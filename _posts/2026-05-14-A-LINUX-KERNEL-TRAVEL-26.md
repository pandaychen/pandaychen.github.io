---
layout:     post
title:  Linux 内核之旅（二十六）：iptables 四表五链的内核实现与数据流分析
subtitle:   基于 v4.11.6 内核的 Netfilter 框架深度拆解
date:       2026-05-14
author:     pandaychen
header-img:
catalog: true
tags:
    - Linux
    - Kernel
    - Netfilter
---

##  0x00    前言

本文代码基于 [v4.11.6](https://elixir.bootlin.com/linux/v4.11.6/source) 版本

本文是 [内核之旅（八）：内核数据包接收](https://pandaychen.github.io/2025/03/02/A-LINUX-KERNEL-TRAVEL-8/) 和 [内核之旅（十）：内核数据包发送](https://pandaychen.github.io/2025/04/02/A-LINUX-KERNEL-TRAVEL-10/) 的深度补充篇，聚焦于 iptables 四表五链机制在内核协议栈中的**精确实现位置、执行顺序和跨层操作能力**。前两篇文章已经完整分析了数据包从网卡到应用层（接收）和从应用层到网卡（发送）的内核函数调用链，其中提到了 `NF_HOOK` 宏在 IP 层的调用，本文深入分析每个 hook 点上四张表的执行逻辑

核心问题：
-   iptables 的四表五链在内核协议栈的**哪个层次**实现？
-   每个 hook 点上，各表按什么顺序执行？各表能做什么？
-   各表如何在 IP 层（L3）的 hook 中**跨层读写** TCP/UDP（L4）头部？
-   四种典型流量场景（入站/转发/出站/发夹弯）的完整 iptables 处理路径是什么？

##  0x01    Netfilter 框架全景

####    如何通俗的理解四表五链
两个问题：
1.  如何通俗的理解四表五链？
2.  哪条链出现在哪张表，是如何界定的？

todo

Netfilter 是 Linux 内核中的包过滤框架，它在 IPv4 协议栈的关键位置插入了 `5` 个 hook 点，允许内核模块在这些点上注册回调函数（按优先级排序）来检查、修改或丢弃数据包

####    五个 hook 点在协议栈中的精确位置

```mermaid
flowchart TD
    subgraph L2_Input ["L2: 网卡驱动 → netif_receive_skb"]
        NIC["网卡收包 → DMA → RingBuffer"]
        NAPI["NAPI poll → skb"]
    end

    subgraph L3_Input ["L3: IP 层接收"]
        IP_RCV["ip_rcv()"]
        HOOK_PRE["NF_INET_PRE_ROUTING<br/>raw(-300) → conntrack(-200)<br/>→ mangle(-150) → nat/DNAT(-100)"]
        IP_RCV_FINISH["ip_rcv_finish() → 路由决策"]
        ROUTE_DEC{"路由决策:<br/>dst.input"}
    end

    subgraph L3_Local_In ["L3: 发往本机"]
        IP_LOCAL_DELIVER["ip_local_deliver()"]
        HOOK_INPUT["NF_INET_LOCAL_IN<br/>mangle(-150) → filter(0)<br/>→ conntrack_confirm(MAX)"]
        IP_LOCAL_DELIVER_FINISH["ip_local_deliver_finish()"]
    end

    subgraph L4 ["L4: 传输层"]
        TCP_RCV["tcp_v4_rcv()"]
        UDP_RCV["udp_rcv()"]
    end

    subgraph L3_Forward ["L3: 转发路径"]
        IP_FORWARD["ip_forward()"]
        HOOK_FORWARD["NF_INET_FORWARD<br/>mangle(-150) → filter(0)"]
        IP_FORWARD_FINISH["ip_forward_finish()"]
    end

    subgraph L3_Output ["L3: 本机发送"]
        IP_LOCAL_OUT["__ip_local_out()"]
        HOOK_OUTPUT["NF_INET_LOCAL_OUT<br/>raw(-300) → conntrack(-200)<br/>→ mangle(-150) → nat/DNAT(-100)<br/>→ filter(0)"]
        DST_OUTPUT["dst_output() → ip_output()"]
    end

    subgraph L3_Post ["L3: 出口"]
        IP_OUTPUT["ip_output()"]
        HOOK_POST["NF_INET_POST_ROUTING<br/>mangle(-150) → nat/SNAT(100)<br/>→ conntrack_confirm(MAX)"]
        IP_FINISH_OUTPUT["ip_finish_output()"]
    end

    subgraph L2_Output ["L2: 网卡驱动发送"]
        DEV_QUEUE["dev_queue_xmit()"]
    end

    NIC --> NAPI --> IP_RCV
    IP_RCV --> HOOK_PRE --> IP_RCV_FINISH --> ROUTE_DEC
    ROUTE_DEC -->|"目的IP是本机"| IP_LOCAL_DELIVER
    ROUTE_DEC -->|"需要转发"| IP_FORWARD

    IP_LOCAL_DELIVER --> HOOK_INPUT --> IP_LOCAL_DELIVER_FINISH
    IP_LOCAL_DELIVER_FINISH --> TCP_RCV
    IP_LOCAL_DELIVER_FINISH --> UDP_RCV

    IP_FORWARD --> HOOK_FORWARD --> IP_FORWARD_FINISH --> IP_OUTPUT

    IP_LOCAL_OUT --> HOOK_OUTPUT --> DST_OUTPUT --> IP_OUTPUT
    IP_OUTPUT --> HOOK_POST --> IP_FINISH_OUTPUT --> DEV_QUEUE
```

####    NF_HOOK 宏的内核实现

`NF_HOOK` 宏是 netfilter 的核心入口，它遍历注册在指定 hook 点上的所有回调函数，按优先级（priority）从小到大执行：

```cpp
//file: include/linux/netfilter.h
static inline int
NF_HOOK(uint8_t pf, unsigned int hook, struct net *net, struct sock *sk,
        struct sk_buff *skb, struct net_device *in, struct net_device *out,
        int (*okfn)(struct net *, struct sock *, struct sk_buff *))
{
    int ret = nf_hook(pf, hook, net, sk, skb, in, out, okfn);
    if (ret == 1)
        ret = okfn(net, sk, skb);   // 所有钩子都NF_ACCEPT，执行后续处理函数
    return ret;
}
```

`nf_hook` 内部遍历注册在该 hook 点上的回调函数链表，每个回调函数返回以下判定之一：

```cpp
//file: include/uapi/linux/netfilter.h
#define NF_DROP   0  // 丢弃该数据包
#define NF_ACCEPT 1  // 放行，继续执行下一个钩子函数
#define NF_STOLEN 2  // 钩子函数接管了该包，不再继续
#define NF_QUEUE  3  // 将包排入用户空间队列（nfqueue）
#define NF_REPEAT 4  // 再次调用当前钩子函数
```

####    钩子注册机制：nf_hook_ops

每个钩子回调通过 [`struct nf_hook_ops`](https://elixir.bootlin.com/linux/v4.11.6/source/include/linux/netfilter.h#L56) 描述，同一 hook 点上的多个回调按 `priority` 从小到大排序执行：

```cpp
//file: include/linux/netfilter.h
struct nf_hook_ops {
    struct list_head    list;
    nf_hookfn           *hook;      // 钩子回调函数指针
    struct module       *owner;
    void                *priv;
    u_int8_t            pf;         // 协议族，如NFPROTO_IPV4
    unsigned int        hooknum;    // hook点编号，如NF_INET_PRE_ROUTING
    int                 priority;   // 优先级，数值越小越先执行
};
```

####    四表五链的优先级常量

各表和 conntrack 模块在内核中通过 [`nf_ip_hook_priorities`](https://elixir.bootlin.com/linux/v4.11.6/source/include/uapi/linux/netfilter_ipv4.h#L58) 枚举定义了优先级，**数值越小越先执行**：

```cpp
//file: include/uapi/linux/netfilter_ipv4.h
//https://elixir.bootlin.com/linux/v4.11.6/source/include/uapi/linux/netfilter_ipv4.h#L57
enum nf_ip_hook_priorities {
    NF_IP_PRI_FIRST = INT_MIN,
    NF_IP_PRI_CONNTRACK_DEFRAG = -400,  // conntrack分片重组
    NF_IP_PRI_RAW = -300,               // raw表
    NF_IP_PRI_SELINUX_FIRST = -225,
    NF_IP_PRI_CONNTRACK = -200,         // conntrack入口(nf_conntrack_in)
    NF_IP_PRI_MANGLE = -150,            // mangle表
    NF_IP_PRI_NAT_DST = -100,           // DNAT（PREROUTING/OUTPUT中的nat表）
    NF_IP_PRI_FILTER = 0,               // filter表
    NF_IP_PRI_SECURITY = 50,            // security表(SELinux)
    NF_IP_PRI_NAT_SRC = 100,            // SNAT（INPUT/POSTROUTING中的nat表）
    NF_IP_PRI_SELINUX_LAST = 225,
    NF_IP_PRI_CONNTRACK_HELPER = 300,   // conntrack helper
    NF_IP_PRI_CONNTRACK_CONFIRM = INT_MAX, // conntrack确认(最后执行)
    NF_IP_PRI_LAST = INT_MAX,
};
```

由此可得出各 hook 点上回调的精确执行顺序：

| Hook 点 | 执行顺序（按 priority 从小到大） |
|---------|------------------------------|
| **PREROUTING** | `raw(-300)` → `conntrack_in(-200)` → `mangle(-150)` → `nat/DNAT(-100)` |
| **INPUT** | `mangle(-150)` → `filter(0)` → `nat/SNAT(100)` → `conntrack_confirm(MAX)` |
| **FORWARD** | `mangle(-150)` → `filter(0)` |
| **OUTPUT** | `raw(-300)` → `conntrack_in(-200)` → `mangle(-150)` → `nat/DNAT(-100)` → `filter(0)` |
| **POSTROUTING** | `mangle(-150)` → `nat/SNAT(100)` → `conntrack_confirm(MAX)` |

####    数据包 + 四表五链完整流转全景（重要）

```mermaid
flowchart TD
    PKT_IN["网卡接收数据包"] --> IP_RCV["ip_rcv()"]

    IP_RCV --> PRE_RAW["PREROUTING: raw表(-300)<br/>可标记NOTRACK跳过conntrack"]
    PRE_RAW --> PRE_CT["PREROUTING: conntrack_in(-200)<br/>创建/查找连接追踪条目"]
    PRE_CT --> PRE_MANGLE["PREROUTING: mangle表(-150)<br/>修改TOS/TTL/MARK"]
    PRE_MANGLE --> PRE_NAT["PREROUTING: nat表/DNAT(-100)<br/>修改目的IP+端口"]
    PRE_NAT --> ROUTE{"路由决策"}

    ROUTE -->|"本机"| IN_MANGLE["INPUT: mangle表(-150)"]
    IN_MANGLE --> IN_FILTER["INPUT: filter表(0)<br/>ACCEPT/DROP/REJECT"]
    IN_FILTER --> IN_NAT["INPUT: nat表/SNAT(100)"]
    IN_NAT --> IN_CT["INPUT: conntrack_confirm(MAX)"]
    IN_CT --> L4["传输层处理<br/>tcp_v4_rcv / udp_rcv"]

    ROUTE -->|"转发"| FWD_MANGLE["FORWARD: mangle表(-150)"]
    FWD_MANGLE --> FWD_FILTER["FORWARD: filter表(0)<br/>ACCEPT/DROP/REJECT"]
    FWD_FILTER --> POST_MANGLE

    L4_SEND["本机应用发包"] --> OUT_RAW["OUTPUT: raw表(-300)"]
    OUT_RAW --> OUT_CT["OUTPUT: conntrack_in(-200)"]
    OUT_CT --> OUT_MANGLE["OUTPUT: mangle表(-150)"]
    OUT_MANGLE --> OUT_NAT["OUTPUT: nat表/DNAT(-100)<br/>本机包重定向(REDIRECT)"]
    OUT_NAT --> OUT_FILTER["OUTPUT: filter表(0)<br/>ACCEPT/DROP/REJECT"]
    OUT_FILTER --> POST_MANGLE

    POST_MANGLE["POSTROUTING: mangle表(-150)"]
    POST_MANGLE --> POST_NAT["POSTROUTING: nat表/SNAT(100)<br/>SNAT/MASQUERADE"]
    POST_NAT --> POST_CT["POSTROUTING: conntrack_confirm(MAX)"]
    POST_CT --> DEV_OUT["dev_queue_xmit → 网卡发送"]
```

##  0x02    四表五链与协议栈层次的映射关系

理解 iptables 的一个关键前提是：**iptables 的所有 `5` 个 hook 点都注册在 IP 层（L3）的内核函数中**，但通过 match/target 扩展模块实现了对 L4（TCP/UDP 端口、TCP flags）乃至更上层的跨层操作能力。本章详细阐明各层次与 iptables 的关系

####    L2（链路层）与 Netfilter 的关系

iptables 本身不在 L2 执行。但 Linux 内核提供了 **bridge netfilter**（`br_netfilter`）机制，允许经过网桥（bridge）转发的 L2 流量被"提升"到 L3 的 iptables 规则处理

1、`br_netfilter` 的工作原理

当一个数据包在网桥设备（如 `cni0`、`docker0`）上进行 L2 转发时，正常情况下它只经过链路层处理，**不会进入 IP 层**，因此 iptables 规则不会生效。`br_netfilter` 模块通过在桥接路径中插入额外的 hook，将桥接包"伪装"成路由包送入 iptables 处理：

```cpp
//file: net/bridge/br_netfilter_hooks.c
// 桥接版的PREROUTING hook
static unsigned int br_nf_pre_routing(void *priv,
                                       struct sk_buff *skb,
                                       const struct nf_hook_state *state)
{
    // ...
    // 将桥接的skb伪装成路由包，调用 NF_HOOK(NF_INET_PRE_ROUTING)
    // 让iptables的PREROUTING链也能处理桥接流量
    nf_bridge_pull_encap_header(skb);
    // ...
    NF_HOOK(NFPROTO_IPV4, NF_INET_PRE_ROUTING, ...);
}
```

2、控制开关

```bash
# 开启：桥接流量经过iptables处理（Kubernetes要求开启）
sysctl -w net.bridge.bridge-nf-call-iptables=1

# 关闭：桥接流量不经过iptables（纯L2转发，性能更好）
sysctl -w net.bridge.bridge-nf-call-iptables=0
```

3、Kubernetes 为何要求开启 `bridge-nf-call-iptables`

在 Kubernetes 中，Pod 通过 veth pair 连接到宿主机的 `cni0`（或 `cbr0`）网桥。同一 Node 上两个 Pod 之间的通信实际上是**网桥的 L2 转发**，数据包不经过 IP 层路由。如果不开启 `bridge-nf-call-iptables`，kube-proxy 在 PREROUTING 链中配置的 DNAT 规则（将 ClusterIP 转换为 PodIP）将不会对同 Node 内的 Pod-to-Service 流量生效

```mermaid
flowchart LR
    subgraph without_br_nf ["bridge-nf-call-iptables=0"]
        A1["Pod A veth"] --> B1["cni0 网桥<br/>L2 转发"]
        B1 --> C1["Pod B veth"]
        D1["iptables PREROUTING<br/>DNAT 规则"] -.->|"不生效!"| B1
    end

    subgraph with_br_nf ["bridge-nf-call-iptables=1"]
        A2["Pod A veth"] --> B2["cni0 网桥"]
        B2 --> E2["br_nf_pre_routing<br/>提升到 L3 处理"]
        E2 --> F2["iptables PREROUTING<br/>DNAT 生效!"]
        F2 --> C2["Pod B veth"]
    end
```

####    L3（IP 层）：四表五链的主战场

所有 `5` 个 hook 点的宿主函数都位于 IP 层（`net/ipv4/ip_output.c` 和 `net/ipv4/ip_input.c`）：

| Hook 点 | 宿主内核函数 | 源码文件 | 触发时机 |
|---------|------------|---------|---------|
| `NF_INET_PRE_ROUTING` | `ip_rcv()` | `net/ipv4/ip_input.c` | 数据包经过 IP 层校验后、路由决策前 |
| `NF_INET_LOCAL_IN` | `ip_local_deliver()` | `net/ipv4/ip_input.c` | 路由决策后确认发往本机 |
| `NF_INET_FORWARD` | `ip_forward()` | `net/ipv4/ip_forward.c` | 路由决策后确认需要转发 |
| `NF_INET_LOCAL_OUT` | `__ip_local_out()` | `net/ipv4/ip_output.c` | 本机进程发出的包进入 IP 层 |
| `NF_INET_POST_ROUTING` | `ip_output()` | `net/ipv4/ip_output.c` | 数据包即将离开 IP 层发往 L2 |

各表在 L3 层的操作对象：

| 表 | 操作的 L3 字段 | 内核实现 |
|----|--------------|---------|
| raw | 控制 conntrack 行为（不直接修改 IP 头） | 设置 `skb->nfct = NULL`，标记 `NOTRACK` |
| mangle | `iph->tos`（TOS/DSCP）、`iph->ttl`（TTL）、`skb->mark`（内核元数据，不在包头中） | `xt_TOS`/`xt_HL` target 修改 IP 头字段 |
| nat | `iph->saddr`（源 IP）、`iph->daddr`（目的 IP） | `nf_nat_l3proto_ipv4->manip_pkt()` 修改 IP 地址并重算 IP 校验和 |
| filter | 基于 `iph->saddr`/`daddr`/`protocol` 等字段做匹配（只读） | `ipt_do_table()` 中的 `ip_packet_match()` |

####    L3 层对 L4（传输层）字段的跨层访问

这是理解 iptables 架构的一个关键点：**iptables 规则在 L3 的 hook 中执行，但可以读取和修改 L4（TCP/UDP）头部字段**

1、读取 L4 字段（match 匹配阶段）

在 `ipt_do_table()` 的规则匹配循环中，如果规则指定了 `-p tcp` 或 `-p udp`，会调用对应的 xt_match 扩展模块来检查 L4 头部。这些模块通过 `skb_header_pointer()` 安全地从 skb 中读取 L4 头部：

```cpp
//file: net/netfilter/xt_tcpudp.c
// -p tcp 的match函数
static bool tcp_mt(const struct sk_buff *skb, struct xt_action_param *par)
{
    const struct xt_tcp *tcpinfo = par->matchinfo;
    const struct tcphdr *th;
    struct tcphdr _tcph;

    // 从skb中安全地读取TCP头部（处理skb分页的情况）
    th = skb_header_pointer(skb, par->thoff, sizeof(_tcph), &_tcph);
    if (th == NULL) {
        par->hotdrop = true;
        return false;
    }

    // 检查源端口范围: -p tcp --sport 1024:65535
    if (!port_match(tcpinfo->spts[0], tcpinfo->spts[1],
                    ntohs(th->source), !!(tcpinfo->invflags & XT_TCP_INV_SRCPT)))
        return false;

    // 检查目的端口范围: -p tcp --dport 80
    if (!port_match(tcpinfo->dpts[0], tcpinfo->dpts[1],
                    ntohs(th->dest), !!(tcpinfo->invflags & XT_TCP_INV_DSTPT)))
        return false;

    // 检查TCP flags: --tcp-flags SYN,ACK SYN
    if (tcpinfo->option) {
        if (tcpinfo->flg_mask) {
            if ((IsSetMask(th, tcpinfo->flg_mask) ^ IsSetMask(th, tcpinfo->flg_cmp))
                    & tcpinfo->flg_mask)
                return false;
        }
    }
    return true;
}
```

```cpp
//file: include/linux/skbuff.h
// skb_header_pointer 用于安全地访问可能跨页的skb头部数据
static inline void *skb_header_pointer(const struct sk_buff *skb, int offset,
                                        int len, void *buffer)
{
    int hlen = skb_headlen(skb);
    if (hlen - offset >= len)
        return skb->data + offset;  // 快速路径：数据在线性区
    // 慢速路径：数据跨页，需要拷贝到buffer
    if (skb_copy_bits(skb, offset, buffer, len) < 0)
        return NULL;
    return buffer;
}
```

2、修改 L4 字段（target 执行阶段）

NAT 模块在修改 L3 地址的同时修改 L4 端口。以 DNAT 为例，`nf_nat_packet()` 最终调用 L4 协议特定的 `manip_pkt()` 修改端口并重算校验和：

```cpp
//file: net/netfilter/nf_nat_proto_tcp.c
static bool tcp_manip_pkt(struct sk_buff *skb, ...)
{
    struct tcphdr *hdr;
    // ...
    hdr = (struct tcphdr *)(skb->data + hdroff);

    if (maniptype == NF_NAT_MANIP_SRC) {
        // SNAT：修改TCP源端口
        inet_proto_csum_replace2(&hdr->check, skb,
                                 hdr->source, tuple->src.u.tcp.port, false);
        hdr->source = tuple->src.u.tcp.port;
    } else {
        // DNAT：修改TCP目的端口
        inet_proto_csum_replace2(&hdr->check, skb,
                                 hdr->dest, tuple->dst.u.tcp.port, false);
        hdr->dest = tuple->dst.u.tcp.port;
    }
    return true;
}
```

```cpp
//file: net/netfilter/nf_nat_proto_udp.c
static bool udp_manip_pkt(struct sk_buff *skb, ...)
{
    struct udphdr *hdr;
    // ...
    hdr = (struct udphdr *)(skb->data + hdroff);

    if (maniptype == NF_NAT_MANIP_SRC) {
        inet_proto_csum_replace2(&hdr->check, skb,
                                 hdr->source, tuple->src.u.udp.port, false);
        hdr->source = tuple->src.u.udp.port;
    } else {
        inet_proto_csum_replace2(&hdr->check, skb,
                                 hdr->dest, tuple->dst.u.udp.port, false);
        hdr->dest = tuple->dst.u.udp.port;
    }
    return true;
}
```

跨层操作的内核调用链如下：

```mermaid
flowchart TD
    A["ipt_do_table() — L3 hook中执行"] --> B{"规则包含L4匹配?<br/>如 -p tcp --dport 80"}
    B -->|"是"| C["调用 xt_match->match()"]
    C --> D["tcp_mt() / udp_mt()"]
    D --> E["skb_header_pointer(skb, thoff, ...)<br/>从skb中安全读取L4头部"]
    E --> F["读取 th->dest / th->source / th->flags<br/>与规则条件比较"]

    A --> G{"规则target是NAT?<br/>如 -j DNAT --to IP:PORT"}
    G -->|"是"| H["nf_nat_packet()"]
    H --> I["L3修改: manip_pkt()<br/>修改 iph->saddr 或 iph->daddr<br/>重算IP校验和"]
    H --> J["L4修改: tcp_manip_pkt() / udp_manip_pkt()<br/>修改 th->source/dest 或 uh->source/dest<br/>重算L4校验和"]
```

####    L4（传输层）自身的过滤机制

TCP/UDP 层函数（`tcp_v4_rcv` / `udp_rcv`）中**没有** netfilter hook 点。传输层有自己的独立过滤机制，与 iptables 无关：

| 机制 | 内核函数 | 功能 | 与 iptables 的区别 |
|------|---------|------|------------------|
| `sk_filter` | `sk_filter_trim_cap()` | BPF socket filter（`SO_ATTACH_FILTER`） | socket 级别的包过滤，在传输层执行 |
| socket lookup | `__inet_lookup_skb()` / `__udp4_lib_lookup_skb()` | 查找目标 socket | 找不到 socket 则发 RST/ICMP，与 iptables 无关 |
| TCP syncookie | `tcp_v4_cookie_check()` | SYN flood 防护 | 传输层的 TCP 状态机保护机制 |
| TCP 序号校验 | `tcp_sequence()` | 检查 TCP 序号是否在接收窗口内 | 传输层协议合法性检查 |

Conntrack 的 L4 协议追踪器虽然追踪 TCP/UDP 状态，但它们注册在 L3 的 hook 中执行（`NF_IP_PRI_CONNTRACK = -200`），而非在 `tcp_v4_rcv` / `udp_rcv` 中：

```cpp
//file: net/netfilter/nf_conntrack_proto_tcp.c
// TCP连接追踪器 — 在L3 hook中执行，但解析L4 TCP状态
static int tcp_packet(struct nf_conn *ct,
                      const struct sk_buff *skb, ...)
{
    struct tcphdr _tcph;
    const struct tcphdr *th;
    // 在L3 hook中读取L4 TCP头部
    th = skb_header_pointer(skb, dataoff, sizeof(_tcph), &_tcph);
    // 根据TCP flags更新conntrack的TCP状态机
    // SYN → SYN_SENT → SYN_RECV → ESTABLISHED → FIN_WAIT → ...
    new_state = tcp_conntracks[dir][index][old_state];
    // ...
}
```

####    L7（应用层）与 iptables 的间接关系

iptables 本身不检查 L7 内容，但以下机制在 L3 hook 中间接涉及 L7：

-   **conntrack helper**（`nf_conntrack_ftp` 等）：在 `NF_IP_PRI_CONNTRACK_HELPER = 300` 优先级的 hook 中解析 L7 协议数据（如 FTP `PORT` 命令），创建 RELATED 连接期望（expectation），使后续的 FTP 数据连接能通过防火墙
-   **xt_string** 模块：在 L3 hook 中对 skb payload 做字符串匹配（如 `-m string --string "GET /" --algo bm`），性能差，生产环境极少使用

####    总结：各层与 iptables 的关系对照表

| 协议栈层次 | Netfilter Hook | 可操作字段 | 实现机制 |
|-----------|---------------|-----------|---------|
| **L2 链路层** | 无直接 hook | 无（但 `br_netfilter` 可将桥接流量提升到 L3） | `br_nf_pre_routing()` 将桥接包伪装成路由包 |
| **L3 IP 层** | **全部 5 个 hook** | IP 头全部字段：`saddr`/`daddr`/`tos`/`ttl`/`protocol` | 各表通过 `ipt_do_table()` 执行 |
| **L3→L4 跨层读取** | 在 L3 hook 中执行 | `tcphdr->source`/`dest`/`flags`，`udphdr->source`/`dest` | `skb_header_pointer()` 安全读取 |
| **L3→L4 跨层修改** | 在 L3 hook 中执行 | 端口：`th->source`/`dest`，`uh->source`/`dest` | `nf_nat_l4proto->manip_pkt()` 修改 + 重算校验和 |
| **L4 传输层** | 无 hook | `sk_filter`(BPF)、socket lookup、TCP 状态机 | 独立于 netfilter 的过滤机制 |
| **L7 应用层** | 无 hook | conntrack helper 可解析 L7 | `nf_conntrack_ftp` 等 helper 模块 |

##  0x03    四张表的内核注册与功能详解

####    raw 表：`iptable_raw` 模块

raw 表注册在 `PREROUTING` 和 `OUTPUT` 链上，优先级 `-300`，是所有表中最先执行的。其主要作用是通过 `-j CT --notrack` 或 `-j NOTRACK` 让指定的数据包跳过 conntrack，在高性能场景（如 DNS 服务器）中减少 conntrack 表的压力

```cpp
//file: net/ipv4/netfilter/iptable_raw.c
static const struct xt_table packet_raw = {
    .name = "raw",
    .valid_hooks = RAW_VALID_HOOKS,  // PREROUTING | OUTPUT
    .me = THIS_MODULE,
    .af = NFPROTO_IPV4,
    .priority = NF_IP_PRI_RAW,      // -300
};

// 注册在PREROUTING上的hook
static struct nf_hook_ops *rawtable_ops __read_mostly;

static int __init iptable_raw_init(void)
{
    // 注册raw表，获取nf_hook_ops
    rawtable_ops = xt_hook_ops_alloc(&packet_raw, iptable_raw_hook);
    // ...
    return ipt_register_table(net, &packet_raw, ...);
}
```

`-j CT --notrack` 的内核实现（v4.11.6 中为 `xt_CT` target）：

```cpp
//file: net/netfilter/xt_CT.c
static unsigned int xt_ct_target(struct sk_buff *skb,
                                  const struct xt_action_param *par)
{
    const struct xt_ct_target_info_v1 *info = par->targinfo;

    if (info->flags & XT_CT_NOTRACK) {
        // 将skb的conntrack指针设置为untracked
        // 后续conntrack_in()看到此标记会跳过追踪
        skb->nfct = &nf_ct_untracked_get()->ct_general;
        skb->nfctinfo = IP_CT_NEW;
        nf_conntrack_get(skb->nfct);
    }
    return XT_CONTINUE;
}
```

####    mangle 表：`iptable_mangle` 模块

mangle 表注册在**全部 `5` 条链**上，优先级 `-150`，主要用于修改包头字段和内核元数据

```cpp
//file: net/ipv4/netfilter/iptable_mangle.c
static const struct xt_table packet_mangler = {
    .name = "mangle",
    .valid_hooks = MANGLE_VALID_HOOKS,  // 全部5条链
    .me = THIS_MODULE,
    .af = NFPROTO_IPV4,
    .priority = NF_IP_PRI_MANGLE,       // -150
};
```

mangle 表在 OUTPUT 链上有特殊处理，如果 mangle 规则修改了 `skb->mark`、`iph->tos` 或 `iph->saddr`（影响路由选择的字段），会触发**路由重查找**：

```cpp
//file: net/ipv4/netfilter/iptable_mangle.c
static unsigned int
iptable_mangle_hook(void *priv, struct sk_buff *skb,
                    const struct nf_hook_state *state)
{
    // 仅在OUTPUT链上做特殊处理
    if (state->hook == NF_INET_LOCAL_OUT) {
        // 保存修改前的mark/tos/saddr
        mark = skb->mark;
        iph = ip_hdr(skb);
        saddr = iph->saddr;
        daddr = iph->daddr;
        tos = iph->tos;

        ret = ipt_do_table(skb, state, state->net->ipv4.iptable_mangle);

        if (ret != NF_DROP && ret != NF_STOLEN) {
            iph = ip_hdr(skb);
            // 如果mark/tos/saddr/daddr被修改了，需要重新路由
            if (iph->saddr != saddr || iph->daddr != daddr ||
                skb->mark != mark || iph->tos != tos) {
                err = ip_route_me_harder(state->net, skb, RTN_UNSPEC);
                if (err < 0)
                    ret = NF_DROP_ERR(err);
            }
        }
        return ret;
    }
    // 其他链直接调用ipt_do_table
    return ipt_do_table(skb, state, state->net->ipv4.iptable_mangle);
}
```

mangle 表常用 target 及其 L3/L4 影响：

| Target | 操作层次 | 内核函数 | 说明 |
|--------|---------|---------|------|
| `MARK` | 内核元数据（非包头） | `xt_MARK` → 修改 `skb->mark` | 用于策略路由、tc、connmark |
| `TOS` | L3（`iph->tos`） | `xt_DSCP` / `xt_TOS` | 修改 IP 头的 TOS/DSCP 字段 |
| `TTL` | L3（`iph->ttl`） | `ipt_TTL` | 修改 IP 头的 TTL 字段 |
| `CONNMARK` | 内核元数据 | `xt_CONNMARK` → 修改 `ct->mark` | 将 skb mark 保存到 conntrack 条目或反向 |
| `CLASSIFY` | 内核元数据 | 修改 `skb->priority` | 影响 TC 的队列分类 |

####    nat 表：`iptable_nat` 模块

nat 表注册在 `PREROUTING`、`INPUT`、`OUTPUT`、`POSTROUTING` 四条链上。在 `PREROUTING`/`OUTPUT` 中做 DNAT（优先级 `-100`），在 `INPUT`/`POSTROUTING` 中做 SNAT（优先级 `100`）

```cpp
//file: net/ipv4/netfilter/iptable_nat.c
static const struct xt_table nf_nat_ipv4_table = {
    .name = "nat",
    .valid_hooks = (1 << NF_INET_PRE_ROUTING) |
                   (1 << NF_INET_POST_ROUTING) |
                   (1 << NF_INET_LOCAL_OUT) |
                   (1 << NF_INET_LOCAL_IN),
    .me = THIS_MODULE,
    .af = NFPROTO_IPV4,
};
```

NAT 的核心设计原则，**仅首包匹配规则，后续包自动转换**：

```cpp
//file: net/ipv4/netfilter/nf_nat_l3proto_ipv4.c
static unsigned int
nf_nat_ipv4_fn(void *priv, struct sk_buff *skb,
               const struct nf_hook_state *state,
               unsigned int (*do_chain)(...))
{
    struct nf_conn *ct;
    enum ip_conntrack_info ctinfo;

    ct = nf_ct_get(skb, &ctinfo);

    switch (ctinfo) {
    case IP_CT_NEW:
        // 仅对连接的第一个包执行iptables nat规则匹配
        return do_chain(priv, skb, state, ct);

    default:
        // ESTABLISHED/RELATED状态的包
        // 直接根据conntrack条目中记录的NAT信息进行转换
        // 无需再遍历iptables规则
        return nf_nat_packet(ct, ctinfo, state->hook, skb);
    }
}
```

`nf_nat_packet()` 执行实际的 L3+L4 修改：

```cpp
//file: net/netfilter/nf_nat_core.c
unsigned int
nf_nat_packet(struct nf_conn *ct, enum ip_conntrack_info ctinfo,
              unsigned int hooknum, struct sk_buff *skb)
{
    enum nf_nat_manip_type mtype = HOOK2MANIP(hooknum);
    // PREROUTING/OUTPUT → NF_NAT_MANIP_DST (DNAT)
    // INPUT/POSTROUTING → NF_NAT_MANIP_SRC (SNAT)

    // 从conntrack条目获取转换后的地址信息
    struct nf_conntrack_tuple target;
    nf_ct_invert_tuplepr(&target, &ct->tuplehash[!dir].tuple);

    // 修改L3头（IP地址）
    l3proto->manip_pkt(skb, ...);   // 修改 iph->saddr 或 iph->daddr
    // 修改L4头（端口）
    l4proto->manip_pkt(skb, ...);   // 修改 th->source/dest 或 uh->source/dest

    return NF_ACCEPT;
}
```

nat 表的常用 target：

| Target | L3 修改 | L4 修改 | 典型用法 |
|--------|--------|--------|---------|
| `DNAT` | `iph->daddr` | `th/uh->dest` | `-j DNAT --to-destination 10.244.1.5:8080` |
| `SNAT` | `iph->saddr` | `th/uh->source` | `-j SNAT --to-source 192.168.1.1` |
| `MASQUERADE` | `iph->saddr`（动态选择出口 IP） | `th/uh->source` | `-j MASQUERADE`（出口 IP 不固定时） |
| `REDIRECT` | `iph->daddr`（改为接收网卡 IP） | `th/uh->dest` | `-j REDIRECT --to-ports 3128`（透明代理） |

####    filter 表：`iptable_filter` 模块

filter 表注册在 `INPUT`、`FORWARD`、`OUTPUT` 三条链上，优先级 `0`，是默认表（`iptables` 命令不指定 `-t` 时操作的就是 filter 表）

```cpp
//file: net/ipv4/netfilter/iptable_filter.c
static const struct xt_table packet_filter = {
    .name = "filter",
    .valid_hooks = FILTER_VALID_HOOKS,  // INPUT | FORWARD | OUTPUT
    .me = THIS_MODULE,
    .af = NFPROTO_IPV4,
    .priority = NF_IP_PRI_FILTER,       // 0
};
```

filter 表的 target 都是终端动作，决定包的最终命运：

| Target | 动作 | 说明 |
|--------|------|------|
| `ACCEPT` | 放行 | `NF_HOOK` 返回 `NF_ACCEPT`，继续后续 hook |
| `DROP` | 静默丢弃 | `NF_HOOK` 返回 `NF_DROP`，不发送任何响应 |
| `REJECT` | 拒绝并响应 | 发送 ICMP port unreachable 或 TCP RST 后丢弃 |
| `LOG` | 记录日志 | 记录到 syslog 后继续匹配下一条规则（非终端动作） |

####    ipt_do_table：核心匹配引擎

[`ipt_do_table`](https://elixir.bootlin.com/linux/v4.11.6/source/net/ipv4/netfilter/ip_tables.c#L232) 是所有表共用的规则匹配函数，逐条遍历规则链：

```cpp
//file: net/ipv4/netfilter/ip_tables.c
unsigned int
ipt_do_table(struct sk_buff *skb,
             const struct nf_hook_state *state,
             struct xt_table *table)
{
    const struct ipt_entry *e;
    const struct xt_entry_target *t;
    const struct xt_entry_match *ematch;
    struct xt_counters *counter;
    unsigned int verdict = NF_DROP;
    const char *indev, *outdev;
    const void *table_base;

    // 获取当前CPU对应的规则表数据
    private = table->private;
    table_base = private->entries;
    e = get_entry(table_base, private->hook_entry[hook]);

    do {
        // === 第一步：L3匹配 ===
        // 检查IP头部字段（源IP/目的IP/协议/入口设备/出口设备）
        if (!ip_packet_match(ip, indev, outdev, &e->ip, acpar.fragoff)) {
no_match:
            e = ipt_next_entry(e);  // 不匹配，跳到下一条规则
            continue;
        }

        // === 第二步：扩展匹配（可能跨层读取L4） ===
        // 遍历 -m 参数指定的扩展match模块
        xt_ematch_foreach(ematch, e) {
            acpar.match = ematch->u.kernel.match;
            // 调用match函数，如tcp_mt()会读取L4头部
            if (!acpar.match->match(skb, &acpar))
                goto no_match;
        }

        // === 第三步：所有条件匹配，执行target ===
        counter = xt_get_this_cpu_counter(&e->counters);
        ADD_COUNTER(*counter, skb->len, 1);  // 更新计数器

        t = ipt_get_target_c(e);
        if (!t->u.kernel.target->target) {
            // 内置target（如跳转到自定义链）
            // ...
        } else {
            // 调用target函数（如DNAT/SNAT会修改L3+L4）
            verdict = t->u.kernel.target->target(skb, &acpar);
        }
        // ...
    } while (e != NULL);

    return verdict;
}
```

从代码可以看出，`ipt_do_table` 的规则匹配是**线性遍历**的：从链表头逐条匹配，直到命中规则或遍历完毕。规则数量直接影响性能

##  0x04    各 Hook 点的内核源码深度分析

####    PREROUTING：ip_rcv → NF_HOOK → ip_rcv_finish

PREROUTING 是接收路径上的第一个 hook 点，位于 `ip_rcv()` 中，在 IP 头基本校验完成后、路由决策前执行

```cpp
//file: net/ipv4/ip_input.c
int ip_rcv(struct sk_buff *skb, struct net_device *dev,
           struct packet_type *pt, struct net_device *orig_dev)
{
    struct iphdr *iph;
    struct net *net = dev_net(dev);
    u32 len;

    // IP头合法性检查（版本、头长度、校验和等）
    // ...
    iph = ip_hdr(skb);
    if (iph->ihl < 5 || iph->version != 4)
        goto inhdr_error;

    if (unlikely(ip_fast_csum((u8 *)iph, iph->ihl)))
        goto csum_error;

    len = ntohs(iph->tot_len);
    if (skb->len < len)
        goto drop;

    // 进入PREROUTING hook
    return NF_HOOK(NFPROTO_IPV4, NF_INET_PRE_ROUTING,
                   net, NULL, skb, dev, NULL,
                   ip_rcv_finish);  // 所有hook通过后执行ip_rcv_finish
}
```

PREROUTING 上回调的执行顺序和各表可做的操作：

```mermaid
flowchart TD
    A["ip_rcv() 完成IP头校验"] --> B["NF_HOOK: NF_INET_PRE_ROUTING"]

    B --> C["1. raw表 (priority=-300)<br/>iptable_raw_hook → ipt_do_table<br/>可执行: -j CT --notrack 跳过conntrack<br/>操作层次: 控制conntrack行为"]

    C --> D["2. conntrack_in (priority=-200)<br/>nf_conntrack_in()<br/>提取L3+L4五元组 → 查找/创建conntrack条目<br/>跨层: 读取L4 sport/dport/flags"]

    D --> E["3. mangle表 (priority=-150)<br/>iptable_mangle_hook → ipt_do_table<br/>可执行: -j MARK/TOS/TTL<br/>操作层次: L3(tos,ttl) + 内核元数据(mark)"]

    E --> F["4. nat表/DNAT (priority=-100)<br/>nf_nat_ipv4_in → ipt_do_table(nat表)<br/>可执行: -j DNAT --to-destination IP:PORT<br/>操作层次: L3(iph→daddr) + L4(th/uh→dest)"]

    F --> G["ip_rcv_finish() → 路由决策<br/>注意: DNAT修改了daddr后<br/>路由决策基于新的目的IP"]
```

**DNAT 影响路由决策**的关键点：`ip_rcv_finish()` 中的路由查找（`ip_route_input_noref`）发生在 PREROUTING hook **之后**。如果 DNAT 修改了 `iph->daddr`，路由决策会基于修改后的目的 IP。这是 Kubernetes 中 ClusterIP 被 DNAT 为 PodIP 后能正确路由到 Pod 的根本原因

####    INPUT：ip_local_deliver → NF_HOOK → ip_local_deliver_finish

INPUT 在路由决策确认"目的 IP 是本机"后执行，是接收路径到达传输层前的最后一道关卡

```cpp
//file: net/ipv4/ip_input.c
int ip_local_deliver(struct sk_buff *skb)
{
    struct net *net = dev_net(skb->dev);

    // 处理IP分片重组
    if (ip_is_fragment(ip_hdr(skb))) {
        if (ip_defrag(net, skb, IP_DEFRAG_LOCAL_DELIVER))
            return 0;
    }

    return NF_HOOK(NFPROTO_IPV4, NF_INET_LOCAL_IN,
                   net, NULL, skb, skb->dev, NULL,
                   ip_local_deliver_finish);
}
```

INPUT 上回调的执行顺序：

```mermaid
flowchart TD
    A["ip_local_deliver()<br/>IP分片重组完成"] --> B["NF_HOOK: NF_INET_LOCAL_IN"]

    B --> C["1. mangle表 (priority=-150)<br/>可修改: TOS/TTL/MARK"]

    C --> D["2. filter表 (priority=0)<br/>可执行: ACCEPT/DROP/REJECT<br/>这是防火墙入站过滤的核心位置<br/>匹配: -p tcp --dport 22 -j ACCEPT"]

    D --> E["3. nat表/SNAT (priority=100)<br/>较新内核支持INPUT链的SNAT"]

    E --> F["4. conntrack_confirm (priority=MAX)<br/>nf_conntrack_confirm()<br/>将unconfirmed的conntrack条目<br/>正式插入全局哈希表"]

    F --> G["ip_local_deliver_finish()<br/>根据iph→protocol分发到传输层:<br/>protocol=6 → tcp_v4_rcv()<br/>protocol=17 → udp_rcv()"]
```

`ip_local_deliver_finish()` 完成协议分发后，数据包进入 L4 传输层。此后 iptables 不再介入：

```cpp
//file: net/ipv4/ip_input.c
static int ip_local_deliver_finish(struct net *net, struct sock *sk,
                                    struct sk_buff *skb)
{
    // 去掉IP头，露出L4头部
    __skb_pull(skb, skb_network_header_len(skb));

    int protocol = ip_hdr(skb)->protocol;
    const struct net_protocol *ipprot;

    rcu_read_lock();
    // 根据协议号查找处理函数
    ipprot = rcu_dereference(inet_protos[protocol]);
    if (ipprot) {
        // TCP → tcp_v4_rcv()
        // UDP → udp_rcv()
        ret = ipprot->handler(skb);
    }
    rcu_read_unlock();
    return ret;
}
```

####    FORWARD：ip_forward → NF_HOOK → ip_forward_finish

FORWARD 在路由决策确认"需要转发"后执行，是网关/路由器场景的核心 hook 点

```cpp
//file: net/ipv4/ip_forward.c
int ip_forward(struct sk_buff *skb)
{
    struct iphdr *iph = ip_hdr(skb);
    struct rtable *rt = skb_rtable(skb);
    struct ip_options *opt = &(IPCB(skb)->opt);

    // 检查TTL：转发会递减TTL，如果已经是1则丢弃并发送ICMP
    if (ip_hdr(skb)->ttl <= 1)
        goto too_many_hops;

    // 检查strict source routing选项
    if (!ip_may_fragment(skb) && ip_exceeds_mtu(skb, dst_mtu(&rt->dst))) {
        // 包大于出口MTU且设置了DF位 → 发送ICMP需要分片
        IP_INC_STATS(net, IPSTATS_MIB_FRAGFAILS);
        icmp_send(skb, ICMP_DEST_UNREACH, ICMP_FRAG_NEEDED,
                  htonl(dst_mtu(&rt->dst)));
        goto drop;
    }

    // 确保skb可写（因为要修改TTL）
    if (skb_cow(skb, LL_RESERVED_SPACE(rt->dst.dev) + rt->dst.header_len))
        goto drop;
    iph = ip_hdr(skb);

    // 递减TTL
    ip_decrease_ttl(iph);

    // 进入FORWARD hook
    return NF_HOOK(NFPROTO_IPV4, NF_INET_FORWARD,
                   net, NULL, skb, skb->dev, rt->dst.dev,
                   ip_forward_finish);

too_many_hops:
    IP_INC_STATS(net, IPSTATS_MIB_INHDRERRORS);
    icmp_send(skb, ICMP_TIME_EXCEEDED, ICMP_EXC_TTL, 0);
drop:
    kfree_skb(skb);
    return NET_RX_DROP;
}
```

FORWARD 上回调的执行顺序：

```mermaid
flowchart TD
    A["ip_forward()<br/>TTL递减完成"] --> B["NF_HOOK: NF_INET_FORWARD"]

    B --> C["1. mangle表 (priority=-150)<br/>可修改: TOS/TTL/MARK"]

    C --> D["2. filter表 (priority=0)<br/>可执行: ACCEPT/DROP/REJECT<br/>这是网关防火墙的核心过滤位置<br/>匹配: -i eth0 -o eth1 -j ACCEPT"]

    D --> E["ip_forward_finish()<br/>→ dst_output() → ip_output()"]
```

FORWARD 链上**没有 raw 表、nat 表和 conntrack**，因为：
-   **raw 和 conntrack**：在 PREROUTING 中已经处理过了
-   **nat**：DNAT 在 PREROUTING 中做，SNAT 在 POSTROUTING 中做，FORWARD 链只负责过滤转发流量

####    OUTPUT：__ip_local_out → NF_HOOK → dst_output

OUTPUT 是本机进程发出的包进入 IP 层后的第一个 hook 点。它是**唯一一个同时注册了全部四张表**的 hook（除 PREROUTING 外最复杂的）

```cpp
//file: net/ipv4/ip_output.c
int __ip_local_out(struct net *net, struct sock *sk, struct sk_buff *skb)
{
    struct iphdr *iph = ip_hdr(skb);

    iph->tot_len = htons(skb->len);    // 设置IP包总长度
    ip_send_check(iph);                  // 计算IP头校验和
    skb->protocol = htons(ETH_P_IP);

    return nf_hook(NFPROTO_IPV4, NF_INET_LOCAL_OUT,
                   net, sk, skb, NULL, skb_dst(skb)->dev,
                   dst_output);
}
```

OUTPUT 上回调的执行顺序：

```mermaid
flowchart TD
    A["__ip_local_out()<br/>IP头校验和计算完成"] --> B["NF_HOOK: NF_INET_LOCAL_OUT"]

    B --> C["1. raw表 (priority=-300)<br/>可执行: -j CT --notrack<br/>跳过本机发出包的conntrack"]

    C --> D["2. conntrack_in (priority=-200)<br/>为本机发出的包创建conntrack条目"]

    D --> E["3. mangle表 (priority=-150)<br/>可修改: TOS/TTL/MARK<br/>如果修改了影响路由的字段<br/>→ ip_route_me_harder() 重新路由"]

    E --> F["4. nat表/DNAT (priority=-100)<br/>OUTPUT链中的nat是DNAT<br/>用于本机包重定向:<br/>-j REDIRECT --to-ports 3128<br/>-j DNAT --to-destination 127.0.0.1:8080"]

    F --> G["5. filter表 (priority=0)<br/>可执行: ACCEPT/DROP/REJECT<br/>出站过滤:<br/>-p tcp --dport 25 -j DROP"]

    G --> H["dst_output() → ip_output()"]
```

OUTPUT 链中 nat 表的特殊性：在 OUTPUT 中，nat 表执行的是 **DNAT**（`NF_IP_PRI_NAT_DST = -100`），而非 SNAT。这用于将本机发出的包重定向到其他地址，典型用法是透明代理的 `REDIRECT` target

####    POSTROUTING：ip_output → NF_HOOK → ip_finish_output

POSTROUTING 是数据包离开 IP 层前的最后一个 hook，是 SNAT/MASQUERADE 的执行位置

```cpp
//file: net/ipv4/ip_output.c
int ip_output(struct net *net, struct sock *sk, struct sk_buff *skb)
{
    struct net_device *dev = skb_dst(skb)->dev;

    IP_UPD_PO_STATS(net, IPSTATS_MIB_OUT, skb->len);

    skb->dev = dev;
    skb->protocol = htons(ETH_P_IP);

    return NF_HOOK_COND(NFPROTO_IPV4, NF_INET_POST_ROUTING,
                        net, sk, skb, NULL, dev,
                        ip_finish_output,
                        !(IPCB(skb)->flags & IPSKB_REROUTED));
}
```

POSTROUTING 上回调的执行顺序：

```mermaid
flowchart TD
    A["ip_output()"] --> B["NF_HOOK: NF_INET_POST_ROUTING"]

    B --> C["1. mangle表 (priority=-150)<br/>最后一次修改包头的机会"]

    C --> D["2. nat表/SNAT (priority=100)<br/>SNAT: 修改源IP+源端口<br/>-j SNAT --to-source 1.2.3.4<br/>MASQUERADE: 动态选择出口IP<br/>-j MASQUERADE<br/>操作: iph→saddr(L3) + th/uh→source(L4)"]

    D --> E["3. conntrack_confirm (priority=MAX)<br/>将unconfirmed的conntrack条目<br/>正式插入全局哈希表<br/>（转发路径的confirm点）"]

    E --> F["ip_finish_output()<br/>→ IP分片(如需要)<br/>→ ip_finish_output2()<br/>→ 邻居子系统 → L2"]
```

##  0x05    Conntrack 连接追踪在完整数据流中的行为

Conntrack 在数据包的完整生命周期中扮演两个角色：**入口处理**（`nf_conntrack_in`）和**出口确认**（`nf_conntrack_confirm`）

####    Conntrack 在各 hook 点的注册位置

```mermaid
flowchart TD
    subgraph recv_path ["接收路径"]
        A["PREROUTING"] --> B["conntrack_in(-200)<br/>创建/查找条目"]
        B --> C["路由决策"]
        C -->|"本机"| D["INPUT"]
        D --> E["conntrack_confirm(MAX)<br/>条目正式插入哈希表"]
        C -->|"转发"| F["FORWARD → POSTROUTING"]
        F --> G["conntrack_confirm(MAX)<br/>条目正式插入哈希表"]
    end

    subgraph send_path ["发送路径"]
        H["OUTPUT"] --> I["conntrack_in(-200)<br/>为本机发出包创建条目"]
        I --> J["POSTROUTING"]
        J --> K["conntrack_confirm(MAX)<br/>条目正式插入哈希表"]
    end
```

####    nf_conntrack_in：连接追踪入口

`nf_conntrack_in()` 注册在 `PREROUTING` 和 `OUTPUT` 上（优先级 `-200`），负责：
1.  从 skb 中提取 L3+L4 五元组（跨层读取！）
2.  在全局哈希表中查找是否已有该连接
3.  如果没有，创建新的 conntrack 条目（暂存在 unconfirmed 链表中）
4.  将 conntrack 条目关联到 skb 上

```cpp
//file: net/netfilter/nf_conntrack_core.c
unsigned int
nf_conntrack_in(struct net *net, u_int8_t pf, unsigned int hooknum,
                struct sk_buff *skb)
{
    struct nf_conntrack_tuple tuple;
    struct nf_conntrack_tuple_hash *h;
    struct nf_conn *ct;
    enum ip_conntrack_info ctinfo;

    // 1. 提取L3+L4五元组（跨层读取TCP/UDP端口）
    if (!nf_ct_get_tuple(skb, skb_network_offset(skb),
                         dataoff, l3num, protonum,
                         net, &tuple, l3proto, l4proto))
        return NF_DROP;

    // 2. 在哈希表中查找
    h = nf_conntrack_find_get(net, zone, &tuple);

    if (!h) {
        // 3. 首次看到 → 创建新条目（状态：NEW）
        ct = init_conntrack(net, tmpl, &tuple, l3proto, l4proto,
                            skb, dataoff, hash);
    } else {
        // 4. 已存在 → 更新状态
        ct = nf_ct_tuplehash_to_ctrack(h);
    }

    // 5. 关联到skb
    skb->nfct = &ct->ct_general;
    skb->nfctinfo = ctinfo;

    // 6. 调用L4协议追踪器更新状态（跨层！）
    ret = l4proto->packet(ct, skb, dataoff, ctinfo, pf, hooknum);

    return ret;
}
```

其中 `nf_ct_get_tuple()` 的跨层读取过程：

```cpp
//file: net/netfilter/nf_conntrack_core.c
bool nf_ct_get_tuple(const struct sk_buff *skb, ...)
{
    // L3: 提取源IP和目的IP
    if (!l3proto->pkt_to_tuple(skb, nhoff, &tuple))
        return false;
    // L4: 提取源端口和目的端口（跨层读取！）
    if (!l4proto->pkt_to_tuple(skb, dataoff, net, &tuple))
        return false;
    return true;
}
```

####    nf_conntrack_confirm：连接追踪确认

`nf_conntrack_confirm()` 注册在 `INPUT` 和 `POSTROUTING` 上（优先级 `INT_MAX`，最后执行），将 unconfirmed 的条目正式插入全局哈希表：

```cpp
//file: include/net/netfilter/nf_conntrack_core.h
static inline int nf_conntrack_confirm(struct sk_buff *skb)
{
    struct nf_conn *ct = (struct nf_conn *)skb->nfct;

    if (ct && !nf_ct_is_confirmed(ct))
        return __nf_conntrack_confirm(skb);
    return NF_ACCEPT;
}
```

为什么要分为"创建"和"确认"两步？因为在 `nf_conntrack_in` 创建条目后，数据包还要经过 nat/filter 等表的处理，可能被 DROP。如果在创建时就插入全局表，被 DROP 的包也会留下无效的 conntrack 条目。分两步可以确保**只有成功通过所有 hook 的包才会创建有效条目**

####    Conntrack 与 NAT 的协作

todo

```mermaid
sequenceDiagram
    participant pkt1 as "首包(NEW)"
    participant ct as "Conntrack表"
    participant nat as "NAT模块"
    participant pkt2 as "后续包(ESTABLISHED)"

    Note over pkt1: SYN包到达PREROUTING
    pkt1->>ct: nf_conntrack_in()<br/>创建条目(unconfirmed)<br/>状态: NEW
    ct-->>pkt1: skb→nfctinfo = IP_CT_NEW
    pkt1->>nat: ctinfo==NEW → 执行iptables nat规则<br/>匹配 -j DNAT --to 10.244.1.5:8080
    nat->>ct: 记录NAT映射到conntrack条目<br/>REPLY tuple: {src=10.244.1.5:8080, dst=...}
    nat->>pkt1: 修改skb: iph→daddr + th→dest

    Note over pkt1: 包通过FORWARD/POSTROUTING
    pkt1->>ct: nf_conntrack_confirm()<br/>条目正式插入哈希表

    Note over pkt2: 同连接后续包到达
    pkt2->>ct: nf_conntrack_in()<br/>查找已有条目
    ct-->>pkt2: skb→nfctinfo = IP_CT_ESTABLISHED
    pkt2->>nat: ctinfo!=NEW → 跳过规则匹配<br/>直接用conntrack中的NAT信息
    nat->>pkt2: 自动修改skb（相同转换）
```

核心设计：**NAT 规则仅在连接的首包（NEW）时匹配执行**，结果记录在 conntrack 条目中。后续包通过 conntrack 条目自动应用相同的转换，无需再遍历 iptables 规则，这对性能至关重要

####    Conntrack 状态机

```mermaid
stateDiagram-v2
    [*] --> NEW: 首包到达<br/>nf_conntrack_in创建条目

    NEW --> ESTABLISHED: 收到回复方向的包<br/>IPS_SEEN_REPLY置位

    ESTABLISHED --> ESTABLISHED: 双向持续通信<br/>更新超时计时器

    NEW --> TimeoutDrop: 超时无回复<br/>条目被清除

    ESTABLISHED --> TimeoutDrop: 连接空闲超时<br/>条目被清除

    ESTABLISHED --> RELATED: FTP/SIP等helper<br/>创建关联连接期望
```

##  0x06    典型场景一：入站路径 — 外部访问本机服务

场景描述：外部客户端（`203.0.113.5:54321`）访问本机 TCP 服务（`192.168.1.10:80`）

####    完整内核函数调用链

```mermaid
flowchart TD
    A["外部包到达网卡 eth0<br/>src: 203.0.113.5:54321<br/>dst: 192.168.1.10:80"] --> B["网卡DMA → RingBuffer → NAPI poll"]
    B --> C["__netif_receive_skb_core → deliver_skb"]
    C --> D["ip_rcv(): IP头校验"]

    D --> E["PREROUTING Hook"]
    subgraph PREROUTING ["PREROUTING (ip_rcv 中)"]
        E1["raw表(-300): 无规则命中 → NF_ACCEPT"]
        E2["conntrack_in(-200):<br/>提取五元组{203.0.113.5:54321→192.168.1.10:80,TCP}<br/>哈希表查找 → 首包 → 创建NEW条目"]
        E3["mangle表(-150): 无规则命中 → NF_ACCEPT"]
        E4["nat表/DNAT(-100): 无DNAT规则 → NF_ACCEPT<br/>（直接访问本机IP，无需DNAT）"]
    end
    E --> E1 --> E2 --> E3 --> E4

    E4 --> F["ip_rcv_finish() → 路由决策"]
    F --> G["dst.input = ip_local_deliver<br/>（目的IP是本机）"]

    G --> H["ip_local_deliver(): IP分片重组"]
    H --> I["INPUT Hook"]
    subgraph INPUT ["INPUT (ip_local_deliver 中)"]
        I1["mangle表(-150): 无规则命中"]
        I2["filter表(0):<br/>匹配 -p tcp --dport 80 -j ACCEPT<br/>→ 放行"]
        I3["conntrack_confirm(MAX):<br/>NEW条目正式插入哈希表"]
    end
    I --> I1 --> I2 --> I3

    I3 --> J["ip_local_deliver_finish()"]
    J --> K["inet_protos[IPPROTO_TCP]→handler"]
    K --> L["tcp_v4_rcv(): L4处理<br/>（iptables不再介入）"]
```

####    skb 中 L3/L4 字段在各 hook 点的变化

| 处理阶段 | `iph->saddr` | `iph->daddr` | `th->source` | `th->dest` | `skb->nfct` |
|---------|-------------|-------------|-------------|-----------|------------|
| ip_rcv 入口 | `203.0.113.5` | `192.168.1.10` | `54321` | `80` | `NULL` |
| PREROUTING 后 | 不变 | 不变 | 不变 | 不变 | 指向 NEW conntrack 条目 |
| INPUT 后 | 不变 | 不变 | 不变 | 不变 | 条目已 confirmed |
| tcp_v4_rcv | 不变 | 不变 | 不变 | 不变 | — |

此场景中无 NAT，所有 L3/L4 字段保持不变。conntrack 在 PREROUTING 创建条目，在 INPUT 确认

##  0x07    典型场景二：转发路径 — 机器作为网关/路由器

场景描述：内网机器（`10.0.0.5:12345`）通过网关（`10.0.0.1`）访问外部服务（`1.2.3.4:443`），网关做 SNAT 将源 IP 替换为公网 IP（`203.0.113.1`）

####    完整内核函数调用链

```mermaid
flowchart TD
    A["内网包到达网关 eth0<br/>src: 10.0.0.5:12345<br/>dst: 1.2.3.4:443"] --> B["ip_rcv(): IP头校验"]

    B --> C["PREROUTING Hook"]
    subgraph PREROUTING ["PREROUTING"]
        C1["raw表(-300): NF_ACCEPT"]
        C2["conntrack_in(-200):<br/>五元组{10.0.0.5:12345→1.2.3.4:443,TCP}<br/>创建NEW条目"]
        C3["mangle表(-150): NF_ACCEPT"]
        C4["nat/DNAT(-100): 无DNAT规则"]
    end
    C --> C1 --> C2 --> C3 --> C4

    C4 --> D["ip_rcv_finish() → 路由决策"]
    D --> E["dst.input = ip_forward<br/>（目的IP非本机，需转发）"]

    E --> F["ip_forward():<br/>TTL递减: iph→ttl = 63→62<br/>DF位检查、MTU检查"]

    F --> G["FORWARD Hook"]
    subgraph FORWARD ["FORWARD"]
        G1["mangle表(-150): NF_ACCEPT"]
        G2["filter表(0):<br/>匹配 -i eth0 -o eth1 -j ACCEPT"]
    end
    G --> G1 --> G2

    G2 --> H["ip_forward_finish() → dst_output() → ip_output()"]

    H --> I["POSTROUTING Hook"]
    subgraph POSTROUTING ["POSTROUTING"]
        I1["mangle表(-150): NF_ACCEPT"]
        I2["nat/SNAT(100):<br/>匹配 -o eth1 -j MASQUERADE<br/>L3修改: iph→saddr = 203.0.113.1<br/>L4修改: th→source = 60000(随机高端口)<br/>重算IP+TCP校验和"]
        I3["conntrack_confirm(MAX):<br/>条目插入哈希表<br/>ORIGINAL: {10.0.0.5:12345→1.2.3.4:443}<br/>REPLY: {1.2.3.4:443→203.0.113.1:60000}"]
    end
    I --> I1 --> I2 --> I3

    I3 --> J["ip_finish_output() → 邻居子系统 → eth1 发出"]
    J --> K["发出的包:<br/>src: 203.0.113.1:60000<br/>dst: 1.2.3.4:443"]
```

####    skb 中 L3/L4 字段在各 hook 点的变化

| 处理阶段 | `iph->saddr` | `iph->daddr` | `th->source` | `th->dest` | `iph->ttl` |
|---------|-------------|-------------|-------------|-----------|-----------|
| ip_rcv 入口 | `10.0.0.5` | `1.2.3.4` | `12345` | `443` | `64` |
| PREROUTING 后 | 不变 | 不变 | 不变 | 不变 | `64` |
| ip_forward 后 | 不变 | 不变 | 不变 | 不变 | **`63`**（递减） |
| POSTROUTING/SNAT 后 | **`203.0.113.1`** | 不变 | **`60000`** | 不变 | `63` |

####    回包路径中的自动反向 NAT

当 `1.2.3.4:443` 回复时，回包（`src=1.2.3.4:443, dst=203.0.113.1:60000`）到达网关后：

1.  PREROUTING 中 `conntrack_in()` 查找到 ESTABLISHED 条目的 REPLY tuple
2.  PREROUTING 中 nat 表自动执行**反向 DNAT**：将 `dst` 从 `203.0.113.1:60000` 还原为 `10.0.0.5:12345`
3.  路由决策后通过 FORWARD → POSTROUTING 转发回内网

##  0x08    典型场景三：出站路径 — 本机进程访问外部

场景描述：本机进程通过 UDP 发送数据到外部服务器（`8.8.8.8:53`），无 NAT 规则

####    完整内核函数调用链

```mermaid
flowchart TD
    A["应用层: sendto(fd, buf, len, 0, 8.8.8.8:53)"] --> B["SYSCALL_DEFINE6(sendto)"]
    B --> C["udp_sendmsg() → ip_make_skb()"]
    C --> D["udp_send_skb(): 构造UDP头<br/>uh→source=随机高端口, uh→dest=53"]
    D --> E["ip_send_skb() → ip_local_out()"]
    E --> F["__ip_local_out():<br/>设置iph→tot_len, 计算IP校验和"]

    F --> G["OUTPUT Hook"]
    subgraph OUTPUT ["OUTPUT"]
        G1["raw表(-300): NF_ACCEPT"]
        G2["conntrack_in(-200):<br/>五元组{本机IP:sport→8.8.8.8:53,UDP}<br/>创建NEW条目"]
        G3["mangle表(-150): NF_ACCEPT"]
        G4["nat/DNAT(-100): 无DNAT/REDIRECT规则"]
        G5["filter表(0):<br/>-p udp --dport 53 -j ACCEPT"]
    end
    G --> G1 --> G2 --> G3 --> G4 --> G5

    G5 --> H["dst_output() → ip_output()"]

    H --> I["POSTROUTING Hook"]
    subgraph POSTROUTING ["POSTROUTING"]
        I1["mangle表(-150): NF_ACCEPT"]
        I2["nat/SNAT(100): 无SNAT规则"]
        I3["conntrack_confirm(MAX):<br/>条目插入哈希表"]
    end
    I --> I1 --> I2 --> I3

    I3 --> J["ip_finish_output() → 邻居子系统 → eth0"]
```

####    OUTPUT 中 REDIRECT 的特殊场景

如果配置了透明代理规则：`iptables -t nat -A OUTPUT -p tcp --dport 80 -j REDIRECT --to-ports 3128`

此时 OUTPUT 链的 nat 表会执行 DNAT：
-   L3 修改：`iph->daddr` 改为 `127.0.0.1`（REDIRECT 将目的 IP 改为本机 loopback）
-   L4 修改：`th->dest` 改为 `3128`
-   修改后触发 `ip_route_me_harder()` 重新路由，包会通过 loopback 发给本机的代理进程

##  0x09    典型场景四："发夹弯"路径 — Pod 通过 Service 访问自己

场景描述：Kubernetes 中，Pod A（`10.244.1.5:8080`）通过 Service（`10.96.0.1:80`）访问自己。DNAT 后目的 IP 恰好指向 Pod A 自己

####    为何必须 SNAT

如果不做 SNAT，数据包 DNAT 后变为 `src=10.244.1.5, dst=10.244.1.5:8080`。Pod A 收到一个 **src 等于自己 IP** 的包，它回复时会发现目的 IP 也是自己，回包不会经过网络栈的 netfilter，conntrack 条目中的 DNAT 无法做反向 NAT，导致连接异常

kube-proxy 通过 `KUBE-MARK-MASQ` 规则标记 hairpin 流量：

```bash
# 如果源IP就是endpoint自身，标记需要MASQUERADE
-A KUBE-SEP-AAAA -s 10.244.1.5/32 -j KUBE-MARK-MASQ
-A KUBE-SEP-AAAA -p tcp -j DNAT --to-destination 10.244.1.5:8080

# POSTROUTING中对标记的包做MASQUERADE
-A KUBE-POSTROUTING -m mark --mark 0x4000/0x4000 -j MASQUERADE
```

####    完整内核函数调用链

```mermaid
flowchart TD
    A["Pod A 发送请求<br/>src: 10.244.1.5:54321<br/>dst: 10.96.0.1:80"] --> B["veth pair → 宿主机 cni0 网桥"]

    B --> C{"bridge-nf-call-iptables=1?"}
    C -->|"是"| D["br_nf_pre_routing()<br/>将L2桥接流量提升到L3 iptables"]
    C -->|"否"| BAD["iptables规则不生效!<br/>DNAT无法执行"]

    D --> E["ip_rcv() → PREROUTING"]
    subgraph PREROUTING ["PREROUTING"]
        E1["raw表: NF_ACCEPT"]
        E2["conntrack_in: 创建NEW条目"]
        E3["mangle表: NF_ACCEPT"]
        E4["nat/DNAT:<br/>匹配 KUBE-SEP-AAAA:<br/>1. -s 10.244.1.5/32 -j KUBE-MARK-MASQ<br/>   → skb→mark |= 0x4000<br/>2. -j DNAT --to 10.244.1.5:8080<br/>   → L3: iph→daddr = 10.244.1.5<br/>   → L4: th→dest = 8080"]
    end
    E --> E1 --> E2 --> E3 --> E4

    E4 --> F["ip_rcv_finish() → 路由决策<br/>目的IP=10.244.1.5(本Pod)"]
    F --> G["FORWARD链<br/>mangle→filter: NF_ACCEPT"]
    G --> H["ip_output() → POSTROUTING"]

    subgraph POSTROUTING ["POSTROUTING"]
        H1["mangle表: NF_ACCEPT"]
        H2["nat/SNAT:<br/>匹配 -m mark --mark 0x4000 -j MASQUERADE<br/>L3: iph→saddr = cni0网桥IP(10.244.1.1)<br/>L4: th→source = 随机端口"]
        H3["conntrack_confirm"]
    end
    H --> H1 --> H2 --> H3

    H3 --> I["通过cni0网桥转发回<br/>Pod A 的 veth"]
    I --> J["Pod A 收到请求:<br/>src: 10.244.1.1:随机端口<br/>dst: 10.244.1.5:8080"]
```

**bridge-nf-call-iptables 的关键作用**：如果不开启此选项，Pod A 发给 Service IP 的包在 `cni0` 网桥上只做 L2 转发，不经过 iptables 的 PREROUTING 链，DNAT 规则不生效，Pod 将无法通过 Service IP 访问自己或同 Node 上的其他 Pod

####    回包路径

Pod A 处理请求后回复（`src=10.244.1.5:8080, dst=10.244.1.1:随机端口`）：

1.  回包到达 cni0 网桥，经 `br_netfilter` 提升到 L3
2.  PREROUTING 中 conntrack 查到 ESTABLISHED 条目
3.  自动反向 DNAT：`dst` 从 `10.244.1.1:随机端口` 还原为 `10.244.1.5:54321`
4.  自动反向 SNAT：`src` 从 `10.244.1.5:8080` 还原为 `10.96.0.1:80`
5.  Pod A 收到回包：`src=10.96.0.1:80, dst=10.244.1.5:54321`，与发出的请求匹配

##  0x0A    性能分析与调优

####    iptables 规则线性遍历的性能开销

`ipt_do_table()` 的规则匹配是**线性遍历**的，每个数据包都要从链头逐条匹配。在 Kubernetes 场景下，每个 Service 生成约 `8-10` 条规则：

| Service 数量 | 约规则数 | 单包 PREROUTING 遍历时间（估计） |
|-------------|---------|--------------------------|
| `100` | `~1000` 条 | `~100μs` |
| `1000` | `~10000` 条 | `~1ms` |
| `5000` | `~50000` 条 | `~5ms` |

所有 hook 点都在 **softirq 上下文**中执行（接收路径在 `NET_RX_SOFTIRQ`，发送路径在进程上下文或 `NET_TX_SOFTIRQ`），规则遍历越慢，softirq 占用 CPU 越多，网络延迟越高

####    Conntrack 调优

| 参数 | 默认值 | 推荐值 | 说明 |
|------|--------|--------|------|
| `net.netfilter.nf_conntrack_max` | `65536` | `1048576` | conntrack 表最大条目数 |
| `net.netfilter.nf_conntrack_buckets` | `16384` | `max/4` | 哈希表 bucket 数 |
| `net.netfilter.nf_conntrack_tcp_timeout_established` | `432000`(5天) | `3600` | TCP 已建立连接超时 |
| `net.netfilter.nf_conntrack_udp_timeout` | `30` | `30` | UDP 超时 |

当 conntrack 表满时（`dmesg` 中出现 `nf_conntrack: table full, dropping packet`），新连接将被静默丢弃。诊断方法：

```bash
# 查看当前/最大条目数
cat /proc/sys/net/netfilter/nf_conntrack_count
cat /proc/sys/net/netfilter/nf_conntrack_max

# 查看conntrack统计（含drop计数）
conntrack -S
```

####    替代方案对比

| 方案 | 服务查找 | 负载均衡算法 | 规则更新 | 大规模性能 |
|------|---------|------------|---------|----------|
| **iptables** | `O(n)` 线性遍历 | 仅随机（statistic 模块） | 全量替换（需锁 `xtables` 锁） | 随 Service 数线性下降 |
| **IPVS** | `O(1)` 哈希查找 | rr/wrr/lc/wlc/sh 等 | 增量更新 | 基本恒定 |
| **nftables** | 集合/字典 `O(1)` | 支持多种 | 增量更新 | 优于 iptables |
| **eBPF/Cilium** | BPF map `O(1)` | 可自定义 | BPF map 原子更新 | 最优 |

eBPF/Cilium 的额外优势：
-   可在 TC hook 或 XDP 层处理包，比 iptables 的 L3 hook 更早，减少协议栈开销
-   可完全绕过 conntrack，避免 conntrack 表消耗
-   支持 socket 级别的负载均衡（`connect()` 时直接选择后端，避免 DNAT）

##  0x0B    参考
-   [A Deep Dive into Iptables and Netfilter Architecture](https://www.digitalocean.com/community/tutorials/a-deep-dive-into-iptables-and-netfilter-architecture)
-   [Monitoring and Tuning the Linux Networking Stack: Receiving Data](https://blog.packagecloud.io/monitoring-tuning-linux-networking-stack-receiving-data/)
-   [Monitoring and Tuning the Linux Networking Stack: Sending Data](https://blog.packagecloud.io/monitoring-tuning-linux-networking-stack-sending-data/)
-   [带你理解 iptables 原理](https://blog.csdn.net/zhangyanfei01/article/details/121782458)
-   [Conntrack tales - one thousand and one flows](https://blog.cloudflare.com/conntrack-tales-one-thousand-and-one-flows/)
-   [Linux 网络栈接收数据（RX）：原理及内核实现（2022）](https://arthurchiao.art/blog/linux-net-stack-implementation-rx-zh/)
-   [IPVS-Based In-Cluster Load Balancing Deep Dive](https://kubernetes.io/blog/2018/07/09/ipvs-based-in-cluster-load-balancing-deep-dive/)
-   [Cilium: BPF and XDP for containers](https://cilium.io/)
-   [Kubernetes Service 实现原理](https://kubernetes.io/docs/concepts/services-networking/service/)
-   [Linux 内核之旅（八）：内核数据包接收](https://pandaychen.github.io/2025/03/02/A-LINUX-KERNEL-TRAVEL-8/)
-   [Linux 内核之旅（十）：内核数据包发送](https://pandaychen.github.io/2025/04/02/A-LINUX-KERNEL-TRAVEL-10/)
-   [重拾 Linux 网络（一）：iptables](https://pandaychen.github.io/2023/08/01/A-IPTABLES-REVIEW/)

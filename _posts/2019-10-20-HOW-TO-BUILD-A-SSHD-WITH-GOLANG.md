---
layout:     post
title:      使用 Golang 实现 SSH 和 SSHD（一）
subtitle:   golang-ssh 库使用（入门篇）：SSHD/Client 构建、端口转发与文件传输
date:       2019-10-20
author:     pandaychen
catalog:    true
tags:
    - OpenSSH
    - Golang
---

##  0x00    前言

[golang 的 SSH 包](https://pkg.go.dev/golang.org/x/crypto/ssh) 提供了极为丰富的接口，基于此包可以很容易的实现 SSH 客户端、SSHD 服务端以及 SSH 代理等常用工具。此包给了开发者极大针对 SSH 体系的扩展能力，可以实现 SSH 客户端及服务端的多种工具及安全实践

通过下面两篇文章可以简单入门：
-   [Writing a replacement to OpenSSH using Go (1/2)](https://scalingo.com/blog/writing-a-replacement-to-openssh-using-go-12.html)
-   [Writing a replacement to OpenSSH using Go (2/2)](https://scalingo.com/blog/writing-a-replacement-to-openssh-using-go-22.html)

笔者基于此包实现过如下的 SSH 工程：
1.  SSH 运维客户端
2.  SSH-Proxy 代理（基于中间人会话劫持 + 转发控制与审计）
3.  SSH honeypot

本文涵盖如下内容：
-   SSH 协议分层架构与核心数据结构
-   SSHD 服务端的构建（认证、Channel、Request 完整处理）
-   SSH 客户端的构建（交互式 / 命令执行 / 窗口变化监听）
-   SSH 端口转发（Local / Remote Forwarding）实现
-   基于 SSH 的文件传输（SCP 协议与 SFTP）
-   ProxyCommand、多路复用等实战机制
-   HostKey 校验、Keepalive、连接超时等细节问题

##  0x01    SSH 协议架构

SSH 的基础架构图如下，进行项目开发之前，首先需要对 SSH 协议（分层）有个直观的认识：

![image](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/2019/1029-ssh.png)

SSH 协议分为三个子协议层，从下往上依次为：

-   **TCP 层**：建立传输层连接，然后进行 SSH 协议处理
-   **SSH-TRANS（传输层协议）**：负责密钥交换（Key Exchange）、加密算法协商、数据完整性校验（MAC）。该层为上层提供加密的传输通道（图中的Handshake）
-   **SSH-USERAUTH（认证协议）**：在传输层之上进行用户身份认证，支持 `password`、`publickey`、`keyboard-interactive` 等方式（图中的Authentication）
-   **SSH-CONNECT（连接协议）**：在认证通过后，将加密隧道多路复用为多个逻辑通道（Channel）。每个 Channel 有自己的类型和用途，Channel 内可以发送带外 Request 进行控制（图中的`Channel` && `Request`）。该层主要是将多个加密隧道分成逻辑通道, 可以复用通道, 常见的类型：`session`、`x11`、`forwarded-tcpip`、`direct-tcpip`, 通道里面的 `Requests` 是用于接收创建 ssh channel 的请求的, 而 ssh channel 就是里面的 connection, 数据的交互基于 connection 交互

```mermaid
graph TB
    subgraph "SSH 协议分层架构"
        TCP["TCP 传输层<br/>建立 TCP 连接"]
        TRANS["SSH-TRANS 传输层协议<br/>密钥交换 / 加密 / MAC / 压缩"]
        AUTH["SSH-USERAUTH 认证协议<br/>password / publickey / keyboard-interactive"]
        CONN["SSH-CONNECT 连接协议<br/>Channel 多路复用"]
        CH1["session Channel<br/>交互式 Shell / exec / subsystem"]
        CH2["direct-tcpip Channel<br/>本地端口转发"]
        CH3["forwarded-tcpip Channel<br/>远程端口转发"]
        CH4["x11 Channel<br/>X11 转发"]
    end
    TCP --> TRANS --> AUTH --> CONN
    CONN --> CH1
    CONN --> CH2
    CONN --> CH3
    CONN --> CH4
```

### SSH Channel 类型总结

Channel 是 SSH 连接协议的核心抽象，一个 SSH 连接上可以同时打开多个 Channel，每个 Channel 独立进行流控（窗口机制）。常见的 Channel 类型如下：

| Channel 类型 | 发起方 | 用途 | 典型场景 |
|---|---|---|---|
| `session` | 客户端 | 交互式 Shell / 执行命令 / 子系统 | `ssh user@host`、`ssh user@host ls`、SFTP |
| `direct-tcpip` | 客户端 | 本地端口转发（Local Forwarding） | `ssh -L 8080:remote:80 user@host` |
| `forwarded-tcpip` | 服务端 | 远程端口转发（Remote Forwarding） | `ssh -R 9090:localhost:80 user@host` |
| `x11` | 服务端 | X11 图形界面转发 | `ssh -X user@host` |

### ssh.Channel 接口

`ssh.Channel` 实现了 `io.ReadWriteCloser` 接口，是数据交互的核心载体：

```go
type Channel interface {
    // 实现 io.ReadWriteCloser，用于双向数据传输
    Read(data []byte) (int, error)
    Write(data []byte) (int, error)
    Close() error

    // 半关闭写端，通知对方不再有数据写入（类似 TCP FIN）
    CloseWrite() error

    // 发送带外 Channel Request（如 pty-req、shell、exec 等）
    // wantReply=true 时会阻塞等待对端回复
    SendRequest(name string, wantReply bool, payload []byte) (bool, error)

    // 获取对端发送的 stderr 数据流
    Stderr() io.ReadWriter
}
```

关键点：`Accept()` 返回的 `<-chan *Request` 必须被消费（至少 discard），否则 Channel 会阻塞挂起。

### ssh.NewChannel 接口

当客户端请求打开一个 Channel 时，服务端通过 `<-chan ssh.NewChannel` 接收请求：

```go
type NewChannel interface {
    Accept() (Channel, <-chan *Request, error)
    Reject(reason RejectionReason, message string) error
    ChannelType() string
    ExtraData() []byte
}
```

服务端可以根据 `ChannelType()` 决定是 `Accept` 还是 `Reject`。对于 `direct-tcpip` 类型，`ExtraData()` 中包含了目标地址和端口信息

####    Request &&  Channel
在 SSH 连接层协议（RFC 4254）里，Channel 是承载数据的逻辑管道，而 Request 是附着在连接或通道上的控制/指令消息；即先有管道（或整条会话），再靠 Request 去协商、配置或触发动作

##  0x02    构建 SSHD

### SSHD 认证接口

库提供了认证接口，常使用的有下面三种方式：
-   `PasswordCallback`：可以实现 `PAM`、`LDAP`、自定义认证（比如可以将用户名和 password 存在 DB 中，如此可以灵活实现后端认证的接口）
-   `PublicKeyCallback`：可以实现公钥认证、证书认证的接口
-   `KeyboardInteractiveCallback`：keyboard 方式，类似于 Challenge/Response 模式，服务端发送一组问题，客户端需要交互式回答

这里以常见的用户名与password 认证方式举例。逻辑核心是实现 `PasswordCallback` 回调函数，该函数的核心是返回一个 `ssh.Permissions` 对象，其中保存了用户认证通过后的权限信息（证书的额外信息：`CriticalOptions` 和 `Extensions`）：

```go
type Permissions struct {
    CriticalOptions map[string]string
    Extensions      map[string]string
}
```

`CriticalOptions` 用于限制默认权限（如 `force-command` 强制执行指定命令、`source-address` 限制来源 IP），`Extensions` 用于声明额外能力（如 `permit-agent-forwarding`、`permit-X11-forwarding`），Go SSH 库不会自动执行这些策略，需要服务端自行实现。

实现口令认证的回调代码如下，如果想实现堡垒机的统一认证功能，可以实现更为复杂的逻辑：

```go
import "crypto/subtle"

config := &ssh.ServerConfig{
    PasswordCallback: func(c ssh.ConnMetadata, pass []byte) (*ssh.Permissions, error) {
        // 使用 constant-time compare 防止时序攻击
        username := []byte("root")
        password := []byte("secure-password")
        if subtle.ConstantTimeCompare([]byte(c.User()), username) == 1 &&
            subtle.ConstantTimeCompare(pass, password) == 1 {
            return &ssh.Permissions{
                Extensions: map[string]string{
                    "user": c.User(),
                },
            }, nil
        }
        return nil, fmt.Errorf("password rejected for %q", c.User())
    },
}
```

注意：生产环境中密码比较**必须**使用 `crypto/subtle.ConstantTimeCompare`，避免时序攻击（timing attack）。攻击者可以通过测量比较耗时来逐字节猜测密码

### ServerConfig 安全配置

除了认证回调外，`ssh.ServerConfig` 还有若干重要的安全相关配置项：

```go
config := &ssh.ServerConfig{
    // 最大认证尝试次数，防止暴力破解（默认 6 次）
    MaxAuthTries: 3,

    // 认证前显示的 Banner 信息（如法律声明、警告等）
    BannerCallback: func(conn ssh.ConnMetadata) string {
        return "Authorized access only. All activities are monitored.\n"
    },

    // 认证日志回调，记录每次认证尝试（无论成功失败）
    AuthLogCallback: func(conn ssh.ConnMetadata, method string, err error) {
        if err != nil {
            log.Printf("Auth attempt: user=%s method=%s from=%s err=%v",
                conn.User(), method, conn.RemoteAddr(), err)
        } else {
            log.Printf("Auth success: user=%s method=%s from=%s",
                conn.User(), method, conn.RemoteAddr())
        }
    },

    // 自定义服务端版本字符串，隐藏实现细节
    ServerVersion: "SSH-2.0-CustomSSHD",

    // 不建议开启：允许无认证连接
    // NoClientAuth: true,
}
```

### SSHD 开发的完整流程

以 [sshd.go](https://gist.github.com/jpillora/b480fde82bff51a06238) 为例，简单看下如何构建一个 SSHD 服务端。一般来说，SSHD 的开发流程如下：

![img](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/ssh/sshd-dev-flow.png)

SSHD 的核心处理流程：

```mermaid
graph TD
    A["net.Listen(tcp, :2200)"] --> B["listener.Accept()"]
    B --> C["ssh.NewServerConn(tcpConn, config)<br/>完成 SSH-TRANS + SSH-USERAUTH"]
    C -->|失败| D["log.Printf / continue"]
    C -->|成功| E["返回 sshConn, chans, reqs"]
    E --> F["go ssh.DiscardRequests(reqs)<br/>处理连接级 global request"]
    E --> G["go handleChannels(chans)"]
    G --> H["for newChannel := range chans"]
    H --> I{"newChannel.ChannelType()"}
    I -->|session| J["newChannel.Accept()<br/>返回 channel + requests"]
    I -->|direct-tcpip| K["处理本地端口转发"]
    I -->|其他| L["newChannel.Reject()"]
    J --> M["go handleRequests(requests)<br/>处理 shell/exec/pty-req/env 等"]
    J --> N["启动 PTY + bash<br/>io.Copy 双向对接"]
```

**1、SSH-Server 配置认证回调及其他配置**

注意配置中的 `NoClientAuth: true`，即任何客户端都可以连，一般不建议开启。此外，回调方法中的 [`ConnMetadata`](https://pkg.go.dev/golang.org/x/crypto/ssh#ConnMetadata) 结构保存了 SSH 连接的相关属性信息，可以用于会话追踪及 Debug 等

从 SSH 库暴露给用户的接口来看，这里可以很容易的实现统一认证的代码，非常灵活，现网中比较常用的有远程验证及 `PAM` 方式

```go
config := &ssh.ServerConfig{
    PasswordCallback: func(c ssh.ConnMetadata, pass []byte) (*ssh.Permissions, error) {
        if subtle.ConstantTimeCompare([]byte(c.User()), []byte("foo")) == 1 &&
            subtle.ConstantTimeCompare(pass, []byte("bar")) == 1 {
            return nil, nil
        }
        return nil, fmt.Errorf("password rejected for %q", c.User())
    },
    ServerVersion: "SSH-2.0-OWN-SERVER",
    MaxAuthTries:  3,
}
```

`ConnMetadata` 的结构如下：

```go
type ConnMetadata interface {
    // User returns the user ID for this connection.
    User() string

    // SessionID returns the session hash, also denoted by H.
    SessionID() []byte

    // ClientVersion returns the client's version string as hashed
    // into the session ID.
    ClientVersion() []byte

    // ServerVersion returns the server's version string as hashed
    // into the session ID.
    ServerVersion() []byte

    // RemoteAddr returns the remote address for this connection.
    RemoteAddr() net.Addr

    // LocalAddr returns the local address for this connection.
    LocalAddr() net.Addr
}
```

**2、配置 SSH-Server 的 Host Key**

Host Key（主机密钥）用于**服务端身份验证**：在 SSH 握手阶段，服务端使用 Host Key 对密钥交换哈希（Key Exchange Hash）进行签名，客户端通过验证签名来确认服务端身份，防止中间人攻击。需要注意的是**Host Key 本身并不直接参与 Diffie-Hellman 密钥交换（DH 使用的是临时密钥对）**

```go
// 推荐使用 ssh-keygen -t ed25519 生成 Host Key
privateBytes, err := os.ReadFile("/etc/ssh/ssh_host_ed25519_key")
if err != nil {
    log.Fatal("Failed to load private key: ", err)
}

private, err := ssh.ParsePrivateKey(privateBytes)
if err != nil {
    log.Fatal("Failed to parse private key: ", err)
}

config.AddHostKey(private)
```

注意：`ioutil.ReadFile` 自 Go 1.16 起已废弃，应使用 `os.ReadFile`

**3、监听 TCP 服务**

通过 `ssh.NewServerConn` 来升级 TCP 为 SSH 连接，SSH 库提供的这个函数根据之前的配置完成如下事情：
1. 传输层协商 [`SSH-TRANS`]：密钥交换、加密算法协商
2. 用户认证 [`SSH-USERAUTH`]：调用配置的认证回调
3. 返回连接层通道：incoming Channels 和 global Requests

这里的 `go ssh.DiscardRequests(reqs)` 是做什么用处？

`ssh.NewServerConn` 返回的 `reqs` 是连接级的 global out-of-band request（如 `keepalive@openssh.com`、`no-more-sessions@openssh.com`、`tcpip-forward` 等）。**必须消费这个 channel**，否则 SSH 连接会阻塞。`ssh.DiscardRequests(reqs)` 会对不需要 reply 的 request 直接丢弃，对需要 reply 的 request 回复 false，确保不会阻塞连接：

```go
listener, err := net.Listen("tcp", "0.0.0.0:2200")
if err != nil {
    log.Fatalf("Failed to listen on 2200 (%s)", err)
}

for {
    tcpConn, err := listener.Accept()
    if err != nil {
        log.Printf("Failed to accept incoming connection (%s)", err)
        continue
    }
    // 握手：完成 SSH-TRANS + SSH-USERAUTH
    sshConn, chans, reqs, err := ssh.NewServerConn(tcpConn, config)
    if err != nil {
        log.Printf("Failed to handshake (%s)", err)
        continue
    }

    log.Printf("New SSH connection from %s (%s)", sshConn.RemoteAddr(), sshConn.ClientVersion())

    // 必须消费 global requests，否则连接会阻塞
    // Discard all global out-of-band Requests
    // DisdCardRequest essentially discard those request that does not want a reply
    go ssh.DiscardRequests(reqs)
    // Accept all channels
    go handleChannels(chans)
}
```

在 `handleChannels` 方法中开启单独的 Goroutine（不阻塞）来处理每个 Channel：

**4、建立 SSH 通道（SSH 连接层）**

一个连接可能包含很多不同的 Channel，`handleChannel` 针对每个 Channel 都单独处理：

```go
func handleChannels(chans <-chan ssh.NewChannel) {
    for newChannel := range chans {
        go handleChannel(newChannel)
    }
}
```

**5、处理 SSH 连接上的每个 Channel**

`handleChannel` 方法是整个 SSH 协议交互实现的核心逻辑。在处理 SSH Channel 的数据之前，需要先获取 Channel 的类型，因为不同类型的 Channel 里面是不同类型的数据，对应不同的处理逻辑。Channel 的类型可以参见 [RFC 4250: The Secure Shell (SSH) Protocol Assigned Numbers](https://tools.ietf.org/html/rfc4250#section-4.9.1)

例子里实现了常用的交互式 tty 的服务端，主要针对 `session` 类型 Channel 的处理，大概分为几个步骤：
1.  建立 SSH Channel（会话交互）
2.  实现数据交互（PTY + bash）
3.  实现指令交互（必要的 Request 及对应的处理方法）

```go
func handleChannel(newChannel ssh.NewChannel) {
    // Since we're handling a shell, we expect a
	// channel type of "session". The also describes
	// "x11", "direct-tcpip" and "forwarded-tcpip"
	// channel types.
    if t := newChannel.ChannelType(); t != "session" {
        // 仅处理 session 类型的 channel，其他的 channel 暂时不处理
        newChannel.Reject(ssh.UnknownChannelType, fmt.Sprintf("unknown channel type: %s", t))
        return
    }

    // At this point, we have the opportunity to reject the client's
	// request for another logical connection
    connection, requests, err := newChannel.Accept()
    if err != nil {
        log.Printf("Could not accept channel (%s)", err)
        return
    }

   // Fire up bash for this session
   bash := exec.Command("bash")

    // 避免使用 close 作为变量名，因为它是 Go 内置函数
    // Prepare teardown function
    cleanup := func() {
        connection.Close()
        _, err := bash.Process.Wait()
        if err != nil {
            log.Printf("Failed to exit bash (%s)", err)
        }
        log.Printf("Session closed")
    }

    // Allocate a terminal for this channel
    log.Print("Creating pty...")
    bashf, err := pty.Start(bash)
    if err != nil {
        log.Printf("Could not start pty (%s)", err)
        cleanup()
        return
    }

    //pipe session to bash and visa-versa
    var once sync.Once
    go func() {
        io.Copy(connection, bashf)
        once.Do(cleanup)
    }()
    go func() {
        io.Copy(bashf, connection)
        once.Do(cleanup)
    }()

    // Sessions have out-of-band requests such as "shell", "pty-req" and "env"
    go func() {
        for req := range requests {
            switch req.Type {
            case "shell":
                // We only accept the default shell
				// (i.e. no command in the Payload)
                if len(req.Payload) == 0 {
                    req.Reply(true, nil)
                }
            case "pty-req":
                termLen := req.Payload[3]
                w, h := parseDims(req.Payload[termLen+4:])
                SetWinsize(bashf.Fd(), w, h)
                // Responding true (OK) here will let the client
				// know we have a pty ready for input
                req.Reply(true, nil)
            case "window-change":
                w, h := parseDims(req.Payload)
                SetWinsize(bashf.Fd(), w, h)
            case "keepalive@openssh.com":
                req.Reply(true, nil)
            }
        }
    }()
}
```

注意上面代码中对 `pty-req` 以及 `window-change` 的处理都包含了 `SetWinsize` 这个方法，前者用于初始化登录设置，后者用于登录后发生窗口改变的监听，二者缺一不可

### 建立 SSH Channel

`ssh.NewChannel` 提供了 `Accept` 方法，该方法 [原型如下](https://pkg.go.dev/golang.org/x/crypto/ssh#NewChannel)：

```go
// Accept accepts the channel creation request. It returns the Channel
// and a Go channel containing SSH requests. The Go channel must be
// serviced otherwise the Channel will hang.
Accept() (Channel, <-chan *Request, error)
```

`Accept()` 返回两个队列：前者用于数据交换（架构图里面的 Connection），后者用于控制指令交互（架构图中的 Requests）。**返回的 `<-chan *Request` 必须被消费**（至少用 `go ssh.DiscardRequests()` 丢弃），否则 Channel 会阻塞挂起

```go
// At this point, we have the opportunity to reject the client's
// request for another logical connection
connection, requests, err := newChannel.Accept()
if err != nil {
    log.Printf("Could not accept channel (%v)", err)
    return
}
```

### 实现数据交互

交互式 `tty` 是打开一个终端 `tty`，然后在 `tty` 上通过键盘输入命令，回车执行，那么数据交互的过程就是打通 `tty` 和 `bash` 的通道。首先，使用 `exec.Command` 打开一个 `bash`，然后将 `bash` 与 SSH Channel 对接，从而实现和 `bash` 的远程交互。注意：这里可以使用定制化 `tty`（比如 `git` 也可通过 SSH 连接来交互）。比如，gliderlabs 的 [sshd 库](https://github.com/gliderlabs/ssh/blob/master/_examples/ssh-pty/pty.go) 代码，对外提供了 `pty` 接口，该库使用 `github.com/kr/pty` 包来实现 `sshd` 的 `tty` 交互功能

PS：这里如果直接将 `bash` 的输入和输出直接对接 `terminal`，这是错误的操作，因为 `bash` 没有运行在 `tty` 中，这里需要一个模拟 `tty` 来运行 `bash`

`tty` 和 `bash` 的关系如下图所示，这样就方便理解了：

![img](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/ssh/tty-bash.png)

最后需要将 `bash` 的管道（输入和输出）和 `Connection` 的管道对接，即完成了 SSHD 的 `tty` 实现逻辑：

```go
// Fire up bash for this session
bash := exec.Command("bash")

// Prepare teardown function
// close 方法用于关闭 ssh channel 和退出 bash 程序
cleanup := func() {
    connection.Close()
    _, err := bash.Process.Wait()
    if err != nil {
        log.Printf("Failed to exit bash (%s)", err)
    }
    log.Printf("Session closed")
}

// Allocate a terminal for this channel
bashf, err := pty.Start(bash)
if err != nil {
    log.Printf("Could not start pty (%s)", err)
    cleanup()
    return
}

//pipe session to bash and visa-versa
var once sync.Once
go func() {
    io.Copy(connection, bashf)
    once.Do(cleanup)
}()
go func() {
    io.Copy(bashf, connection)
    // 使用 Once 保证 close 函数 (connection 资源释放) 只被调用一次
    once.Do(cleanup)
}()
```

### 实现指令交互（Request 处理）

这里主要处理以下几种类型的 Request（根据 [RFC 4254](https://tools.ietf.org/html/rfc4254)）：

-   `shell`：启动用户的默认 Shell（不带命令参数），对应 `ssh user@host` 交互式登录
-   `exec`：在远端执行一个指定的命令（Payload 中携带命令字符串），对应 `ssh user@host ls -la` 或 SCP
-   `subsystem`：启动一个子系统（如 `sftp`），对应 SFTP 文件传输
-   `pty-req`：请求分配一个伪终端（PTY），Payload 中包含终端类型、窗口尺寸等
-   `window-change`：终端窗口尺寸发生变化时通知服务端
-   `env`：在 Shell 启动前设置环境变量
-   `signal`：向远端进程发送信号（如 `SIGINT`、`SIGTERM`）

下面给出一个更完整的 Request 处理示例：

```go
// Sessions have out-of-band requests such as "shell", "pty-req" and "env"
go func() {
    for req := range requests {
        switch req.Type {
        case "shell":
            // We only accept the default shell
            // (i.e. no command in the Payload)
            if len(req.Payload) == 0 {
                req.Reply(true, nil)
            } else {
                req.Reply(false, nil)
            }

        case "exec":
            // Payload 格式：uint32(len) + command_string
            var payload struct{ Command string }
            if err := ssh.Unmarshal(req.Payload, &payload); err != nil {
                req.Reply(false, nil)
                continue
            }
            req.Reply(true, nil)
            cmd := exec.Command("bash", "-c", payload.Command)
            cmd.Stdout = connection
            cmd.Stderr = connection.Stderr()
            if err := cmd.Run(); err != nil {
                log.Printf("exec command error: %v", err)
            }
            // 发送 exit-status 通知客户端命令执行结果
            exitCode := 0
            if exitErr, ok := err.(*exec.ExitError); ok {
                exitCode = exitErr.ExitCode()
            }
            connection.SendRequest("exit-status", false, ssh.Marshal(struct{ Code uint32 }{uint32(exitCode)}))
            connection.Close()

        case "subsystem":
            var payload struct{ Subsystem string }
            if err := ssh.Unmarshal(req.Payload, &payload); err != nil {
                req.Reply(false, nil)
                continue
            }
            if payload.Subsystem == "sftp" {
                req.Reply(true, nil)
                // 启动 SFTP Server（见 0x05 SFTP 章节）
            } else {
                req.Reply(false, nil)
            }

        case "pty-req":
            // Payload: string(TERM) + uint32(width_chars) + uint32(height_rows)
            //          + uint32(width_px) + uint32(height_px) + string(modes)
            termLen := req.Payload[3]
            w, h := parseDims(req.Payload[termLen+4:])
            SetWinsize(bashf.Fd(), w, h)
            // Responding true (OK) here will let the client
            // know we have a pty ready for input
            req.Reply(true, nil)

        case "window-change":
            w, h := parseDims(req.Payload)
            SetWinsize(bashf.Fd(), w, h)

        case "env":
            var envReq struct {
                Name  string
                Value string
            }
            if err := ssh.Unmarshal(req.Payload, &envReq); err == nil {
                // 在启动 shell 前设置环境变量
                os.Setenv(envReq.Name, envReq.Value)
            }
            req.Reply(true, nil)

        case "signal":
            var sigReq struct{ Signal string }
            if err := ssh.Unmarshal(req.Payload, &sigReq); err == nil {
                // 转发信号到子进程
                switch sigReq.Signal {
                case "INT":
                    bash.Process.Signal(syscall.SIGINT)
                case "TERM":
                    bash.Process.Signal(syscall.SIGTERM)
                case "KILL":
                    bash.Process.Signal(syscall.SIGKILL)
                }
            }

        case "keepalive@openssh.com":
            req.Reply(true, nil)

        default:
            if req.WantReply {
                req.Reply(false, nil)
            }
        }
    }
}()
```

关于 `pty-req` 的 Payload 解析，需要注意：SSH 协议中字符串编码为 `uint32(长度) + 数据`。代码中 `termLen := req.Payload[3]` 实际上是取 `4` 字节长度的最低位，这在 TERM 名称长度 `< 256` 时能正常工作，但严格做法应使用 `binary.BigEndian.Uint32(req.Payload[:4])`

以上就实现了一个功能完整的 SSH Server。

##  0x03    构建 SSH 客户端

SSH 客户端常见的实现有交互式 tty-bash 和命令执行，其中命令执行又分为交互式 command 和一般的 bash 命令，比如 `gdb`、`top` 等就属于交互式命令，而 `ls` 就属于一般的 bash 执行。

### 交互模式

此模式为最常用的场景，客户端连接上服务器并获取了 tty-bash。以下是完整的带错误处理的实现：

```go
func main() {
    config := &ssh.ClientConfig{
        User: "root",
        Auth: []ssh.AuthMethod{ssh.Password("xxx")},
        HostKeyCallback: ssh.InsecureIgnoreHostKey(), // 生产环境应使用 knownhosts 校验
        Timeout:         5 * time.Second,
    }

    client, err := ssh.Dial("tcp", "localhost:1234", config)
    if err != nil {
        log.Fatalf("Failed to dial: %v", err)
    }
    defer client.Close()

    session, err := client.NewSession()
    if err != nil {
        log.Fatalf("Failed to create session: %v", err)
    }
    defer session.Close()

    session.Stdout = os.Stdout
    session.Stderr = os.Stderr
    session.Stdin = os.Stdin

    modes := ssh.TerminalModes{
        ssh.ECHO:          1,
        ssh.ECHOCTL:       0,
        ssh.TTY_OP_ISPEED: 14400,
        ssh.TTY_OP_OSPEED: 14400,
    }

    termFD := int(os.Stdin.Fd())
    w, h, err := terminal.GetSize(termFD)
    if err != nil {
        log.Fatalf("Failed to get terminal size: %v", err)
    }

    termState, err := terminal.MakeRaw(termFD)
    if err != nil {
        log.Fatalf("Failed to make raw terminal: %v", err)
    }
    defer terminal.Restore(termFD, termState)

    if err := session.RequestPty("xterm-256color", h, w, modes); err != nil {
        log.Fatalf("Failed to request PTY: %v", err)
    }

    // 监听窗口大小变化（SIGWINCH），及时通知服务端
    sigwinchCh := make(chan os.Signal, 1)
    signal.Notify(sigwinchCh, syscall.SIGWINCH)
    go func() {
        for range sigwinchCh {
            if newW, newH, err := terminal.GetSize(termFD); err == nil {
                session.WindowChange(newH, newW)
            }
        }
    }()

    if err := session.Shell(); err != nil {
        log.Fatalf("Failed to start shell: %v", err)
    }

    if err := session.Wait(); err != nil {
        log.Printf("Session exited: %v", err)
    }
}
```

关键改进点：
-   **SIGWINCH 监听**：当用户调整终端窗口大小时，通过 `session.WindowChange(h, w)` 通知服务端更新 PTY 尺寸，否则服务端的终端输出会错位
-   **完整的错误处理**：每个关键操作都检查 `err`
-   **HostKeyCallback**：虽然示例中使用 `InsecureIgnoreHostKey()`，但已标注生产环境应使用 `knownhosts` 校验（见 0x08 章节）

### 远程命令模式

远程命令模式分为两种：

**1、一般的命令执行，执行完即返回结果**

```go
func runCommand(client *ssh.Client, command string) error {
    session, err := client.NewSession()
    if err != nil {
        return fmt.Errorf("create session: %w", err)
    }
    defer session.Close()

    session.Stdout = os.Stdout
    session.Stderr = os.Stderr
    return session.Run(command)
}
```

**2、交互式指令（如 `top`、`gdb`），需要 PTY 支持**

```go
func runInteractiveCommand(client *ssh.Client, command string) error {
    session, err := client.NewSession()
    if err != nil {
        return fmt.Errorf("create session: %w", err)
    }
    defer session.Close()

    fd := int(os.Stdin.Fd())
    oldState, err := terminal.MakeRaw(fd)
    if err != nil {
        return fmt.Errorf("make raw: %w", err)
    }
    defer terminal.Restore(fd, oldState)

    session.Stdout = os.Stdout
    session.Stderr = os.Stderr
    session.Stdin = os.Stdin

    termWidth, termHeight, err := terminal.GetSize(fd)
    if err != nil {
        return fmt.Errorf("get size: %w", err)
    }
    modes := ssh.TerminalModes{
        ssh.ECHO:          1,
        ssh.TTY_OP_ISPEED: 14400,
        ssh.TTY_OP_OSPEED: 14400,
    }

    if err := session.RequestPty("xterm-256color", termHeight, termWidth, modes); err != nil {
        return fmt.Errorf("request pty: %w", err)
    }

    return session.Run(command)
}
```

### SSH Agent 机制

![ssh-agent](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/ssh/ssh_agent.gif)

[SSH Agent](https://en.wikipedia.org/wiki/Ssh-agent) 严格的说是一个客户端认证机制。`ssh-agent` 是一个独立的守护进程，它在内存中持有用户的私钥。客户端通过 `SSH_AUTH_SOCK` 这个环境变量指向的 Unix Domain Socket 与 `ssh-agent` 进程通信，请求对数据进行签名（私钥不会离开 agent 进程），以此作为 SSH 的客户端验证方式：

```go
func SSHAgent() ssh.AuthMethod {
    if sshAgent, err := net.Dial("unix", os.Getenv("SSH_AUTH_SOCK")); err == nil {
        return ssh.PublicKeysCallback(agent.NewClient(sshAgent).Signers)
    }
    return nil
}

func main() {
    sshConfig := &ssh.ClientConfig{
        User:            "login_name",
        Auth:            []ssh.AuthMethod{SSHAgent()},
        HostKeyCallback: ssh.InsecureIgnoreHostKey(),
    }
    // ...
}
```

在此之前，需要在机器上开启 `ssh-agent` 功能及通过 `ssh-add` 向其中添加私钥：

```bash
[root@VM_0_7_centos ~]# eval `ssh-agent -s`
Agent pid 26303
[root@VM_0_7_centos ~]# ssh-add ~/.ssh/id_rsa
Identity added: /root/.ssh/id_rsa (/root/.ssh/id_rsa)
Certificate added: /root/.ssh/id_rsa-cert.pub ()
[root@VM_0_7_centos ~]# env|grep SSH_AUTH_SOCK
SSH_AUTH_SOCK=/tmp/ssh-IcFeG5r3XuQA/agent.26302
```

### ProxyCommand 机制介绍

ProxyCommand 是 SSH 的代理机制，如下图所示：

![proxycommand](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/ssh/ssh-proxycommand.jpg)

通常有两种方式：

**1、通过 SSH 原生方式**

ProxyCommand 配置为：

```bash
ssh -W HostC:PortC -l USER -i PRIVATE_KEY -p PortB HostB
```

本方法原理是通过 SSH 命令自提供的代理机制，在机器 A 上建立与 B 的 SSH 连接（B 机器与 C 机器建立连接在先），最终 A 连接 C 完成。A 上 ssh_config 配置文件内容如下：

```bash
Host B
    HostName %h
    User xxx
    Port 12345
    IdentityFile ~/.ssh/id_dsa

Host C
    HostName %h
    User xxx
    Port 22
    IdentityFile ~/.ssh/id_rsa
    ProxyCommand ssh -W %h:%p B
```

**2、通过第三方软件连接**

常用的有 `nc`、`corkscrew` 等等，以 `nc` 为例，配置为：

```bash
nc -X 5 -x HostB:PortB HostC PortC  # -X 指定与代理服务器的通信协议 SOCKS4/SOCKS5/HTTPS
```

原理是利用 `nc` 在机器 A 上使用 `nc` 命令与代理服务器建立连接，该代理连接的 B 机器与 C 机器的 SSH 建立连接，最终 A 连接 C 完成。A 上 ssh_config 配置文件内容如下：

```bash
Host C
    HostName %h
    User xxxx
    Port 22
    IdentityFile ~/.ssh/id_rsa
    ProxyCommand nc -X 5 -x B:12345 %h %p
```

### ProxyCommand 的实战

通过 corkscrew 可以很轻松的搭建 ssh-proxy，笔者修改了原始的 corkscrew，支持多个代理跳转，[项目](https://github.com/pandaychen/corkscrew)，一种可能的配置方式如下（`~/.ssh/config`）：

```bash
ForwardAgent yes
StrictHostKeyChecking no
Port 22
ProxyCommand bash -c "/bin/corkscrew %r@%h"
```

上面是个非常有用的配置，`%r`、`%h` 用来代替最终命令中的登录用户和登录 IP（即动态的配置）；当然，`/bin/corkscrew` 也可以换成其他的工具，在项目中是自己实现的 ProxyCommand 工具，加了一些如权限控制，免密登录的特性

PS：新版本的 SSH 客户端还支持 `Match` 指令，该指令可以决定是否触发子配置（类似 PreCheck 预先检查）：

```bash
Match exec "/bin/sometools check %h %r"
ForwardAgent yes
StrictHostKeyChecking no
Port 22
ProxyCommand bash -c "/bin/sometools proxy %r@%h"
```

### SSH 客户端的多路复用机制

OpenSSH（5.6 版本以上）有一项特性叫作 SSH 多路复用（SSH multiplexing），也称长连接保持（ControlPersist）。当使用 SSH 多路复用连接同一个服务器的 SSH 会话（一般是：登录用户#IP#Port）时将会共享同一条 TCP 连接，这样消耗在 TCP 建立连接的时间就只会发生在第一次连接的时候（后续的直接复用 SSH Channel）

修改 SSH 客户端配置文件 `~/.ssh/config`，增加下述配置：

```text
Host *
    Compression yes
    ServerAliveInterval 30
    ServerAliveCountMax 360
    ControlMaster auto
    ControlPath ~/.ssh/socket/%h-%p-%r
    ControlPersist yes
    #ControlPersist 4h
```

配置说明如下：
-   `Host`：指定生效的 Host 范围
-   `ControlMaster`：设置为 `auto` 时，SSH 将尝试使用主连接，若对应的主连接不存在，将创建新连接作为主连接
-   `ControlPath`：设置存储复用的主连接的 UNIX 套接字文件，`%h` 代表远程主机名、`%p` 代表远程端口号、`%r` 代表登录用户
-   `ControlPersist`：表示在创建首个连接（即主连接）的会话退出后，该连接是否仍然在后台保留，继续供其他复用该连接的会话使用

按照上述配置，SSH 每连上一个 Server 都会自动在 `~/.ssh/socket/` 下创建一个 Socket 文件，**下次用相同用户名、端口、主机名进行连接就会自动复用**

SSH 多路复用的原理如下：
1.  首次 SSH 连接到服务器时，OpenSSH 将启动主连接
2.  OpenSSH 创建一个 UNIX 套接字（即 Control Socket）维持与远程服务器的连接
3.  当下一次 SSH 连接到服务器时（相同用户#IP#Port），OpenSSH 将会使用已建立的控制套接字与服务器通信，而不再重新建立新的 TCP 连接
4.  主连接保持的时间根据用户的配置决定，超时后 SSH 客户端将会关闭这个连接

##  0x04    SSH 端口转发

SSH 端口转发（Port Forwarding / Tunneling）是 SSH 协议最强大的功能之一，可以将任意 TCP 流量通过加密的 SSH 隧道进行转发。`golang.org/x/crypto/ssh` 库完整支持了 Local 和 Remote 两种转发模式

### Local Forwarding（本地端口转发）

Local Forwarding 的含义：在本地监听一个端口，将发往该端口的流量通过 SSH 隧道转发到远端网络中的目标地址。等价于 `ssh -L localPort:remoteHost:remotePort user@sshServer`

其原理是客户端向 SSH 服务端发送 `direct-tcpip` 类型的 Channel 请求，服务端收到后连接目标地址并转发数据

```mermaid
sequenceDiagram
    participant App as 本地应用
    participant Local as SSH Client<br/>(localhost:8080)
    participant SSHServer as SSH Server
    participant Target as 目标服务<br/>(db-server:3306)
    App->>Local: TCP 连接 localhost:8080
    Local->>SSHServer: SSH Channel (direct-tcpip)
    SSHServer->>Target: TCP 连接 db-server:3306
    Target-->>SSHServer: 数据响应
    SSHServer-->>Local: SSH Channel 数据
    Local-->>App: TCP 响应
```

Go 实现如下：

```go
func localForward(client *ssh.Client, localAddr, remoteAddr string) error {
    listener, err := net.Listen("tcp", localAddr)
    if err != nil {
        return fmt.Errorf("listen on %s: %w", localAddr, err)
    }
    defer listener.Close()
    log.Printf("Local forwarding: %s -> (SSH) -> %s", localAddr, remoteAddr)

    for {
        localConn, err := listener.Accept()
        if err != nil {
            return fmt.Errorf("accept: %w", err)
        }
        go func() {
            defer localConn.Close()
            // 通过 SSH 连接打开 direct-tcpip Channel
            remoteConn, err := client.Dial("tcp", remoteAddr)
            if err != nil {
                log.Printf("Remote dial %s failed: %v", remoteAddr, err)
                return
            }
            defer remoteConn.Close()
            // 双向转发数据
            copyDone := make(chan struct{}, 2)
            go func() { io.Copy(remoteConn, localConn); copyDone <- struct{}{} }()
            go func() { io.Copy(localConn, remoteConn); copyDone <- struct{}{} }()
            <-copyDone
        }()
    }
}

func main() {
    config := &ssh.ClientConfig{
        User:            "user",
        Auth:            []ssh.AuthMethod{ssh.Password("password")},
        HostKeyCallback: ssh.InsecureIgnoreHostKey(),
    }
    client, err := ssh.Dial("tcp", "ssh-server:22", config)
    if err != nil {
        log.Fatal(err)
    }
    defer client.Close()

    // 将本地 8080 端口转发到远端的 db-server:3306
    log.Fatal(localForward(client, "127.0.0.1:8080", "db-server:3306"))
}
```

### Remote Forwarding（远程端口转发）

Remote Forwarding 的含义：在远端 SSH 服务器上监听一个端口，将发往该端口的流量通过 SSH 隧道转发回本地网络。等价于 `ssh -R remotePort:localHost:localPort user@sshServer`

其原理是客户端向 SSH 服务端发送 `tcpip-forward` 的 global request，服务端开始监听指定端口；当有连接到达时，服务端通过 `forwarded-tcpip` Channel 将数据转发回客户端

```go
func remoteForward(client *ssh.Client, remoteAddr, localAddr string) error {
    // 请求 SSH 服务端监听指定端口
    listener, err := client.Listen("tcp", remoteAddr)
    if err != nil {
        return fmt.Errorf("remote listen on %s: %w", remoteAddr, err)
    }
    defer listener.Close()
    log.Printf("Remote forwarding: %s -> (SSH) -> %s", remoteAddr, localAddr)

    for {
        remoteConn, err := listener.Accept()
        if err != nil {
            return fmt.Errorf("accept: %w", err)
        }
        go func() {
            defer remoteConn.Close()
            localConn, err := net.Dial("tcp", localAddr)
            if err != nil {
                log.Printf("Local dial %s failed: %v", localAddr, err)
                return
            }
            defer localConn.Close()
            copyDone := make(chan struct{}, 2)
            go func() { io.Copy(localConn, remoteConn); copyDone <- struct{}{} }()
            go func() { io.Copy(remoteConn, localConn); copyDone <- struct{}{} }()
            <-copyDone
        }()
    }
}
```

### SSHD 服务端处理端口转发

如果要在自建的 SSHD 中支持端口转发，需要处理两类请求：

1.  **`direct-tcpip` Channel**：客户端请求 Local Forwarding 时发送
2.  **`tcpip-forward` Global Request**：客户端请求 Remote Forwarding 时发送

对于 `direct-tcpip`，在 `handleChannel` 中增加处理逻辑：

```go
func handleChannel(newChannel ssh.NewChannel) {
    switch newChannel.ChannelType() {
    case "session":
        // ... 已有的 session 处理逻辑
    case "direct-tcpip":
        handleDirectTCPIP(newChannel)
    default:
        newChannel.Reject(ssh.UnknownChannelType, "unknown channel type")
    }
}

func handleDirectTCPIP(newChannel ssh.NewChannel) {
    var payload struct {
        DestAddr   string
        DestPort   uint32
        OriginAddr string
        OriginPort uint32
    }
    if err := ssh.Unmarshal(newChannel.ExtraData(), &payload); err != nil {
        newChannel.Reject(ssh.ConnectionFailed, "failed to parse forwarding data")
        return
    }

    dest := net.JoinHostPort(payload.DestAddr, fmt.Sprintf("%d", payload.DestPort))
    targetConn, err := net.DialTimeout("tcp", dest, 10*time.Second)
    if err != nil {
        newChannel.Reject(ssh.ConnectionFailed, fmt.Sprintf("dial %s failed", dest))
        return
    }

    channel, requests, err := newChannel.Accept()
    if err != nil {
        targetConn.Close()
        return
    }
    go ssh.DiscardRequests(requests)

    go func() {
        defer channel.Close()
        defer targetConn.Close()
        done := make(chan struct{}, 2)
        go func() { io.Copy(channel, targetConn); done <- struct{}{} }()
        go func() { io.Copy(targetConn, channel); done <- struct{}{} }()
        <-done
    }()
}
```

##  0x05    基于 SSH 的文件传输

基于 SSH 的文件传输有 `scp` 和 `sftp` 两种方式，区别如下：

| 特性 | SCP | SFTP |
|---|---|---|
| SSH Request 类型 | `exec`（执行远端 `scp` 命令） | `subsystem`（启动 `sftp` 子系统） |
| 依赖 | 远端必须有 `scp` 二进制 | 远端必须有 `sftp-server`（或内嵌实现） |
| 功能 | 仅文件复制（上传 / 下载） | 完整的远程文件系统操作（ls / mkdir / rename / rm 等） |
| 断点续传 | 不支持 | 支持（Seek） |
| 协议复杂度 | 简单文本协议 | 二进制包协议 |
| 推荐程度 | OpenSSH 8.0+ 已标记为 deprecated | 推荐使用 |

### SFTP 实现

SFTP 基于 SSH 连接协议的 `subsystem` 机制实现，对应 `SSH_MSG_CHANNEL_REQUEST` 的 `subsystem` 请求。Go 生态中 [github.com/pkg/sftp](https://github.com/pkg/sftp) 是最成熟的 SFTP 实现

**SFTP 客户端**

```go
import "github.com/pkg/sftp"

func sftpExample(client *ssh.Client) error {
    sftpClient, err := sftp.NewClient(client)
    if err != nil {
        return fmt.Errorf("create sftp client: %w", err)
    }
    defer sftpClient.Close()

    // 上传文件
    srcFile, err := os.Open("/local/path/file.txt")
    if err != nil {
        return err
    }
    defer srcFile.Close()

    dstFile, err := sftpClient.Create("/remote/path/file.txt")
    if err != nil {
        return err
    }
    defer dstFile.Close()

    if _, err := io.Copy(dstFile, srcFile); err != nil {
        return fmt.Errorf("upload: %w", err)
    }

    // 下载文件
    remoteSrc, err := sftpClient.Open("/remote/path/data.csv")
    if err != nil {
        return err
    }
    defer remoteSrc.Close()

    localDst, err := os.Create("/local/path/data.csv")
    if err != nil {
        return err
    }
    defer localDst.Close()

    if _, err := io.Copy(localDst, remoteSrc); err != nil {
        return fmt.Errorf("download: %w", err)
    }

    // 列出远程目录
    entries, err := sftpClient.ReadDir("/remote/path/")
    if err != nil {
        return err
    }
    for _, entry := range entries {
        fmt.Printf("%s %8d %s\n", entry.Mode(), entry.Size(), entry.Name())
    }

    return nil
}
```

**SFTP 服务端（嵌入 SSHD）**

在自建 SSHD 中内嵌 SFTP Server，无需依赖外部 `sftp-server` 二进制：

```go
import "github.com/pkg/sftp"

// 在 subsystem request 处理中启动 SFTP Server
case "subsystem":
    var payload struct{ Subsystem string }
    if err := ssh.Unmarshal(req.Payload, &payload); err != nil {
        req.Reply(false, nil)
        continue
    }
    if payload.Subsystem == "sftp" {
        req.Reply(true, nil)
        server, err := sftp.NewServer(channel)
        if err != nil {
            log.Printf("sftp server init error: %v", err)
            return
        }
        if err := server.Serve(); err == io.EOF {
            server.Close()
            log.Print("sftp client exited session")
        } else if err != nil {
            log.Printf("sftp server error: %v", err)
        }
    } else {
        req.Reply(false, nil)
    }
```

### SCP 协议与实现

`scp` 基于命令的标准 IO 实现：本地 `scp` 命令（客户端）会使用 SSH 连接协议，打开一个 `session`，通过 `SSH_MSG_CHANNEL_REQUEST` 的 `exec` 在服务端执行 `scp` 命令，服务端 `scp` 会读取文件，按照 SCP 协议将文件写入标准输出，这个标准输出通过 SSH Channel 传递到本地的 `scp` 进程中，本地 `scp` 按照协议解析标准输出，并写入本地文件，即可完成文件下载。文件上传的过程类似。`scp` 仅支持有限的指令，因为是借助于 `scp` 工具实现

下面详细介绍下 SCP 服务端的原理：使用 `scp` 工具的客户端在连接上远端 Server 的 `sshd` 后又启动了一个 `scp` 进程，利用 stdin 和 stdout/stderr 进行数据通信，也就是 `scp` 在本地客户端使用**必须依赖于目标服务器有 `scp` 存在**，不然会报错（下图）：

![without-scp-error](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/refs/heads/master/blog_img/openssh/scp/scp_binary_removed.png)

-   当 SSH 连接到服务端后，首先在远程服务端运行 `scp -t` 来告知 `scp` 运行模式是**从标准输入读入数据写入至指定文件**
-   `-t` 参数接收一个参数是将文件保存在哪里，即使用方式是 `scp -t {target}`。如果目标文件不存在则会创建，但目标文件的父目录不存在则会报错；如果目标文件是一个目录，应当指定 `-d` 参数；如果需要输入详细日志指定 `-v` 参数，如果不指定 `-v` 参数那么所有的交互都是利用 stdin/stdout 完成的，指定了 `-v` 参数则会在 stderr 中输出调试日志

SCP 的交互协议如下描述，Go 实现可以参考 [Production-ready Secure Copy Protocol (SCP) implementation in Golang](https://github.com/povsister/scp)。

SCP 协议的交互时序如下：

```mermaid
sequenceDiagram
    participant C as SCP Client
    participant S as SCP Server (scp -t)
    Note over C,S: 文件上传场景
    C->>S: exec "scp -qrt /dest/path"
    S-->>C: 0x00 (OK, ready)
    C->>S: C0644 1024 file.txt\n
    S-->>C: 0x00 (OK)
    C->>S: [1024 bytes file content]
    C->>S: 0x00 (transfer done)
    S-->>C: 0x00 (OK)
    Note over C,S: 目录上传场景
    C->>S: D0755 0 mydir\n
    S-->>C: 0x00 (OK, enter dir)
    C->>S: C0644 5 a.txt\n
    S-->>C: 0x00 (OK)
    C->>S: hello\0
    S-->>C: 0x00 (OK)
    C->>S: E\n
    S-->>C: 0x00 (OK, exit dir)
```

**1、请求（local -> remote）**：向远端发送消息并期待远端回复，消息的发送使用 stdin、回复使用 stdout，有如下 case：

-   连接建立时不会向 stdin 写入内容，但远端会认为收到了一条内容而在 stdout 中回复；如果直接返回了错误（例如文件不存在）那么整个 SCP 连接可以认为没有建立成功，应当直接报错退出
-   要创建文件时发送 `C{perm} {size} {filename}\n {文件内容}\0`，参考 [`handleSend`](https://github.com/povsister/scp/blob/master/protocol.go#L214)
-   要进入目录时发送 `D{perm} 0 {filename}\n`，参考 [`handleSend`](https://github.com/povsister/scp/blob/master/protocol.go#L242)
-   要退出目录时发送 `E\n`，参考 [`handleSend`](https://github.com/povsister/scp/blob/master/protocol.go#L253)
-   要设定文件时间发送 `T...\n`，协议 Go 实现参考 [`sendTimestamp`](https://github.com/povsister/scp/blob/master/protocol.go#L264)
-   权限 `perm` 是 `4` 位数字字符，与 Linux 权限位相同，常见的目录为 `0755` 文件为 `0644`

这里以 `handleSend` 方法来分析下文件内容的发送逻辑，分别代表着创建文件和写入内容，二者不可分割，但中间需要有一次检查 stdout 输出（`checkResponse` 方法）。如果写入目标是文件那么文件名没有意义，而如果写入目标是目录那么该文件名会是要写入的内容的文件名。文件内容就是原始的文件内容，字节数应当和创建时给定的 `size` 相同，全都发送完后使用 `0x00` 代表结束然后检查 stdout。如果 `size` 和实际写入的字符数不同或是文件结束没有输入 `0x00` 都会出错：

```go
func handleSend(j sendJob, stream *sessionStream) {
    switch j.Type {
    case file:
        // close if required
        if j.close {
            if rc, ok := j.Reader.(io.ReadCloser); ok {
                defer rc.Close()
            }
        }

        // set timestamp for the next coming file
        if j.AccessTime != nil && j.ModifiedTime != nil {
            sendTimestamp(j, stream)
        }

        // send signal
        _, err := fmt.Fprintf(stream.In, "C0%o %d %s\n", j.Perm, j.Size, j.Destination)
        if err != nil {
            panicf("error sending signal C: %s", err)
        }
        checkResponse(stream)

        // send file
        _, err = io.Copy(stream.In, j.Reader)
        if err != nil {
            panicf("error sending file %q: %s", j.Destination, err)
        }
        _, err = fmt.Fprint(stream.In, "\x00")
        if err != nil {
            panicf("error finishing file %q: %s", j.Destination, err)
        }
        checkResponse(stream)

    case directory:
        if j.AccessTime != nil && j.ModifiedTime != nil {
            sendTimestamp(j, stream)
        }
        // size is always 0 for directory
        _, err := fmt.Fprintf(stream.In, "D0%o 0 %s\n", j.Perm, j.Destination)
        if err != nil {
            panicf("error sending signal D: %s", err)
        }
        checkResponse(stream)

    case exit:
        _, err := fmt.Fprintf(stream.In, "E\n")
        if err != nil {
            panicf("error sending signal E: %s", err)
        }
        checkResponse(stream)
    default:
        panicf("programmer error: unknown transferType %q", j.Type)
    }
}
```

**2、回复（remote -> local）**：回复的规范是固定的，参考 [`checkResponse`](https://github.com/povsister/scp/blob/master/protocol.go#L754)

-   第一个字节是 `0x00` / `0x01` / `0x02`，`0x00` 代表正确，`0x01`/`0x02` 代表有异常发生；其中 `0x01` 代表错误，`0x02` 代表有严重错误，但因为有严重错误会导致进程直接被结束因此实际上客户端不可能收到 `0x02` 的返回
-   如果第一个字节不是 `0x00`（也就是说发生了错误），那么紧接着会有若干字符出现写明错误原因，这些字符都是 `ASCII` 字符，以 `\n` 结尾

以目录的进入 / 退出为例，想要创建一个如下结构的目录，那么依次发送如下命令字：

```bash
---- A
  ---- a
  ---- b
---- B
  ---- c
  ---- d
```

-   `D0755 0 A\n`：创建 `A` 目录，权限为 `755`，进入 `A` 目录（后续的文件都是在 `A` 目录中）
-   `C0644 1 a\n a\0` 在 `A` 目录中创建 `a` 文件，权限为 `644`，大小为 `1` 字节，内容为 `a`
-   `C0644 1 b\n b\0` 在 `A` 目录中创建 `b` 文件，权限为 `644`，大小为 `1` 字节，内容为 `b`
-   `E\n` 退出 `A` 目录
-   `D0755 0 B\n` 创建 `B` 目录，权限为 `755`，进入 `B` 目录
-   `C0644 2 c\n hh\0` 在 `B` 目录中创建 `c` 文件，权限为 `644`，大小为 `2` 字节，内容为 `hh`
-   `C0644 2 d\n XX\0` 在 `B` 目录中创建 `d` 文件，权限为 `644`，大小为 `2` 字节，内容为 `XX`
-   `E\n` 退出 `B` 目录

小结下：
-   对于上传文件场景：客户端按照 `handleSend` 的实现逻辑进行，需要按照 SCP 协议规范，通过 stdin 向 remote 发送组装好的命令字、数据等
-   对于下载文件场景：客户端需要按照 SCP 协议的规范对 stdin 的协议格式进行解析，然后执行相关的操作，参考 [`copyFromRemote`](https://github.com/povsister/scp/blob/master/transfer.go#L449) 的实现

SCP 客户端示例，通过 `ssh.Session` 配合在服务端运行指令 `/usr/bin/scp -qrt $destdir` 实现文件上传功能：

```go
func scpUpload(client *ssh.Client, content []byte, filename, destDir string) error {
    session, err := client.NewSession()
    if err != nil {
        return fmt.Errorf("create session: %w", err)
    }
    defer session.Close()

    go func() {
        //数据上传逻辑实现
        w, _ := session.StdinPipe()
        defer w.Close()
        fmt.Fprintf(w, "C0644 %d %s\n", len(content), filename)
        w.Write(content)
        fmt.Fprint(w, "\x00")    // 传输以\x00結束
    }()

    return session.Run(fmt.Sprintf("/usr/bin/scp -qrt %s", destDir))
}
```

不依赖命令行的实现可参考 [go-scp: Simple Golang scp client](https://github.com/bramvdbogaerde/go-scp)。

##  0x06    其他应用

基于 golang-SSH 库还有很多有趣的应用，这里列举几个：
-   [SSH Tron](https://github.com/zachlatta/sshtron)：此包实现了一个在线多人贪吃蛇服务
-   [Chat over SSH](https://github.com/shazow/ssh-chat)：基于 SSH 的聊天工具
-   [Easy SSH servers in Golang](https://github.com/gliderlabs/ssh)：一个通用的 SSHD 框架实现
-   [Wish](https://github.com/charmbracelet/wish)：Charm 出品的 SSH 应用框架，支持 Bubble Tea TUI
-   [Awesome SSH - Curated list of awesome lists](https://project-awesome.org/moul/awesome-ssh)：Awesome SSH Lists

##  0x07    实战细节

### 客户端的 HostKey 认证

在客户端 `ssh.Dial` 中的 `HostKeyCallback`，为客户端验证 HostKey 的回调接口，通常都设置为 `ssh.InsecureIgnoreHostKey()`，但是这样做是不安全的（SSH 中间人攻击），参考 [Man-in-the-Middle Attack](https://www.ssh.com/attack/man-in-the-middle)：

```go
client, err := ssh.Dial("tcp", "127.0.0.1:22", &ssh.ClientConfig{
    User:            "root",
    Auth:            []ssh.AuthMethod{ssh.Password("xxxxx")},
    HostKeyCallback: ssh.InsecureIgnoreHostKey(),
})
```

更安全的做法，是在这里检查上一次登录中保存的机器指纹数据（或者系统采集的机器指纹数据）与登录时的指纹进行比对，相同才放行。`HostKeyCallback` 的原型如下：

```go
HostKeyCallback: func(hostname string, remote net.Addr, key ssh.PublicKey) error {
    // hostname 格式为 "host:port"
    // key 是服务端的 Host Public Key
    // 返回 nil 表示验证通过，返回 error 表示拒绝连接
    return nil
},
```

这里给出一个使用 `knownhosts` 做 HostKey 指纹校验的例子：

```go
import kh "golang.org/x/crypto/ssh/knownhosts"

func main() {
    hostKeyCallback, err := kh.New("/root/.ssh/known_hosts")
    if err != nil {
        log.Fatal("could not create hostkeycallback function: ", err)
    }

    config := &ssh.ClientConfig{
        User:            "root",
        Auth:            []ssh.AuthMethod{ssh.Password("xxxxx")},
        HostKeyCallback: hostKeyCallback,
    }

    client, err := ssh.Dial("tcp", address+":"+port, config)
    if err != nil {
        log.Fatalf("unable to connect: %v", err)
    }
    defer client.Close()

    session, err := client.NewSession()
    if err != nil {
        log.Fatal("unable to create SSH session: ", err)
    }
    defer session.Close()

    session.Stdout = os.Stdout
    session.Run(command)
    fmt.Println("done")
}
```

此外，也可以实现"首次信任"（Trust On First Use, TOFU）策略：首次连接时记录 HostKey 指纹，后续连接时比对。

### 客户端 Keepalive 机制

如何实现 SSH 客户端的 keepalive 机制？答案是使用 `SendRequest` 定时向服务端发送心跳包，Stack Overflow 上给出了 [解决方案](https://stackoverflow.com/questions/31554196/ssh-connection-timeout)：

```go
func SSHDialTimeout(network, addr string, config *ssh.ClientConfig, timeout time.Duration) (*ssh.Client, error) {
    conn, err := net.DialTimeout(network, addr, timeout)
    if err != nil {
        return nil, err
    }

    timeoutConn := &Conn{conn, timeout, timeout}
    c, chans, reqs, err := ssh.NewClientConn(timeoutConn, addr, config)
    if err != nil {
        return nil, err
    }
    client := ssh.NewClient(c, chans, reqs)

    // this sends keepalive packets every 2 seconds
    // there's no useful response from these, so we can just abort if there's an error
    go func() {
        t := time.NewTicker(2 * time.Second)
        defer t.Stop()
        for range t.C {
            _, _, err := client.Conn.SendRequest("keepalive@golang.org", true, nil)
            if err != nil {
                return
            }
        }
    }()
    return client, nil
}
```

不过，在现网中更常见的是通过在交互式的 Session 中发送 `SendRequest` 来实现 keepalive，如下面的客户端代码：

```go
func Client() {
    // ...
    session, _ := client.NewSession()
    defer session.Close()
    session.Stdout = os.Stdout
    session.Stderr = os.Stderr
    session.Stdin = os.Stdin
    modes := ssh.TerminalModes{
        ssh.ECHO:          1,
        ssh.ECHOCTL:       0,
        ssh.TTY_OP_ISPEED: 14400,
        ssh.TTY_OP_OSPEED: 14400,
    }
    termFD := int(os.Stdin.Fd())
    w, h, _ := terminal.GetSize(termFD)
    termState, _ := terminal.MakeRaw(termFD)
    defer terminal.Restore(termFD, termState)
    err = session.RequestPty("xterm-256color", h, w, modes)

    go func() {
        for {
            time.Sleep(30 * time.Second)
            session.SendRequest("keepalive@openssh.com", true, nil)
        }
    }()
    session.Shell()
    session.Wait()
    // ...
}
```

有个细节是，SSHD 服务端必须对 `keepalive@openssh.com` 这个 Request 有 reply 行为，不然的话，客户端会阻塞在 `session.SendRequest` 方法上（因为 `wantReply=true`）。SSHD 服务端需要添加如下 [代码](https://github.com/pandaychen/golang_in_action/blob/master/sshserver/sshserver.go#L167)：

```go
go func() {
    for req := range requests {
        switch req.Type {
        // ...
        case "keepalive@openssh.com":
            req.Reply(true, nil)
        }
    }
}()
```

### 连接超时与 Context 支持

在生产环境中，SSH 连接需要妥善处理超时和取消。`ssh.ClientConfig` 已经内置了 `Timeout` 字段用于连接超时：

```go
config := &ssh.ClientConfig{
    User:            "root",
    Auth:            []ssh.AuthMethod{ssh.Password("xxx")},
    HostKeyCallback: ssh.InsecureIgnoreHostKey(),
    Timeout:         10 * time.Second, // 连接 + 握手超时
}
```

如果需要更细粒度的控制（如通过 `context.Context` 取消连接），可以使用 `net.Dialer`：

```go
func dialWithContext(ctx context.Context, network, addr string, config *ssh.ClientConfig) (*ssh.Client, error) {
    d := net.Dialer{Timeout: config.Timeout}
    conn, err := d.DialContext(ctx, network, addr)
    if err != nil {
        return nil, err
    }

    // ssh.NewClientConn 本身不接受 context，但底层 conn 关闭会导致它返回
    // 通过 goroutine 监听 ctx 取消来实现超时
    done := make(chan struct{})
    go func() {
        select {
        case <-ctx.Done():
            conn.Close()
        case <-done:
        }
    }()

    c, chans, reqs, err := ssh.NewClientConn(conn, addr, config)
    close(done)
    if err != nil {
        return nil, err
    }
    return ssh.NewClient(c, chans, reqs), nil
}
```

对于 Session 操作的超时控制，可以结合 `time.AfterFunc`：

```go
session, _ := client.NewSession()
defer session.Close()

timer := time.AfterFunc(30*time.Second, func() {
    session.Close()
})
defer timer.Stop()

output, err := session.CombinedOutput("long-running-command")
```

### 客户端 SetEnv 问题

SSH 客户端可以使用 [`Setenv` 方法](https://pkg.go.dev/golang.org/x/crypto/ssh#Session.Setenv) 在 SSH 会话中设置环境变量，其原理也是通过 `ssh.SendRequest` 方法，但是这里需要注意的是：在 SSH 服务端的配置 `/etc/ssh/sshd_config` 中需要加上这样的配置：

```bash
AcceptEnv ENV_NAME
```

这样，客户端就可以设置名字为 `ENV_NAME` 的环境变量了。如果服务端没有配置 `AcceptEnv`，`Setenv` 调用会返回错误

```go
func (s *Session) Setenv(name, value string) error {
    msg := setenvRequest{
        Name:  name,
        Value: value,
    }
    ok, err := s.ch.SendRequest("env", true, Marshal(&msg))
    if err == nil && !ok {
        err = errors.New("ssh: setenv failed")
    }
    return err
}
```

##  0x08    总结

本文介绍了使用 golang-SSH 包构造 SSHD、SSH 客户端的完整方法，包括：
-   SSH 协议三层架构（TRANS / USERAUTH / CONNECT）与 Channel 多路复用机制
-   SSHD 服务端的完整构建流程（认证、Channel 处理、Request 处理包括 exec / subsystem / env / signal）
-   SSH 客户端的构建（交互式 / 命令执行 / SIGWINCH 窗口变化监听）
-   SSH 端口转发（Local / Remote Forwarding）的 Go 实现与 SSHD 端的 `direct-tcpip` 处理
-   文件传输方案对比（SCP 协议详解与 SFTP 实现）
-   ProxyCommand、SSH 多路复用等实战机制
-   HostKey 校验、Keepalive、连接超时与 Context 支持等生产环境必备细节

利用 `golang.org/x/crypto/ssh` 包的灵活接口，可以实现从简单的远程执行到复杂的 SSH 代理 / 堡垒机 / Honeypot 等各类安全工程

##  0x09    参考
-   [Writing a replacement to OpenSSH using Go (1/2)](https://scalingo.com/blog/writing-a-replacement-to-openssh-using-go-12.html)
-   [Writing a replacement to OpenSSH using Go (2/2)](https://scalingo.com/blog/writing-a-replacement-to-openssh-using-go-22.html)
-   [Simple SSH Harvester in Go](https://parsiya.net/blog/2017-12-29-simple-ssh-harvester-in-go/)
-   [Go ssh 交互式执行命令](https://mritd.me/2018/11/09/go-interactive-shell/)
-   [SSH Client connection in Golang](https://blog.ralch.com/tutorial/golang-ssh-connection/)
-   [Writing an SSH server in Go](https://blog.gopheracademy.com/advent-2015/ssh-server-in-go/)
-   [SSH Agent Explained](https://smallstep.com/blog/ssh-agent-explained/)
-   [SSH Agent Forwarding 原理](https://blog.csdn.net/sdcxyz/article/details/41487897)
-   [ssh 命令之 ProxyCommand 选项](https://dslztx.github.io/blog/2017/05/19/ssh%E5%91%BD%E4%BB%A4%E4%B9%8BProxyCommand%E9%80%89%E9%A1%B9/)
-   [SSH port forwarding with Go](https://eli.thegreenplace.net/2022/ssh-port-forwarding-with-go/)
-   [scp 原理](https://blog.singee.me/2021/01/02/d9e5fe31d708454fb99869a4c9d78f24/)
-   [pkg/sftp - SFTP support for the go.crypto/ssh package](https://github.com/pkg/sftp)
-   [RFC 4254 - The Secure Shell (SSH) Connection Protocol](https://tools.ietf.org/html/rfc4254)
-   [RFC 4253 - The Secure Shell (SSH) Transport Layer Protocol](https://tools.ietf.org/html/rfc4253)

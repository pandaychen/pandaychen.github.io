---
layout: post
title: Golang 网络编程（二）：轻量级 TCP 框架实现分析
subtitle: 分析典型的 TCP 框架：getty && xtcp
date: 2022-03-24
author: pandaychen
catalog: true
tags:
  - Golang
  - 网络编程
---


##  0x00    前言
本文分析两个典型的 tcp-framework 实现：

[xtcp](https://github.com/xfxdev/xtcp/tree/master) 是一个轻量级的 tcp 框架，支持用户自定义如下属性：
* how to define the protocol format
* how to create server and client
* how to custom the logger
* how to handle event
* how to stop the server and client

[getty](https://github.com/AlexStocks/getty)：a netty like asynchronous network I/O library based on tcp/udp/websocket; a bidirectional RPC framework based on JSON/Protobuf; a microservice framework based on zookeeper/etcd

##  0x01  核心结构封装

####  [Server](https://github.com/xfxdev/xtcp/blob/master/xserver.go#L10)
```golang
// Server used for running a tcp server.
type Server struct {
	Opts    *Options
	stopped chan struct{}
	wg      sync.WaitGroup
	mu      sync.Mutex
	once    sync.Once
	lis     net.Listener
	conns   map[*Conn]bool
}
```

`conns map[*Conn]bool`：使用 map 而非 slice 来追踪所有活跃连接，这样在连接关闭时可以 `O(1)` 删除，避免了 slice 遍历查找的开销；`bool` 值始终为 `true`，本质上是用 map 模拟 set


####  Conn：单个连接
```go
// A Conn represents the server side of an tcp connection.
type Conn struct {
	sync.Mutex
	Opts        *Options
	RawConn     net.Conn
	UserData    interface{}
	sendBufList chan []byte
	closed      chan struct{}
	state       int32
	wg          sync.WaitGroup
	once        sync.Once
	SendDropped uint32
	sendBytes   uint64
	recvBytes   uint64
	dropped     uint32
}
```


####    Options：配置选项

[`Options`](https://github.com/xfxdev/xtcp/blob/master/xtcp.go) 封装了 Server/Conn 的所有配置参数，`NewOpts` 创建时会 panic 如果 `Handler` 或 `Protocol` 为 nil：

```golang
type Options struct {
	Handler         Handler
	Protocol        Protocol
	RecvBufSize     int           // 接收缓冲区大小，默认 4KB
	SendBufListLen  int           // 异步发送队列长度，默认 1024
	AsyncWrite      bool          // 是否异步写，默认 true
	NoDelay         bool          // TCP_NODELAY，默认 true
	KeepAlive       bool          // TCP KeepAlive，默认 false
	KeepAlivePeriod time.Duration
	ReadDeadline    time.Duration
	WriteDeadline   time.Duration
}
```

####    StopMode：停止模式

xtcp 提供三种停止模式，用于 Server 和 Conn 的优雅关闭控制：

```golang
type StopMode uint8

const (
	StopImmediately          StopMode = iota // 立即关闭，缓冲区中未发送的数据可能丢失
	StopGracefullyButNotWait                 // 优雅关闭，flush 缓冲区但不等待完成
	StopGracefullyAndWait                    // 优雅关闭，阻塞直到所有缓冲数据发送完毕
)
```

####    Protocol 接口：协议编解码

[`Protocol`](https://github.com/xfxdev/xtcp/blob/master/xtcp.go) 是 xtcp 的核心抽象之一，定义了如何将用户自定义的 `Packet` 进行序列化（Pack）和反序列化（Unpack）：

```golang
// Packet 是数据传输的最小单元
type Packet interface {
	fmt.Stringer
}

// Protocol 定义了 Packet 的编解码规则
type Protocol interface {
	// PackSize 返回打包一个 Packet 所需的字节数
	PackSize(p Packet) int
	// PackTo 将 Packet 写入 io.Writer
	PackTo(p Packet, w io.Writer) (int, error)
	// Pack 将 Packet 打包为新的 []byte
	Pack(p Packet) ([]byte, error)
	// Unpack 尝试从 buf 中解包出一个 Packet
	// 返回值约定：
	//   (nil, 0, nil)   : buf 不够解出一个完整 Packet（半包）
	//   (nil, len, err) : buf 够长但解析出错
	//   (p, len, nil)   : 解包成功，buf[:len] 将被丢弃
	Unpack(buf []byte) (Packet, int, error)
}
```

`Unpack` 的三种返回值约定是处理 TCP 粘包/半包的关键设计：框架的 `recvLoop` 会不断调用 `Unpack`，当返回 `(nil, 0, nil)` 时表示数据不够，会继续等待下一次 `Read`；解包成功后通过 `buf[:len]` 消费已解析的字节

####    Handler 接口：事件回调

[`Handler`](https://github.com/xfxdev/xtcp/blob/master/xtcp.go) 定义了连接生命周期中的五个事件回调，用户需要实现此接口来处理业务逻辑：

```golang
type Handler interface {
	OnAccept(*Conn)              // Server 接受新连接时触发
	OnConnect(*Conn)             // Client 连接成功时触发（DialAndServe）
	OnRecv(*Conn, Packet)        // 收到一个完整 Packet 时触发
	OnUnpackErr(*Conn, []byte, error) // Unpack 失败时触发
	OnClose(*Conn)               // 连接关闭时触发
}
```

####    xtcp 架构总览

```mermaid
graph TB
    subgraph userLayer [用户层]
        UserHandler["Handler 实现<br/>OnAccept/OnRecv/OnClose..."]
        UserProtocol["Protocol 实现<br/>Pack/Unpack"]
        UserPacket["Packet 实现"]
    end

    subgraph xtcpCore [xtcp 框架层]
        Server["Server<br/>Accept 循环"]
        Conn["Conn<br/>连接管理"]
        RecvLoop["recvLoop<br/>读取+Unpack循环"]
        SendLoop["sendLoop<br/>异步发送"]
        Options["Options<br/>配置参数"]
    end

    subgraph netLayer [网络层]
        TCPListener["net.Listener"]
        TCPConn["net.TCPConn"]
    end

    TCPListener -->|Accept| Server
    Server -->|handleRawConn| Conn
    Conn --> RecvLoop
    Conn --> SendLoop
    RecvLoop -->|Protocol.Unpack| UserProtocol
    RecvLoop -->|OnRecv| UserHandler
    SendLoop -->|Protocol.Pack| UserProtocol
    TCPConn -->|Read| RecvLoop
    SendLoop -->|Write| TCPConn
    Options -->|配置| Server
    Options -->|配置| Conn
    UserPacket -->|传入| UserProtocol
```

##  0x02    xtcp：核心流程分析

####    Server Accept 循环

[`Serve`](https://github.com/xfxdev/xtcp/blob/master/xserver.go) 方法是 Server 的核心入口，在 Accept 循环中使用了指数退避策略处理临时错误：

```golang
func (s *Server) Serve(l net.Listener) {
	defer s.wg.Done()
	s.wg.Add(1)

	s.mu.Lock()
	s.lis = l
	s.mu.Unlock()

	var tempDelay time.Duration
	maxDelay := 1 * time.Second

	for {
		conn, err := l.Accept()
		if err != nil {
			if nerr, ok := err.(net.Error); ok && nerr.Temporary() {
				// 临时错误：指数退避重试，初始 5ms，最大 1s
				if tempDelay == 0 {
					tempDelay = 5 * time.Millisecond
				} else {
					tempDelay *= 2
				}
				if tempDelay > maxDelay {
					tempDelay = maxDelay
				}
				select {
				case <-time.After(tempDelay):
					continue
				case <-s.stopped:
					return
				}
			}

			if !s.IsStopped() {
				s.Stop(StopImmediately)
			}
			return
		}

		tempDelay = 0
		go s.handleRawConn(conn) // 每个连接一个 goroutine
	}
}
```

`handleRawConn` 负责将原始 `net.Conn` 封装为 xtcp 的 `Conn`，加入连接追踪 map，触发 `OnAccept` 回调，然后进入读写循环：

```golang
func (s *Server) handleRawConn(conn net.Conn) {
	s.mu.Lock()
	if s.conns == nil { // conns == nil 表示 server 已停止
		s.mu.Unlock()
		conn.Close()
		return
	}
	s.mu.Unlock()

	tcpConn := NewConn(s.Opts)
	tcpConn.RawConn = conn

	if !s.addConn(tcpConn) {
		tcpConn.Stop(StopImmediately)
		return
	}

	s.wg.Add(1)
	defer func() {
		s.removeConn(tcpConn)
		s.wg.Done()
	}()

	s.Opts.Handler.OnAccept(tcpConn)
	tcpConn.serve() // 进入读写循环，阻塞直到连接关闭
}
```

Server 的 `Stop` 方法通过 `sync.Once` 保证只执行一次，关闭 `stopped` channel 通知所有 goroutine，然后根据 `StopMode` 决定是否等待所有连接处理完毕：

```golang
func (s *Server) Stop(mode StopMode) {
	s.once.Do(func() {
		close(s.stopped)

		s.mu.Lock()
		lis := s.lis
		s.lis = nil
		conns := s.conns
		s.conns = nil // 置 nil 防止新连接加入
		s.mu.Unlock()

		if lis != nil {
			lis.Close()
		}

		m := mode
		if m == StopGracefullyAndWait {
			m = StopGracefullyButNotWait // 先对每个 conn 发起优雅关闭
		}
		for c := range conns {
			c.Stop(m)
		}

		if mode == StopGracefullyAndWait {
			s.wg.Wait() // 等待所有连接处理完毕
		}
	})
}
```

####    Conn 读写循环

[`serve`](https://github.com/xfxdev/xtcp/blob/master/xconn.go) 方法是每个连接的核心入口，设置 TCP 参数后启动读写两个循环：

```golang
func (c *Conn) serve() {
	tcpConn := c.RawConn.(*net.TCPConn)
	tcpConn.SetNoDelay(c.Opts.NoDelay)
	tcpConn.SetKeepAlive(c.Opts.KeepAlive)
	if c.Opts.KeepAlive {
		tcpConn.SetKeepAlivePeriod(c.Opts.KeepAlivePeriod)
	}

	if c.Opts.AsyncWrite {
		c.wg.Add(2)
		go c.sendLoop() // 异步写模式：单独启动发送协程
	} else {
		c.wg.Add(1)
	}

	c.recvLoop() // 接收循环在当前协程运行，阻塞

	c.Opts.Handler.OnClose(c) // recvLoop 退出后触发 OnClose
}
```

**`recvLoop`（接收循环）** 是协议解析的核心：持续从 TCP 连接读取数据，累积到 buffer 中，然后循环调用 `Protocol.Unpack` 尝试解出完整的 Packet：

```golang
func (c *Conn) recvLoop() {
	defer c.wg.Done()

	tempBuf := make([]byte, c.Opts.RecvBufSize)
	var recvBuf bytes.Buffer

	for {
		if c.Opts.ReadDeadline > 0 {
			c.RawConn.SetReadDeadline(time.Now().Add(c.Opts.ReadDeadline))
		}

		n, err := c.RawConn.Read(tempBuf)
		if err != nil {
			if !c.IsStopped() {
				c.Stop(StopImmediately)
			}
			return
		}

		recvBuf.Write(tempBuf[:n])
		atomic.AddUint64(&c.recvBytes, uint64(n))

		// 循环 Unpack：一次 Read 可能包含多个完整 Packet（粘包）
		for {
			p, pl, err := c.Opts.Protocol.Unpack(recvBuf.Bytes())
			if err != nil {
				c.Opts.Handler.OnUnpackErr(c, recvBuf.Bytes(), err)
				break
			}
			if p == nil {
				break // 数据不够，等待下一次 Read
			}
			recvBuf.Next(pl) // 消费已解析的字节
			c.Opts.Handler.OnRecv(c, p) // 触发业务回调
		}
	}
}
```

**`sendLoop`（发送循环）** 从 channel 中消费待发送数据，写入 TCP 连接：

```golang
func (c *Conn) sendLoop() {
	defer c.wg.Done()

	for {
		select {
		case buf, ok := <-c.sendBufList:
			if !ok {
				return // channel 已关闭
			}
			c.sendBuf(buf)
			putBufferToPool(buf)
		case <-c.closed:
			// 优雅关闭：drain channel 中剩余数据
			for {
				select {
				case buf, ok := <-c.sendBufList:
					if !ok {
						return
					}
					c.sendBuf(buf)
					putBufferToPool(buf)
				default:
					return
				}
			}
		}
	}
}
```

**`Send` / `SendPacket`** 是用户发送数据的入口。异步模式下将数据放入 `sendBufList` channel，若 channel 满则丢弃并计数；同步模式下直接加锁写入：

```golang
func (c *Conn) Send(buf []byte) error {
	if c.Opts.AsyncWrite {
		// 从 pool 中取 buffer，拷贝数据
		b := getBufferFromPool(len(buf))
		copy(b, buf)
		select {
		case c.sendBufList <- b:
		default:
			// channel 满，丢弃
			atomic.AddUint32(&c.dropped, 1)
			putBufferToPool(b)
			return errSendListFull
		}
	} else {
		c.Lock()
		defer c.Unlock()
		c.sendBuf(buf)
	}
	return nil
}

func (c *Conn) SendPacket(p Packet) error {
	buf, err := c.Opts.Protocol.Pack(p)
	if err != nil {
		return err
	}
	return c.Send(buf)
}
```

####    xtcp 读写循环数据流

```mermaid
sequenceDiagram
    participant Net as net.TCPConn
    participant RL as recvLoop
    participant Buf as recvBuf
    participant Proto as Protocol.Unpack
    participant Handler as Handler.OnRecv
    participant User as 用户代码
    participant SL as sendLoop
    participant Chan as sendBufList channel

    Note over RL: 接收路径
    Net->>RL: Read(tempBuf)
    RL->>Buf: Write(tempBuf[:n])
    loop 循环Unpack直到数据不够
        Buf->>Proto: Unpack(buf.Bytes())
        alt 数据不够
            Proto-->>RL: (nil, 0, nil) break
        else 解包成功
            Proto-->>RL: (pkt, len, nil)
            RL->>Buf: Next(len) 消费字节
            RL->>Handler: OnRecv(conn, pkt)
        else 解析错误
            Proto-->>RL: (nil, len, err)
            RL->>Handler: OnUnpackErr(conn, buf, err)
        end
    end

    Note over User: 发送路径
    User->>Chan: Send(buf) / SendPacket(pkt)
    Chan->>SL: 从 channel 取出 buf
    SL->>Net: sendBuf(buf) 写入连接
```

####    Client 端 DialAndServe

xtcp 的 Client 端通过 `DialAndServe` 建立连接，流程与 Server 端类似，区别在于触发的是 `OnConnect` 回调而非 `OnAccept`：

```golang
func DialAndServe(addr string, opts *Options) (*Conn, error) {
	conn, err := net.Dial("tcp", addr)
	if err != nil {
		return nil, err
	}

	tcpConn := NewConn(opts)
	tcpConn.RawConn = conn

	go func() {
		opts.Handler.OnConnect(tcpConn)
		tcpConn.serve() // 同样进入 recvLoop + sendLoop
	}()

	return tcpConn, nil
}
```

####    用户态序列化示例：基于 Length-Prefix 协议实现 xtcp Protocol 接口

下面是一个完整的 Length-Prefix 协议实现示例，协议格式为 `[4字节大端 body 长度][body]`，这是最简单的分包协议，适合展示 `Protocol` 接口的语义：

```golang
package main

import (
	"bytes"
	"encoding/binary"
	"errors"
	"fmt"
	"io"

	"github.com/xfxdev/xtcp"
)

const headerSize = 4 // 4 字节长度前缀

// MyPacket 实现 xtcp.Packet 接口
type MyPacket struct {
	Body []byte
}

func (p *MyPacket) String() string {
	return fmt.Sprintf("MyPacket{len=%d, body=%s}", len(p.Body), string(p.Body))
}

// LengthPrefixProtocol 实现 xtcp.Protocol 接口
type LengthPrefixProtocol struct{}

func (lp *LengthPrefixProtocol) PackSize(p xtcp.Packet) int {
	pkt := p.(*MyPacket)
	return headerSize + len(pkt.Body)
}

func (lp *LengthPrefixProtocol) PackTo(p xtcp.Packet, w io.Writer) (int, error) {
	pkt := p.(*MyPacket)
	// 写入 4 字节大端 body 长度
	if err := binary.Write(w, binary.BigEndian, uint32(len(pkt.Body))); err != nil {
		return 0, err
	}
	// 写入 body
	n, err := w.Write(pkt.Body)
	return headerSize + n, err
}

func (lp *LengthPrefixProtocol) Pack(p xtcp.Packet) ([]byte, error) {
	var buf bytes.Buffer
	_, err := lp.PackTo(p, &buf)
	if err != nil {
		return nil, err
	}
	return buf.Bytes(), nil
}

func (lp *LengthPrefixProtocol) Unpack(buf []byte) (xtcp.Packet, int, error) {
	// 半包：header 都不够
	if len(buf) < headerSize {
		return nil, 0, nil
	}

	bodyLen := binary.BigEndian.Uint32(buf[:headerSize])

	// 防止恶意超大包
	if bodyLen > 1<<20 { // 1MB 上限
		return nil, headerSize, errors.New("packet body too large")
	}

	totalLen := headerSize + int(bodyLen)

	// 半包：header 够但 body 不够
	if len(buf) < totalLen {
		return nil, 0, nil
	}

	// 完整包：拷贝 body 防止 buf 被复用后数据错乱
	body := make([]byte, bodyLen)
	copy(body, buf[headerSize:totalLen])

	return &MyPacket{Body: body}, totalLen, nil
}
```

##	0x03	getty 库：分层架构与核心接口

[getty](https://github.com/AlexStocks/getty) 是一个类似 Netty 的异步网络 I/O 库，支持 TCP/UDP/WebSocket 三种传输协议，是 [dubbo-go](https://github.com/apache/dubbo-go) 的底层通信框架。Getty 基于分层设计，主要分为三层：

-   **网络层**（`Connection`）：封装 `net.TCPConn`/`net.UDPConn`/`websocket.Conn`，负责原始字节的读写
-   **会话层**（`Session`）：连接生命周期管理、读写循环、心跳定时器、任务池分发
-   **应用层**（`ReadWriter` + `EventListener`）：用户实现的协议编解码和业务事件处理

####    分层架构图

```mermaid
graph TB
    subgraph appLayer [应用层 - 用户实现]
        RW["ReadWriter<br/>Read: 反序列化<br/>Write: 序列化"]
        EL["EventListener<br/>OnOpen/OnClose/OnError<br/>OnCron/OnMessage"]
    end

    subgraph sessionLayer [会话层 - Session]
        Session["Session<br/>生命周期管理"]
        HandlePkg["handleTCPPackage<br/>流式读取+解析"]
        AddTask["addTask<br/>任务分发"]
        Heartbeat["heartbeat<br/>定时器 OnCron"]
        TaskPool["TaskPool<br/>goroutine池"]
    end

    subgraph netLayer [网络层 - Connection]
        TCPConn["gettyTCPConn"]
        UDPConn["gettyUDPConn"]
        WSConn["gettyWSConn"]
    end

    subgraph endpointLayer [端点层 - EndPoint]
        ServerEP["Server"]
        ClientEP["Client"]
    end

    ServerEP -->|Accept + newSession| Session
    ClientEP -->|Dial + newSession| Session
    Session --> HandlePkg
    HandlePkg -->|Reader.Read| RW
    HandlePkg -->|OnMessage| AddTask
    AddTask -->|有TaskPool| TaskPool
    AddTask -->|无TaskPool| EL
    TaskPool --> EL
    Heartbeat --> EL
    Session --> Heartbeat
    TCPConn -->|Read bytes| HandlePkg
    Session -->|Writer.Write| RW
    RW -->|Send bytes| TCPConn
```

####    核心接口定义

Getty 的核心接口定义在 [`transport/getty.go`](https://github.com/AlexStocks/getty/blob/master/transport/getty.go) 中：

**1、`EndPoint` 接口**：Server 和 Client 的共同抽象

```golang
type EndPoint interface {
	ID() EndPointID
	EndPointType() EndPointType
	RunEventLoop(newSession NewSessionCallback)
	IsClosed() bool
	Close()
	GetTaskPool() gxsync.GenericTaskPool
}
```

**2、`NewSessionCallback`**：当 Server accept 新连接或 Client 连接成功时调用，用户在此设置 Session 的各项参数（PkgHandler、EventListener、超时等）。若返回非 nil error，Getty 会关闭该 Session

```golang
type NewSessionCallback func(Session) error
```

**3、`Reader` 接口**：从字节流中反序列化出完整的包

```golang
type Reader interface {
	// Read 从 TCP 流中解析包，存在五种情况：
	// case 1: 流中发现错误       → return (nil, 0, error)
	// case 2: header 都不够      → return (nil, 0, nil)
	// case 3: header 够但 body 不够 → return (nil, pkgLen, nil)
	// case 4: 刚好解出一个包      → return (pkg, pkgLen, nil)
	// case 5: 包含多个包         → handleTCPPackage 会多次调用 Read
	Read(Session, []byte) (interface{}, int, error)
}
```

**4、`Writer` 接口**：将包序列化为字节流

```golang
type Writer interface {
	Write(Session, interface{}) ([]byte, error)
}
```

**5、`ReadWriter` 接口**：组合 Reader + Writer，通过 `session.SetPkgHandler()` 设置

```golang
type ReadWriter interface {
	Reader
	Writer
}
```

**6、`EventListener` 接口**：会话生命周期事件回调

```golang
type EventListener interface {
	OnOpen(Session) error        // Session 开启时
	OnClose(Session)             // Session 关闭时
	OnError(Session, error)      // 发生错误时
	OnCron(Session)              // 定时触发（周期由 SetCronPeriod 设置）
	OnMessage(Session, interface{}) // 收到完整包时（不要阻塞，尽快返回）
}
```

##  0x04    getty：Server 与 Session 核心实现

####    Server RunEventLoop

[`server.go`](https://github.com/AlexStocks/getty/blob/master/transport/server.go) 中的 `RunEventLoop` 是 Server 的启动入口，它先 listen 再根据协议类型进入不同的 event loop：

```golang
func (s *server) RunEventLoop(newSession NewSessionCallback) {
	s.newSession = newSession
	s.wg.Add(1)
	go s.listen() // 后台启动监听
}

func (s *server) listen() {
	switch s.endPointType {
	case TCP_SERVER:
		s.runTCPEventLoop()
	case UDP_ENDPOINT:
		s.runUDPEventLoop()
	case WS_SERVER:
		s.runWSEventLoop()
	case WSS_SERVER:
		s.runWSSEventLoop()
	}
}
```

TCP 的 event loop 核心逻辑——accept 循环：

```golang
func (s *server) runTCPEventLoop() {
	defer s.wg.Done()
	var (
		err    error
		conn   net.Conn
		delay  time.Duration
	)
	for {
		if s.IsClosed() {
			break
		}
		conn, err = s.streamListener.Accept()
		if err != nil {
			if nerr, ok := err.(net.Error); ok && nerr.Temporary() {
				// 指数退避，与 xtcp 类似
				if delay == 0 {
					delay = 5 * time.Millisecond
				} else {
					delay *= 2
				}
				if max := 1 * time.Second; delay > max {
					delay = max
				}
				time.Sleep(delay)
				continue
			}
			break
		}
		delay = 0

		if gconn, err := s.newTCPSession(conn); err == nil {
			// newSession callback 设置 Session 参数
			if err = s.newSession(gconn); err == nil {
				gconn.run() // 启动 Session 的读写循环
			}
		}
	}
}
```

####    Session 生命周期

[`session.go`](https://github.com/AlexStocks/getty/blob/master/transport/session.go) 是 Getty 最核心的文件。Session 的生命周期如下：

```mermaid
stateDiagram-v2
    [*] --> Created: newTCPSession / newWSSession
    Created --> Running: run()
    Running --> HandlePackage: go handlePackage()
    HandlePackage --> Reading: handleTCPPackage 循环
    Reading --> Reading: Reader.Read 成功 → addTask → OnMessage
    Reading --> Error: Read 出错
    Reading --> Closed: EOF / 超时
    Error --> Stopping: stop()
    Closed --> Stopping: stop()
    Stopping --> OnError: err != nil
    OnError --> OnClose: 触发 OnClose
    Stopping --> OnClose: err == nil
    OnClose --> GC: gc() 异步关闭底层连接
    GC --> [*]
```

**`run()` 方法** 启动 Session 的事件循环：

```golang
func (s *session) run() {
	// 校验必要参数
	if s.Connection == nil || s.listener == nil || s.writer == nil {
		panic("session.run: nil connection/listener/writer")
	}

	s.UpdateActive()
	// OnOpen 回调，失败则关闭
	if err := s.listener.OnOpen(s); err != nil {
		s.Close()
		return
	}

	// 注册心跳定时器
	// 启动读取 goroutine
	go s.handlePackage()
}
```

**`handleTCPPackage`** 是 TCP 连接的流式读取核心，使用 `pktBuf` 累积数据，循环调用 `Reader.Read` 解出完整包：

```golang
func (s *session) handleTCPPackage() {
	defer func() {
		s.stop()
		if err != nil {
			s.listener.OnError(s, err)
		}
		s.listener.OnClose(s)
		s.gc()
	}()

	var (
		err    error
		pktBuf *bytes.Buffer
		pkg    interface{}
		pkgLen int
	)

	pktBuf = new(bytes.Buffer)
	buf := make([]byte, maxReadBufLen)

	for {
		// 读取超时控制
		if s.readTimeout > 0 {
			s.Connection.SetReadTimeout(s.readTimeout)
		}

		// 从连接读取数据到 buf
		bufLen, err := s.read(buf)
		if err != nil {
			break
		}
		pktBuf.Write(buf[:bufLen])

		for {
			// 调用用户实现的 Reader.Read 解析
			pkg, pkgLen, err = s.reader.Read(s, pktBuf.Bytes())
			if err != nil {
				break
			}
			if pkg == nil {
				break // 数据不够
			}
			s.UpdateActive()
			pktBuf.Next(pkgLen) // 消费已解析字节
			s.addTask(pkg)       // 分发到业务层
		}
		if err != nil {
			break
		}
	}
}
```

####    addTask 与 TaskPool 集成

`addTask` 方法决定了 `OnMessage` 的执行方式：如果配置了 TaskPool，则异步提交到协程池执行，避免阻塞读取循环；否则同步执行：

```golang
func (s *session) addTask(pkg interface{}) {
	f := func() {
		s.listener.OnMessage(s, pkg)
		s.IncReadPkgNum()
	}

	if taskPool := s.EndPoint().GetTaskPool(); taskPool != nil {
		taskPool.AddTaskAlways(f) // 异步：提交到协程池
	} else {
		f() // 同步：在读取协程中直接执行
	}
}
```

####    心跳定时器（OnCron）

Getty 通过 `time.Ticker` 定期触发 `OnCron` 回调，用户可以在 `OnCron` 中实现心跳检测、超时断连等逻辑。对于 WebSocket 连接，Getty 还会自动发送 Ping 帧：

```golang
func (s *session) heartbeat(period time.Duration) {
	ticker := time.NewTicker(period)
	defer ticker.Stop()

	for {
		select {
		case <-ticker.C:
			f := func() {
				if wsConn, ok := s.Connection.(*gettyWSConn); ok {
					wsConn.writePing() // WebSocket 自动 ping
				}
				s.listener.OnCron(s)
			}
			if taskPool := s.EndPoint().GetTaskPool(); taskPool != nil {
				taskPool.AddTaskAlways(f)
			} else {
				f()
			}
		case <-s.done:
			return
		}
	}
}
```

##  0x05    getty：echo 示例分析

初步分析可以从其 [echo-server](https://github.com/AlexStocks/getty/tree/master/examples/echo/tcp-echo/server) 例子入手，先窥探下 Getty 构建一个简单的服务端，（至少）需要用户实现哪些功能？

####	协议
[echo](https://github.com/AlexStocks/getty/blob/master/examples/echo/tcp-echo/server/app/echo.go)协议，这个似乎没啥好说的，需要用户自行设置TLV的协议

```GO
type EchoPkgHeader struct {
	Magic uint32
	LogID uint32 // log id

	Sequence  uint32 // request/response sequence
	ServiceID uint32 // service id

	Command uint32 // operation command code
	Code    int32  // error code

	Len uint16 // body length
	_   uint16
	_   int32 // reserved, maybe used as package md5 checksum
}

type EchoPackage struct {
	H EchoPkgHeader		//Unmarshal 和 Marshal方法
	B string
}
```

####	echo-server

从 [`initServer`](https://github.com/AlexStocks/getty/blob/master/examples/echo/tcp-echo/server/app/server.go#L126) 切入，最核心的设置部分为 `server.RunEventLoop(newSession)`，其中最重要的两个方法：

-	`session.SetPkgHandler(echoPkgHandler)`
-	`session.SetEventListener(echoMsgHandler)`

```GOLANG
func newSession(session getty.Session) error {
	var (
		ok      bool
		tcpConn *net.TCPConn
	)

	if conf.GettySessionParam.CompressEncoding {
		session.SetCompressType(getty.CompressZip)
	}

	if tcpConn, ok = session.Conn().(*net.TCPConn); !ok {
		panic("bad connection type")
	}

	tcpConn.SetNoDelay(conf.GettySessionParam.TcpNoDelay)
	tcpConn.SetKeepAlive(conf.GettySessionParam.TcpKeepAlive)
	if conf.GettySessionParam.TcpKeepAlive {
		tcpConn.SetKeepAlivePeriod(conf.GettySessionParam.keepAlivePeriod)
	}
	tcpConn.SetReadBuffer(conf.GettySessionParam.TcpRBufSize)
	tcpConn.SetWriteBuffer(conf.GettySessionParam.TcpWBufSize)

	session.SetName(conf.GettySessionParam.SessionName)
	session.SetMaxMsgLen(conf.GettySessionParam.MaxMsgLen)
	session.SetPkgHandler(echoPkgHandler)				//设置pkg处理方法
	session.SetEventListener(echoMsgHandler)			//设置事件钩子
	session.SetReadTimeout(conf.GettySessionParam.tcpReadTimeout)
	session.SetWriteTimeout(conf.GettySessionParam.tcpWriteTimeout)
	session.SetCronPeriod((int)(conf.sessionTimeout.Nanoseconds() / 1e6))
	session.SetWaitTime(conf.GettySessionParam.waitTimeout)
	// session.SetTaskPool(taskPool)

	return nil
}

func initServer() {
	var (
		addr     string
		portList []string
		server   getty.Server
	)

	portList = conf.Ports
	if len(portList) == 0 {
		panic("portList is nil")
	}
	for _, port := range portList {
		addr = gxnet.HostAddress2(conf.Host, port)
		serverOpts := []getty.ServerOption{getty.WithLocalAddress(addr)}
		serverOpts = append(serverOpts, getty.WithServerTaskPool(taskPool))
		server = getty.NewTCPServer(serverOpts...)
		// run server
		server.RunEventLoop(newSession)		//核心入口
		log.Debug("server bind addr ok")
		serverList = append(serverList, server)
	}
}
```

1、`session.SetPkgHandler(echoPkgHandler)`

`echoPkgHandler`是[`EchoPackageHandler`](https://github.com/AlexStocks/getty/blob/master/examples/echo/tcp-echo/server/app/readwriter.go)，实现了`Read`/`Write`方法，从例子看，需要用户自行实现反序列化 `Read`（bytes -> struct，Unmarshal）以及序列化 `Write`（struct -> bytes，Marshal）这两个方法

```GO
func (h *EchoPackageHandler) Read(ss getty.Session, data []byte) (interface{}, int, error) {
	var (
		err error
		len int
		pkg EchoPackage		//用户需要自定义的协议
		buf *bytes.Buffer
	)

	buf = bytes.NewBuffer(data)
	len, err = pkg.Unmarshal(buf)
	if err != nil {
		if err == ErrNotEnoughStream {
			return nil, 0, nil
		}

		return nil, 0, err
	}

	return &pkg, len, nil
}

func (h *EchoPackageHandler) Write(ss getty.Session, pkg interface{}) ([]byte, error) {
	var (
		ok        bool
		err       error
		startTime time.Time
		echoPkg   *EchoPackage
		buf       *bytes.Buffer
	)

	startTime = time.Now()
	if echoPkg, ok = pkg.(*EchoPackage); !ok {
		//bad package
		return nil, errors.New("invalid echo package!")
	}

	buf, err = echoPkg.Marshal()
	if err != nil {
		return nil, err
	}

	log.Debug("WriteEchoPkgTimeMs = %s", time.Since(startTime).String())

	return buf.Bytes(), nil
}
```

2、`session.SetEventListener(echoMsgHandler)`

感觉这个是比较核心的设置，主要是设置一次会话Session的

```golang
// EventListener is used to process pkg that received from remote session
type EventListener interface {
	// OnOpen invoked when session opened
	// If the return error is not nil, @Session will be closed.
	OnOpen(Session) error

	// OnClose invoked when session closed.
	OnClose(Session)

	// OnError invoked when got error.
	OnError(Session, error)

	// OnCron invoked periodically, its period can be set by (Session)SetCronPeriod
	OnCron(Session)

	// OnMessage invoked when getty received a package. Pls attention that do not handle long time
	// logic processing in this func. You'd better set the package's maximum length.
	// If the message's length is greater than it, u should should return err in
	// Reader{Read} and getty will close this connection soon.
	//
	// If ur logic processing in this func will take a long time, u should start a goroutine
	// pool(like working thread pool in cpp) to handle the processing asynchronously. Or u
	// can do the logic processing in other asynchronous way.
	// !!!In short, ur OnMessage callback func should return asap.
	//
	// If this is a udp event listener, the second parameter type is UDPContext.
	OnMessage(Session, interface{})
}
```

现在看`echo-server`的实现，首先是`EchoMessageHandler`的定义：

```GO
type EchoMessageHandler struct {
	handlers map[uint32]PackageHandler		//定义自定义协议命令字的处理方法

	rwlock     sync.RWMutex
	sessionMap map[getty.Session]*clientEchoSession	
}

func newEchoMessageHandler() *EchoMessageHandler {
	handlers := make(map[uint32]PackageHandler)
	handlers[heartbeatCmd] = hbHandler		//处理方法1
	handlers[echoCmd] = msgHandler			//处理方法2

	return &EchoMessageHandler{sessionMap: make(map[getty.Session]*clientEchoSession), handlers: handlers}
}
```

再看各个方法的实现：
```go
func (h *EchoMessageHandler) OnOpen(session getty.Session) error {
	var err error

	h.rwlock.RLock()
	if conf.SessionNumber <= len(h.sessionMap) {
		err = errTooManySessions
	}
	h.rwlock.RUnlock()
	if err != nil {
		return err
	}

	log.Info("got session:%s", session.Stat())
	h.rwlock.Lock()
	h.sessionMap[session] = &clientEchoSession{session: session}
	h.rwlock.Unlock()
	return nil
}

func (h *EchoMessageHandler) OnError(session getty.Session, err error) {
	log.Info("session %s got error %v, will be closed.", session.Stat(), err)
	h.rwlock.Lock()
	delete(h.sessionMap, session)
	h.rwlock.Unlock()
}

func (h *EchoMessageHandler) OnClose(session getty.Session) {
	log.Info("session %s is closing......", session.Stat())
	h.rwlock.Lock()
	delete(h.sessionMap, session)
	h.rwlock.Unlock()
}

func (h *EchoMessageHandler) OnMessage(session getty.Session, pkg interface{}) {
	p, ok := pkg.(*EchoPackage)
	if !ok {
		//illegal package
		return
	}

	handler, ok := h.handlers[p.H.Command]
	if !ok {
		log.Error("illegal command %d", p.H.Command)
		return
	}
	err := handler.Handle(session, p)
	if err != nil {
		h.rwlock.Lock()
		if _, ok := h.sessionMap[session]; ok {
			h.sessionMap[session].reqNum++
		}
		h.rwlock.Unlock()
	}
}

func (h *EchoMessageHandler) OnCron(session getty.Session) {
	var (
		flag   bool
		active time.Time
	)
	h.rwlock.RLock()
	if _, ok := h.sessionMap[session]; ok {
		active = session.GetActive()
		if conf.sessionTimeout.Nanoseconds() < time.Since(active).Nanoseconds() {
			flag = true
			log.Warn("session %s timeout %s, reqNum %d",
				session.Stat(), time.Since(active).String(), h.sessionMap[session].reqNum)
		}
	}
	h.rwlock.RUnlock()
	if flag {
		h.rwlock.Lock()
		delete(h.sessionMap, session)
		h.rwlock.Unlock()
		session.Close()
	}
}
```

####	echo-client

echo-client 的实现与 server 对称，核心差异在于使用 `getty.NewTCPClient` 创建客户端，通过 `RunEventLoop` 触发连接和重连逻辑：

```golang
func initClient() {
	clientOpts := []getty.ClientOption{
		getty.WithServerAddress(gxnet.HostAddress(conf.ServerHost, conf.ServerPort)),
		getty.WithConnectionNumber(conf.ConnectionNum),
		getty.WithClientTaskPool(taskPool),
	}
	client = getty.NewTCPClient(clientOpts...)
	client.RunEventLoop(newSession)
}
```

Client 端的 `newSession` 回调与 Server 几乎一致，同样需要设置 `PkgHandler` 和 `EventListener`：

```golang
func newSession(session getty.Session) error {
	var (
		ok      bool
		tcpConn *net.TCPConn
	)

	if tcpConn, ok = session.Conn().(*net.TCPConn); !ok {
		panic("bad connection type")
	}

	tcpConn.SetNoDelay(conf.GettySessionParam.TcpNoDelay)
	tcpConn.SetKeepAlive(conf.GettySessionParam.TcpKeepAlive)
	tcpConn.SetReadBuffer(conf.GettySessionParam.TcpRBufSize)
	tcpConn.SetWriteBuffer(conf.GettySessionParam.TcpWBufSize)

	session.SetName(conf.GettySessionParam.SessionName)
	session.SetMaxMsgLen(conf.GettySessionParam.MaxMsgLen)
	session.SetPkgHandler(echoPkgHandler)
	session.SetEventListener(echoMsgHandler)
	session.SetReadTimeout(conf.GettySessionParam.tcpReadTimeout)
	session.SetWriteTimeout(conf.GettySessionParam.tcpWriteTimeout)
	session.SetCronPeriod((int)(conf.heartbeatPeriod.Nanoseconds() / 1e6))
	session.SetWaitTime(conf.GettySessionParam.waitTimeout)

	return nil
}
```

Client 端 `EchoMessageHandler` 的关键差异在于 `OnOpen` 和 `OnCron`：
- `OnOpen`：连接建立后，客户端主动发送第一个 echo 请求
- `OnCron`：定时发送心跳包保活

```golang
func (h *EchoMessageHandler) OnOpen(session getty.Session) error {
	h.rwlock.Lock()
	h.sessionMap[session] = &clientEchoSession{session: session}
	h.rwlock.Unlock()

	// 客户端连接成功后主动发送请求
	go func() {
		echoTimes := conf.EchoTimes
		for i := 0; i < echoTimes; i++ {
			pkg := buildEchoPackage(session)
			_, _, err := session.WritePkg(pkg, conf.GettySessionParam.waitTimeout)
			if err != nil {
				break
			}
		}
	}()
	return nil
}

func (h *EchoMessageHandler) OnCron(session getty.Session) {
	h.rwlock.RLock()
	_, ok := h.sessionMap[session]
	h.rwlock.RUnlock()
	if ok {
		// 发送心跳包
		pkg := buildHeartbeatPackage(session)
		session.WritePkg(pkg, conf.GettySessionParam.waitTimeout)
	}
}
```

Getty Client 的核心特性是**自动重连**机制：当连接断开后，`reConnect` 方法会在后台不断重试，直到成功或 Client 被关闭：

```golang
func (c *client) reConnect() {
	for {
		if c.IsClosed() {
			return
		}
		if c.sessionNum() >= c.number {
			break // 连接池已满
		}
		ss, err := c.connect()
		if err != nil {
			// 连接失败，等待 connectInterval 后重试
			time.Sleep(c.connectInterval)
			continue
		}
		if err = c.newSession(ss); err != nil {
			ss.Close()
			continue
		}
		ss.run()
		break
	}
}
```

####    用户态序列化示例：基于自定义 Header 协议实现 getty ReadWriter 接口

下面是一个完整的自定义 Header 协议实现示例，协议格式为 `[2字节 Magic][4字节 Sequence][2字节 Body 长度][Body]`，演示 `Reader.Read` 中五种返回值约定的处理：

```golang
package mycodec

import (
	"bytes"
	"encoding/binary"
	"errors"
	"fmt"

	getty "github.com/AlexStocks/getty/transport"
)

const (
	MagicNumber = 0xCAFE
	HeaderSize  = 2 + 4 + 2 // Magic(2) + Sequence(4) + BodyLen(2) = 8 bytes
	MaxBodySize = 1 << 16   // 64KB
)

var (
	ErrBadMagic    = errors.New("invalid magic number")
	ErrBodyTooLong = errors.New("body exceeds max size")
)

type MyHeader struct {
	Magic    uint16
	Sequence uint32
	BodyLen  uint16
}

type MyPackage struct {
	Header MyHeader
	Body   []byte
}

func (p *MyPackage) String() string {
	return fmt.Sprintf("MyPackage{seq=%d, bodyLen=%d}", p.Header.Sequence, p.Header.BodyLen)
}

// MyPkgHandler 实现 getty.ReadWriter 接口
type MyPkgHandler struct{}

// Read 从字节流中反序列化出 MyPackage
func (h *MyPkgHandler) Read(ss getty.Session, data []byte) (interface{}, int, error) {
	// case 2: header 都不够
	if len(data) < HeaderSize {
		return nil, 0, nil
	}

	// 解析 header
	var header MyHeader
	reader := bytes.NewReader(data[:HeaderSize])
	if err := binary.Read(reader, binary.BigEndian, &header); err != nil {
		// case 1: 解析错误
		return nil, 0, err
	}

	// 校验 Magic
	if header.Magic != MagicNumber {
		return nil, 0, ErrBadMagic
	}

	// 防止超大包
	if header.BodyLen > MaxBodySize {
		return nil, 0, ErrBodyTooLong
	}

	totalLen := HeaderSize + int(header.BodyLen)

	// case 3: header 够但 body 不够
	if len(data) < totalLen {
		return nil, totalLen, nil // 返回 pkgLen 提示框架还需要多少字节
	}

	// case 4: 完整解包
	body := make([]byte, header.BodyLen)
	copy(body, data[HeaderSize:totalLen])

	pkg := &MyPackage{
		Header: header,
		Body:   body,
	}
	return pkg, totalLen, nil
}

// Write 将 MyPackage 序列化为字节流
func (h *MyPkgHandler) Write(ss getty.Session, msg interface{}) ([]byte, error) {
	pkg, ok := msg.(*MyPackage)
	if !ok {
		return nil, errors.New("invalid package type")
	}

	pkg.Header.Magic = MagicNumber
	pkg.Header.BodyLen = uint16(len(pkg.Body))

	var buf bytes.Buffer
	buf.Grow(HeaderSize + len(pkg.Body))

	if err := binary.Write(&buf, binary.BigEndian, &pkg.Header); err != nil {
		return nil, err
	}
	buf.Write(pkg.Body)

	return buf.Bytes(), nil
}
```

关键点说明：
- `Read` 的 case 3 返回 `(nil, totalLen, nil)`：`totalLen` 告诉框架完整包有多长，便于 `handleTCPPackage` 预分配缓冲区
- Magic 校验在 header 解析后立即进行，尽早发现协议不匹配的连接
- `Write` 中强制覆写 `Magic` 和 `BodyLen`，确保序列化的正确性

##  0x06    getty：Client 核心实现补充

Getty 的 Client 实现在 [`transport/client.go`](https://github.com/AlexStocks/getty/blob/master/transport/client.go) 中，相比 Server 多了连接池管理和自动重连：

```golang
type client struct {
	endPointID   EndPointID
	endPointType EndPointType
	newSession   NewSessionCallback
	ssMap        map[Session]gxtime.Time // Session 池
	number       int                     // 最大连接数
	addr         string
	tPool        gxsync.GenericTaskPool
	connectInterval time.Duration
	done         chan struct{}
	wg           sync.WaitGroup
}
```

核心流程：
1. `RunEventLoop`：保存 `newSession` 回调，启动 `reConnect` 协程
2. `connect`：根据协议类型（TCP/UDP/WS/WSS）拨号建立连接
3. `reConnect`：在循环中不断尝试连接，直到连接池满或 Client 关闭
4. 当 Session 断开时，Getty 会自动触发 `reConnect`，实现断线重连

```mermaid
sequenceDiagram
    participant User as 用户代码
    participant Client as getty.Client
    participant Session as getty.Session
    participant Server as 远端Server

    User->>Client: RunEventLoop(newSession)
    Client->>Client: reConnect()
    Client->>Server: Dial TCP
    Server-->>Client: 连接建立
    Client->>Session: newTCPSession(conn)
    Client->>User: newSession(session) 回调
    User->>Session: SetPkgHandler / SetEventListener
    Session->>Session: run() → OnOpen → handlePackage
    Note over Session: 正常读写循环...
    Session--xSession: 连接断开
    Session->>User: OnError → OnClose
    Session->>Client: 触发 reConnect
    Client->>Server: 重新 Dial TCP
    Note over Client: 循环直到重连成功或Client关闭
```

##  0x07    xtcp vs getty 设计对比

| 维度 | xtcp | getty |
|------|------|-------|
| **定位** | 轻量级 TCP 框架 | Netty-like 异步网络 I/O 库，支持 TCP/UDP/WebSocket |
| **协议抽象** | `Protocol` 接口（`Pack`/`Unpack`） | `ReadWriter` 接口（`Read`/`Write`） |
| **事件模型** | `Handler` 接口（5 个回调） | `EventListener` 接口（5 个回调） |
| **连接管理** | `map[*Conn]bool`，Server 直接管理 | `Session` 抽象层，支持 SessionMap + 连接池 |
| **读循环** | `recvLoop`：Read → buffer → `Unpack` 循环 | `handleTCPPackage`：Read → pktBuf → `Reader.Read` 循环 |
| **写模式** | 支持 `AsyncWrite`（channel）和同步写两种模式 | 统一的 `WritePkg` 接口，内部通过 `Connection.Send` 写入 |
| **半包处理** | `Unpack` 返回 `(nil,0,nil)` 表示数据不够 | `Read` 返回 `(nil,0,nil)` 或 `(nil,pkgLen,nil)` 两种信号 |
| **任务池** | 无内置任务池，回调在读循环 goroutine 中同步执行 | 内置 `TaskPool` 集成，`OnMessage` 可异步分发到协程池 |
| **心跳** | 无内置心跳，需用户在业务层实现 | 内置 `heartbeat` 定时器，通过 `SetCronPeriod` 配置 |
| **重连** | 无内置重连 | Client 内置 `reConnect` 自动重连机制 |
| **优雅关闭** | 三种 `StopMode`，`StopGracefullyAndWait` 支持 drain + wait | `Close()` 关闭所有 Session，`wg.Wait()` 等待完成 |

总结：xtcp 适合需要极简 TCP 通信的场景，代码量小，易于理解和定制；getty 适合生产级的复杂网络服务，提供了完整的会话管理、任务池、心跳、重连等基础设施，是 dubbo-go 等 RPC 框架的底层依赖

##  0x08	参考
- [Go 语言网络库 getty 的那些事](https://developer.aliyun.com/article/791609)
- [example](https://github.com/xfxdev/xtcp/blob/master/_example/main.go)
- [getty 开发日志](https://alexstocks.github.io/html/getty.html)
- [Go 网络库 getty 的那些事](https://cloud.tencent.com/developer/article/1877651)
- [dubbo-go 的开发、设计与功能介绍](https://dubbogo.github.io/zh-cn/docs/md/arch/dubbo-go-design-implement-and-featrues.html)
- [基于 getty 的 seata-golang 通信模型详解](https://seata.io/zh-cn/blog/seata-golang-communication-mode.html)
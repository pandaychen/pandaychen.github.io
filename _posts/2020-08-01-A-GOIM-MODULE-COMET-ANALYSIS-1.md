---
layout:     post
title:      GoIM 源码分析（一）：Comet
subtitle:   分析 GoIM 对外服务模块 Comet
date:       2020-08-01
author:     pandaychen
catalog:    true
tags:
    - GOIM
---


##  0x00	前言
本篇文章，分析下 GoIM 的 Comet 模块。
1.	Comet 主方法
2.	Comet 主要数据结构
3.	Comet 管理服务（与 Job 模块通信）

Comet模块的位置：
![COMET](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/2022/goim/goim2-arch.png)

##	0x01	Comet 模块
Comet 模块为用户代理 Server（主要提供对外服务），用于客户端的连接，根据情况可部署多个 Comet-Server（扩展）。Comet 模块支持 Tcp, Http, WebSocket, TLS WebSocket 等多种服务。

##  0x02   主逻辑入口
Comet 的入口 [main.go](https://github.com/Terry-Mao/goim/blob/master/cmd/comet/main.go)，主要完成初始化及服务器的启动工作及注册：
这里提几点可借鉴的经验：
1.  使用随机数必须运行 `rand.Seed(time.Now().UTC().UnixNano())`，一般放在初始化时
2.  使用 `runtime.GOMAXPROCS(runtime.NumCPU())` 设置合适的 core 数是个好习惯，K8S 环境常用 `automaxprocess` 设置
3.  启动了 N 个监听端口（配置文件）
    -   对外端口有：`InitTCP`，`InitWebsocket`
    -   对内端口（管理）：`grpc.New(conf.Conf.RPCServer, srv)`
4.  服务的注册使用 `register` 完成，用于客户端服务发现
5.  Server 端优雅退出
6.  Comet 维护了一个 [白名单](https://github.com/Terry-Mao/goim/blob/master/internal/comet/whitelist.go) 机制

```golang
func main() {
    ...
	rand.Seed(time.Now().UTC().UnixNano())
	runtime.GOMAXPROCS(runtime.NumCPU())
	println(conf.Conf.Debug)
	log.Infof("goim-comet [version: %s env: %+v] start", ver, conf.Conf.Env)
	// register discovery
	dis := naming.New(conf.Conf.Discovery)
	resolver.Register(dis)
	// new comet server
	srv := comet.NewServer(conf.Conf)
	if err := comet.InitWhitelist(conf.Conf.Whitelist); err != nil {
		panic(err)
	}
	if err := comet.InitTCP(srv, conf.Conf.TCP.Bind, runtime.NumCPU()); err != nil {
		panic(err)
	}
	if err := comet.InitWebsocket(srv, conf.Conf.Websocket.Bind, runtime.NumCPU()); err != nil {
		panic(err)
	}
	if conf.Conf.Websocket.TLSOpen {
		if err := comet.InitWebsocketWithTLS(srv, conf.Conf.Websocket.TLSBind, conf.Conf.Websocket.CertFile, conf.Conf.Websocket.PrivateFile, runtime.NumCPU()); err != nil {
			panic(err)
		}
	}
	// new grpc server
	rpcSrv := grpc.New(conf.Conf.RPCServer, srv)
	cancel := register(dis, srv)
	// signal
	c := make(chan os.Signal, 1)
	signal.Notify(c, syscall.SIGHUP, syscall.SIGQUIT, syscall.SIGTERM, syscall.SIGINT)
	for {
		s := <-c
		log.Infof("goim-comet get a signal %s", s.String())
		switch s {
		case syscall.SIGQUIT, syscall.SIGTERM, syscall.SIGINT:
			if cancel != nil {
				cancel()
			}
			rpcSrv.GracefulStop()
			srv.Close()
			log.Infof("goim-comet [version: %s] exit", ver)
			log.Flush()
			return
		case syscall.SIGHUP:
		default:
			return
		}
	}
}
```

##  0x03	Comet 结构
[comet 结构定义](https://github.com/Terry-Mao/goim/tree/master/internal/comet)，Comet 对应的结构是项目中最复杂的，下面先简单列举下：

[`Server`](https://github.com/Terry-Mao/goim/blob/master/internal/comet/server.go#L54)：
```golang
// Server is comet server.
type Server struct {
	c         *conf.Config
	round     *Round    // accept round store
	buckets   []*Bucket // subkey bucket
	bucketIdx uint32

	serverID  string
	rpcClient logic.LogicClient
}
```

[`Round`](https://github.com/Terry-Mao/goim/blob/master/internal/comet/round.go#L21)：
```golang
// Round userd for connection round-robin get a reader/writer/timer for split big lock.
type Round struct {
	readers []bytes.Pool
	writers []bytes.Pool
	timers  []time.Timer
	options RoundOptions
}
```

[`Bucket`](https://github.com/Terry-Mao/goim/blob/master/internal/comet/bucket.go#L12)：
```golang
// Bucket is a channel holder.
type Bucket struct {
	c     *conf.Bucket
	cLock sync.RWMutex        // protect the channels for chs
	chs   map[string]*Channel // map sub key to a channel
	// room
	rooms       map[string]*Room // bucket room channels
	routines    []chan *pb.BroadcastRoomReq  // pb 为 import pb "github.com/Terry-Mao/goim/api/comet"
	routinesNum uint64

	ipCnts map[string]int32
}
```


##	0x04	Channel 结构

[`Channel`](https://github.com/Terry-Mao/goim/blob/master/internal/comet/channel.go) 代表一个客户端长连接，是 Comet 中最核心的数据结构之一。每个 TCP/WebSocket 连接对应一个 Channel：

```golang
// Channel 对应一个客户端连接，用于消息推送协程与写协程之间的通信
type Channel struct {
	Room     *Room                    // 所属房间（nil 表示不在任何房间）
	CliProto Ring                     // 环形缓冲区，复用 Proto 对象
	signal   chan *protocol.Proto     // 信号通道，通知写协程有数据待发送
	Writer   bufio.Writer             // 连接写缓冲（从 Round Pool 分配）
	Reader   bufio.Reader             // 连接读缓冲（从 Round Pool 分配）
	Next     *Channel                 // Room 双向链表 - 下一个节点
	Prev     *Channel                 // Room 双向链表 - 上一个节点

	Mid      int64                    // 用户 ID
	Key      string                   // 连接唯一标识
	IP       string                   // 客户端 IP
	watchOps map[int32]struct{}       // 订阅的操作码集合
	mutex    sync.RWMutex
}
```

Channel 的核心方法：

```golang
// NewChannel 创建 Channel，初始化 Ring 和 signal channel
func NewChannel(cli, svr int) *Channel {
	c := new(Channel)
	c.CliProto.Init(cli)                       // 初始化环形缓冲区
	c.signal = make(chan *protocol.Proto, svr)  // 服务端推送消息缓冲
	c.watchOps = make(map[int32]struct{})
	return c
}

// Watch 订阅操作码，只有订阅的 Op 才会被推送
func (c *Channel) Watch(accepts ...int32) {
	c.mutex.Lock()
	for _, op := range accepts {
		c.watchOps[op] = struct{}{}
	}
	c.mutex.Unlock()
}

// NeedPush 检查是否需要推送该操作码的消息
func (c *Channel) NeedPush(op int32) bool {
	c.mutex.RLock()
	_, ok := c.watchOps[op]
	c.mutex.RUnlock()
	return ok
}

// Push 服务端推送消息到 Channel（非阻塞，满则丢弃）
func (c *Channel) Push(p *protocol.Proto) (err error) {
	select {
	case c.signal <- p:
	default:
		err = errors.ErrSignalFullMsgDropped
	}
	return
}

// Ready 阻塞等待消息就绪（写协程调用）
func (c *Channel) Ready() *protocol.Proto {
	return <-c.signal
}

// Signal 通知写协程：Ring 中有新的客户端请求待处理
func (c *Channel) Signal() {
	c.signal <- protocol.ProtoReady
}

// Close 通知写协程退出
func (c *Channel) Close() {
	c.signal <- protocol.ProtoFinish
}
```

Channel 的 `signal` 通道是读协程和写协程之间的桥梁，传递三种类型的信号：
- `protocol.ProtoReady`：Ring 中有客户端请求的响应待发送
- `protocol.ProtoFinish`：连接关闭，写协程应退出
- 其他 `*protocol.Proto`：服务端主动推送的消息（来自 Job 模块）

##	0x05	Room 结构

[`Room`](https://github.com/Terry-Mao/goim/blob/master/internal/comet/room.go) 代表一个房间，使用**双向链表**管理房间内的所有 Channel：

```golang
type Room struct {
	ID        string
	rLock     sync.RWMutex
	next      *Channel     // 链表头指针
	drop      bool         // 标记房间是否为空（可回收）
	Online    int32        // 本 Comet 节点的房间在线数
	AllOnline int32        // 全局房间在线数（由 Logic 汇总后下发）
}

// Put 将 Channel 插入房间链表（头插法）
func (r *Room) Put(ch *Channel) (err error) {
	r.rLock.Lock()
	if !r.drop {
		if r.next != nil {
			r.next.Prev = ch
		}
		ch.Next = r.next
		ch.Prev = nil
		r.next = ch
		r.Online++
	} else {
		err = errors.ErrRoomDroped
	}
	r.rLock.Unlock()
	return
}

// Del 从房间链表中删除 Channel
func (r *Room) Del(ch *Channel) bool {
	r.rLock.Lock()
	if ch.Next != nil {
		ch.Next.Prev = ch.Prev
	}
	if ch.Prev != nil {
		ch.Prev.Next = ch.Next
	} else {
		r.next = ch.Next
	}
	ch.Next = nil
	ch.Prev = nil
	r.Online--
	r.drop = r.Online == 0
	r.rLock.Unlock()
	return r.drop
}

// Push 遍历房间链表，向每个 Channel 推送消息
func (r *Room) Push(p *protocol.Proto) {
	r.rLock.RLock()
	for ch := r.next; ch != nil; ch = ch.Next {
		_ = ch.Push(p)   // 非阻塞，满则丢弃
	}
	r.rLock.RUnlock()
}

// OnlineNum 返回房间在线人数（优先返回全局统计）
func (r *Room) OnlineNum() int32 {
	if r.AllOnline > 0 {
		return r.AllOnline
	}
	return r.Online
}
```

## 0x06	Round 对象池

[`Round`](https://github.com/Terry-Mao/goim/blob/master/internal/comet/round.go) 使用 **round-robin** 策略为连接分配共享的读写缓冲池和定时器，避免每个连接独占资源，同时通过分片减少锁争用：

```golang
type Round struct {
	readers []bytes.Pool   // 读缓冲对象池数组
	writers []bytes.Pool   // 写缓冲对象池数组
	timers  []time.Timer   // 定时器数组（最小堆实现）
	options RoundOptions
}

// Reader 按连接序号轮询获取读缓冲池
func (r *Round) Reader(rn int) *bytes.Pool {
	return &(r.readers[rn%r.options.Reader])
}

// Writer 按连接序号轮询获取写缓冲池
func (r *Round) Writer(rn int) *bytes.Pool {
	return &(r.writers[rn%r.options.Writer])
}

// Timer 按连接序号轮询获取定时器
func (r *Round) Timer(rn int) *time.Timer {
	return &(r.timers[rn%r.options.Timer])
}
```

设计思路：假如有 `1000` 个连接，Timer 池大小为 `32`，则每 `32` 个连接共享一个 Timer 实例（最小堆），而不是每个连接创建独立的 `time.AfterFunc`。读写缓冲池同理

## 0x07	TCP 服务完整流程

TCP 服务的启动和处理流程是 Comet 的核心，整体采用**一连接两协程**模型（读协程 + 写协程）：

```mermaid
graph TB
    subgraph tcpLifecycle [TCP 连接生命周期]
        InitTCP[InitTCP: 监听 TCP 端口]
        Accept[acceptTCP: N 个 accept 协程]
        Serve[serveTCP: 分配 Round 资源]
        ServeTCP[ServeTCP: 主读协程]
        Auth[authTCP: 认证握手]
        Dispatch[dispatchTCP: 写协程]
        ReadLoop[读循环: ReadTCP 解析帧]
        HandleHB[心跳处理: Timer.Set]
        HandleOp[业务处理: Operate]
        Signal[ch.Signal 通知写协程]
        WriteBack[写回响应/推送消息]
        Cleanup[清理: Bucket.Del/Timer.Del/Disconnect]
    end

    InitTCP --> Accept
    Accept -->|每个连接| Serve
    Serve --> ServeTCP
    ServeTCP --> Auth
    Auth -->|成功| Dispatch
    Auth -->|成功| ReadLoop
    ReadLoop -->|OpHeartbeat| HandleHB
    ReadLoop -->|其他 Op| HandleOp
    HandleHB --> Signal
    HandleOp --> Signal
    Signal --> WriteBack
    ReadLoop -->|err/EOF| Cleanup
```

####	InitTCP -> acceptTCP -> serveTCP

```golang
// InitTCP 为每个绑定地址启动 N 个 accept 协程（N = runtime.NumCPU()）
func InitTCP(server *Server, addrs []string, accept int) (err error) {
	for _, bind := range addrs {
		addr, _ := net.ResolveTCPAddr("tcp", bind)
		listener, _ := net.ListenTCP("tcp", addr)
		for i := 0; i < accept; i++ {
			go acceptTCP(server, listener)
		}
	}
	return
}

// acceptTCP 接受连接，设置 TCP 参数，启动 serveTCP
func acceptTCP(server *Server, lis *net.TCPListener) {
	var r int
	for {
		conn, _ := lis.AcceptTCP()
		conn.SetKeepAlive(server.c.TCP.KeepAlive)
		conn.SetReadBuffer(server.c.TCP.Rcvbuf)
		conn.SetWriteBuffer(server.c.TCP.Sndbuf)
		go serveTCP(server, conn, r)
		if r++; r == maxInt { r = 0 }  // r 用于 Round-robin 选池
	}
}

// serveTCP 从 Round 中按 r 取 Timer/Reader/Writer Pool
func serveTCP(s *Server, conn *net.TCPConn, r int) {
	tr := s.round.Timer(r)    // 定时器
	rp := s.round.Reader(r)   // 读缓冲池
	wp := s.round.Writer(r)   // 写缓冲池
	s.ServeTCP(conn, rp, wp, tr)
}
```

####	ServeTCP 主流程

`ServeTCP` 是每个 TCP 连接的主读协程，完整流程如下：

```golang
func (s *Server) ServeTCP(conn *net.TCPConn, rp, wp *bytes.Pool, tr *xtime.Timer) {
	// 1. 从池中分配读写 Buffer，创建 Channel
	rb := rp.Get()
	wb := wp.Get()
	ch := NewChannel(s.c.Protocol.CliProto, s.c.Protocol.SvrProto)
	ch.Reader.ResetBuffer(conn, rb.Bytes())
	ch.Writer.ResetBuffer(conn, wb.Bytes())

	// 2. 设置握手超时定时器（超时则关闭连接）
	trd := tr.Add(time.Duration(s.c.Protocol.HandshakeTimeout), func() {
		conn.Close()
	})

	// 3. 认证握手（读取 OpAuth 请求 -> 调用 Logic gRPC Connect）
	p, _ := ch.CliProto.Set()
	ch.Mid, ch.Key, rid, accepts, hb, err = s.authTCP(ctx, rr, wr, p)
	ch.Watch(accepts...)
	b := s.Bucket(ch.Key)
	b.Put(rid, ch)

	// 4. 启动写协程
	go s.dispatchTCP(conn, wr, wp, wb, ch)

	// 5. 读循环
	for {
		p, _ := ch.CliProto.Set()          // 从 Ring 获取空闲 Proto 槽位
		p.ReadTCP(rr)                       // 读取并解析二进制帧

		if p.Op == protocol.OpHeartbeat {
			tr.Set(trd, hb)                 // 重置超时定时器
			p.Op = protocol.OpHeartbeatReply
			p.Body = nil
			// 间隔较长时通知 Logic 续约
			if now.Sub(lastHb) > serverHeartbeat {
				s.Heartbeat(ctx, ch.Mid, ch.Key)
				lastHb = now
			}
		} else {
			s.Operate(ctx, p, ch, b)        // 业务处理（切换房间/订阅/上行消息）
		}

		ch.CliProto.SetAdv()                // Ring 写游标前进
		ch.Signal()                         // 通知写协程
	}

	// 6. 清理资源
	b.Del(ch)
	tr.Del(trd)
	rp.Put(rb)
	conn.Close()
	ch.Close()
	s.Disconnect(ctx, ch.Mid, ch.Key)
}
```

####	dispatchTCP 写协程

写协程负责将消息写回客户端，处理三种信号：

```golang
func (s *Server) dispatchTCP(conn *net.TCPConn, wr *bufio.Writer, wp *bytes.Pool, wb *bytes.Buffer, ch *Channel) {
	for {
		var p = ch.Ready()  // 阻塞等待信号

		switch p {
		case protocol.ProtoFinish:
			// 连接关闭信号，退出写协程
			goto failed

		case protocol.ProtoReady:
			// Ring 中有客户端请求的响应
			for {
				p, err := ch.CliProto.Get()
				if err != nil { break }
				if p.Op == protocol.OpHeartbeatReply {
					// 心跳回复携带房间在线人数
					p.WriteTCPHeart(wr, ch.Room.OnlineNum())
				} else {
					p.WriteTCP(wr)
				}
				p.Body = nil  // 释放 Body 引用防止内存泄漏
				ch.CliProto.GetAdv()
			}

		default:
			// 服务端主动推送的消息（来自 Job -> Comet gRPC）
			p.WriteTCP(wr)
		}

		wr.Flush()  // 批量刷写，减少系统调用
	}
}
```

## 0x08	WebSocket 服务流程

WebSocket 与 TCP 流程高度一致，主要区别在于：

1. 连接建立时需要先完成 HTTP Upgrade 握手（`websocket.ReadRequest` + `websocket.Upgrade`）
2. 读写使用 `ReadWebsocket`/`WriteWebsocket` 方法（WebSocket 帧封装）
3. 请求路径固定为 `/sub`
4. 支持 TLS（`InitWebsocketWithTLS`）

```golang
func (s *Server) ServeWebsocket(conn net.Conn, rp, wp *bytes.Pool, tr *xtime.Timer) {
	// WebSocket 特有：先读取 HTTP 请求，校验路径
	req, err := websocket.ReadRequest(rr)
	if err != nil || req.RequestURI != "/sub" {
		conn.Close(); return
	}
	// 完成 WebSocket Upgrade
	ws, err := websocket.Upgrade(conn, rr, wr, req)
	// 后续认证、读循环、写协程与 TCP 一致
	// 读用 p.ReadWebsocket(ws), 写用 p.WriteWebsocket(ws)
}
```

## 0x09	Comet gRPC Server（Job -> Comet 通信）

[`internal/comet/grpc/server.go`](https://github.com/Terry-Mao/goim/blob/master/internal/comet/grpc/server.go) 实现了 `pb.CometServer` 接口，供 Job 模块通过 gRPC 调用：

```golang
// PushMsg 按 key 推送消息给指定用户
func (s *server) PushMsg(ctx context.Context, req *pb.PushMsgReq) (*pb.PushMsgReply, error) {
	for _, key := range req.Keys {
		bucket := s.srv.Bucket(key)           // CityHash 选桶
		if channel := bucket.Channel(key); channel != nil {
			if !channel.NeedPush(req.ProtoOp) {  // 检查订阅
				continue
			}
			channel.Push(req.Proto)               // 非阻塞推送到 signal channel
		}
	}
	return &pb.PushMsgReply{}, nil
}

// Broadcast 全量广播（异步执行，支持限速）
func (s *server) Broadcast(ctx context.Context, req *pb.BroadcastReq) (*pb.BroadcastReply, error) {
	go func() {
		for _, bucket := range s.srv.Buckets() {
			bucket.Broadcast(req.GetProto(), req.ProtoOp)
			if req.Speed > 0 {
				t := bucket.ChannelCount() / int(req.Speed)
				time.Sleep(time.Duration(t) * time.Second)
			}
		}
	}()
	return &pb.BroadcastReply{}, nil
}

// BroadcastRoom 房间广播
func (s *server) BroadcastRoom(ctx context.Context, req *pb.BroadcastRoomReq) (*pb.BroadcastRoomReply, error) {
	for _, bucket := range s.srv.Buckets() {
		bucket.BroadcastRoom(req)  // 通过 routines channel 分发给 roomproc 协程
	}
	return &pb.BroadcastRoomReply{}, nil
}
```

广播消息在 Bucket 中的分发路径：

```mermaid
graph LR
    JobGRPC[Job gRPC 调用] --> BroadcastRoom[Bucket.BroadcastRoom]
    BroadcastRoom -->|atomic 轮询| R1[routines channel 0]
    BroadcastRoom -->|atomic 轮询| R2[routines channel 1]
    BroadcastRoom -->|atomic 轮询| RN[routines channel N]
    R1 --> RP1[roomproc goroutine]
    R2 --> RP2[roomproc goroutine]
    RN --> RPN[roomproc goroutine]
    RP1 --> Room1[Room.Push: 遍历 Channel 链表]
    RP2 --> Room1
    RPN --> Room1
    Room1 --> CH1[Channel.Push]
    Room1 --> CH2[Channel.Push]
    Room1 --> CHN[Channel.Push]
```

## 0x0A	Comet -> Logic gRPC 调用

[`operation.go`](https://github.com/Terry-Mao/goim/blob/master/internal/comet/operation.go) 封装了 Comet 调用 Logic 的所有 gRPC 方法：

```golang
// Connect 连接认证：Comet 将客户端 token 转发给 Logic 进行认证
func (s *Server) Connect(c context.Context, p *protocol.Proto, cookie string) (mid int64, key, rid string, accepts []int32, heartbeat time.Duration, err error) {
	reply, err := s.rpcClient.Connect(c, &logic.ConnectReq{
		Server: s.serverID,
		Cookie: cookie,
		Token:  p.Body,    // 客户端 OpAuth 消息的 Body
	})
	return reply.Mid, reply.Key, reply.RoomID, reply.Accepts, time.Duration(reply.Heartbeat), nil
}

// Disconnect 断开连接：通知 Logic 清理路由映射
func (s *Server) Disconnect(c context.Context, mid int64, key string) (err error) {
	_, err = s.rpcClient.Disconnect(context.Background(), &logic.DisconnectReq{
		Server: s.serverID, Mid: mid, Key: key,
	})
	return
}

// Heartbeat 心跳续约：间隔较长时通知 Logic 刷新 Redis TTL
func (s *Server) Heartbeat(ctx context.Context, mid int64, key string) (err error) {
	_, err = s.rpcClient.Heartbeat(ctx, &logic.HeartbeatReq{
		Server: s.serverID, Mid: mid, Key: key,
	})
	return
}

// RenewOnline 定时上报房间在线数（onlineproc 协程每 10s 调用一次）
func (s *Server) RenewOnline(ctx context.Context, serverID string, roomCount map[string]int32) (allRoom map[string]int32, err error) {
	reply, err := s.rpcClient.RenewOnline(ctx, &logic.OnlineReq{
		Server: s.serverID, RoomCount: roomCount,
	}, grpc.UseCompressor(gzip.Name))  // 使用 gzip 压缩（房间数据可能较大）
	return reply.AllRoomCount, nil
}

// Operate 处理客户端业务请求
func (s *Server) Operate(ctx context.Context, p *protocol.Proto, ch *Channel, b *Bucket) error {
	switch p.Op {
	case protocol.OpChangeRoom:
		b.ChangeRoom(string(p.Body), ch)  // 切换房间
		p.Op = protocol.OpChangeRoomReply
	case protocol.OpSub:
		ops, _ := strings.SplitInt32s(string(p.Body), ",")
		ch.Watch(ops...)                  // 动态订阅操作码
		p.Op = protocol.OpSubReply
	case protocol.OpUnsub:
		ops, _ := strings.SplitInt32s(string(p.Body), ",")
		ch.UnWatch(ops...)                // 取消订阅
		p.Op = protocol.OpUnsubReply
	default:
		s.Receive(ctx, ch.Mid, p)         // 上行消息转发给 Logic
		p.Body = nil
	}
	return nil
}
```

#### Comet 模块通信总结

```mermaid
graph LR
    subgraph cometInternal [Comet 内部]
        TCPServer[TCP Server]
        WSServer[WebSocket Server]
        GRPCServer[gRPC Server]
        Buckets[Buckets 分片]
        Rooms[Rooms 房间]
        Channels[Channels 连接]
    end

    Client[客户端] -->|TCP/WS 长连接| TCPServer
    Client -->|TCP/WS 长连接| WSServer
    TCPServer -->|Connect/Disconnect/Heartbeat| LogicGRPC[Logic gRPC]
    WSServer -->|Connect/Disconnect/Heartbeat| LogicGRPC
    Job[Job 模块] -->|PushMsg/Broadcast/BroadcastRoom| GRPCServer
    GRPCServer --> Buckets
    Buckets --> Rooms
    Rooms --> Channels
    Channels -->|signal channel| TCPServer
    Channels -->|signal channel| WSServer
```

##  参考
-	[消息推送架构-Based-GOIM](https://yeqown.github.io/2020/04/02/%E6%B6%88%E6%81%AF%E6%8E%A8%E9%80%81%E6%9E%B6%E6%9E%84-based-GOIM/)
-	[goim 架构与定制](https://tsingson.github.io/tech/goim-go-01/)
-	[goim 及分布式工程解构](https://github.com/talkgo/night/issues/363)
-	[goim via nats](https://github.com/tsingson/ex-goim/releases)
-	[goim源码剖析](https://laohanlinux.github.io/2016/12/22/goim%E6%BA%90%E7%A0%81%E5%89%96%E6%9E%90/)
-	[goim v2.0](https://github.com/Terry-Mao/goim/blob/master/README_cn.md)
-	[分享 直播 -- 弹幕系统简介](https://ruby-china.org/topics/39574)
-	[对于router服务存在的疑问](https://github.com/Terry-Mao/goim/issues/33)
-	[高并发实时弹幕系统的实战之路](https://zhuanlan.zhihu.com/p/22016939)
-	[goim 中的 data flow 数据流转及优化思考](https://tsingson.github.io/tech/goim-go-04/)
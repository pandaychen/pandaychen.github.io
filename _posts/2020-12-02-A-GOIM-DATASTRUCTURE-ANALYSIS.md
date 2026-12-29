---
layout:     post
title:      GoIM 源码分析（四）：数据结构与优化机制
subtitle:   深入分析 GoIM 的核心数据结构与性能优化
date:       2020-08-01
author:     pandaychen
catalog:    true
tags:
    - GOIM
---

##  0x00    前言

本篇文章分析 GoIM 中的核心数据结构设计与性能优化机制。goim 作为支撑百万级长连接的 IM 系统，在数据结构层面做了大量精细化设计：

1. Ring Buffer：环形缓冲区复用 Proto 对象
2. Timer：最小堆定时器管理连接超时
3. bytes.Pool：内存池复用读写缓冲
4. bytes.Writer：动态增长的写缓冲
5. Room 双向链表
6. Bucket 分片设计
7. 通信协议详解
8. 优化机制全面总结

##  0x01    数据结构：Ring

####    Ring的使用场景
[Ring](https://github.com/Terry-Mao/goim/blob/master/internal/comet/ring.go#L11)本质上是一个环形缓冲区，其中保存的是空闲的`protocol.Proto`对象，主要用于长连接下TCP数据的拆包封包（每个连接都会初始化自己的`Ring`结构）

为什么要设计如此的结构呢？这里有个[issue](https://github.com/Terry-Mao/goim/issues/109)，思考下，长连接的场景，连接上不断有报文收发，使用一个可复用协议包体的数据结构是一个不错的优化手段（避免频繁内存申请释放，此外还可以控制总大小）

如下面的结构，一个`Channel`代表一个TCP连接：
```golang
// Channel used by message pusher send msg to write goroutine.
type Channel struct {
        Room     *Room
        CliProto Ring
        signal   chan *protocol.Proto   //
        Writer   bufio.Writer
        Reader   bufio.Reader
        Next     *Channel
        Prev     *Channel
        mutex    sync.RWMutex
        //...
}
```

####    Ring的结构

```golang
// Ring ring proto buffer.
type Ring struct {
	// read
	rp   uint64 // read位置
	num  uint64 // 总长度
	mask uint64 // 掩码：用于%num的效果
	// TODO split cacheline, many cpu cache line size is 64
	// pad [40]byte
	// write
	wp   uint64  // write位置
	data []protocol.Proto   // 对象数组
}
```

`Ring`的操作：<br>
```golang
//初始化对象数组长度为2的n次方
func (r *Ring) init(num uint64) {
	// 2^N
	if num&(num-1) != 0 {
		for num&(num-1) != 0 {
			num &= num - 1
		}
		num <<= 1
	}
	r.data = make([]protocol.Proto, num)
	r.num = num
	r.mask = r.num - 1
}

// 读写入的对象内容
func (r *Ring) Get() (proto *protocol.Proto, err error) {
	if r.rp == r.wp {
		return nil, errors.ErrRingEmpty
	}
	proto = &r.data[r.rp&r.mask]
	return
}

// 读游标+1
func (r *Ring) GetAdv() {
	r.rp++
	if conf.Conf.Debug {
		log.Infof("ring rp: %d, idx: %d", r.rp, r.rp&r.mask)
	}
}

//  获取待写入对象
func (r *Ring) Set() (proto *protocol.Proto, err error) {
	if r.wp-r.rp >= r.num {
		return nil, errors.ErrRingFull
	}
	proto = &r.data[r.wp&r.mask]
	return
}

//写入游标+1
func (r *Ring) SetAdv() {
	r.wp++
	if conf.Conf.Debug {
		log.Infof("ring wp: %d, idx: %d", r.wp, r.wp&r.mask)
	}
}

// 重置
func (r *Ring) Reset() {
	r.rp = 0
	r.wp = 0
	// prevent pad compiler optimization
	// r.pad = [40]byte{}
}
```

####    Ring在项目中的应用

Ring 在 Comet 的 TCP/WebSocket 读写循环中使用，是读协程和写协程之间传递响应数据的桥梁：

```mermaid
graph LR
    subgraph ringUsage [Ring 在读写协程中的使用]
        ReadGoroutine[读协程 ServeTCP]
        Ring[Ring Buffer<br/>data: Proto数组]
        WriteGoroutine[写协程 dispatchTCP]
    end

    ReadGoroutine -->|1. Set: 获取空闲 Proto 槽位| Ring
    ReadGoroutine -->|2. ReadTCP: 解析帧到 Proto| Ring
    ReadGoroutine -->|3. SetAdv: 写游标前进| Ring
    ReadGoroutine -->|4. ch.Signal: 通知写协程| WriteGoroutine
    WriteGoroutine -->|5. Get: 读取已填充的 Proto| Ring
    WriteGoroutine -->|6. WriteTCP: 写回客户端| Ring
    WriteGoroutine -->|7. GetAdv: 读游标前进| Ring
```

具体在代码中的使用：

```golang
// 读协程（ServeTCP）中：
for {
    // Set() 获取 Ring 中下一个空闲的 Proto 槽位（返回指针，零拷贝）
    p, err := ch.CliProto.Set()
    if err != nil { break }

    // ReadTCP 直接将数据解析到这个 Proto 对象中
    p.ReadTCP(rr)

    // 处理心跳或业务逻辑...

    // 写游标前进，标记这个 Proto 已填充
    ch.CliProto.SetAdv()
    // 通知写协程有数据待发送
    ch.Signal()
}

// 写协程（dispatchTCP）中：
case protocol.ProtoReady:
    for {
        // Get() 读取 Ring 中已填充的 Proto
        p, err := ch.CliProto.Get()
        if err != nil { break }

        // 写回客户端
        p.WriteTCP(wr)
        p.Body = nil  // 释放引用

        // 读游标前进，回收 Proto 槽位
        ch.CliProto.GetAdv()
    }
```

设计优势：
- **零拷贝**：`Set()` 和 `Get()` 返回的是数组元素的指针，数据直接在原地读写，无需复制
- **对象复用**：Proto 数组预分配，整个连接生命周期内循环使用，避免频繁 GC
- **大小控制**：Ring 容量固定（2 的幂次方），满时返回错误，防止内存无限增长
- **位运算取模**：`r.rp & r.mask` 等价于 `r.rp % r.num`，但位运算更快

##  0x02    数据结构：Timer（最小堆定时器）

[`Timer`](https://github.com/Terry-Mao/goim/blob/master/pkg/time/timer.go) 实现了一个基于**最小堆**的定时器，用于管理连接超时（握手超时、心跳超时）。相比为每个连接使用 `time.AfterFunc`，最小堆方式共享一个 `time.Timer`，大幅减少系统定时器数量

####	TimerData 结构

```golang
type TimerData struct {
	Key    string       // 连接标识（用于日志）
	expire itime.Time   // 过期时间
	fn     func()       // 超时回调函数（通常是关闭连接）
	index  int          // 在堆中的位置
	next   *TimerData   // 空闲链表指针
}
```

####	Timer 结构

```golang
type Timer struct {
	lock   sync.Mutex
	free   *TimerData       // 空闲 TimerData 链表（对象池）
	timers []*TimerData     // 最小堆数组
	signal *itime.Timer     // 唯一的系统定时器
	num    int
}
```

####	核心操作

```golang
// Add 添加定时事件，O(log n)
func (t *Timer) Add(expire itime.Duration, fn func()) (td *TimerData) {
	t.lock.Lock()
	td = t.get()                     // 从空闲链表获取 TimerData
	td.expire = itime.Now().Add(expire)
	td.fn = fn
	t.add(td)                        // 插入最小堆
	t.lock.Unlock()
	return
}

func (t *Timer) add(td *TimerData) {
	td.index = len(t.timers)
	t.timers = append(t.timers, td)
	t.up(td.index)                   // 上浮维护堆性质
	if td.index == 0 {
		d := td.Delay()
		t.signal.Reset(d)            // 堆顶变更，重置系统定时器
	}
}

// Del 删除定时事件，O(log n)
func (t *Timer) Del(td *TimerData) {
	t.lock.Lock()
	t.del(td)
	t.put(td)                        // 归还到空闲链表
	t.lock.Unlock()
}

// Set 更新过期时间（先删再加）
func (t *Timer) Set(td *TimerData, expire itime.Duration) {
	t.lock.Lock()
	t.del(td)
	td.expire = itime.Now().Add(expire)
	t.add(td)
	t.lock.Unlock()
}
```

####	驱动机制

Timer 启动时开启一个协程，循环等待系统定时器触发，然后检查并执行所有已过期的事件：

```golang
func (t *Timer) start() {
	for {
		t.expire()
		<-t.signal.C  // 等待系统定时器触发
	}
}

func (t *Timer) expire() {
	t.lock.Lock()
	for {
		if len(t.timers) == 0 {
			t.signal.Reset(infiniteDuration)
			break
		}
		td := t.timers[0]          // 堆顶（最近过期）
		if d := td.Delay(); d > 0 {
			t.signal.Reset(d)       // 未过期，设置下次唤醒时间
			break
		}
		fn := td.fn
		t.del(td)
		t.lock.Unlock()
		if fn != nil { fn() }       // 执行超时回调（如关闭连接）
		t.lock.Lock()
	}
	t.lock.Unlock()
}
```

####	堆操作

```golang
// up 上浮：新元素插入后向上调整
func (t *Timer) up(j int) {
	for {
		i := (j - 1) / 2   // 父节点
		if i >= j || !t.less(j, i) { break }
		t.swap(i, j)
		j = i
	}
}

// down 下沉：删除或替换元素后向下调整
func (t *Timer) down(i, n int) {
	for {
		j1 := 2*i + 1      // 左子节点
		if j1 >= n || j1 < 0 { break }
		j := j1
		if j2 := j1 + 1; j2 < n && !t.less(j1, j2) {
			j = j2          // 选较小的子节点
		}
		if !t.less(j, i) { break }
		t.swap(i, j)
		i = j
	}
}

func (t *Timer) less(i, j int) bool {
	return t.timers[i].expire.Before(t.timers[j].expire)
}

func (t *Timer) swap(i, j int) {
	t.timers[i], t.timers[j] = t.timers[j], t.timers[i]
	t.timers[i].index = i   // 更新堆索引
	t.timers[j].index = j
}
```

####	Timer 在项目中的应用

Timer 通过 Round 分片后分配给连接使用：

```golang
// ServeTCP 中的使用
trd := tr.Add(time.Duration(s.c.Protocol.HandshakeTimeout), func() {
    conn.Close()  // 握手超时回调：关闭连接
})

// 认证成功后，切换为心跳超时
trd.Key = ch.Key
tr.Set(trd, hb)

// 收到心跳后重置超时
if p.Op == protocol.OpHeartbeat {
    tr.Set(trd, hb)
}

// 连接关闭时删除定时器
tr.Del(trd)
```

对象池设计：Timer 内部维护 `free` 链表作为 TimerData 对象池，`get()` 从链表头获取，`put()` 归还到链表头，配合 `grow()` 批量分配，避免频繁 `new`

##  0x03    数据结构：bytes.Pool（内存池）

[`bytes.Pool`](https://github.com/Terry-Mao/goim/blob/master/pkg/bytes/buffer.go) 是 goim 自定义的内存池，用于复用 TCP/WebSocket 连接的读写缓冲区：

```golang
type Buffer struct {
	buf  []byte
	next *Buffer    // 空闲链表指针
}

type Pool struct {
	lock sync.Mutex
	free *Buffer    // 空闲 Buffer 链表头
	max  int        // 总内存大小 = num * size
	num  int        // Buffer 数量
	size int        // 单个 Buffer 大小
}
```

####	grow：批量分配

```golang
func (p *Pool) grow() {
	var (
		i   int
		b   *Buffer
		bs  []Buffer
		buf []byte
	)
	buf = make([]byte, p.max)     // 一次性分配大块内存
	bs = make([]Buffer, p.num)    // 一次性分配所有 Buffer 结构
	p.free = &bs[0]
	b = p.free
	for i = 1; i < p.num; i++ {
		b.buf = buf[(i-1)*p.size : i*p.size]  // 切片引用大块内存的不同区间
		b.next = &bs[i]
		b = b.next
	}
	b.buf = buf[(i-1)*p.size : i*p.size]
	b.next = nil
}
```

这里有一个精妙的设计：所有 Buffer 的 `buf` 字段共享同一块大内存的不同切片，减少了内存碎片和 GC 压力

####	Get / Put

```golang
// Get 从池中获取一个 Buffer
func (p *Pool) Get() (b *Buffer) {
	p.lock.Lock()
	if b = p.free; b == nil {
		p.grow()         // 池空，批量扩容
		b = p.free
	}
	p.free = b.next
	p.lock.Unlock()
	return
}

// Put 归还 Buffer 到池中
func (p *Pool) Put(b *Buffer) {
	p.lock.Lock()
	b.next = p.free
	p.free = b
	p.lock.Unlock()
}
```

####	在项目中的应用

bytes.Pool 通过 Round 分片后用于分配连接的读写缓冲：

```golang
// serveTCP 中
rb := rp.Get()   // 从读缓冲池获取
wb := wp.Get()   // 从写缓冲池获取
ch.Reader.ResetBuffer(conn, rb.Bytes())  // 绑定到 Channel Reader
ch.Writer.ResetBuffer(conn, wb.Bytes())  // 绑定到 Channel Writer

// 连接关闭后归还
rp.Put(rb)
wp.Put(wb)
```

##  0x04    数据结构：bytes.Writer

[`bytes.Writer`](https://github.com/Terry-Mao/goim/blob/master/pkg/bytes/writer.go) 是 Job 模块中使用的动态增长写缓冲，用于 Room 消息批量聚合时拼接多条序列化帧：

```golang
type Writer struct {
	n   int      // 已写入字节数
	buf []byte   // 底层 buffer
}

func NewWriterSize(n int) *Writer {
	return &Writer{buf: make([]byte, n)}
}

// Peek 预留 n 字节空间并返回切片引用（零拷贝写入）
func (w *Writer) Peek(n int) []byte {
	w.grow(n)
	buf := w.buf[w.n : w.n+n]
	w.n += n
	return buf
}

// Write 追加写入
func (w *Writer) Write(p []byte) {
	w.grow(len(p))
	w.n += copy(w.buf[w.n:], p)
}

// grow 容量不足时 2 倍扩容
func (w *Writer) grow(n int) {
	if w.n+n < len(w.buf) { return }
	buf := make([]byte, 2*len(w.buf)+n)
	copy(buf, w.buf[:w.n])
	w.buf = buf
}

// Buffer 返回已写入的数据
func (w *Writer) Buffer() []byte {
	return w.buf[:w.n]
}
```

`Peek` 方法是关键优化：`Proto.WriteTo()` 调用 `b.Peek(_rawHeaderSize)` 直接获取 header 区域的引用，然后原地写入二进制头，避免了中间缓冲区的拷贝

##  0x05    数据结构：Room 双向链表

Room 使用**侵入式双向链表**管理 Channel（利用 Channel 自身的 Next/Prev 指针），避免了额外的链表节点分配：

```golang
type Room struct {
	ID        string
	rLock     sync.RWMutex
	next      *Channel      // 链表头
	drop      bool
	Online    int32
	AllOnline int32
}
```

```mermaid
graph LR
    Room[Room.next] --> CH1[Channel A]
    CH1 -->|Next| CH2[Channel B]
    CH2 -->|Next| CH3[Channel C]
    CH3 -->|Next| NIL[nil]
    CH3 -->|Prev| CH2
    CH2 -->|Prev| CH1
    CH1 -->|Prev| NIL2[nil]
```

####	Put 头插法

```golang
func (r *Room) Put(ch *Channel) (err error) {
	r.rLock.Lock()
	if !r.drop {
		if r.next != nil {
			r.next.Prev = ch    // 原头节点的 Prev 指向新节点
		}
		ch.Next = r.next        // 新节点的 Next 指向原头节点
		ch.Prev = nil           // 新节点成为头
		r.next = ch             // 更新链表头
		r.Online++
	} else {
		err = errors.ErrRoomDroped
	}
	r.rLock.Unlock()
	return
}
```

头插法的时间复杂度为 O(1)，且不需要遍历链表

####	Del 删除

```golang
func (r *Room) Del(ch *Channel) bool {
	r.rLock.Lock()
	if ch.Next != nil {
		ch.Next.Prev = ch.Prev  // 后继指向前驱
	}
	if ch.Prev != nil {
		ch.Prev.Next = ch.Next  // 前驱指向后继
	} else {
		r.next = ch.Next        // 删除的是头节点
	}
	ch.Next = nil
	ch.Prev = nil
	r.Online--
	r.drop = r.Online == 0      // 空房间标记为可回收
	r.rLock.Unlock()
	return r.drop
}
```

删除操作的时间复杂度也是 O(1)，因为已经持有待删除节点的指针

####	Push 遍历推送

```golang
func (r *Room) Push(p *protocol.Proto) {
	r.rLock.RLock()
	for ch := r.next; ch != nil; ch = ch.Next {
		_ = ch.Push(p)  // 非阻塞写入 signal channel
	}
	r.rLock.RUnlock()
}
```

遍历推送使用 RLock（读锁），允许多个推送并发执行，不会阻塞新连接的加入

##  0x06    Bucket 分片设计

[`Bucket`](https://github.com/Terry-Mao/goim/blob/master/internal/comet/bucket.go) 通过 CityHash 将所有 Channel 分散到多个桶中，减少单一大锁的争用：

```golang
type Bucket struct {
	c     *conf.Bucket
	cLock sync.RWMutex
	chs   map[string]*Channel       // key -> Channel
	rooms map[string]*Room           // roomID -> Room
	routines []chan *pb.BroadcastRoomReq  // 房间广播 worker channel
	routinesNum uint64
	ipCnts map[string]int32          // IP 连接计数
}
```

####	CityHash 选桶

```golang
// Server 通过 CityHash 选择 Bucket
func (s *Server) Bucket(subKey string) *Bucket {
	idx := cityhash.CityHash32([]byte(subKey), uint32(len(subKey))) % s.bucketIdx
	return s.buckets[idx]
}
```

假设配置 `Bucket.Size = 32`，则 32 个 Bucket 各持有独立的 `sync.RWMutex`，并发操作不同 Bucket 时完全无锁竞争

####	routines channel 分发

Bucket 预创建 `RoutineAmount` 个 `roomproc` 协程，房间广播通过 atomic 轮询分发到不同协程：

```golang
func NewBucket(c *conf.Bucket) (b *Bucket) {
	b.routines = make([]chan *pb.BroadcastRoomReq, c.RoutineAmount)
	for i := uint64(0); i < c.RoutineAmount; i++ {
		c := make(chan *pb.BroadcastRoomReq, c.RoutineSize)
		b.routines[i] = c
		go b.roomproc(c)
	}
	return
}

func (b *Bucket) BroadcastRoom(arg *pb.BroadcastRoomReq) {
	num := atomic.AddUint64(&b.routinesNum, 1) % b.c.RoutineAmount
	b.routines[num] <- arg
}

func (b *Bucket) roomproc(c chan *pb.BroadcastRoomReq) {
	for {
		arg := <-c
		if room := b.Room(arg.RoomID); room != nil {
			room.Push(arg.Proto)
		}
	}
}
```

####	IP 连接计数

Bucket 维护 `ipCnts` 用于统计每个 IP 的连接数，可在业务层做 IP 级别的连接限制：

```golang
func (b *Bucket) Put(rid string, ch *Channel) (err error) {
	b.cLock.Lock()
	if dch := b.chs[ch.Key]; dch != nil {
		dch.Close()  // 同 key 旧连接踢下线
	}
	b.chs[ch.Key] = ch
	b.ipCnts[ch.IP]++
	b.cLock.Unlock()
	// ...
}

func (b *Bucket) Del(dch *Channel) {
	b.cLock.Lock()
	if ch, ok := b.chs[dch.Key]; ok {
		if ch == dch {
			delete(b.chs, ch.Key)
		}
		if b.ipCnts[ch.IP] > 1 {
			b.ipCnts[ch.IP]--
		} else {
			delete(b.ipCnts, ch.IP)
		}
	}
	b.cLock.Unlock()
}
```

## 0x07	通信协议详解

goim 使用自定义的二进制帧协议，TCP 和 WebSocket 共用同一套帧格式：

```text
+-------------------------------------------------------------------+
| PacketLen (4 bytes, big-endian)                                   |
+-------------------------------------------------------------------+
| HeaderLen (2 bytes, big-endian) | Ver (2 bytes, big-endian)       |
+-------------------------------------------------------------------+
| Op (4 bytes, big-endian)        | Seq (4 bytes, big-endian)       |
+-------------------------------------------------------------------+
| Body (PacketLen - HeaderLen bytes, 可选)                          |
+-------------------------------------------------------------------+
```

| 字段 | 大小 | 偏移 | 说明 |
|------|------|------|------|
| PacketLen | 4 bytes | 0 | 整包长度（Header + Body） |
| HeaderLen | 2 bytes | 4 | 固定 16 字节 |
| Ver | 2 bytes | 6 | 协议版本 |
| Op | 4 bytes | 8 | 操作码 |
| Seq | 4 bytes | 12 | 序列号 |
| Body | 变长 | 16 | 消息体 |

最大包大小：`_maxPackSize = MaxBodySize(4096) + _rawHeaderSize(16) = 4112` 字节

####	协议编解码

```golang
// ReadTCP 从 TCP 连接读取一个 Proto
func (p *Proto) ReadTCP(rr *bufio.Reader) (err error) {
	buf, _ := rr.Pop(_rawHeaderSize)              // 读取 16 字节 header
	packLen := binary.BigEndian.Int32(buf[0:4])    // 解析 PacketLen
	headerLen := binary.BigEndian.Int16(buf[4:6])  // 解析 HeaderLen
	p.Ver = int32(binary.BigEndian.Int16(buf[6:8]))
	p.Op = binary.BigEndian.Int32(buf[8:12])
	p.Seq = binary.BigEndian.Int32(buf[12:16])
	if packLen > _maxPackSize { return ErrProtoPackLen }
	if bodyLen := int(packLen - int32(headerLen)); bodyLen > 0 {
		p.Body, err = rr.Pop(bodyLen)              // 读取 Body
	}
	return
}

// WriteTCP 写入一个 Proto 到 TCP 连接
func (p *Proto) WriteTCP(wr *bufio.Writer) (err error) {
	if p.Op == OpRaw {
		_, err = wr.WriteRaw(p.Body)               // OpRaw: 直接写入原始字节
		return
	}
	packLen := _rawHeaderSize + int32(len(p.Body))
	buf, _ := wr.Peek(_rawHeaderSize)              // 获取 header 区域引用
	binary.BigEndian.PutInt32(buf[0:], packLen)
	binary.BigEndian.PutInt16(buf[4:], int16(_rawHeaderSize))
	binary.BigEndian.PutInt16(buf[6:], int16(p.Ver))
	binary.BigEndian.PutInt32(buf[8:], p.Op)
	binary.BigEndian.PutInt32(buf[12:], p.Seq)
	if p.Body != nil {
		_, err = wr.Write(p.Body)
	}
	return
}
```

####	心跳回复的特殊处理

心跳回复在 Body 中携带 `4` 字节的房间在线人数：

```golang
func (p *Proto) WriteTCPHeart(wr *bufio.Writer, online int32) (err error) {
	packLen := _rawHeaderSize + _heartSize  // 16 + 4 = 20
	buf, _ := wr.Peek(packLen)
	// header
	binary.BigEndian.PutInt32(buf[0:], int32(packLen))
	binary.BigEndian.PutInt16(buf[4:], int16(_rawHeaderSize))
	binary.BigEndian.PutInt16(buf[6:], int16(p.Ver))
	binary.BigEndian.PutInt32(buf[8:], p.Op)
	binary.BigEndian.PutInt32(buf[12:], p.Seq)
	// body: 4 字节在线人数
	binary.BigEndian.PutInt32(buf[16:], online)
	return
}
```

####	WebSocket 协议适配

WebSocket 消息帧内部使用相同的二进制格式，区别在于 I/O 层：

```golang
// ReadWebsocket 从 WebSocket 帧中读取 Proto
func (p *Proto) ReadWebsocket(ws *websocket.Conn) (err error) {
	_, buf, err := ws.ReadMessage()  // 读取完整 WebSocket 消息
	// 从 buf 中解析 header 和 body（与 TCP 相同的字段布局）
}

// WriteWebsocket 写入 Proto 到 WebSocket 帧
func (p *Proto) WriteWebsocket(ws *websocket.Conn) (err error) {
	packLen := _rawHeaderSize + len(p.Body)
	ws.WriteHeader(websocket.BinaryMessage, packLen)  // 写 WS 帧头
	buf, _ := ws.Peek(_rawHeaderSize)                 // 获取写缓冲引用
	// 写入 header（与 TCP 相同）
	if p.Body != nil { ws.WriteBody(p.Body) }
}
```

## 0x08    优化机制总结

goim 中的性能优化机制可以分为以下几个层面：

####	1. 内存优化

| 优化 | 说明 | 位置 |
|------|------|------|
| Ring Buffer 复用 Proto | 每个连接预分配固定大小的 Proto 数组，循环复用，避免每次请求 new Proto | `internal/comet/ring.go` |
| bytes.Pool 内存池 | 读写缓冲通过对象池管理，`grow()` 批量分配大块内存后切片分配 | `pkg/bytes/buffer.go` |
| Timer 对象池 | TimerData 通过 free 链表管理，`get()/put()` 避免频繁 new | `pkg/time/timer.go` |
| Body 主动置 nil | 写协程发送完成后 `p.Body = nil`，断开对消息体的引用，加速 GC | `server_tcp.go` |

####	2. 并发优化

| 优化 | 说明 | 位置 |
|------|------|------|
| Round 分片 | Reader/Writer/Timer 池按连接序号 round-robin 分配，将锁争用分散到多个实例 | `internal/comet/round.go` |
| Bucket 分片 | CityHash 将 Channel 分散到多个 Bucket，每个 Bucket 独立锁 | `internal/comet/bucket.go` |
| 多 accept 协程 | `runtime.NumCPU()` 个 accept 协程并行接受连接 | `server_tcp.go` |
| Bucket routines | 房间广播通过多个 routines channel 分发到多个 roomproc 协程 | `internal/comet/bucket.go` |
| Job 多 worker | 每个 Comet 连接分配多个 pushChan/roomChan 工作协程 | `internal/job/comet.go` |

####	3. 协议优化

| 优化 | 说明 | 位置 |
|------|------|------|
| OpRaw 预序列化 | Job 端 `Proto.WriteTo()` 预编码为二进制帧，设 `Op=OpRaw`，Comet 直接写入连接 | `api/protocol/protocol.go` |
| Room 消息批量聚合 | Job 端 `pushproc` 将多条房间消息通过 `WriteTo` 拼接到同一 buffer 后一次 gRPC 发送 | `internal/job/room.go` |
| 位运算取模 | Ring 的 `rp & mask` 替代 `rp % num`，要求 num 为 2 的幂 | `internal/comet/ring.go` |
| Peek 零拷贝 | `bufio.Writer.Peek()` 和 `bytes.Writer.Peek()` 返回缓冲引用，直接原地写入 | `pkg/bufio/bufio.go` |

####	4. 网络优化

| 优化 | 说明 | 位置 |
|------|------|------|
| gRPC 大窗口 | `InitialWindowSize = 16MB`，减少流控等待 | `server.go`, `comet.go` |
| gRPC keepalive | 客户端/服务端均配置 keepalive 参数，维持长连接健康 | 各 gRPC 初始化代码 |
| TCP 参数调优 | `SetKeepAlive`, `SetReadBuffer`, `SetWriteBuffer` 优化连接性能 | `server_tcp.go` |
| 批量 Flush | 写协程处理完所有待发消息后一次性 `wr.Flush()`，合并系统调用 | `dispatchTCP` |

####	5. 架构优化

| 优化 | 说明 | 位置 |
|------|------|------|
| Kafka 异步解耦 | Logic 不直接推送到 Comet，通过 Kafka 异步缓冲，解耦推送流量高峰 | `internal/logic/dao/kafka.go` |
| Redis Pipeline | `AddMapping`/`DelMapping` 等使用 Pipeline 批量操作，减少网络 RTT | `internal/logic/dao/redis.go` |
| Channel signal 非阻塞 | `Push()` 使用 `select-default`，channel 满时丢弃消息，避免推送阻塞 | `internal/comet/channel.go` |
| Broadcast 限速 | 广播支持 Speed 参数，按 Bucket 的 Channel 数计算休眠时间，防止流量风暴 | `internal/comet/grpc/server.go` |
| 在线数据分片存储 | `AddServerOnline` 按 CityHash % 64 分片存入 Redis HASH，避免单 field 过大 | `internal/logic/dao/redis.go` |
| 双心跳机制 | 客户端应用层心跳（控制 Timer 超时）+ 间隔较长时触发 Logic 心跳（刷新 Redis TTL） | `server_tcp.go` |
| 同 key 踢旧连接 | `Bucket.Put` 检测到同 key 旧连接存在时自动关闭，保证单 key 单连接 | `internal/comet/bucket.go` |

```mermaid
graph TB
    subgraph memoryOpt [内存优化]
        Ring[Ring Buffer<br/>Proto 对象复用]
        Pool[bytes.Pool<br/>读写缓冲池]
        TimerPool[Timer 对象池<br/>TimerData 复用]
    end

    subgraph concurrencyOpt [并发优化]
        Round[Round 分片<br/>Pool/Timer round-robin]
        BucketShard[Bucket 分片<br/>CityHash 选桶]
        MultiAccept[多 accept 协程<br/>NumCPU 并行]
    end

    subgraph protocolOpt [协议优化]
        OpRaw[OpRaw 预序列化<br/>避免重复编码]
        BatchRoom[Room 批量聚合<br/>多消息合并发送]
        PeekZeroCopy[Peek 零拷贝<br/>原地写入 header]
    end

    subgraph networkOpt [网络优化]
        BigWindow[gRPC 大窗口 16MB]
        BatchFlush[批量 Flush<br/>合并系统调用]
        KafkaAsync[Kafka 异步解耦]
    end
```

##  0x09    参考
-   [goim源码剖析](https://laohanlinux.github.io/2016/12/22/goim%E6%BA%90%E7%A0%81%E5%89%96%E6%9E%90/)
-   [goim 架构与定制](https://tsingson.github.io/tech/goim-go-01/)
-   [goim 中的 data flow 数据流转及优化思考](https://tsingson.github.io/tech/goim-go-04/)
-   [高并发实时弹幕系统的实战之路](https://zhuanlan.zhihu.com/p/22016939)
-   [goim v2.0](https://github.com/Terry-Mao/goim/blob/master/README_cn.md)
-   [Ring Buffer 复用讨论](https://github.com/Terry-Mao/goim/issues/109)

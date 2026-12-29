---
layout:     post
title:      基于 Golang HTTP 传输文件的一些思考
subtitle:   文件传输核心机制与大文件传输最佳实践
date:       2024-01-15
author:     pandaychen
catalog:    true
tags:
    - Golang
---


##  0x00    前言

本文基于 Go 1.21 版本，深入分析 Golang 中 HTTP 文件传输的核心机制，包括 `io.Pipe`、`multipart/form-data`、`http.ServeContent`、Chunked Transfer Encoding 等机制，并给出大文件传输的最佳实践方案（含 gRPC streaming）

####    方法 1：bytes.Buffer 全量缓冲（不推荐用于大文件）

如下，将整个文件读到 `buf` 里，使用 `mime/multipart` 包处理。此方法会将整个文件内容加载到内存中，对于大文件会造成内存暴涨

```GO
buf := new(bytes.Buffer)
writer := multipart.NewWriter(buf)
//defer writer.Close()  //错误用法
part, err := writer.CreateFormFile("myFile", "foo.txt")
if err != nil {
    return err
}
file, err := os.Open(name)
if err != nil {
    return err
}
defer file.Close()
if _, err = io.Copy(part, file); err != nil {
    return err
}

// 必须在 http.Post 之前调用 Close，写入 multipart 终止边界
// 如果使用 defer writer.Close()，终止边界会在 http.Post 之后才写入 buf，
// 导致服务端收到的数据缺少终止边界 "\r\n--boundary--\r\n" 而解析失败
writer.Close()

http.Post(url, writer.FormDataContentType(), buf)
```

注意上面代码中 `writer.Close()` 的调用时机：`multipart.Writer.Close()` 方法负责写入终止边界（参考 Go 1.21 源码 `src/mime/multipart/writer.go`）：

```go
// Close finishes the multipart message and writes the trailing
// boundary end line to the output.
func (w *Writer) Close() error {
    if w.lastpart != nil {
        if err := w.lastpart.close(); err != nil {
            return err
        }
        w.lastpart = nil
    }
    _, err := fmt.Fprintf(w.w, "\r\n--%s--\r\n", w.boundary)
    return err
}
```

如果将 `writer.Close()` 放在 `defer` 中，那么 `http.Post` 发送请求时 `buf` 中尚未写入 `\r\n--boundary--\r\n` 终止边界，服务端的 multipart parser 会因为找不到结束标记而报错

####    方法 2：io.Pipe() 流式传输（推荐）
参考前文 [神奇的 Golang-IO 包](https://pandaychen.github.io/2020/01/01/MAGIC-GO-IO-PACKAGE/) 提到的 `io.Pipe` 方法，将文件传输强行限制在一个管道中：

```go
r, w := io.Pipe()
m := multipart.NewWriter(w)
go func() {
    defer w.Close()
    defer m.Close()
    part, err := m.CreateFormFile("myFile", "foo.txt")
    if err != nil {
        w.CloseWithError(err)   // 重要！将错误传播给读端，避免主 goroutine 死锁
        return
    }
    file, err := os.Open(name)
    if err != nil {
        w.CloseWithError(err)
        return
    }
    defer file.Close()
    if _, err = io.Copy(part, file); err != nil {
        w.CloseWithError(err)
        return
    }
}()
http.Post(url, m.FormDataContentType(), r)
```

在这个示例中，`io.Pipe` 充当了一个同步的内存管道，它在两个 goroutine 之间传输数据。当主 goroutine 从管道的读取端（`r`）读取数据时，新 goroutine 将从文件中读取数据并将数据写入管道的写入端（`w`），此方法的优点是文件数据的读取和上传是并发进行的，此外由于使用了内存管道，不需要将整个文件加载到内存中，从而减少了内存消耗

关键点：goroutine 中发生错误时必须调用 `w.CloseWithError(err)` 将错误传播给读端。如果只是简单 `return`，pipe 的写端不会被关闭，主 goroutine 中 `http.Post` 读取 `r` 时会**永久阻塞**（deadlock），因为 `io.Pipe` 的 `read` 方法会一直在 `select` 中等待 `wrCh` 的数据或 `done` 信号

如果抓包看，客户端的 HTTP 头部可能是这样，注意 `Transfer-Encoding: chunked`，表示**客户端**将使用分块传输编码（chunked transfer encoding）来发送请求体。因为使用 `io.Pipe` 作为 `http.Post` 的 body 时，Go 的 `net/http` Transport 无法预知 `Content-Length`（pipe 不支持 `Seek`），因此自动选择 chunked 编码来发送请求体

```TEXT
POST / HTTP/1.1
...
Transfer-Encoding: chunked
Accept-Encoding: gzip
Content-Type: multipart/form-data; boundary=....
User-Agent: Go-http-client/1.1
```

两种方式的内存使用对比：

```mermaid
flowchart LR
    subgraph method1 ["方法1: bytes.Buffer"]
        F1["os.File"] -->|"io.Copy 全量"| B1["bytes.Buffer<br/>内存=文件大小"]
        B1 -->|"http.Post"| N1["Network"]
    end
    subgraph method2 ["方法2: io.Pipe"]
        F2["os.File"] -->|"io.Copy 流式"| P2["io.Pipe<br/>内存=0, 无缓冲"]
        P2 -->|"chunked encoding"| N2["Network"]
    end
```

##  0x01    io.Pipe 源码分析（Go 1.21）

`io.Pipe` 是文件流式传输的核心组件，在 Go 1.21 中基于 **channel** 实现同步管道（早期版本使用 `sync.Cond`）

####    核心数据结构

```go
// src/io/pipe.go (Go 1.21)
type pipe struct {
    wrMu sync.Mutex    // 序列化 Write 操作，保证并发写安全
    wrCh chan []byte    // 无缓冲 channel：writer 发送数据切片
    rdCh chan int       // 无缓冲 channel：reader 返回消费的字节数

    once sync.Once     // 保护 done channel 只被关闭一次
    done chan struct{}  // 关闭信号，任意一端 Close 后关闭
    rerr onceError     // reader 端的关闭错误
    werr onceError     // writer 端的关闭错误
}
```

关键设计：`wrCh` 和 `rdCh` 都是**无缓冲 channel**，这意味着数据从 writer 直接传递到 reader，**没有任何中间缓冲**

####    write 方法

```go
func (p *pipe) write(b []byte) (n int, err error) {
    select {
    case <-p.done:
        return 0, p.writeCloseError()   // 管道已关闭，直接返回错误
    default:
        p.wrMu.Lock()                    // 序列化多个并发 writer
        defer p.wrMu.Unlock()
    }

    // 循环发送，直到 b 中所有字节都被 reader 消费
    for once := true; once || len(b) > 0; once = false {
        select {
        case p.wrCh <- b:        // 将 b（切片引用）发送给 reader
            nw := <-p.rdCh       // 阻塞等待 reader 返回实际消费的字节数
            b = b[nw:]           // 推进切片，处理 reader buffer 不够大的情况
            n += nw
        case <-p.done:           // 管道被关闭
            return n, p.writeCloseError()
        }
    }
    return n, nil
}
```

要点：
- `wrMu` 保证同一时刻只有一个 goroutine 在写
- 一次 `Write` 调用可能需要多次循环才能完成（当 reader 的 buffer 比 writer 的数据小时）
- 数据通过 channel 传递的是**切片引用**（零拷贝），真正的 `copy` 发生在 reader 端

####    read 方法

```go
func (p *pipe) read(b []byte) (n int, err error) {
    select {
    case <-p.done:
        return 0, p.readCloseError()    // 管道已关闭
    default:
    }

    select {
    case bw := <-p.wrCh:     // 从 writer 接收数据切片（阻塞直到有数据）
        nr := copy(b, bw)    // 将数据拷贝到 reader 的 buffer 中（真正的数据拷贝）
        p.rdCh <- nr          // 告知 writer 消费了多少字节
        return nr, nil
    case <-p.done:            // 管道被关闭
        return 0, p.readCloseError()
    }
}
```

####    read/write 握手过程

```mermaid
sequenceDiagram
    participant W as Writer goroutine
    participant wrCh as wrCh (unbuffered)
    participant rdCh as rdCh (unbuffered)
    participant R as Reader goroutine

    W->>W: wrMu.Lock()
    W->>wrCh: send []byte
    Note over W: blocked until reader receives
    wrCh->>R: receive []byte (bw)
    R->>R: nr = copy(b, bw)
    R->>rdCh: send nr
    Note over R: reader done
    rdCh->>W: receive nw
    W->>W: b = b[nw:], n += nw
    Note over W: if len(b) > 0, loop again
    W->>W: wrMu.Unlock()
```

####    Close 机制

```go
func (p *pipe) closeWrite(err error) error {
    if err == nil {
        err = EOF       // writer 正常关闭时，reader 收到 EOF
    }
    p.werr.Store(err)
    p.once.Do(func() { close(p.done) })    // 只关闭一次 done channel
    return nil
}
```

`close(p.done)` 会使所有阻塞在 `select { case <-p.done }` 的 goroutine 立即收到通知，这是 `CloseWithError` 能中断对端阻塞的关键

##  0x02    multipart/form-data 上传机制

####    协议格式

`multipart/form-data` 是 HTTP 文件上传的标准编码方式（RFC 2046），其 wire format 如下：

```TEXT
--boundary\r\n
Content-Disposition: form-data; name="myFile"; filename="foo.txt"\r\n
Content-Type: application/octet-stream\r\n
\r\n
<file bytes...>
\r\n--boundary--\r\n
```

####    multipart.Writer 核心源码

```go
// src/mime/multipart/writer.go (Go 1.21)

// NewWriter 创建一个 Writer，生成随机 boundary
func NewWriter(w io.Writer) *Writer {
    return &Writer{
        w:        w,
        boundary: randomBoundary(),   // 30 字节 crypto/rand -> hex 编码 = 60 字符
    }
}

// CreatePart 创建一个新的 multipart section
func (w *Writer) CreatePart(header textproto.MIMEHeader) (io.Writer, error) {
    if w.lastpart != nil {
        if err := w.lastpart.close(); err != nil {
            return nil, err
        }
    }
    // 将 boundary 和 headers 写入一个临时 buffer，然后一次性写出
    var b bytes.Buffer
    if w.lastpart != nil {
        fmt.Fprintf(&b, "\r\n--%s\r\n", w.boundary)
    } else {
        fmt.Fprintf(&b, "--%s\r\n", w.boundary)    // 第一个 part
    }

    // headers 按 key 排序输出（保证确定性）
    keys := make([]string, 0, len(header))
    for k := range header {
        keys = append(keys, k)
    }
    sort.Strings(keys)
    for _, k := range keys {
        for _, v := range header[k] {
            fmt.Fprintf(&b, "%s: %s\r\n", k, v)
        }
    }
    fmt.Fprintf(&b, "\r\n")
    _, err := io.Copy(w.w, &b)    // 将 header 写入底层 writer
    if err != nil {
        return nil, err
    }
    p := &part{mw: w}
    w.lastpart = p
    return p, nil       // 返回的 io.Writer 用于写入 body 数据
}

// CreateFormFile 是 CreatePart 的便捷封装
func (w *Writer) CreateFormFile(fieldname, filename string) (io.Writer, error) {
    h := make(textproto.MIMEHeader)
    h.Set("Content-Disposition",
        fmt.Sprintf(`form-data; name="%s"; filename="%s"`,
            escapeQuotes(fieldname), escapeQuotes(filename)))
    h.Set("Content-Type", "application/octet-stream")
    return w.CreatePart(h)
}
```

####    part.Write 的数据流向

```go
// part 的 Write 方法直接转发到底层 writer，无额外缓冲
func (p *part) Write(d []byte) (n int, err error) {
    if p.closed {
        return 0, errors.New("multipart: can't write to finished part")
    }
    n, err = p.mw.w.Write(d)    // 直接写入 Writer.w（即 io.Pipe 的写端或 bytes.Buffer）
    if err != nil {
        p.we = err
    }
    return
}
```

当 `multipart.Writer` 的底层 `w` 是 `io.Pipe` 的写端时，`part.Write(d)` -> `pipeWriter.Write(d)` -> `pipe.write(d)`，数据直接通过 channel 传递给 reader，**从文件到网络的整条路径上没有额外的全量缓冲**：

```mermaid
flowchart LR
    A["os.File.Read"] -->|"io.Copy 32KB buf"| B["part.Write"]
    B --> C["pipe.write"]
    C -->|"wrCh channel"| D["pipe.read"]
    D --> E["http.Transport"]
    E -->|"chunked encoding"| F["Network"]
```

##  0x03    服务端文件接收

####    ParseMultipartForm vs MultipartReader

Go 标准库提供两种服务端接收 multipart 文件的方式：

| 方法 | 内存模型 | 适用场景 |
|------|---------|---------|
| `r.ParseMultipartForm(maxMemory)` | 将不超过 `maxMemory` 的部分放内存，超出部分写临时文件 | 小文件、表单字段混合 |
| `r.MultipartReader()` | 返回 `*multipart.Reader`，逐 part 流式读取 | 大文件、需要精细控制 |

**注意**：`ParseMultipartForm` 与 `MultipartReader` 互斥，调用前者后再调用后者会返回错误

####    流式接收完整实现

```go
package main

import (
    "crypto/sha256"
    "fmt"
    "io"
    "log"
    "net/http"
    "os"
    "path/filepath"
)

const (
    uploadDir   = "./uploads"
    maxFileSize = 1 << 30 // 1GB
)

func uploadHandler(w http.ResponseWriter, r *http.Request) {
    if r.Method != http.MethodPost {
        http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
        return
    }

    // 限制请求体大小，防止 OOM 攻击
    r.Body = http.MaxBytesReader(w, r.Body, maxFileSize)

    // 使用 MultipartReader 流式读取，不会将整个文件加载到内存
    mr, err := r.MultipartReader()
    if err != nil {
        http.Error(w, "failed to get multipart reader: "+err.Error(), http.StatusBadRequest)
        return
    }

    for {
        part, err := mr.NextPart()
        if err == io.EOF {
            break
        }
        if err != nil {
            http.Error(w, "failed to read part: "+err.Error(), http.StatusBadRequest)
            return
        }

        if part.FormName() != "myFile" {
            part.Close()
            continue
        }

        filename := filepath.Base(part.FileName())
        if filename == "" || filename == "." || filename == "/" {
            http.Error(w, "invalid filename", http.StatusBadRequest)
            return
        }

        // 写入临时文件，完成后原子 rename
        tmpFile, err := os.CreateTemp(uploadDir, "upload-*.tmp")
        if err != nil {
            http.Error(w, "failed to create temp file", http.StatusInternalServerError)
            return
        }
        tmpPath := tmpFile.Name()

        hasher := sha256.New()
        // 同时写入文件和计算 hash
        multiWriter := io.MultiWriter(tmpFile, hasher)

        written, err := io.Copy(multiWriter, part)
        tmpFile.Close()
        part.Close()

        if err != nil {
            os.Remove(tmpPath)
            http.Error(w, "failed to save file: "+err.Error(), http.StatusInternalServerError)
            return
        }

        finalPath := filepath.Join(uploadDir, filename)
        if err := os.Rename(tmpPath, finalPath); err != nil {
            os.Remove(tmpPath)
            http.Error(w, "failed to finalize file", http.StatusInternalServerError)
            return
        }

        checksum := fmt.Sprintf("%x", hasher.Sum(nil))
        fmt.Fprintf(w, "uploaded: %s, size: %d, sha256: %s\n", filename, written, checksum)
    }
}

func main() {
    os.MkdirAll(uploadDir, 0755)
    http.HandleFunc("/upload", uploadHandler)
    log.Printf("server listening on :8080")
    log.Fatal(http.ListenAndServe(":8080", nil))
}
```

关键点：
-   `http.MaxBytesReader` 在请求体超过 `maxFileSize` 时返回错误，防止恶意大文件 OOM
-   `MultipartReader()` 返回的 `*multipart.Reader` 不会预加载文件内容，`io.Copy` 会以 `32KB` 的默认 buffer 逐块拷贝
-   先写入临时文件，再通过 `os.Rename` 原子替换，避免并发写入导致的文件损坏
-   使用 `io.MultiWriter` 同时写文件和计算 SHA256，只需一次遍历

##  0x04    http.ServeContent 与 Range 请求

`http.ServeContent` 是 Go 标准库中处理文件下载的核心函数，自动支持 Range 请求（断点续传）、条件请求（304）、Content-Type 探测等

####    ServeContent 签名

```go
// src/net/http/fs.go (Go 1.21)
func ServeContent(w ResponseWriter, req *Request, name string, modtime time.Time, content io.ReadSeeker) {
    sizeFunc := func() (int64, error) {
        size, err := content.Seek(0, io.SeekEnd)     // Seek 到末尾获取文件大小
        if err != nil {
            return 0, errSeeker
        }
        _, err = content.Seek(0, io.SeekStart)        // Seek 回起始位置
        if err != nil {
            return 0, errSeeker
        }
        return size, nil
    }
    serveContent(w, req, name, modtime, sizeFunc, content)
}
```

要求 `content` 实现 `io.ReadSeeker` 接口（`*os.File` 天然满足），通过 `Seek` 获取文件大小而非一次性读取

####    serveContent 核心逻辑

```go
func serveContent(w ResponseWriter, r *Request, name string, modtime time.Time,
    sizeFunc func() (int64, error), content io.ReadSeeker) {

    // 1. 设置 Last-Modified 头
    setLastModified(w, modtime)

    // 2. 检查条件请求头（可能直接返回 304 或 412）
    done, rangeReq := checkPreconditions(w, r, modtime)
    if done {
        return
    }

    // 3. Content-Type 探测：先扩展名 -> 再 sniff 前 512 字节 -> Seek 回起点
    // ...（省略）

    // 4. 获取文件大小
    size, err := sizeFunc()
    // ...

    // 5. 解析 Range 头
    sendSize := size
    var sendContent io.Reader = content
    ranges, err := parseRange(rangeReq, size)
    // ...

    // 6. 安全防护：总请求量超过文件大小时忽略 Range（防攻击）
    if sumRangesSize(ranges) > size {
        ranges = nil
    }

    switch {
    case len(ranges) == 1:
        // 单 Range：Seek 到起始位置，直接输出
        ra := ranges[0]
        content.Seek(ra.start, io.SeekStart)
        sendSize = ra.length
        code = StatusPartialContent
        w.Header().Set("Content-Range", ra.contentRange(size))

    case len(ranges) > 1:
        // 多 Range：使用 io.Pipe + multipart.NewWriter 输出多段
        sendSize = rangesMIMESize(ranges, ctype, size)
        code = StatusPartialContent

        pr, pw := io.Pipe()
        mw := multipart.NewWriter(pw)
        w.Header().Set("Content-Type", "multipart/byteranges; boundary="+mw.Boundary())
        sendContent = pr
        defer pr.Close()
        go func() {
            for _, ra := range ranges {
                part, err := mw.CreatePart(ra.mimeHeader(ctype, size))
                if err != nil {
                    pw.CloseWithError(err)
                    return
                }
                if _, err := content.Seek(ra.start, io.SeekStart); err != nil {
                    pw.CloseWithError(err)
                    return
                }
                if _, err := io.CopyN(part, content, ra.length); err != nil {
                    pw.CloseWithError(err)
                    return
                }
            }
            mw.Close()
            pw.Close()
        }()
    }

    w.Header().Set("Accept-Ranges", "bytes")
    if w.Header().Get("Content-Encoding") == "" {
        w.Header().Set("Content-Length", strconv.FormatInt(sendSize, 10))
    }
    w.WriteHeader(code)

    if r.Method != "HEAD" {
        io.CopyN(w, sendContent, sendSize)    // 实际发送数据
    }
}
```

####    Range 请求处理流程

```mermaid
flowchart TD
    A["客户端请求"] --> B{"有 Range 头?"}
    B -->|"无"| C["200 OK, 返回全量"]
    B -->|"有"| D["parseRange 解析"]
    D --> E{"ranges 有效?"}
    E -->|"无效/无重叠"| F["416 Range Not Satisfiable"]
    E -->|"有效"| G{"sumRangesSize > fileSize?"}
    G -->|"是（可能攻击）"| C
    G -->|"否"| H{"range 数量"}
    H -->|"1 个"| I["206 + Content-Range<br/>Seek + CopyN"]
    H -->|"多个"| J["206 + multipart/byteranges<br/>io.Pipe + multipart.Writer"]
```

####    条件请求检查顺序（RFC 7232 Section 6）

```mermaid
flowchart TD
    S["checkPreconditions"] --> A{"If-Match?"}
    A -->|"有"| A1{"ETag 匹配?"}
    A1 -->|"否"| P412["412 Precondition Failed"]
    A1 -->|"是"| B
    A -->|"无"| A2{"If-Unmodified-Since?"}
    A2 -->|"有且 modified"| P412
    A2 -->|"无/未修改"| B
    B{"If-None-Match?"} -->|"有"| B1{"ETag 匹配?"}
    B1 -->|"是 GET/HEAD"| P304["304 Not Modified"]
    B1 -->|"是 其他方法"| P412
    B1 -->|"否"| C
    B -->|"无"| C{"If-Modified-Since?"}
    C -->|"有且未修改"| P304
    C -->|"无/已修改"| D["继续处理 Range"]
```

##  0x05    Chunked Transfer Encoding

####    Chunked 编码格式

HTTP/1.1 的 Chunked Transfer Encoding 允许在不知道 `Content-Length` 的情况下传输数据：

```TEXT
<chunk-size-hex>\r\n
<chunk-data>\r\n
<chunk-size-hex>\r\n
<chunk-data>\r\n
0\r\n
\r\n
```

####    chunkedWriter 源码（Go 1.21）

```go
// src/net/http/internal/chunked.go

// 每次 Write 调用生成一个 chunk
func (cw *chunkedWriter) Write(data []byte) (n int, err error) {
    // 不发送空数据，否则会被解释为 chunked 编码的终止标记
    if len(data) == 0 {
        return 0, nil
    }

    // 写入 chunk 头：hex 格式的长度 + CRLF
    if _, err = fmt.Fprintf(cw.Wire, "%x\r\n", len(data)); err != nil {
        return 0, err
    }
    // 写入 chunk 数据
    if n, err = cw.Wire.Write(data); err != nil {
        return
    }
    if n != len(data) {
        err = io.ErrShortWrite
        return
    }
    // 写入 chunk 尾部 CRLF
    if _, err = io.WriteString(cw.Wire, "\r\n"); err != nil {
        return
    }
    // FlushAfterChunkWriter：Transport 使用此机制在每个 chunk 后 flush
    // 确保慢速生成的 body 能及时发送（参见 Issue 6574）
    if bw, ok := cw.Wire.(*FlushAfterChunkWriter); ok {
        err = bw.Flush()
    }
    return
}

// Close 写入终止 chunk "0\r\n"
func (cw *chunkedWriter) Close() error {
    _, err := io.WriteString(cw.Wire, "0\r\n")
    return err
}
```

####    Go 自动选择 Chunked 编码的条件

**客户端（Transport）**：当 `Request.Body` 不为 `nil` 且 `ContentLength` 为 `0` 或 `-1`（未设置）时，Transport 自动使用 chunked 编码。`io.Pipe` 的 reader 不实现 `io.Seeker`，因此无法预知长度，触发 chunked

**服务端（Handler）**：当 handler 写入 `ResponseWriter` 时未设置 `Content-Length` 头，`net/http` 框架自动使用 chunked 编码（HTTP/1.1）。注意不要在 handler 中手动使用 `NewChunkedWriter`，否则会导致双重 chunked

##  0x06    大文件传输最佳实践

####    方案对比

| 方案 | 内存占用 | 吞吐量 | 断点续传 | 复杂度 | 适用场景 |
|------|---------|--------|---------|--------|---------|
| bytes.Buffer 全量 | O(filesize) | 低 | 不支持 | 低 | 小文件 (<10MB) |
| io.Pipe 流式 | O(bufsize) | 中高 | 需自实现 | 中 | 中大文件上传 |
| http.ServeContent | O(bufsize) | 高 | 原生支持 | 低 | 文件下载（推荐） |
| gRPC streaming | O(chunksize) | 高 | 需自实现 | 中高 | 微服务间传输 |
| sendfile 零拷贝 | O(1) | 最高 | 不支持 | 低 | 静态文件服务 |

####    方案一：HTTP 流式上传（io.Pipe + multipart）

完整的客户端 + 服务端实现，支持进度回调和缓冲区复用

**客户端实现**：

```go
package main

import (
    "context"
    "crypto/sha256"
    "fmt"
    "io"
    "log"
    "mime/multipart"
    "net/http"
    "os"
    "sync"
    "time"
)

// ProgressReader 包装 io.Reader，支持进度回调
type ProgressReader struct {
    reader     io.Reader
    total      int64
    read       int64
    onProgress func(read, total int64)
}

func (pr *ProgressReader) Read(p []byte) (int, error) {
    n, err := pr.reader.Read(p)
    pr.read += int64(n)
    if pr.onProgress != nil {
        pr.onProgress(pr.read, pr.total)
    }
    return n, err
}

var bufPool = sync.Pool{
    New: func() interface{} {
        buf := make([]byte, 256*1024) // 256KB buffer
        return &buf
    },
}

func streamUpload(ctx context.Context, url, filePath string) error {
    file, err := os.Open(filePath)
    if err != nil {
        return fmt.Errorf("open file: %w", err)
    }
    defer file.Close()

    stat, err := file.Stat()
    if err != nil {
        return fmt.Errorf("stat file: %w", err)
    }

    // 计算上传前的 SHA256（可选，用于服务端校验）
    hasher := sha256.New()
    if _, err := io.Copy(hasher, file); err != nil {
        return fmt.Errorf("hash file: %w", err)
    }
    checksum := fmt.Sprintf("%x", hasher.Sum(nil))
    file.Seek(0, io.SeekStart) // Seek 回起始位置

    pr, pw := io.Pipe()
    mw := multipart.NewWriter(pw)

    // 写入 goroutine
    go func() {
        // 写入校验和字段
        if err := mw.WriteField("sha256", checksum); err != nil {
            pw.CloseWithError(fmt.Errorf("write field: %w", err))
            return
        }

        part, err := mw.CreateFormFile("file", stat.Name())
        if err != nil {
            pw.CloseWithError(fmt.Errorf("create form file: %w", err))
            return
        }

        // 使用 sync.Pool 复用 buffer，减少 GC 压力
        bufp := bufPool.Get().(*[]byte)
        defer bufPool.Put(bufp)

        // 包装 ProgressReader
        progressReader := &ProgressReader{
            reader: file,
            total:  stat.Size(),
            onProgress: func(read, total int64) {
                pct := float64(read) / float64(total) * 100
                fmt.Printf("\ruploading: %.1f%% (%d/%d bytes)", pct, read, total)
            },
        }

        if _, err := io.CopyBuffer(part, progressReader, *bufp); err != nil {
            pw.CloseWithError(fmt.Errorf("copy file: %w", err))
            return
        }
        fmt.Println()

        // 必须先 Close multipart writer（写入终止边界），再 Close pipe writer
        mw.Close()
        pw.Close()
    }()

    req, err := http.NewRequestWithContext(ctx, http.MethodPost, url, pr)
    if err != nil {
        pr.Close()
        return fmt.Errorf("new request: %w", err)
    }
    req.Header.Set("Content-Type", mw.FormDataContentType())

    client := &http.Client{Timeout: 30 * time.Minute}
    resp, err := client.Do(req)
    if err != nil {
        return fmt.Errorf("do request: %w", err)
    }
    defer resp.Body.Close()

    if resp.StatusCode != http.StatusOK {
        body, _ := io.ReadAll(resp.Body)
        return fmt.Errorf("server returned %d: %s", resp.StatusCode, body)
    }

    respBody, _ := io.ReadAll(resp.Body)
    fmt.Printf("server response: %s\n", respBody)
    return nil
}

func main() {
    ctx := context.Background()
    if err := streamUpload(ctx, "http://localhost:8080/upload", os.Args[1]); err != nil {
        log.Fatal(err)
    }
}
```

**服务端实现**（与 0x03 类似但增加了校验）：

```go
package main

import (
    "crypto/sha256"
    "fmt"
    "io"
    "log"
    "net/http"
    "os"
    "path/filepath"
    "sync"
)

const (
    uploadDir   = "./uploads"
    maxFileSize = 2 << 30 // 2GB
)

var bufPool = sync.Pool{
    New: func() interface{} {
        buf := make([]byte, 256*1024)
        return &buf
    },
}

func uploadHandler(w http.ResponseWriter, r *http.Request) {
    if r.Method != http.MethodPost {
        http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
        return
    }

    r.Body = http.MaxBytesReader(w, r.Body, maxFileSize)

    mr, err := r.MultipartReader()
    if err != nil {
        http.Error(w, "multipart reader: "+err.Error(), http.StatusBadRequest)
        return
    }

    var expectedHash string

    for {
        part, err := mr.NextPart()
        if err == io.EOF {
            break
        }
        if err != nil {
            http.Error(w, "read part: "+err.Error(), http.StatusBadRequest)
            return
        }

        // 读取校验和字段
        if part.FormName() == "sha256" {
            data, _ := io.ReadAll(io.LimitReader(part, 128))
            expectedHash = string(data)
            part.Close()
            continue
        }

        if part.FormName() != "file" {
            part.Close()
            continue
        }

        filename := filepath.Base(part.FileName())
        if filename == "" || filename == "." {
            http.Error(w, "invalid filename", http.StatusBadRequest)
            return
        }

        tmpFile, err := os.CreateTemp(uploadDir, "upload-*.tmp")
        if err != nil {
            http.Error(w, "create temp file", http.StatusInternalServerError)
            return
        }
        tmpPath := tmpFile.Name()

        hasher := sha256.New()
        multiWriter := io.MultiWriter(tmpFile, hasher)

        bufp := bufPool.Get().(*[]byte)
        written, err := io.CopyBuffer(multiWriter, part, *bufp)
        bufPool.Put(bufp)
        tmpFile.Close()
        part.Close()

        if err != nil {
            os.Remove(tmpPath)
            http.Error(w, "save file: "+err.Error(), http.StatusInternalServerError)
            return
        }

        actualHash := fmt.Sprintf("%x", hasher.Sum(nil))
        if expectedHash != "" && actualHash != expectedHash {
            os.Remove(tmpPath)
            http.Error(w, fmt.Sprintf("checksum mismatch: expected %s, got %s", expectedHash, actualHash),
                http.StatusBadRequest)
            return
        }

        finalPath := filepath.Join(uploadDir, filename)
        if err := os.Rename(tmpPath, finalPath); err != nil {
            os.Remove(tmpPath)
            http.Error(w, "finalize file", http.StatusInternalServerError)
            return
        }

        fmt.Fprintf(w, "uploaded: %s, size: %d, sha256: %s\n", filename, written, actualHash)
    }
}

func main() {
    os.MkdirAll(uploadDir, 0755)
    http.HandleFunc("/upload", uploadHandler)
    log.Printf("listening on :8080")
    log.Fatal(http.ListenAndServe(":8080", nil))
}
```

####    方案二：HTTP 断点续传

**下载方向**：`http.ServeContent` 天然支持 Range，客户端通过 `Range` 头实现断点续传

**服务端（下载 + 上传续传）**：

```go
package main

import (
    "fmt"
    "io"
    "log"
    "net/http"
    "os"
    "path/filepath"
    "strconv"
    "strings"
    "time"
)

const uploadDir = "./uploads"

// 下载：利用 http.ServeContent 天然支持 Range
func downloadHandler(w http.ResponseWriter, r *http.Request) {
    filename := filepath.Base(r.URL.Query().Get("file"))
    if filename == "" || filename == "." {
        http.Error(w, "missing file parameter", http.StatusBadRequest)
        return
    }
    filePath := filepath.Join(uploadDir, filename)
    f, err := os.Open(filePath)
    if err != nil {
        http.Error(w, "file not found", http.StatusNotFound)
        return
    }
    defer f.Close()

    stat, _ := f.Stat()
    // ServeContent 自动处理：
    // - Range 头 -> 206 Partial Content
    // - If-Modified-Since -> 304 Not Modified
    // - Content-Type 探测
    // - Accept-Ranges: bytes
    http.ServeContent(w, r, filename, stat.ModTime(), f)
}

// 上传续传：客户端通过 Content-Range 指定偏移量追加写入
func uploadResumeHandler(w http.ResponseWriter, r *http.Request) {
    switch r.Method {
    case http.MethodHead:
        // HEAD 请求返回已上传大小，客户端据此决定续传偏移
        filename := filepath.Base(r.URL.Query().Get("file"))
        filePath := filepath.Join(uploadDir, filename)
        stat, err := os.Stat(filePath)
        if err != nil {
            w.Header().Set("X-Upload-Offset", "0")
            w.WriteHeader(http.StatusOK)
            return
        }
        w.Header().Set("X-Upload-Offset", strconv.FormatInt(stat.Size(), 10))
        w.WriteHeader(http.StatusOK)

    case http.MethodPatch:
        filename := filepath.Base(r.URL.Query().Get("file"))
        if filename == "" || filename == "." {
            http.Error(w, "missing file", http.StatusBadRequest)
            return
        }
        filePath := filepath.Join(uploadDir, filename)

        // 解析 Content-Range: bytes <start>-<end>/<total>
        var offset int64
        cr := r.Header.Get("Content-Range")
        if cr != "" {
            // 格式: bytes 1000-1999/5000
            parts := strings.Split(strings.TrimPrefix(cr, "bytes "), "-")
            if len(parts) >= 1 {
                offset, _ = strconv.ParseInt(parts[0], 10, 64)
            }
        }

        f, err := os.OpenFile(filePath, os.O_CREATE|os.O_WRONLY, 0644)
        if err != nil {
            http.Error(w, "open file: "+err.Error(), http.StatusInternalServerError)
            return
        }
        defer f.Close()

        if _, err := f.Seek(offset, io.SeekStart); err != nil {
            http.Error(w, "seek: "+err.Error(), http.StatusInternalServerError)
            return
        }

        written, err := io.Copy(f, r.Body)
        if err != nil {
            http.Error(w, "write: "+err.Error(), http.StatusInternalServerError)
            return
        }

        stat, _ := f.Stat()
        w.Header().Set("X-Upload-Offset", strconv.FormatInt(stat.Size(), 10))
        fmt.Fprintf(w, "written %d bytes at offset %d\n", written, offset)

    default:
        http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
    }
}

func main() {
    os.MkdirAll(uploadDir, 0755)
    http.HandleFunc("/download", downloadHandler)
    http.HandleFunc("/upload-resume", uploadResumeHandler)
    log.Printf("listening on :8080")
    log.Fatal(http.ListenAndServe(":8080", nil))
}
```

**客户端（断点续传下载 + 上传）**：

```go
package main

import (
    "fmt"
    "io"
    "log"
    "net/http"
    "os"
    "strconv"
    "time"
)

// resumeDownload 支持断点续传的文件下载
func resumeDownload(url, localPath string) error {
    var offset int64
    // 检查本地已下载大小
    if stat, err := os.Stat(localPath); err == nil {
        offset = stat.Size()
    }

    req, err := http.NewRequest(http.MethodGet, url, nil)
    if err != nil {
        return err
    }
    if offset > 0 {
        req.Header.Set("Range", fmt.Sprintf("bytes=%d-", offset))
    }

    client := &http.Client{Timeout: 30 * time.Minute}
    resp, err := client.Do(req)
    if err != nil {
        return err
    }
    defer resp.Body.Close()

    switch resp.StatusCode {
    case http.StatusOK:
        offset = 0 // 服务端返回全量，重新下载
    case http.StatusPartialContent:
        // 断点续传成功
    case http.StatusRequestedRangeNotSatisfiable:
        fmt.Println("file already fully downloaded")
        return nil
    default:
        return fmt.Errorf("unexpected status: %d", resp.StatusCode)
    }

    flags := os.O_CREATE | os.O_WRONLY
    if offset > 0 {
        flags |= os.O_APPEND
    } else {
        flags |= os.O_TRUNC
    }
    f, err := os.OpenFile(localPath, flags, 0644)
    if err != nil {
        return err
    }
    defer f.Close()

    written, err := io.Copy(f, resp.Body)
    if err != nil {
        return err
    }
    fmt.Printf("downloaded %d bytes (offset %d)\n", written, offset)
    return nil
}

// resumeUpload 支持断点续传的文件上传
func resumeUpload(baseURL, filePath string) error {
    file, err := os.Open(filePath)
    if err != nil {
        return err
    }
    defer file.Close()

    stat, err := file.Stat()
    if err != nil {
        return err
    }
    totalSize := stat.Size()

    // 1. HEAD 请求获取服务端已接收大小
    headReq, _ := http.NewRequest(http.MethodHead,
        fmt.Sprintf("%s?file=%s", baseURL, stat.Name()), nil)
    client := &http.Client{Timeout: 30 * time.Minute}
    headResp, err := client.Do(headReq)
    if err != nil {
        return err
    }
    headResp.Body.Close()

    var offset int64
    if v := headResp.Header.Get("X-Upload-Offset"); v != "" {
        offset, _ = strconv.ParseInt(v, 10, 64)
    }

    if offset >= totalSize {
        fmt.Println("file already fully uploaded")
        return nil
    }

    // 2. Seek 到偏移位置
    if _, err := file.Seek(offset, io.SeekStart); err != nil {
        return err
    }

    // 3. PATCH 请求续传
    patchURL := fmt.Sprintf("%s?file=%s", baseURL, stat.Name())
    req, err := http.NewRequest(http.MethodPatch, patchURL, file)
    if err != nil {
        return err
    }
    req.Header.Set("Content-Range",
        fmt.Sprintf("bytes %d-%d/%d", offset, totalSize-1, totalSize))
    req.ContentLength = totalSize - offset

    resp, err := client.Do(req)
    if err != nil {
        return err
    }
    defer resp.Body.Close()

    body, _ := io.ReadAll(resp.Body)
    fmt.Printf("upload response: %s\n", body)
    return nil
}

func main() {
    if len(os.Args) < 3 {
        log.Fatal("usage: client <download|upload> <file>")
    }
    switch os.Args[1] {
    case "download":
        err := resumeDownload("http://localhost:8080/download?file="+os.Args[2], os.Args[2])
        if err != nil {
            log.Fatal(err)
        }
    case "upload":
        err := resumeUpload("http://localhost:8080/upload-resume", os.Args[2])
        if err != nil {
            log.Fatal(err)
        }
    }
}
```

####    方案三：gRPC Streaming 文件传输

gRPC 基于 HTTP/2，天然支持流式传输、流控（HTTP/2 flow control）和头部压缩（HPACK），适合微服务间的大文件传输

**Proto 定义**：

```protobuf
syntax = "proto3";

package filetransfer;

option go_package = "./pb";

service FileTransferService {
    // 客户端流式上传
    rpc Upload(stream UploadRequest) returns (UploadResponse);
    // 服务端流式下载
    rpc Download(DownloadRequest) returns (stream DownloadResponse);
}

message UploadRequest {
    oneof data {
        FileMetadata metadata = 1;  // 首个消息携带元数据
        bytes chunk = 2;            // 后续消息携带文件块
    }
}

message FileMetadata {
    string filename = 1;
    int64 file_size = 2;
}

message UploadResponse {
    int64 size = 1;
    string sha256 = 2;
}

message DownloadRequest {
    string filename = 1;
}

message DownloadResponse {
    bytes chunk = 1;
    int64 offset = 2;
    int64 total_size = 3;
}
```

**服务端实现**：

```go
package main

import (
    "crypto/sha256"
    "fmt"
    "io"
    "log"
    "net"
    "os"
    "path/filepath"

    pb "your_module/pb"

    "google.golang.org/grpc"
    "google.golang.org/grpc/codes"
    "google.golang.org/grpc/status"
)

const (
    uploadDir = "./uploads"
    chunkSize = 256 * 1024 // 256KB per chunk
)

type fileServer struct {
    pb.UnimplementedFileTransferServiceServer
}

// Upload 处理客户端流式上传
func (s *fileServer) Upload(stream pb.FileTransferService_UploadServer) error {
    // 1. 接收第一个消息（元数据）
    req, err := stream.Recv()
    if err != nil {
        return status.Errorf(codes.Internal, "recv metadata: %v", err)
    }
    meta := req.GetMetadata()
    if meta == nil {
        return status.Error(codes.InvalidArgument, "first message must be metadata")
    }

    filename := filepath.Base(meta.Filename)
    if filename == "" || filename == "." {
        return status.Error(codes.InvalidArgument, "invalid filename")
    }

    tmpFile, err := os.CreateTemp(uploadDir, "grpc-upload-*.tmp")
    if err != nil {
        return status.Errorf(codes.Internal, "create temp file: %v", err)
    }
    tmpPath := tmpFile.Name()
    defer func() {
        tmpFile.Close()
        if err != nil {
            os.Remove(tmpPath)
        }
    }()

    hasher := sha256.New()
    var totalSize int64

    // 2. 循环接收 chunk
    for {
        req, err := stream.Recv()
        if err == io.EOF {
            break
        }
        if err != nil {
            return status.Errorf(codes.Internal, "recv chunk: %v", err)
        }

        chunk := req.GetChunk()
        if len(chunk) == 0 {
            continue
        }

        n, err := tmpFile.Write(chunk)
        if err != nil {
            return status.Errorf(codes.Internal, "write chunk: %v", err)
        }
        hasher.Write(chunk)
        totalSize += int64(n)
    }

    tmpFile.Close()

    // 3. 原子 rename
    finalPath := filepath.Join(uploadDir, filename)
    if err := os.Rename(tmpPath, finalPath); err != nil {
        return status.Errorf(codes.Internal, "rename: %v", err)
    }

    checksum := fmt.Sprintf("%x", hasher.Sum(nil))
    return stream.SendAndClose(&pb.UploadResponse{
        Size:   totalSize,
        Sha256: checksum,
    })
}

// Download 处理服务端流式下载
func (s *fileServer) Download(req *pb.DownloadRequest, stream pb.FileTransferService_DownloadServer) error {
    filename := filepath.Base(req.Filename)
    filePath := filepath.Join(uploadDir, filename)

    f, err := os.Open(filePath)
    if err != nil {
        return status.Errorf(codes.NotFound, "file not found: %v", err)
    }
    defer f.Close()

    stat, err := f.Stat()
    if err != nil {
        return status.Errorf(codes.Internal, "stat: %v", err)
    }
    totalSize := stat.Size()

    buf := make([]byte, chunkSize)
    var offset int64

    for {
        n, err := f.Read(buf)
        if n > 0 {
            if sendErr := stream.Send(&pb.DownloadResponse{
                Chunk:     buf[:n],
                Offset:    offset,
                TotalSize: totalSize,
            }); sendErr != nil {
                return status.Errorf(codes.Internal, "send: %v", sendErr)
            }
            offset += int64(n)
        }
        if err == io.EOF {
            break
        }
        if err != nil {
            return status.Errorf(codes.Internal, "read: %v", err)
        }
    }

    return nil
}

func main() {
    os.MkdirAll(uploadDir, 0755)

    lis, err := net.Listen("tcp", ":9090")
    if err != nil {
        log.Fatalf("listen: %v", err)
    }

    grpcServer := grpc.NewServer(
        grpc.MaxRecvMsgSize(4*1024*1024),   // 单条消息最大 4MB
        grpc.MaxSendMsgSize(4*1024*1024),
    )
    pb.RegisterFileTransferServiceServer(grpcServer, &fileServer{})

    log.Printf("gRPC server listening on :9090")
    log.Fatal(grpcServer.Serve(lis))
}
```

**客户端实现**：

```go
package main

import (
    "context"
    "fmt"
    "io"
    "log"
    "os"
    "time"

    pb "your_module/pb"

    "google.golang.org/grpc"
    "google.golang.org/grpc/credentials/insecure"
)

const chunkSize = 256 * 1024 // 256KB，与 gRPC 默认消息大小兼容

func uploadFile(ctx context.Context, client pb.FileTransferServiceClient, filePath string) error {
    file, err := os.Open(filePath)
    if err != nil {
        return fmt.Errorf("open: %w", err)
    }
    defer file.Close()

    stat, err := file.Stat()
    if err != nil {
        return fmt.Errorf("stat: %w", err)
    }

    stream, err := client.Upload(ctx)
    if err != nil {
        return fmt.Errorf("upload stream: %w", err)
    }

    // 1. 发送元数据
    if err := stream.Send(&pb.UploadRequest{
        Data: &pb.UploadRequest_Metadata{
            Metadata: &pb.FileMetadata{
                Filename: stat.Name(),
                FileSize: stat.Size(),
            },
        },
    }); err != nil {
        return fmt.Errorf("send metadata: %w", err)
    }

    // 2. 分块发送文件
    buf := make([]byte, chunkSize)
    var sent int64
    for {
        n, err := file.Read(buf)
        if n > 0 {
            if sendErr := stream.Send(&pb.UploadRequest{
                Data: &pb.UploadRequest_Chunk{
                    Chunk: buf[:n],
                },
            }); sendErr != nil {
                return fmt.Errorf("send chunk: %w", sendErr)
            }
            sent += int64(n)
            pct := float64(sent) / float64(stat.Size()) * 100
            fmt.Printf("\ruploading: %.1f%%", pct)
        }
        if err == io.EOF {
            break
        }
        if err != nil {
            return fmt.Errorf("read: %w", err)
        }
    }
    fmt.Println()

    // 3. 关闭流并接收响应
    resp, err := stream.CloseAndRecv()
    if err != nil {
        return fmt.Errorf("close and recv: %w", err)
    }
    fmt.Printf("uploaded: size=%d, sha256=%s\n", resp.Size, resp.Sha256)
    return nil
}

func downloadFile(ctx context.Context, client pb.FileTransferServiceClient, filename, localPath string) error {
    stream, err := client.Download(ctx, &pb.DownloadRequest{Filename: filename})
    if err != nil {
        return fmt.Errorf("download stream: %w", err)
    }

    f, err := os.Create(localPath)
    if err != nil {
        return fmt.Errorf("create: %w", err)
    }
    defer f.Close()

    var received int64
    for {
        resp, err := stream.Recv()
        if err == io.EOF {
            break
        }
        if err != nil {
            return fmt.Errorf("recv: %w", err)
        }

        if _, err := f.Write(resp.Chunk); err != nil {
            return fmt.Errorf("write: %w", err)
        }
        received += int64(len(resp.Chunk))
        if resp.TotalSize > 0 {
            pct := float64(received) / float64(resp.TotalSize) * 100
            fmt.Printf("\rdownloading: %.1f%%", pct)
        }
    }
    fmt.Println()
    fmt.Printf("downloaded: %d bytes\n", received)
    return nil
}

func main() {
    conn, err := grpc.Dial("localhost:9090",
        grpc.WithTransportCredentials(insecure.NewCredentials()),
        grpc.WithDefaultCallOptions(
            grpc.MaxCallRecvMsgSize(4*1024*1024),
            grpc.MaxCallSendMsgSize(4*1024*1024),
        ),
    )
    if err != nil {
        log.Fatalf("dial: %v", err)
    }
    defer conn.Close()

    client := pb.NewFileTransferServiceClient(conn)
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Minute)
    defer cancel()

    if len(os.Args) < 3 {
        log.Fatal("usage: client <upload|download> <file>")
    }

    switch os.Args[1] {
    case "upload":
        if err := uploadFile(ctx, client, os.Args[2]); err != nil {
            log.Fatal(err)
        }
    case "download":
        localPath := os.Args[2]
        if len(os.Args) > 3 {
            localPath = os.Args[3]
        }
        if err := downloadFile(ctx, client, os.Args[2], localPath); err != nil {
            log.Fatal(err)
        }
    }
}
```

gRPC streaming 方案的性能优势：
1.  **HTTP/2 多路复用**：多个文件传输可以在同一个 TCP 连接上并行进行，避免了 HTTP/1.1 的队头阻塞
2.  **HTTP/2 流控**：内置的流量控制机制天然实现了 backpressure，不需要像 `io.Pipe` 那样手动管理
3.  **HPACK 头部压缩**：gRPC 的元数据（metadata）经过 HPACK 压缩，传输开销更小
4.  **二进制帧**：相比 HTTP/1.1 的文本协议 + chunked 编码，protobuf + HTTP/2 二进制帧的编解码开销更低
5.  **每个 chunk 的协议开销**：gRPC 只需 5 字节帧头（1 字节 compressed flag + 4 字节 length），而 HTTP/1.1 chunked 需要 hex-length + 2 个 CRLF

####    方案四：sendfile 零拷贝

当使用 `http.ServeContent` 或 `io.Copy(conn, file)` 时，Go 在底层可能触发 `sendfile(2)` 系统调用，实现内核态的零拷贝传输（数据不经过用户态 buffer）

原理：`net.TCPConn` 实现了 `io.ReaderFrom` 接口，`io.Copy` 会优先检查 dst 是否实现了 `ReaderFrom`。当 `src` 是 `*os.File` 时，`TCPConn.ReadFrom` 内部调用 `sendfile`：

```go
// 简化的调用链：
// io.Copy(tcpConn, osFile)
//   -> tcpConn.ReadFrom(osFile)
//     -> poll.SendFile(tcpConn.fd, osFile.fd, ...)
//       -> syscall.Sendfile(dst, src, offset, count)
```

验证 sendfile 是否生效（Linux）：

```bash
# 用 strace 跟踪系统调用
strace -e trace=sendfile,sendfile64 -p <pid>

# 或启动时跟踪
strace -e trace=sendfile,sendfile64 ./your-server
```

注意：以下情况 sendfile **不会**生效：
-   响应启用了 gzip 压缩（需要在用户态压缩数据）
-   使用了 `io.Pipe`（非 `*os.File`）
-   TLS 连接（数据需要在用户态加密）

####    整体架构流程

```mermaid
flowchart TD
    subgraph client ["客户端"]
        C1["方案1: io.Pipe 流式上传"]
        C2["方案2: Range 断点续传"]
        C3["方案3: gRPC Streaming"]
    end

    subgraph server ["服务端"]
        S1["MultipartReader 流式接收"]
        S2["ServeContent Range 下载<br/>Content-Range 续传上传"]
        S3["gRPC Upload/Download"]
    end

    subgraph kernel ["内核优化"]
        K1["sendfile 零拷贝"]
    end

    C1 -->|"chunked encoding"| S1
    C2 -->|"Range / Content-Range"| S2
    C3 -->|"HTTP/2 stream"| S3
    S2 -.->|"*os.File -> TCPConn"| K1
```

##  0x07    参考
-   [使用 multipart/form-data 实现文件的上传与下载](https://tonybai.com/2021/01/16/upload-and-download-file-using-multipart-form-over-http/)
-   [Sending big file with minimal memory in Golang](https://medium.com/@owlwalks/sending-big-file-with-minimal-memory-in-golang-8f3fc280d2c)
-   [Go 1.21 src/io/pipe.go](https://github.com/golang/go/blob/go1.21.0/src/io/pipe.go)
-   [Go 1.21 src/mime/multipart/writer.go](https://github.com/golang/go/blob/go1.21.0/src/mime/multipart/writer.go)
-   [Go 1.21 src/net/http/fs.go](https://github.com/golang/go/blob/go1.21.0/src/net/http/fs.go)
-   [Go 1.21 src/net/http/internal/chunked.go](https://github.com/golang/go/blob/go1.21.0/src/net/http/internal/chunked.go)
-   [io: consider reusing buffers for io.Copy to reduce GC pressure](https://github.com/golang/go/issues/12450)
-   [RFC 7233 - HTTP Range Requests](https://datatracker.ietf.org/doc/html/rfc7233)
-   [RFC 7232 - HTTP Conditional Requests](https://datatracker.ietf.org/doc/html/rfc7232)
-   [gRPC Streaming Best Practices](https://grpc.io/docs/guides/performance/)

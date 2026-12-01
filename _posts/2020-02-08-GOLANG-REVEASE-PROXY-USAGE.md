---
layout:     post
title:      Golang的httputil.ReverseProxy使用（基础篇）
subtitle:   如何构建典型场景下的反向代理（reverse proxy）及排坑
date:       2020-02-08
author:     pandaychen
header-img: 
catalog: true
category:   false
tags:
    - 负载均衡
    - 反向代理
    - ReverseProxy
---

##  0x00    前言
本文介绍下golang标准库中httputil.ReverseProxy的使用及排坑。关于 `ReverseProxy` 的源码深度分析，可参考 [Golang ReverseProxy 深度分析（基于 Go 1.21）](https://pandaychen.github.io/2021/07/01/GOLANG-REVERSEPROXY-LIB-ANALYSIS/)

![rproxy](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/reverseproxy/reverse-proxy-0.png)

####    REVERSE PROXY USE CASES
-   Load balancing: a reverse proxy can provide a load balancing solution which will distribute the incoming traffic evenly among the different servers to prevent any single server from becoming overloaded

-   Preventing security attacks: since the actual web-servers never need to expose their public IP address, attacks such as DDoS can only target the reverse proxy which can be secured with more resources to fend off the cyber attack. Your actual servers are always safe.

-   Caching: Let's say your actual servers are in a region far from your users, you can deploy regional reverse proxies which can cache content and serve to local users.

-   SSL encryption: As SSL communication with each client is computationally expensive, using a reverse proxy it can handle all your SSL related stuff and then freeing up valuable resources on your actual servers.

####    basic
如下面调用`NewSingleHostReverseProxy`创建代理的例子，将请求`http://127.0.0.1:8080/test?id=1`转发到`http://1.2.3.4:8081/reverse/test?id=1`：

```golang
func main() {
	rs1 := "http://1.2.3.4:12345/reverse"
	targetUrl, err := url.Parse(rs1)
	if err != nil {
		log.Fatal("err")
	}

    //代理到哪个地址？
	proxy := httputil.NewSingleHostReverseProxy(targetUrl)

	if err := http.ListenAndServe(":8080", proxy); err != nil {
		log.Fatal("Start server failed, err:", err)
	}
}
```

假设目标URI是`/base`，请求的URI是`/dir`，那么原请求会被反向代理到`http://x.x.x.x/base/dir`；由于`ReverseProxy`实现了`ServeHTTP(ResponseWriter, *Request)`方法，所以可以直接传入`http.ListenAndServe`方法中

####    NewSingleHostReverseProxy实现
参考[此文](https://pandaychen.github.io/2021/07/01/GOLANG-REVERSEPROXY-LIB-ANALYSIS/#newsinglehostreverseproxy-%E6%96%B9%E6%B3%95)

####    ReverseProxy 结构体
`httputil.ReverseProxy`提供了丰富的可自定义字段，详细的源码分析见 [深度分析文章](https://pandaychen.github.io/2021/07/01/GOLANG-REVERSEPROXY-LIB-ANALYSIS/)，这里简要列出各字段的用途：

| 字段 | 版本 | 用途 |
|------|------|------|
| `Director` | - | **已废弃**（Go 1.20），修改转发请求（存在安全隐患） |
| `Rewrite` | Go 1.20 | 替代 Director，通过 `ProxyRequest` 安全地修改请求 |
| `Transport` | - | 转发 HTTP 客户端连接池，建议全局共享 |
| `FlushInterval` | - | 响应体刷新间隔，负值表示立即刷新（SSE 场景必设） |
| `ErrorLog` | Go 1.4 | 自定义错误日志 |
| `BufferPool` | Go 1.6 | 自定义 `[]byte` 缓冲池，减少 GC 压力 |
| `ModifyResponse` | Go 1.8 | 修改后端响应，返回 error 时触发 ErrorHandler |
| `ErrorHandler` | Go 1.11 | 自定义错误处理，默认返回 502 |

##  0x01    case1：基础用法

启动一个监听在端口`12345`的http服务：

```bash
python3 -m http.server 12345 --bind 127.0.0.1
```

基础例子在此，[示例1](https://github.com/pandaychen/golang_in_action/blob/master/reverse_proxy/reverse0.go)、[示例2](https://github.com/pandaychen/golang_in_action/blob/master/reverse_proxy/reverse1.go)，比较简单，四步：

1.  Step 1: Create origin server
2.  Step 2: Create a reverse proxy server
3.  Step 3: Forward a client request to the origin server (via reverse proxy)
4.  Step 4: Copy Origin Server Response

`http.ReverseProxy`提供了很多用户可以自定义的传参：

```go
// 处理进来的请求，并发送转发至后端 server 实现反向代理，并将响应请求回传给客户端
type ReverseProxy struct {
    // Director must be a function which modifies
    // the request into a new request to be sent
    // using Transport. Its response is then copied
    // back to the original client unmodified.
    // Director must not access the provided Request
    // after returning.
    Director func(*http.Request)  // 通过 transport 可修改请求，响应体将原封不动的返回

    // The transport used to perform proxy requests.
    // If nil, http.DefaultTransport is used.
    Transport http.RoundTripper // 通过 transport 设置转发 http-client 的参数

    // FlushInterval specifies the flush interval
    // to flush to the client while copying the
    // response body.
    // If zero, no periodic flushing is done.
    // A negative value means to flush immediately
    // after each write to the client.
    // The FlushInterval is ignored when ReverseProxy
    // recognizes a response as a streaming response, or
    // if its ContentLength is -1; for such responses, writes
    // are flushed to the client immediately.
    FlushInterval time.Duration

    // ErrorLog specifies an optional logger for errors
    // that occur when attempting to proxy the request.
    // If nil, logging is done via the log package's standard logger.
    ErrorLog *log.Logger // Go 1.4 // 默认为 std.err，可用于自定义 logger

    // BufferPool optionally specifies a buffer pool to
    // get byte slices for use by io.CopyBuffer when
    // copying HTTP response bodies.
    BufferPool BufferPool // Go 1.6 // 用于执行 io.CopyBuffer 复制响应体，将其存放至 byte 切片

    // ModifyResponse is an optional function that modifies the
    // Response from the backend. It is called if the backend
    // returns a response at all, with any HTTP status code.
    // If the backend is unreachable, the optional ErrorHandler is
    // called without any call to ModifyResponse.
    //
    // If ModifyResponse returns an error, ErrorHandler is called
    // with its error value. If ErrorHandler is nil, its default
    // implementation is used.
    ModifyResponse func(*http.Response) error // Go 1.8 // 用于修改响应结果及 HTTP 状态码，当返回结果 error 不为空时，会调用 ErrorHandler

    // ErrorHandler is an optional function that handles errors
    // reaching the backend or errors from ModifyResponse.
    //
    // If nil, the default is to log the provided error and return
    // a 502 Status Bad Gateway response.
    ErrorHandler func(http.ResponseWriter, *http.Request, error) // Go 1.11 // 用于处理后端和 ModifyResponse 返回的错误信息，默认将返回传递过来的错误信息，并返回 HTTP 502
}
```

接下来介绍各字段的典型用法：

####    修改请求：`Director`
`Director`用于将请求转发到后端服务器之前对其进行修改，可以在请求发送之前对其进行任何更改，但是务必要遵循基本的HTTP协议，否则，后端服务器不一定能接受该请求

```golang
// NewProxy takes target host and creates a reverse proxy
func NewProxy(targetHost string) (*httputil.ReverseProxy, error) {
    url, err := url.Parse(targetHost)
    if err != nil {
        return nil, err
    }

    proxy := httputil.NewSingleHostReverseProxy(url)

    originalDirector := proxy.Director
    proxy.Director = func(req *http.Request) {
        originalDirector(req)
        modifyRequest(req)
    }

    proxy.ModifyResponse = modifyResponse()
    proxy.ErrorHandler = errorHandler()
    return proxy, nil
}

//修改客户端的原始请求，注意到参数是*http.Request
func modifyRequest(req *http.Request) {
    //在请求发送到服务器之前添加了一个 Header 头
    req.Header.Set("X-Proxy", "Simple-Reverse-Proxy")
}
```

#### 修改响应：`ModifyResponse`
可以利用成员`ModifyResponse`，修改从后端服务器获得的响应， 通常情况下根据应用场景来缓存或更改此响应：
-   修改响应header
-   **读取响应体body，并对其进行修改或缓存，然后将其设置回客户端**

```golang
// NewProxy takes target host and creates a reverse proxy
func NewProxy(targetHost string) (*httputil.ReverseProxy, error) {
    url, err := url.Parse(targetHost)
    if err != nil {
        return nil, err
    }

    proxy := httputil.NewSingleHostReverseProxy(url)
    proxy.ModifyResponse = modifyResponse()
    return proxy, nil
}

func modifyResponse() func(*http.Response) error {
    return func(resp *http.Response) error {
        //在响应回包中增加Header头
        resp.Header.Set("X-Proxy", "Magical")
        return nil
    }
}
```

此外，在 `modifyResponse` 方法中，假设在处理响应时发生了错误，那么返回此错误（ 如果设置了 `proxy.ErrorHandler`），`modifyResponse` 返回错误时会自动调用 `ErrorHandler` 进行错误处理

```golang
// NewProxy takes target host and creates a reverse proxy
func NewProxy(targetHost string) (*httputil.ReverseProxy, error) {
    url, err := url.Parse(targetHost)
    if err != nil {
        return nil, err
    }

    proxy := httputil.NewSingleHostReverseProxy(url)
    proxy.ModifyResponse = modifyResponse()

    //设置了proxy.ErrorHandler
    proxy.ErrorHandler = errorHandler()
    return proxy, nil
}

func errorHandler() func(http.ResponseWriter, *http.Request, error) {
    return func(w http.ResponseWriter, req *http.Request, err error) {
        fmt.Printf("Got error while modifying response: %v \n", err)
        return
    }
}

func modifyResponse() func(*http.Response) error {
    return func(resp *http.Response) error {
        return errors.New("response body is invalid")
    }
}
```

##  0x02    case2：修改响应包（支持缓存）

####    简单的修改response
[示例3](https://github.com/pandaychen/golang_in_action/blob/master/reverse_proxy/reverse3.go#L60)提供了修改response，加入自定义前缀的逻辑：注意修改了resp包体之后需要更新Content-Length的值。下图给出了前后请求的抓包：

```golang
resp.Body = io.NopCloser(bytes.NewBuffer(newData))
resp.ContentLength = int64(len(newData))
resp.Header.Set("Content-Length", fmt.Sprint(len(newData)))
```

![req1](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/reverseproxy/req-1.png)

![req2](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/reverseproxy/outreq-1.png)

##  0x03    case3：给请求后端加上负载均衡

`httputil.ReverseProxy`本身不内置负载均衡，但可以通过 `Director` / `Rewrite` + 自定义后端选择逻辑实现。本小节给出几种常见的负载均衡模式：

```mermaid
flowchart TD
    Client["Client Request"] --> Router["HTTP Router"]
    Router --> LB["Load Balancer<br/>Round-Robin / Weighted"]
    LB --> RP["httputil.ReverseProxy<br/>Director/Rewrite + Transport"]
    RP --> B1["Backend 1"]
    RP --> B2["Backend 2"]
    RP --> B3["Backend 3"]
```

####    Round-Robin 轮询

```golang
type RoundRobinBalancer struct {
    backends []*url.URL
    current  atomic.Int64
}

func (b *RoundRobinBalancer) Next() *url.URL {
    idx := b.current.Add(1)
    return b.backends[int(idx)%len(b.backends)]
}

func NewLBProxy(backends []*url.URL) *httputil.ReverseProxy {
    lb := &RoundRobinBalancer{backends: backends}
    return &httputil.ReverseProxy{
        Director: func(req *http.Request) {
            target := lb.Next()
            req.URL.Scheme = target.Scheme
            req.URL.Host = target.Host
            req.Header.Set("X-Forwarded-Host", req.Host)
        },
        Transport: sharedTransport,
    }
}

var sharedTransport = &http.Transport{
    MaxIdleConns:        1000,
    MaxIdleConnsPerHost: 100,
    IdleConnTimeout:     90 * time.Second,
}
```

####    加权轮询（Weighted Round-Robin）

```golang
type WeightedBackend struct {
    URL             *url.URL
    Weight          int
    currentWeight   int
    effectiveWeight int
}

type WeightedBalancer struct {
    mu       sync.Mutex
    backends []*WeightedBackend
}

func (b *WeightedBalancer) Next() *url.URL {
    b.mu.Lock()
    defer b.mu.Unlock()

    totalWeight := 0
    var best *WeightedBackend
    for _, backend := range b.backends {
        totalWeight += backend.effectiveWeight
        backend.currentWeight += backend.effectiveWeight
        if best == nil || backend.currentWeight > best.currentWeight {
            best = backend
        }
    }
    if best == nil {
        return nil
    }
    best.currentWeight -= totalWeight
    return best.URL
}
```

####    基于 hash 的一致性路由

当需要同一客户端的请求始终路由到同一后端时，可以使用 IP hash 或 URL hash：

```golang
func NewHashProxy(backends []*url.URL) *httputil.ReverseProxy {
    return &httputil.ReverseProxy{
        Director: func(req *http.Request) {
            clientIP, _, _ := net.SplitHostPort(req.RemoteAddr)
            hash := fnv.New32a()
            hash.Write([]byte(clientIP))
            idx := int(hash.Sum32()) % len(backends)
            target := backends[idx]
            req.URL.Scheme = target.Scheme
            req.URL.Host = target.Host
        },
    }
}
```

##  0x04    case4：给请求后端加上服务发现及探测

在生产环境中，后端实例的地址往往是动态变化的（扩缩容、滚动发布等），因此需要结合服务发现和健康检测来动态维护后端列表。

####    动态后端管理

```golang
type DynamicBackends struct {
    mu       sync.RWMutex
    backends []*url.URL
    healthy  map[string]bool
}

func (d *DynamicBackends) GetHealthy() []*url.URL {
    d.mu.RLock()
    defer d.mu.RUnlock()
    var result []*url.URL
    for _, b := range d.backends {
        if d.healthy[b.String()] {
            result = append(result, b)
        }
    }
    return result
}

func (d *DynamicBackends) UpdateBackends(backends []*url.URL) {
    d.mu.Lock()
    defer d.mu.Unlock()
    d.backends = backends
    for _, b := range backends {
        if _, ok := d.healthy[b.String()]; !ok {
            d.healthy[b.String()] = true
        }
    }
}
```

####    主动健康检测（Active Health Check）

```golang
func (d *DynamicBackends) StartHealthCheck(ctx context.Context, interval time.Duration) {
    ticker := time.NewTicker(interval)
    defer ticker.Stop()
    client := &http.Client{Timeout: 3 * time.Second}
    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            d.mu.Lock()
            for _, b := range d.backends {
                healthURL := *b
                healthURL.Path = "/health"
                resp, err := client.Get(healthURL.String())
                if err != nil || resp.StatusCode != http.StatusOK {
                    d.healthy[b.String()] = false
                } else {
                    d.healthy[b.String()] = true
                }
                if resp != nil {
                    resp.Body.Close()
                }
            }
            d.mu.Unlock()
        }
    }
}
```

####    被动健康检测（Passive Health Check）

被动检测通过 `ErrorHandler` 在请求失败时标记后端为不健康，并在一定时间后自动恢复：

```golang
func NewPassiveHealthProxy(backends *DynamicBackends) *httputil.ReverseProxy {
    lb := &RoundRobinBalancer{} // 使用上节的负载均衡实现
    return &httputil.ReverseProxy{
        Director: func(req *http.Request) {
            healthy := backends.GetHealthy()
            if len(healthy) == 0 {
                return
            }
            target := healthy[lb.current.Add(1)%int64(len(healthy))]
            req.URL.Scheme = target.Scheme
            req.URL.Host = target.Host
        },
        ErrorHandler: func(w http.ResponseWriter, r *http.Request, err error) {
            backends.mu.Lock()
            backends.healthy[r.URL.Host] = false
            backends.mu.Unlock()

            // 延迟恢复
            go func(host string) {
                time.Sleep(30 * time.Second)
                backends.mu.Lock()
                backends.healthy[host] = true
                backends.mu.Unlock()
            }(r.URL.Host)

            http.Error(w, "service unavailable", http.StatusServiceUnavailable)
        },
    }
}
```

####    结合 consul 进行服务发现

```mermaid
flowchart LR
    Consul["Consul / etcd"] -->|"Watch Service"| Watcher["Service Watcher"]
    Watcher -->|"Update Backends"| DynBackends["DynamicBackends"]
    DynBackends -->|"GetHealthy()"| LB["Load Balancer"]
    LB -->|"Select Backend"| RP["ReverseProxy"]
    RP --> Backend1["instance-1:8080"]
    RP --> Backend2["instance-2:8080"]
    HealthChecker["Health Checker"] -->|"Periodic Check"| DynBackends
```

##  0x05    case5：Gin + ReverseProxy 中间件集成

Gin + `httputil.ReverseProxy` 是最常见的网关模式之一。下面给出基于路径前缀路由 + 鉴权中间件 + 反向代理的完整示例：

```mermaid
flowchart TD
    Client["Client"] --> GinEngine["Gin Engine"]
    GinEngine --> AuthMW["Auth Middleware<br/>JWT / Token 验证"]
    AuthMW --> RateLimitMW["Rate Limit Middleware"]
    RateLimitMW --> ProxyHandler["ReverseProxy Handler"]
    ProxyHandler --> Upstream["Upstream Service"]
```

####    基础集成

```golang
func NewGinProxy(target *url.URL) gin.HandlerFunc {
    proxy := httputil.NewSingleHostReverseProxy(target)
    proxy.Transport = sharedTransport

    return func(c *gin.Context) {
        proxy.ServeHTTP(c.Writer, c.Request)
    }
}

func main() {
    r := gin.Default()
    target, _ := url.Parse("http://backend:8080")

    api := r.Group("/api")
    api.Use(authMiddleware())
    api.Any("/*proxyPath", NewGinProxy(target))

    r.Run(":9090")
}
```

####    基于路径前缀的多后端路由

```golang
func setupRoutes(r *gin.Engine) {
    userTarget, _ := url.Parse("http://user-service:8080")
    orderTarget, _ := url.Parse("http://order-service:8080")
    payTarget, _ := url.Parse("http://pay-service:8080")

    r.Group("/api/user").Any("/*path", NewGinProxy(userTarget))
    r.Group("/api/order").Any("/*path", NewGinProxy(orderTarget))
    r.Group("/api/pay").Any("/*path", NewGinProxy(payTarget))
}
```

####    路径剥离（Strip Prefix）

网关收到的请求是 `/api/user/profile`，需要转发到后端的 `/profile`：

```golang
func NewStripPrefixProxy(target *url.URL, prefix string) gin.HandlerFunc {
    proxy := &httputil.ReverseProxy{
        Director: func(req *http.Request) {
            req.URL.Scheme = target.Scheme
            req.URL.Host = target.Host
            req.URL.Path = strings.TrimPrefix(req.URL.Path, prefix)
            if req.URL.Path == "" {
                req.URL.Path = "/"
            }
            req.Header.Set("X-Forwarded-Host", req.Host)
            req.Host = target.Host
        },
        Transport: sharedTransport,
    }
    return func(c *gin.Context) {
        proxy.ServeHTTP(c.Writer, c.Request)
    }
}
```

##  0x06    case6：SSE / 流式响应代理

Server-Sent Events（SSE）和 chunked transfer 场景要求代理能够实时将后端数据推送到客户端，而不是等响应全部完成后一次性返回。`ReverseProxy` 通过 `FlushInterval` 字段控制此行为：

-   `FlushInterval: 0`：不进行周期性刷新（默认值）
-   `FlushInterval: -1`：每次写入后立即刷新
-   `FlushInterval > 0`：按指定间隔周期刷新
-   当响应的 `Content-Type` 为 `text/event-stream` 或 `ContentLength == -1` 时，**自动立即刷新**

```golang
func NewSSEProxy(target *url.URL) *httputil.ReverseProxy {
    return &httputil.ReverseProxy{
        Director: func(req *http.Request) {
            req.URL.Scheme = target.Scheme
            req.URL.Host = target.Host
            req.Host = target.Host
        },
        FlushInterval: -1, // 关键：立即刷新每次写入
        Transport:     sharedTransport,
    }
}
```

####    配合 Gin 使用

```golang
func NewGinSSEProxy(target *url.URL) gin.HandlerFunc {
    proxy := NewSSEProxy(target)
    return func(c *gin.Context) {
        // SSE 需要禁用 Gin 的缓冲
        c.Writer.Header().Set("X-Accel-Buffering", "no")
        proxy.ServeHTTP(c.Writer, c.Request)
    }
}
```

####    LLM / AI 流式响应

在 LLM 服务（如 OpenAI API 兼容接口）场景中，流式输出是典型需求。代理需要确保 token 级别的数据能实时推送：

```golang
func NewLLMStreamProxy(target *url.URL) *httputil.ReverseProxy {
    return &httputil.ReverseProxy{
        Director: func(req *http.Request) {
            req.URL.Scheme = target.Scheme
            req.URL.Host = target.Host
            req.Host = target.Host
        },
        FlushInterval: -1,
        ModifyResponse: func(resp *http.Response) error {
            // 确保不被下游 nginx/CDN 缓冲
            resp.Header.Set("X-Accel-Buffering", "no")
            resp.Header.Set("Cache-Control", "no-cache")
            return nil
        },
    }
}
```

##  0x07    case7：gRPC 反向代理

gRPC 基于 HTTP/2，直接用 `httputil.ReverseProxy` 代理 gRPC 流量需要使用 HTTP/2 transport。需要注意的是，`httputil.ReverseProxy` 对 gRPC 的支持有一定限制（如 trailer 处理），生产环境推荐使用 [grpc-go](https://github.com/grpc/grpc-go) 的 `UnknownServiceHandler` 或 [grpcproxy](https://github.com/mwitkow/grpc-proxy) 等专用库。

####    基于 HTTP/2 的简单 gRPC 代理

```golang
func NewGRPCProxy(target *url.URL) *httputil.ReverseProxy {
    director := func(req *http.Request) {
        req.URL.Scheme = target.Scheme
        req.URL.Host = target.Host
    }

    return &httputil.ReverseProxy{
        Director:      director,
        FlushInterval: -1, // gRPC streaming 需要立即刷新
        Transport: &http2.Transport{
            AllowHTTP: true,
            DialTLSContext: func(ctx context.Context, network, addr string, _ *tls.Config) (net.Conn, error) {
                return net.DialContext(ctx, network, addr)
            },
        },
    }
}
```

####    使用 grpcproxy 的透明代理

对于生产环境，推荐使用 [grpcproxy](https://github.com/mwitkow/grpc-proxy) 库，它能正确处理 gRPC 的所有语义（unary、server-streaming、client-streaming、bidi-streaming）：

```golang
import "github.com/mwitkow/grpc-proxy/proxy"

func transparentGRPCProxy(target string) *grpc.Server {
    director := func(ctx context.Context, fullMethodName string) (context.Context, *grpc.ClientConn, error) {
        conn, err := grpc.DialContext(ctx, target, grpc.WithInsecure())
        return ctx, conn, err
    }

    return grpc.NewServer(
        grpc.UnknownServiceHandler(proxy.TransparentHandler(director)),
    )
}
```

##  0x08    case8：基于fasthttp构建
基于fasthttp实现的反向代理项目：[fasthttp-reverse-proxy](https://github.com/yeqown/fasthttp-reverse-proxy)

相比标准库的 `httputil.ReverseProxy`，fasthttp 的优势在于零内存分配和更高的吞吐量，适合极高并发的代理场景。使用示例：

```golang
import fhProxy "github.com/yeqown/fasthttp-reverse-proxy/v2"

func main() {
    proxy, _ := fhProxy.NewReverseProxyWith(
        fhProxy.WithBalancer(roundrobin.New(
            &server.Server{Addr: "localhost:8080"},
            &server.Server{Addr: "localhost:8081"},
        )),
    )

    if err := fasthttp.ListenAndServe(":9090", proxy.ServeHTTP); err != nil {
        log.Fatal(err)
    }
}
```

##  0x09    零信任代理网关：Pomerium
[pomerium](https://github.com/pomerium/pomerium)是一个基于零信任理念构建的代理网关，[官方文档](https://www.pomerium.com/docs)。Pomerium v0.6.0 是纯 Go 实现，直接使用 `httputil.NewSingleHostReverseProxy` 作为其反向代理核心，是理解 `ReverseProxy` 在实际项目中应用的绝佳案例。

详细的源码分析见[Pomerium v0.6.0 零信任代理深度分析](https://pandaychen.github.io/2026/04/02/A-POMERIUM-V06-ANALYSIS/)

其架构如下：

####    System Level
![System Level](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/reverseproxy/pomerium/pomerium-system-context.png)

![auth-flow](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/reverseproxy/pomerium/pomerium_arch_k8s.png)

####    Component：组件
-   Proxy Service: 使用 `httputil.NewSingleHostReverseProxy` 代理请求，通过中间件链实现认证和授权
-   Authentication Service (AuthN): 通过 OAuth2/OIDC 与 IdP 交互，验证用户身份
-   Authorization Service (AuthZ): 基于白名单策略判断权限，通过 gRPC 被 Proxy 调用
-   Cache Service: 存储和刷新 IdP 的 access token 及 session 数据

![Component Level](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/reverseproxy/pomerium/pomerium-component.png)

####    Authentication Flow
![Authentication](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/reverseproxy/pomerium/pomerium-auth-flow.png)

####    Data
![data](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/reverseproxy/pomerium/flow_arch.png)


##  0x0A    其他开源项目
-   [reproxy](https://github.com/umputun/reproxy)：Simple edge server / reverse proxy
-   [ginproxy](https://github.com/abrander/ginproxy)：A very simple proxy handler for gin-gonic
-   [ReverseProxy](https://github.com/ilanyu/ReverseProxy)：ReverseProxy in golang
-   [gin-reverseproxy](https://github.com/chenhg5/gin-reverseproxy)：Gin Reverse Proxy Middleware
-   [pomerium](https://github.com/pomerium/pomerium)：Pomerium is an identity and context-aware access proxy
-   [Caddy](https://github.com/caddyserver/caddy)：带自动 HTTPS 的 Web 服务器和反向代理
-   [Traefik](https://github.com/traefik/traefik)：云原生反向代理和负载均衡

##  0x0B    参考
-   [Golang Reverse Proxy](https://www.integralist.co.uk/posts/golang-reverse-proxy/)
-   [The Right Use of ReverseProxy in Golang](https://blog.joshsoftware.com/2021/05/25/simple-and-powerful-reverseproxy-in-go/)
-   [A simple reverse proxy in Go using Gin](https://le-gall.bzh/post/go/a-reverse-proxy-in-go-using-gin/)
-   [Golang gin gonic web framework proxy route to another backend](https://stackoverflow.com/questions/38970561/golang-gin-gonic-web-framework-proxy-route-to-another-backend)
-   [Introduction to modern network load balancing and proxying](https://blog.envoyproxy.io/introduction-to-modern-network-load-balancing-and-proxying-a57f6ff80236)
-   [Capturing Metrics with Go's Reverse Proxy](https://www.sidneyw.com/capturing-metrics-with-gos-reverse-proxy/)
-   [Build reverse proxy server in Go](https://dev.to/b0r/implement-reverse-proxy-in-gogolang-2cp4)
-   [Architecture](https://www.pomerium.com/docs/overview/architecture)
-   [Go 标准库 net/http/httputil 文档](https://pkg.go.dev/net/http/httputil)
-   [Go 1.20 Release Notes - ReverseProxy Rewrite](https://go.dev/doc/go1.20#reverseproxy)

转载请注明出处，本文采用 [CC4.0](http://creativecommons.org/licenses/by-nc-nd/4.0/) 协议授权

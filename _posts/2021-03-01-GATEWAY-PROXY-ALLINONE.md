---
layout: post
title: 项目开发：网关（Gateway）与反向代理（ReverseProxy）的那些事
subtitle: 基于 Golang 网关开发核心技术与业界开源方案
date: 2021-03-01
author: pandaychen
header-img:
catalog: true
category: false
tags:
  - Gateway
  - 网关
  - 反向代理
  - ReverseProxy
---

## 0x00 前言

本文是网关及代理开发过程中的一些总结。代理（常见正向代理及反向代理）可以视为网关的核心组件之一

#### 网关的层次分类

按照网络层次和功能复杂度，网关大致可以划分为以下几类：

```mermaid
graph LR
    L4["L4 网关<br/>TCP/UDP 转发"] --> L7["L7 网关<br/>HTTP/gRPC 代理"]
    L7 --> API["API 网关<br/>路由+治理+安全"]
    API --> MESH["Service Mesh<br/>Sidecar 代理"]
```

- **L4 网关（四层转发）**：工作在传输层，仅做 TCP/UDP 连接的转发与负载均衡，不解析应用层协议。代表项目：gobetween、LVS、HAProxy（TCP 模式）
- **L7 网关（七层代理）**：工作在应用层，能够解析 HTTP/gRPC 等协议，支持基于 Host/Path/Header 的路由。代表项目：Nginx、Envoy、Traefik
- **API 网关（微服务网关）**：在七层代理的基础上，增加认证鉴权、限流熔断、协议转换、服务编排等治理能力。代表项目：Kong、APISIX、Tyk、KrakenD
- **Service Mesh Sidecar**：以 Sidecar 形式部署在每个服务实例旁，透明代理服务间通信。代表项目：Envoy（作为 Istio 数据面）、Linkerd2-proxy

按照应用场景，常见网关可以进一步分为：
- 安全网关（Secure Gateway）：零信任网络入口，负责 TLS 终止、身份认证、访问控制
- 开放认证网关（Open IDP Gateway）：对接 OAuth2/OIDC/SAML 等协议的统一认证入口
- 微服务网关（MicroService Gateway）：微服务架构中的流量入口，提供路由、负载均衡、服务治理等能力
- 流量网关（Traffic Gateway）：侧重于高性能流量转发和全局流量管控（限流、黑白名单等）

#### 网关的核心关注点

对网关的特性主要关注下面几点：

1. 功能 && 部署架构
2. 高性能（低延迟、高吞吐）
3. 高可用（无单点故障、优雅重启）
4. 可扩展性：插件式应用，如中间件等
5. 可观测性：合理集成微服务特性，如 Tracing/Metrics 观测 / 超时传递 / 熔断、限流机制 / 服务发现等等
6. 动态配置：热加载 / 热重启，无需停机即可变更路由和策略

#### API 网关的核心功能

API 网关主要提供以下的功能：

- **反向代理和路由**：网关给出了访问后端 API 的所有客户端的单一入口，并隐藏内部服务部署的细节
- **负载均衡**：网关能够将单个传入的请求路由到多个后端目的地，支持 RoundRobin / WeightedRR / LeastConn / ConsistentHash 等算法
- **身份验证和授权**：网关能够成功进行身份验证并仅允许可信客户端访问 API，并且还能够使用类似 RBAC 等方式来授权
- **IP 列表白 / 黑名单**：允许或阻止某些 IP 地址通过
- **可观测性**：提供一种记录与 API 调用相关的使用和其他有用度量的方法，包括 Metrics、AccessLog、分布式 Tracing
- **限速和流控**：控制 API 调用的能力，支持单机限流和分布式限流
- **请求修改**：能够在转发之前转换请求和响应（包括 Header 和 Body）
- **版本控制与灰度发布**：同时使用不同版本的 API 选项或可能以金丝雀发布或蓝 / 绿部署的形式提供慢速推出 API
- **熔断器（Circuit Breaker）**：微服务架构模式有用，避免级联故障导致雪崩
- **多协议支持**：HTTP/1.1、HTTP/2、WebSocket、gRPC、TCP 等
- **缓存**：减少网络带宽和往返时间消耗，如果可以缓存频繁要求的数据，则可以提高性能和响应时间
- **API 文档**：如果计划将 API 暴露给组织以外的开发人员，那么必须考虑使用 API 文档，例如 Swagger/OpenAPI

笔者的相关blog汇总如下：
- [Golang ReverseProxy 分析](https://pandaychen.github.io/2021/07/01/GOLANG-REVERSEPROXY-LIB-ANALYSIS/)
- [HTTP(s) 代理中间件库：Oxy](https://pandaychen.github.io/2020/12/16/ANOTHER-GOLANG-HTTP-GATEWAY-OXY-ANALYSIS/)
- [DiDi 开源 API 网关 gatekeeper 项目分析](https://pandaychen.github.io/2021/06/10/A-DIDI-GATEWAY-PROXY-GATEKEEPER-ANALYSIS/)
- [基于 Golang 实现的负载均衡网关：gobetween 分析（一）](https://pandaychen.github.io/2020/10/01/GOLB-PROJECT-GOBETWEEN-ANALYSIS/)
- [一个 Http(s) 反向代理（网关）的实现分析](https://pandaychen.github.io/2020/03/22/A-GOLANG-HTTP-GATEWAY-ANALYSIS/)
- [Nginx 容器动态流量管理方案：Upsync](https://pandaychen.github.io/2021/01/03/ANOTHER-GRACEFUL-NGINX-CONFIG-RELOAD-METHOD/)

## 0x01 一种网关的实现

下面是本人近期项目中实现的一个身份认证网关的基础流程：
![a-basic-idp-gateway-workflow](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/gateway/a-basic-idp-gateway-workflow.png)

整个网关的架构大致如下图所示：
![api-gateway](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/gateway/bifrost-api-gateway.png)

## 0x02 实现的细节

反向代理的实现一般需要下面几步，项目使用 `httputil.ReverseProxy` 实现反向代理功能：

```mermaid
sequenceDiagram
    participant C as Client
    participant GW as Gateway
    participant MW as Middleware Chain
    participant BE as Backend Service

    C->>GW: 1. 发起请求
    GW->>GW: 2. 复制/复用原始请求对象
    GW->>MW: 3. 前置中间件处理（认证/限流/改写）
    MW->>GW: 4. 返回处理后的请求
    GW->>GW: 5. Director 修改请求指向（Host/URL/Header）
    GW->>BE: 6. 转发请求到后端节点
    BE->>GW: 7. 后端返回响应
    GW->>MW: 8. 后置中间件处理（ModifyResponse）
    MW->>GW: 9. 返回处理后的响应
    GW->>C: 10. 返回最终响应给客户端
```

具体步骤：

- 代理接收到客户端的请求，复制（或复用）原始请求对象
- 根据一些规则，修改新请求的请求指向（如域名 / URL / 请求头等），或者需要在向后端转发请求时需要加上一些安全属性（如我司的智能网关会加上 HTTP 签名等）
- 把新请求发送到业务服务后端节点，并接收到服务器端返回的响应
- 将上一步的响应根据需求处理（修改），然后返回给客户端

下面介绍下相关细节：

#### 使用 httputil.ReverseProxy 实现反向代理功能

[Golang ReverseProxy 分析](https://pandaychen.github.io/2021/07/01/GOLANG-REVERSEPROXY-LIB-ANALYSIS/) 分析了原生库 `httputil.ReverseProxy` 的使用，下面给出一个简单的例子（将 `:8080` 请求转发到 `http://127.0.0.1:8081`）：

```golang
func ProxyHandler(c *gin.Context) {
    remote, err := url.Parse("http://127.0.0.1:8081")
    if err != nil {
        c.String(http.StatusBadGateway, "parse upstream url failed: %v", err)
        return
    }

    proxy := httputil.NewSingleHostReverseProxy(remote)

    // 设置 proxy 的 Director 属性
    proxy.Director = func(req *http.Request) {
        req.Header = c.Request.Header
        req.Host = remote.Host
        req.URL.Scheme = remote.Scheme
        req.URL.Host = remote.Host
        req.URL.Path = c.Param("proxyPath")
    }

    // 设置 proxy 的 Transport 属性
    proxy.Transport = &http.Transport{
        Proxy: http.ProxyFromEnvironment,
        DialContext: (&net.Dialer{
            Timeout:   60 * time.Second,
            KeepAlive: 60 * time.Second,
            // DualStack: true,
            // Go 1.16+ 默认启用 Happy Eyeballs (RFC 6555)，无需设置 DualStack
        }).DialContext,
        MaxIdleConns:          100,
        MaxIdleConnsPerHost:   10,
        IdleConnTimeout:       90 * time.Second,
        TLSHandshakeTimeout:   10 * time.Second,
        ExpectContinueTimeout: 1 * time.Second,
    }

    proxy.ErrorHandler = func(w http.ResponseWriter, r *http.Request, err error) {
        http.Error(w, fmt.Sprintf("proxy error: %v", err), http.StatusBadGateway)
    }

    proxy.ServeHTTP(c.Writer, c.Request)
}

func main() {
    r := gin.Default()
    r.Any("/*proxyPath", ProxyHandler)
    r.Run(":8080")
}
```

#### 多 Host 动态代理

如果要实现对多个不同域名 Host 的代理，那么可以创建 `map[string]*httputil.ReverseProxy` 的代理池，根据请求的 Host 选择对应的代理实例：

```golang
type ProxyPool struct {
    mu      sync.RWMutex
    proxies map[string]*httputil.ReverseProxy
}

func (p *ProxyPool) GetOrCreate(host string, target *url.URL) *httputil.ReverseProxy {
    p.mu.RLock()
    if proxy, ok := p.proxies[host]; ok {
        p.mu.RUnlock()
        return proxy
    }
    p.mu.RUnlock()

    p.mu.Lock()
    defer p.mu.Unlock()
    if proxy, ok := p.proxies[host]; ok {
        return proxy
    }
    proxy := httputil.NewSingleHostReverseProxy(target)
    proxy.Transport = sharedTransport // 共享连接池
    p.proxies[host] = proxy
    return proxy
}
```

这里有一个要点：**`http.Transport` 应当全局共享（或少量共享），而不是每个请求创建一个。`http.Transport` 内部维护了连接池，频繁创建会导致连接泄露和 TIME_WAIT 堆积**

#### 中间件链（Middleware Chain）

网关的中间件模式是经典的装饰器模式，利用 Go 的 `http.Handler` 接口进行嵌套组合：

```golang
type Middleware func(http.Handler) http.Handler

func ChainMiddlewares(handler http.Handler, middlewares ...Middleware) http.Handler {
    for i := len(middlewares) - 1; i >= 0; i-- {
        handler = middlewares[i](handler)
    }
    return handler
}

// 限流中间件示例
func RateLimitMiddleware(limiter *rate.Limiter) Middleware {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            if !limiter.Allow() {
                http.Error(w, "rate limit exceeded", http.StatusTooManyRequests)
                return
            }
            next.ServeHTTP(w, r)
        })
    }
}
```

组合使用：

```golang
handler := ChainMiddlewares(
    proxyHandler,
    LoggingMiddleware(),
    RateLimitMiddleware(limiter),
    AuthMiddleware(authProvider),
)
```

#### http.Transport 连接池调优

`http.Transport` 是 Go HTTP 客户端的核心，它管理着 TCP 连接池。以下是网关场景下的关键参数：

| 参数 | 含义 | 网关推荐值 |
|------|------|-----------|
| `MaxIdleConns` | 全局最大空闲连接数 | `1000`（视后端数量调整） |
| `MaxIdleConnsPerHost` | 每个 Host 最大空闲连接数（默认仅 `2`） | `100`（网关场景需调大） |
| `MaxConnsPerHost` | 每个 Host 最大连接数（`0` 为不限） | 根据后端承载力设置 |
| `IdleConnTimeout` | 空闲连接超时 | `90s` |
| `TLSHandshakeTimeout` | TLS 握手超时 | `10s` |
| `ResponseHeaderTimeout` | 等待响应头超时 | `30s`（防止后端 hang 住） |
| `DisableKeepAlives` | 是否关闭 Keep-Alive | `false`（网关必须开启） |

`MaxIdleConnsPerHost` 默认值为 `2`，在网关高并发场景下会导致频繁建立新连接，这是一个常见的性能陷阱，务必根据实际情况调大

## 0x03 微服务网关参考

目前汇总业界开源的微服务 API 网关实现（Go 实现或支持 Go 插件）：

1、[Traefik](https://github.com/traefik/traefik)：云原生反向代理和负载均衡器，纯 Go 实现。支持自动服务发现（Docker/K8s/Consul 等），动态配置热加载无需重启，Provider 机制灵活对接多种基础设施。笔者认为 Traefik 是目前最流行的 Go 网关

2、[Tyk](https://github.com/TykTechnologies/tyk)：纯 Go 实现的 API 网关，支持 REST、GraphQL、TCP 和 gRPC 协议。拥有完善的 Dashboard、Analytics 和 Developer Portal，Go 原生插件系统（编译为 `.so` 加载），中间件流水线分为 Pre/Auth/PostAuth/Post/Response 五个阶段

3、[KrakenD/Lura](https://www.krakend.io/)：纯 Go 无状态 API 网关，核心框架 [Lura](https://github.com/luraproject/lura) 是 Linux Foundation 项目。采用 Pipe 架构（Endpoint -> Proxy -> Backend 流水线），擅长 API 聚合（将多个后端响应合并为单一响应），配置采用声明式 JSON，编译为单一二进制无外部依赖

4、[Easegress](https://github.com/easegress-io/easegress)：MegaEase 出品的云原生流量编排系统，纯 Go 实现。采用 Pipeline-Filter 架构，每个 Filter 独立可插拔；内置 Raft 共识实现高可用；支持 HTTP/1.1、HTTP/2、HTTP/3、MQTT 等多协议

5、[BFE](https://github.com/bfenetworks/bfe)：百度开源的七层负载均衡平台，纯 Go 实现，CNCF 项目。基于模块化架构，支持灵活的流量路由和转发策略，内置丰富的负载均衡算法

6、[didi/GateKeeper](https://github.com/didi/GateKeeper)：滴滴开源的 Go API 网关，基于 `gin` 实现，支持 HTTP/WebSocket/TCP 代理、在线热更新配置、自动剔除故障节点。笔者的分析文章见 [DiDi 开源 API 网关 gatekeeper 项目分析](https://pandaychen.github.io/2021/06/10/A-DIDI-GATEWAY-PROXY-GATEKEEPER-ANALYSIS/)
    - [0.1](https://github.com/didi/GateKeeper/tree/v0.1) 版本
    - [重构](https://github.com/didi/GateKeeper/tree/master) 版本

7、[manba](https://github.com/fagongzi/manba)：HTTP API Gateway，支持动态路由、流量拆分、API 聚合等功能

8、[APISIX](https://github.com/apache/apisix)：Apache 顶级项目，基于 OpenResty/Nginx 实现（非纯 Go），但提供 [Go Plugin Runner](https://github.com/apache/apisix-go-plugin-runner) 支持 Go 语言开发插件，性能极强（单节点可达 23000+ QPS）

9、[apinto](https://github.com/eolinker/apinto)：基于 Go 开发的网关，具有各种插件可自行扩展，即插即用

#### 正 / 反向代理库参考

- [goproxy](https://github.com/elazarl/goproxy)：An HTTP proxy library for Go
- [Oxy](https://github.com/vulcand/oxy)：Go middlewares for HTTP servers & proxies
- [net/http/httputil](https://pkg.go.dev/net/http/httputil)：Go 标准库反向代理实现
- [google/martian](https://github.com/google/martian)：可编程 HTTP 代理，用于测试和流量修改

#### 网关功能对比

| 特性 | Traefik | Tyk | KrakenD | Easegress | BFE | GateKeeper |
|------|---------|-----|---------|-----------|-----|------------|
| **语言** | Go | Go | Go | Go | Go | Go |
| **协议** | HTTP/1.1, HTTP/2, TCP, UDP, gRPC | HTTP, GraphQL, TCP, gRPC | HTTP/1.1, HTTP/2, gRPC | HTTP/1-3, gRPC, MQTT | HTTP/1.1, HTTP/2, QUIC | HTTP, WebSocket, TCP |
| **配置方式** | YAML/TOML + 动态 Provider | Dashboard + API | 声明式 JSON | YAML + API | JSON 配置文件 | DB + `/reload` API |
| **热加载** | Provider Watcher 自动热加载 | Dashboard 推送 | 需重启（无状态） | API 动态更新 | 模块级热加载 | API 触发 reload |
| **服务发现** | Docker/K8s/Consul/Etcd/ZK | Consul/Etcd/K8s | DNS | 自定义 | 自定义 | 静态配置 + 探测 |
| **插件机制** | Go Plugin + Wasm + Middleware | Go Native Plugin (.so) | Go Plugin + Lua | Pipeline-Filter | Go Module 回调 | gin Middleware |
| **负载均衡** | WRR/Mirror/Sticky | RoundRobin/LeastConn | 内置 | RoundRobin/WeightedRandom/IPHash | WRR/WLC 等多种 | WeightedRR |
| **高可用** | 无状态多实例 | Redis 集群 | 无状态多实例 | Raft 共识 | 无状态多实例 | 无状态 + Nginx 接入 |
| **适用场景** | K8s 云原生环境 | 企业级 API 管理 | API 聚合/BFF | 流量编排 | 大规模七层 LB | 轻量级 API 代理 |

## 0x04 Oxy：HTTP 代理中间件库

[Oxy](https://github.com/vulcand/oxy) 是一个非常经典的 Go HTTP(s) 代理中间件库，另一个负载均衡网关 [vulcand](https://github.com/vulcand/vulcand) 也基于此库实现反向代理引擎。Oxy 围绕原生 `net/http` 库，通过装饰器模式构建功能丰富的代理流水线。详细的分析见 [HTTP(s) 代理中间件库：Oxy](https://pandaychen.github.io/2020/12/16/ANOTHER-GOLANG-HTTP-GATEWAY-OXY-ANALYSIS/)

本章节简单小结下该组件

#### 核心组件

Oxy 的组件全部实现了 `http.Handler` 接口，可以通过嵌套组合构建复杂的代理流水线：

| 组件 | 职责 | 说明 |
|------|------|------|
| **Forward** | 反向代理转发 | 将请求转发到远程后端，支持 HTTP 和 WebSocket，底层使用 `httputil.ReverseProxy` |
| **RoundRobin** | 负载均衡 | 轮询策略将请求分发到多个后端，支持权重和动态增删节点 |
| **Buffer** | 请求缓冲与重试 | 缓冲请求 Body，在网络错误时自动重试，表达式驱动的重试条件 |
| **Stream** | 流式转发 | 直通模式，支持 chunked encoding 和可配置的 flush 间隔 |
| **Circuit Breaker** | 熔断器 | Hystrix 风格的熔断，基于表达式触发（如错误率阈值），支持 tripped/standby/recovery 三态 |
| **Connlimit** | 并发连接限制 | 限制同时并发的连接数，按来源 IP 或自定义 key 统计 |
| **Ratelimit** | 速率限制 | 基于令牌桶算法的限流，支持按 IP / Header 等维度限流 |
| **Trace** | 请求追踪 | 结构化的请求和响应日志记录 |

#### 装饰器模式与中间件链

Oxy 的设计精髓在于：每个组件都是 `http.Handler`，通过层层嵌套（装饰器模式）构建完整的代理流水线。外层组件包裹内层组件，请求从外到内传递，响应从内到外返回：

```mermaid
graph LR
    Client -->|request| CL["Connlimit"]
    CL --> RL["Ratelimit"]
    RL --> CB["CircuitBreaker"]
    CB --> BUF["Buffer（重试）"]
    BUF --> LB["RoundRobin（负载均衡）"]
    LB --> FWD["Forward（转发）"]
    FWD --> Backend1
    FWD --> Backend2
    FWD --> Backend3
```

代码层面的组合方式非常直观：

```golang
fwd, _ := forward.New()

lb, _ := roundrobin.New(fwd)
lb.UpsertServer(url1)
lb.UpsertServer(url2)

// Buffer 包裹 LB，在网络错误时自动重试（最多 2 次）
buf, _ := buffer.New(lb, buffer.Retry(`IsNetworkError() && Attempts() < 2`))

// 限流包裹 Buffer
rl, _ := ratelimit.New(buf, ratelimit.Rate{
    Period:  time.Second,
    Average: 100,
    Burst:   200,
})

// 最终 rl 作为 http.Handler 提供服务
s := &http.Server{Addr: ":8080", Handler: rl}
s.ListenAndServe()
```

这种设计的优势在于：
- 每个组件职责单一，实现简洁
- 组件之间通过标准 `http.Handler` 接口解耦
- 可以按需自由组合，增删组件不影响其他部分
- 新增自定义中间件只需实现 `http.Handler` 接口

#### Forward 组件核心实现

Forward 是 Oxy 的基础转发组件，封装了 HTTP 和 WebSocket 两种转发实现。核心结构 `httpForwarder` 在最终调用 `httputil.ReverseProxy` 前做了大量定制：

```golang
type httpForwarder struct {
    roundTripper    http.RoundTripper  // 用于转发的 Transport，默认 http.DefaultTransport
    rewriter        ReqRewriter        // 请求改写器
    passHost        bool               // 是否透传客户端 Host
    flushInterval   time.Duration      // 流式刷新间隔
    modifyResponse  func(*http.Response) error  // 响应改写回调
    bufferPool      httputil.BufferPool         // 缓冲池复用
}
```

`ServeHTTP` 流程：先判断是否是 WebSocket 请求（通过检查 `Connection: upgrade` 和 `Upgrade: websocket` 头），然后分别走 HTTP 或 WebSocket 转发路径。HTTP 转发路径最终构造 `httputil.ReverseProxy` 并调用其 `ServeHTTP`

## 0x05 martian 库
笔者项目中使用 martian 构建 MITM 代理功能，参考 [martian](https://github.com/google/martian/blob/master/cmd/proxy/main.go) 的示例代码构建一个代理程序；KrakenD 使用了 [gin](https://gin-gonic.github.io/gin/) 作为 `http(s)` 的 route engine，使用了 google 发布的 [Martian](https://github.com/google/martian) 作为 proxy engine，此库很值得一读，它的描述如下：

```text
Martian Proxy is a programmable HTTP proxy designed to be used for testing.
Martian is a great tool to use if you want to:
Verify that all (or some subset) of requests are secure
Mock external services at the network layer
Inject headers, modify cookies or perform other mutations of HTTP requests and responses
Verify that pingbacks happen when you think they should
Unwrap encrypted traffic (requires install of CA certificate in browser)
By taking advantage of Go cross-compilation, Martian can be deployed anywhere that Go can target.
Martian can also be included into any Go program and used as a library
```


通过下面的方式来快速实现一个 proxy：

```BASH
go get github.com/google/martian/
go install github.com/google/martian/cmd/proxy
$GOPATH/bin/proxy -addr=:9999 -api-addr=:9898
#By default, Martian will be running on port 8080, and the Martian API will be running on 8181 . The port can be specified via flags:
```

Martian 支持强大的配置，如在 proxy 的过程中，来修改 request 和 response，可以参考此文档 [Modifier Reference](https://github.com/google/martian/wiki/Modifier-Reference)

```JSON
{
    "header.Modifier": {
      "scope": ["response"],
      "name": "Test-Header",
      "value": "true"
    }
  }
{
    "querystring.Modifier": {
      "scope": ["request", "response"],
      "name": "foo",
      "value": "bar"
    }
  }
{
    "url.Modifier": {
      "scope": ["request"],
      "scheme": "https",
      "host": "www.google.com",
      "path": "/proxy",
      "query": "testing=true"
    }
  }
{
    "body.Modifier": {
      "scope": ["request", "response"],
      "contentType": "text/plain; charset=utf-8",
      "body": "TWFydGlhbiBpcyBhd2Vzb21lIQ=="
    }
  }
```

## 0x06 基于 Golang 高性能网关技术总结

本节从业界开源 Go 网关的实现中提炼出共性的架构模式和核心技术点

#### 核心模块（必要）

一个功能完备的 Go 网关通常需要以下核心模块：

```mermaid
graph TB
    subgraph dataPlane ["数据平面（Data Plane）"]
        EP["EntryPoint<br/>入口监听"]
        RT["Router<br/>路由匹配"]
        MW["Middleware Chain<br/>中间件链"]
        LB["Load Balancer<br/>负载均衡"]
        FWD["Forwarder<br/>转发引擎"]
    end

    subgraph controlPlane ["控制平面（Control Plane）"]
        CFG["Config Manager<br/>配置管理"]
        SD["Service Discovery<br/>服务发现"]
        HC["Health Check<br/>健康检查"]
        PLUGIN["Plugin System<br/>插件系统"]
        OBS["Observability<br/>可观测性"]
    end

    EP --> RT --> MW --> LB --> FWD
    SD --> LB
    HC --> SD
    CFG -->|"动态更新"| RT
    CFG -->|"动态更新"| MW
    PLUGIN -->|"注入"| MW
    OBS -->|"采集"| FWD
    OBS -->|"采集"| MW
```

各模块的职责和常见实现如下：

**1. EntryPoint（入口监听）**

负责监听网络端口、接收连接。高性能网关通常：
- 支持多端口监听（HTTP `:80`、HTTPS `:443` 同时服务）
- 使用 `SO_REUSEPORT` 允许多个 goroutine/进程绑定同一端口，由内核做连接级负载均衡
- TLS 终止在 EntryPoint 层完成，支持 SNI 路由和 ACME 自动证书管理
- Traefik 的 `EntryPoint` 是典型实现，每个端口对应一个 `EntryPoint`

**2. Router（路由匹配）**

将入站请求路由到正确的处理链。Go 网关常见的路由实现：
- **Radix Tree（前缀树）**：高效的路径匹配，`gin` 和 `httprouter` 均采用此方案
- **规则引擎**：Traefik 支持 `Host()` / `Path()` / `PathPrefix()` / `Headers()` 等规则组合
- **优先级排序**：多条规则匹配时按优先级选择，最长前缀优先或显式指定优先级
- 路由模块应支持动态更新，配置变更后无需重启即可生效

**3. Middleware Chain（中间件链）**

网关的可扩展性核心，所有横切关注点（认证、限流、日志等）均以中间件形式注入。Go 语言中经典的中间件链模式为 `func(http.Handler) http.Handler`，请求依次经过中间件后到达核心处理逻辑，响应按反方向返回。常见的内置中间件：
- 认证鉴权（JWT / OAuth2 / BasicAuth）
- 限流熔断（令牌桶 / 滑动窗口 / Hystrix 模式）
- 请求改写（Header 注入 / Path 重写 / Body 转换）
- 跨域处理（CORS）
- 压缩（gzip）
- 访问日志

**4. Load Balancer（负载均衡）**

从可用的后端节点中选择一个转发请求。常见算法：

| 算法 | 特点 | 适用场景 |
|------|------|---------|
| Round Robin | 简单轮询 | 后端节点性能一致 |
| Weighted Round Robin | 带权轮询，Nginx 平滑加权算法 | 后端节点性能不一致 |
| Least Connections | 选择当前连接数最少的节点 | 长连接场景 |
| Consistent Hash | 一致性哈希 | 需要会话保持或缓存亲和 |
| P2C (Power of 2 Choices) | 随机选 2 个取负载低的 | 大规模集群，如 Kratos/gRPC |
| Random | 随机选择 | 简单场景 |

**5. Forwarder / Proxy（转发引擎）**

实际执行请求转发的模块。Go 网关中通常基于 `httputil.ReverseProxy` 或自定义 `http.RoundTripper` 实现：
- `Director`：在转发前修改请求（URL/Host/Header）
- `Transport`：底层连接管理和连接池
- `ModifyResponse`：在返回前修改响应
- `ErrorHandler`：处理后端不可达等错误

**6. Config Manager（配置管理）**

管理网关的路由规则、中间件配置、后端列表等。详见下文「配置实现」小节

**7. Service Discovery（服务发现）**

从注册中心获取后端服务节点列表。常见对接方式：
- Consul / Etcd / ZooKeeper Watch 机制
- Kubernetes Endpoints/EndpointSlices API
- DNS SRV 记录
- 静态配置 + 健康检查

**8. Health Check（健康检查）**

确保流量只发往健康节点。分为：
- **主动健康检查**：网关定时向后端发送探测请求（TCP 连接 / HTTP GET），超时或返回非 2xx 则标记为不健康
- **被动健康检查**：统计转发请求的错误率和延迟，超过阈值时自动摘除节点

**9. Plugin System（插件系统）**

业界 Go 网关的插件实现方式主要有：
- **Go Native Plugin**（`.so` 共享库）：Tyk 采用此方案，需 CGO 编译，跨平台限制多
- **Go Plugin + Yaegi 解释器**：Traefik 使用 [Yaegi](https://github.com/traefik/yaegi) 动态解释执行 Go 代码
- **Wasm 插件**：APISIX / Easegress 支持，隔离性好、跨语言
- **Pipeline-Filter 模式**：Easegress 的方案，每个 Filter 是独立模块
- **脚本引擎**：Lua (OpenResty) / JavaScript / Expr 表达式

**10. Observability（可观测性）**

- **Metrics**：暴露 Prometheus 格式的指标（请求计数、延迟直方图、错误率、连接池状态等）
- **Tracing**：集成 OpenTelemetry / Jaeger / Zipkin，传递 Trace Context
- **Access Log**：结构化访问日志，记录请求路径、状态码、耗时、上游节点等

#### 模块之间的联动

一次完整的请求处理流程涉及上述模块的协同工作：

```mermaid
sequenceDiagram
    participant Client
    participant EP as EntryPoint
    participant RT as Router
    participant MW as Middleware
    participant LB as LoadBalancer
    participant SD as ServiceDiscovery
    participant HC as HealthCheck
    participant FWD as Forwarder
    participant BE as Backend

    Client->>EP: TCP/TLS 连接
    EP->>RT: 解析请求, 匹配路由规则
    RT->>MW: 进入中间件链（认证->限流->改写...）
    MW->>LB: 请求负载均衡选择后端
    LB->>SD: 获取健康节点列表
    SD->>HC: 过滤不健康节点
    HC-->>LB: 返回可用节点
    LB->>FWD: 选定 Backend, 转发请求
    FWD->>BE: HTTP RoundTrip
    BE-->>FWD: 响应
    FWD-->>MW: ModifyResponse
    MW-->>RT: 后置中间件处理
    RT-->>EP: 写入响应
    EP-->>Client: 返回响应
```

配置变更的传播路径：当配置中心（如 Etcd/Consul/K8s）发生变更时，Config Manager 通过 Watch 机制感知变更，然后原子地更新 Router 的路由表、Middleware 链和 LB 的后端列表。Traefik 的 Provider 机制是这一模式的典型实现。

#### 配置实现

##### 前后端配置映射

网关配置通常分为两层：
- **前端配置（面向用户）**：YAML / JSON / TOML 文件、Dashboard UI、Kubernetes CRD
- **后端运行时结构体**：Go struct，直接用于路由匹配和请求处理

映射过程一般为：配置文件 → 反序列化为 Go struct → 校验 → 构建运行时对象（Router/Middleware/Service）。以 Traefik 为例，一个路由的配置到运行时的映射：

```yaml
# traefik 动态配置（YAML）
http:
  routers:
    my-router:
      rule: "Host(`example.com`) && PathPrefix(`/api`)"
      service: my-service
      middlewares:
        - rate-limit
  services:
    my-service:
      loadBalancer:
        servers:
          - url: "http://10.0.0.1:8080"
          - url: "http://10.0.0.2:8080"
```

Traefik 将上述 YAML 反序列化为 `dynamic.Configuration` 结构体，然后由 `RouterManager` 编译路由规则、`ServiceManager` 构建负载均衡器、`MiddlewareManager` 实例化中间件链。

##### 高效热重启方案对比

在高并发场景下，如何实现配置变更不中断服务是网关的核心难题：

```mermaid
graph TB
    subgraph schemeA ["方案 A: nginx -s reload"]
        A1["Master 收到 SIGHUP"] --> A2["Fork 新 Worker"]
        A2 --> A3["旧 Worker 处理完存量连接后退出"]
    end

    subgraph schemeB ["方案 B: Go tableflip/endless"]
        B1["收到 SIGHUP"] --> B2["Fork 新进程, 继承 Listener FD"]
        B2 --> B3["新进程 Ready 后旧进程 Graceful Shutdown"]
    end

    subgraph schemeC ["方案 C: Provider + Watcher"]
        C1["Provider Watch 配置源"] --> C2["检测到变更"]
        C2 --> C3["原子替换运行时对象（Router/MW/Service）"]
        C3 --> C4["进程不重启, 零中断"]
    end
```

| 方案 | 原理 | 优点 | 缺点 | 代表 |
|------|------|------|------|------|
| `nginx -s reload` | Master 进程 fork 新 Worker，旧 Worker drain | 成熟可靠 | reload 期间新旧 Worker 共存，频繁 reload 有性能损耗，长连接会断开 | Nginx |
| `tableflip` / `endless` | 新进程继承 Listener FD，接管流量 | 真正的零停机重启 | 需要进程级重启，状态迁移复杂 | Caddy、自研网关 |
| Provider + Watcher | Watch 配置源变更，原子替换运行时对象 | 无需重启进程，毫秒级生效 | 实现复杂度高，需保证并发安全 | Traefik、Envoy (xDS) |
| Atomic Config Swap | `atomic.Value` 存储配置指针，读用 `Load()`，更新用 `Store()` | 读零锁开销，更新原子化 | 仅适合配置粒度的更新 | 大量 Go 网关 |

举例，如Go 中的 Atomic Config Swap 实现模式：

```golang
type GatewayConfig struct {
    routes      atomic.Value // 存储 *RouteTable
    middlewares atomic.Value // 存储 []Middleware
}

func (g *GatewayConfig) UpdateRoutes(newRoutes *RouteTable) {
    g.routes.Store(newRoutes)
}

func (g *GatewayConfig) GetRoutes() *RouteTable {
    return g.routes.Load().(*RouteTable)
}
```

关于 Nginx reload 的性能问题及 Upsync 动态路由方案，可参考笔者的文章：[Nginx 容器动态流量管理方案：Upsync](https://pandaychen.github.io/2021/01/03/ANOTHER-GRACEFUL-NGINX-CONFIG-RELOAD-METHOD/)

#### 转发高性能与高并发

Go 网关要实现高性能转发，需要在以下几个层面做优化：

**1. http.Transport 连接池调优**

前文已介绍关键参数。补充两个常见的性能陷阱：
- 默认 `MaxIdleConnsPerHost = 2`：在网关到固定后端的场景下，大量请求会因为连接池耗尽而排队等待或新建连接
- 未设置 `ResponseHeaderTimeout`：后端 hang 住时，网关的 goroutine 会永久阻塞

**2. `io.Copy` / FlushWriter 流式转发**

`httputil.ReverseProxy` 内部使用 `io.Copy` 将后端响应流式写入客户端连接。对于大文件下载或 SSE（Server-Sent Events）场景，需要设置 `FlushInterval` 确保数据及时刷出：

```golang
proxy := &httputil.ReverseProxy{
    Director:      director,
    FlushInterval: 100 * time.Millisecond, // SSE 场景建议 100ms
}
```

**3. sync.Pool 缓冲池复用**

`httputil.ReverseProxy` 支持 `BufferPool` 接口，通过 `sync.Pool` 复用 `[]byte` 缓冲区，减少 GC 压力：

```golang
type bufferPool struct {
    pool sync.Pool
}

func (b *bufferPool) Get() []byte {
    buf := b.pool.Get()
    if buf == nil {
        return make([]byte, 32*1024)
    }
    return buf.([]byte)
}

func (b *bufferPool) Put(buf []byte) {
    b.pool.Put(buf)
}

proxy.BufferPool = &bufferPool{}
```

**4. Context 超时传递**

网关作为调用链的入口，应当正确传递和衔接超时：
- 客户端请求的 `context.Context` 应传递给后端请求
- 配置合理的 `ReadTimeout` / `WriteTimeout` / `IdleTimeout`
- 使用 `context.WithTimeout` 为每次后端调用设置独立超时

**5. Go Runtime 调优**

- `GOMAXPROCS`：容器环境下使用 [automaxprocs](https://github.com/uber-go/automaxprocs) 自动适配 cgroup CPU 限制
- GC 调优：`GOGC` 默认 `100`，高吞吐场景可适当调大（如 `200~400`）减少 GC 频率；Go 1.19+ 可使用 `GOMEMLIMIT` 设置内存软上限
- 避免不必要的内存分配：复用对象、使用 `sync.Pool`、避免 `[]byte` 和 `string` 频繁互转

**6. Kernel 层面优化**

- `SO_REUSEPORT`：多个 goroutine/进程绑定同一端口，内核级负载均衡，避免 accept 锁竞争
- 调大 `net.core.somaxconn` 和 `net.ipv4.tcp_max_syn_backlog`
- 开启 TCP Fast Open (`net.ipv4.tcp_fastopen = 3`)
- 调整文件描述符上限 `ulimit -n`

#### 其他知识点

**1. 优雅关停（Graceful Shutdown）**

Go 1.8+ 的 `http.Server` 提供了 `Shutdown(ctx)` 方法：

```golang
srv := &http.Server{Addr: ":8080", Handler: handler}

go func() {
    if err := srv.ListenAndServe(); err != http.ErrServerClosed {
        log.Fatal(err)
    }
}()

quit := make(chan os.Signal, 1)
signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
<-quit

ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()
srv.Shutdown(ctx)
```

**2. TLS 终止与 SNI 路由**

网关在 EntryPoint 层进行 TLS 终止，对后端使用明文 HTTP 通信。通过 SNI（Server Name Indication）可以在同一个 443 端口上根据客户端请求的域名选择不同的证书和路由规则。Go 的 `tls.Config.GetCertificate` 回调可以实现动态证书选择。

**3. WebSocket / gRPC / HTTP2 代理**

- **WebSocket**：需要检测 `Connection: Upgrade` + `Upgrade: websocket` 头，走专门的双向流转发逻辑（Oxy 的 Forward 组件已支持）
- **gRPC**：本质是 HTTP/2 上的流式调用，`httputil.ReverseProxy` 在 Go 1.20+ 已较好支持 HTTP/2 代理。也可使用 `google.golang.org/grpc` 的 `TransparentHandler`
- **HTTP/2**：需在 `http.Transport` 中配置 `ForceAttemptHTTP2: true`

**4. 灰度发布与流量染色**

网关通过 Header 标记（如 `X-Canary: true`）或路由规则实现流量拆分：
- 按百分比拆分（如 5% 流量到新版本）
- 按 Header/Cookie 匹配（指定用户走灰度）
- 按来源 IP 拆分

**5. 分布式链路追踪集成**

网关作为入口节点，负责：
- 生成或提取 Trace ID（从 `traceparent` / `X-Request-Id` 等 Header）
- 创建 Root Span 并注入上下文
- 将 Trace Context 透传给后端（通过 HTTP Header）
- 记录网关层面的 Span（路由匹配耗时、中间件执行耗时、后端调用耗时等）

## 0x07 典型案例分析：Easegress

本节选择 [Easegress](https://github.com/easegress-io/easegress) 作为典型案例进行分析

#### 为什么选择 Easegress

- **纯 Go 实现**
- **Pipeline-Filter** 架构模式，每个 Filter 是独立可插拔组件，代码可读性高
- **功能完整**：HTTP/gRPC/WebSocket/MQTT 代理、负载均衡、熔断限流
- **内置 Raft 共识**实现高可用，无需外部依赖

#### 整体架构

```mermaid
graph TB
    subgraph cluster ["Easegress 集群"]
        subgraph node1 ["节点 1（Leader）"]
            RAFT1["Raft Module"]
            STORE1["Object Store"]
            TC1["Traffic Controller"]
        end

        subgraph node2 ["节点 2（Follower）"]
            RAFT2["Raft Module"]
            STORE2["Object Store"]
            TC2["Traffic Controller"]
        end

        RAFT1 <-->|"日志复制"| RAFT2
    end

    subgraph trafficFlow ["流量处理"]
        HS["HTTPServer<br/>（入口监听 + 路由）"]
        PL["Pipeline<br/>（Filter 编排）"]
        F1["Filter: RateLimiter"]
        F2["Filter: Validator"]
        F3["Filter: RequestAdaptor"]
        F4["Filter: Proxy"]
    end

    Client --> HS
    HS -->|"路由匹配"| PL
    PL --> F1 --> F2 --> F3 --> F4
    F4 --> Backend

    TC1 --> HS
    STORE1 -->|"配置同步"| TC1
```

Easegress 的架构分为两个层面：
- **集群层**：多个 Easegress 节点通过 Raft 协议选举 Leader、同步配置。配置写入 Leader 后通过日志复制扩散到所有 Follower
- **流量层**：每个节点上的 Traffic Controller 管理 HTTPServer 和 Pipeline 对象，处理实际流量

#### 核心概念

**1. HTTPServer**

HTTPServer 是流量入口，负责端口监听和路由匹配。每个 HTTPServer 可以绑定多个路由规则，将请求分发到不同的 Pipeline：

```yaml
kind: HTTPServer
name: server-demo
port: 10080
keepAlive: true
https: false
rules:
  - paths:
    - pathPrefix: /api/v1
      backend: pipeline-demo
    - pathPrefix: /api/v2
      backend: pipeline-v2
```

**2. Pipeline**

Pipeline 是 Easegress 的核心处理单元，它按顺序编排 Filter 来处理请求。Pipeline 支持：
- 顺序执行 Filter
- `JumpIf` 条件分支：根据 Filter 返回结果跳转到指定 Filter 或直接结束
- 内置 `END` 终止节点

```yaml
kind: Pipeline
name: pipeline-demo
flow:
  - filter: rate-limiter
    jumpIf:
      LIMITED: END
  - filter: validator
    jumpIf:
      INVALID: END
  - filter: proxy

filters:
  - name: rate-limiter
    kind: RateLimiter
    policies:
      - name: default
        limitForPeriod: 100
        limitRefreshPeriod: 1s
  - name: validator
    kind: Validator
    headers:
      Content-Type:
        values: ["application/json"]
  - name: proxy
    kind: Proxy
    pools:
      - servers:
        - url: http://127.0.0.1:9091
        - url: http://127.0.0.1:9092
        loadBalance:
          policy: roundRobin
```

**3. Filter**

Filter 是最小的处理单元，每个 Filter 实现一个独立的功能（限流、认证、转发等）。Easegress 内置了丰富的 Filter：

| 类型 | Filter | 功能 |
|------|--------|------|
| 流量治理 | RateLimiter, CircuitBreaker, TimeLimiter, Retry | 限流、熔断、超时、重试 |
| 代理转发 | Proxy, GRPCProxy, WebSocketProxy, MQTTProxy | 多协议代理 |
| 请求处理 | RequestAdaptor, ResponseAdaptor, RequestBuilder | 请求/响应改写 |
| 安全认证 | Validator, OIDCAdaptor, OPAFilter, CORSAdaptor | 认证、鉴权、CORS |
| 可观测性 | Tracing（集成 OpenTelemetry） | 链路追踪 |

#### 请求处理流程

```mermaid
sequenceDiagram
    participant C as Client
    participant HS as HTTPServer
    participant PL as Pipeline
    participant F1 as RateLimiter
    participant F2 as Validator
    participant F3 as Proxy
    participant BE as Backend

    C->>HS: HTTP Request
    HS->>HS: 匹配路由规则（pathPrefix/headers等）
    HS->>PL: 分发到对应 Pipeline
    PL->>F1: 执行 RateLimiter
    alt 限流触发
        F1-->>PL: 返回 LIMITED
        PL-->>HS: JumpIf LIMITED -> END
        HS-->>C: 429 Too Many Requests
    else 通过
        F1-->>PL: 返回 OK
        PL->>F2: 执行 Validator
        alt 校验失败
            F2-->>PL: 返回 INVALID
            PL-->>HS: JumpIf INVALID -> END
            HS-->>C: 400 Bad Request
        else 校验通过
            F2-->>PL: 返回 OK
            PL->>F3: 执行 Proxy
            F3->>BE: 转发请求（负载均衡选节点）
            BE-->>F3: 响应
            F3-->>PL: 返回响应
            PL-->>HS: Pipeline 执行完毕
            HS-->>C: 返回响应
        end
    end
```

#### 配置管理与热加载

Easegress 的配置管理有以下特点：

- **声明式配置**：所有对象（HTTPServer/Pipeline/Filter）均通过 YAML 声明
- **API 驱动更新**：通过 RESTful API（`egctl` 命令行或 HTTP 接口）创建/更新/删除对象
- **Raft 同步**：配置变更写入 Leader 节点后，通过 Raft 日志复制同步到所有节点
- **实时生效**：配置变更后 Traffic Controller 重新构建受影响的 Pipeline，无需重启进程

```bash
# 通过 egctl 创建/更新配置
egctl create -f pipeline-demo.yaml

# 查看对象状态
egctl get pipeline pipeline-demo

# 动态更新 Pipeline
egctl apply -f pipeline-demo-v2.yaml
```

#### 高可用（Raft）设计

Easegress 内置 Raft 共识算法实现集群高可用：

- **Leader 选举**：集群启动后通过 Raft 选举出 Leader，只有 Leader 处理写请求（配置变更）
- **日志复制**：配置变更作为 Raft Log Entry 复制到多数节点后才确认成功
- **故障恢复**：Leader 宕机后其余节点自动重新选举，新 Leader 继承完整的配置状态
- **读写分离**：所有节点都可以处理流量（读），只有 Leader 处理配置变更（写）

这种设计使得 Easegress 不依赖外部的 Etcd / Redis 等组件即可实现集群配置同步和高可用，部署和运维更加简单

#### 与核心模块的映射

将 Easegress 的组件映射到前文总结的网关核心模块：

| 核心模块 | Easegress 对应 |
|---------|---------------|
| EntryPoint | HTTPServer（端口监听） |
| Router | HTTPServer 的 rules 配置（路由匹配） |
| Middleware Chain | Pipeline + Filter 链 |
| Load Balancer | Proxy Filter 内的 loadBalance 策略 |
| Forwarder | Proxy / GRPCProxy / WebSocketProxy Filter |
| Config Manager | Raft + Object Store + egctl |
| Service Discovery | Proxy Filter 的 serversTags + 自定义 Filter |
| Health Check | Proxy Filter 内置健康检查 |
| Plugin System | 自定义 Filter（实现 Filter 接口） |
| Observability | Tracing Filter + 内置 Metrics |

## 0x08 参考

- [Proxy route to another backend](https://github.com/gin-gonic/gin/issues/686)
- [A simple reverse proxy in Go using Gin](https://le-gall.bzh/post/go/a-reverse-proxy-in-go-using-gin/)
- [网关选择](https://chunlife.top/2018/09/22/%E7%BD%91%E5%85%B3%E9%80%89%E6%8B%A9/)
- [开源 API 网关大全 20 款](https://www.iamle.com/archives/2591.html)
- [Traefik Architecture and Source Code Analysis](https://zhoukuncheng.github.io/posts/traefik-architecture-and-source-code-analysis/)
- [KrakenD Execution Flow Design](https://www.krakend.io/docs/design/execution-flow/)
- [Tyk Middleware Pipeline and Chain](https://deepwiki.com/TykTechnologies/tyk/5.1-middleware-pipeline-and-chain)
- [Easegress Pipeline Explained](https://megaease.cn/docs/easegress/02.tutorials/2.3.pipeline-explained/)
- [Easegress Filters Reference](https://megaease.cn/docs/easegress/07.reference/7.02.filters/)
- [Cloudflare tableflip - Graceful process rets](https://github.com/cloudflare/tableflip)
- [fvbock/endless - Zero downtime restarts for Go servers](https://github.com/fvbock/endless)
- [uber-go/automaxprocs](https://github.com/uber-go/automaxprocs)

转载请注明出处，本文采用 [CC4.0](http://creativecommons.org/licenses/by-nc-nd/4.0/) 协议授权

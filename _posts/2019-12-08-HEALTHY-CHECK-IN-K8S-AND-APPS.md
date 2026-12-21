---
layout:     post
title:      Kubernetes 之旅（二）：健康检查
subtitle:   健康检查与探针的应用
date:       2019-12-08
author:     pandaychen
header-img: img/golang-horse-fly.png
catalog: true
tags:
    - Kubernetes
---


##  0x00  前言

健康检查（HealthCheck）机制用于检测后端服务节点是否正常工作，通常应用于负载均衡下的业务，如果后端节点的状态探测异常，将会把该实例下线，保证服务的可用性。本文涵盖以下内容：

1. Kubernetes 三种探针（Liveness / Readiness / Startup）的原理与区别
2. 探针的四种检测机制与配置参数详解
3. 基于 gin 框架的 HTTP 服务探针实战示例（含完整 Go 代码 + Deployment YAML）
4. Kubernetes Pod 优雅退出的完整流程
5. 探针使用的最佳实践与常见陷阱
6. gRPC 服务的健康检查（含 K8s 1.24+ 原生 gRPC 探针）
7. Consul 的健康检查集成

服务的健康检测一般是指检测服务是否正常运行：

- 是否存在，因为程序逻辑错误或者 OOM 等进程不存在
- 存在是否可以正常的响应请求，尽管进程存在但可能因为请求量过大或者程序逻辑错误，导致服务 HANG 住，无法正常对外请求

健康检查的要素有如下几点：
- 后端服务信息（如 `ip:port`）、协议及发送健康检查的数据
- 健康检查所使用的协议以及发送的数据（比如 HTTP 协议的话检查所访问的 url path、HTTP method、认证信息等，TCP 协议的话可能是发送特定的数据表示请求做健康检查等）
- 判断服务健康的依据：
  - 基本的连通性
  - 响应的内容，比如表示服务健康的 HTTP 响应状态码是哪些，响应的 body 内容需要包含什么内容等
  - 不健康的策略：检查不通过几次算服务不健康（对于 Connection Refused 错误一般建议直接标记为不健康而不是等几次失败再标记为不健康）、以及健康恢复的策略、从不健康到健康需要通过几次检查才算恢复健康
- 健康检查的间隔，健康检查太频繁可能会影响被检查的服务，间隔太长可能会失去健康检查的意义无法及时探查到不健康的状态
- 超时，健康检查的请求也需要设置超时

##  0x01	Kubernetes 的三种探针

Kubernetes 服务的主动健康检查机制是通过健康探针来实现的。自 Kubernetes 1.16 起，提供了三种探针：

#### 就绪探针（Readiness Probe）

在 Pod 启动时，Kubelet 使用 Readiness Probe（就绪探针）来确定容器是否已经就绪可以接受流量。只有当 Pod 中的容器都处于就绪状态时 Kubelet 才会认定该 Pod 处于就绪状态。该信号的作用是控制哪些 Pod 应该作为 Service 的后端。如果 Pod 处于非就绪状态，那么它们将会被从 Service 的 Load Balancer 中移除

![readinessprobe](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/google-kubernetes-probe-readiness6ktf.gif)

很常见的一个场景：某个服务刚启动，需要做一系列的初始化工作（比如初始化 MySQL/Redis/Kafka 等连接），需要一些时间，而这段时间里不希望 Kubernetes 把流量导入到这些还未初始化完成的 Pod 上。所以就绪探针非常适合这种场景，只有 Pod 就绪后 Kubernetes 才会把请求打过来，如果非就绪状态，这些 Pod 会从 Service 的 Load Balancer 中短暂移除

#### 存活探针（Liveness Probe）

在 Pod 运行中，Kubelet 使用 Liveness Probe（存活探针）来确定何时重启容器。例如，当应用程序处于运行状态但无法做进一步操作（如死锁），Liveness 探针将捕获到这种异常，重启处于该状态下的容器，使应用程序在存在 bug 的情况下依然能够继续运行下去

![livenessprobe](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/google-kubernetes-probe-livenessae14.gif)

#### 启动探针（Startup Probe）

Startup Probe（启动探针）是 Kubernetes 1.16 引入、1.20 GA 的探针类型，专门用于解决**慢启动应用**的问题。在 Startup Probe 成功之前，Kubelet 不会执行 Liveness 和 Readiness 探针，避免应用还在启动过程中就被 Liveness 探针杀掉

典型使用场景：
- Java Spring Boot 应用启动可能需要 30-60 秒
- 需要加载大量数据到内存的服务（如机器学习模型、缓存预热）
- 需要执行数据库迁移的服务

**Startup Probe vs `initialDelaySeconds`**：`initialDelaySeconds` 是一个固定的延迟值（需要开发者猜测启动时间），如果设得太短应用还没启动完就被杀，设得太长则浪费时间。Startup Probe 是动态检测的，一旦启动完成立即通过，既不会误杀也不会浪费等待时间。

```yaml
startupProbe:
  httpGet:
    path: /startupz
    port: 8080
  failureThreshold: 30    # 最多允许 30 次失败（30 * 10s = 300s = 5 分钟启动时间）
  periodSeconds: 10
```

#### 三种探针的协作关系

```mermaid
flowchart TD
    PodCreate["Pod 创建"] --> ContainerStart["容器启动"]
    ContainerStart --> StartupCheck{"Startup Probe"}
    StartupCheck -->|"失败且未超 failureThreshold"| StartupRetry["等待 periodSeconds 后重试"]
    StartupRetry --> StartupCheck
    StartupCheck -->|"超过 failureThreshold"| Kill["重启容器"]
    StartupCheck -->|"成功"| ProbesActive["Liveness + Readiness 开始工作"]
    ProbesActive --> LivenessCheck{"Liveness Probe"}
    ProbesActive --> ReadinessCheck{"Readiness Probe"}
    LivenessCheck -->|"成功"| LivenessOK["容器健康"]
    LivenessCheck -->|"失败超阈值"| RestartContainer["重启容器"]
    ReadinessCheck -->|"成功"| AddToService["加入 Service Endpoints"]
    ReadinessCheck -->|"失败"| RemoveFromService["从 Service Endpoints 移除"]
```

##  0x02  探针检测机制与配置参数

Kubernetes 提供了四种探针检测机制，可以用于上述三种探针中的任意一种：

#### 四种检测机制

| 机制 | YAML 字段 | 判定成功条件 | 适用场景 |
|------|-----------|-------------|----------|
| HTTP GET | `httpGet` | 返回 `200 <= status < 400` | HTTP/REST 服务 |
| TCP Socket | `tcpSocket` | TCP 连接建立成功 | 任何 TCP 服务（数据库、缓存、非 HTTP 服务） |
| Exec 命令 | `exec` | 命令退出码为 `0` | 需要自定义检查逻辑的服务 |
| gRPC | `grpc`（K8s 1.24+） | gRPC Health 协议返回 `SERVING` | gRPC 服务 |

每种机制的 YAML 配置示例：

```yaml
# 1. HTTP GET
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
    httpHeaders:
    - name: X-Custom-Header
      value: probe

# 2. TCP Socket
livenessProbe:
  tcpSocket:
    port: 3306

# 3. Exec 命令
livenessProbe:
  exec:
    command:
    - cat
    - /tmp/healthy

# 4. gRPC（K8s 1.24+）
livenessProbe:
  grpc:
    port: 50051
    service: "my.package.MyService"
```

#### 探针配置参数详解

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `initialDelaySeconds` | 0 | 容器启动后首次执行探针前的等待秒数 |
| `periodSeconds` | 10 | 探针执行间隔秒数 |
| `timeoutSeconds` | 1 | 探针超时秒数，超时视为失败 |
| `successThreshold` | 1 | 从失败状态转为成功所需的连续成功次数（Liveness/Startup 必须为 1） |
| `failureThreshold` | 3 | 连续失败多少次后触发动作（Liveness/Startup 重启容器，Readiness 移除 Endpoints） |

##  0x03  实战：gin-apiserver + 探针配置

本节以一个基于 gin 框架的 HTTP API 服务为例，演示如何实现三种探针端点，并配合完整的 Kubernetes Deployment YAML 进行部署

#### Go 服务代码

```go
package main

import (
	"context"
	"database/sql"
	"log"
	"net/http"
	"os"
	"os/signal"
	"sync/atomic"
	"syscall"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/go-redis/redis/v8"
	_ "github.com/go-sql-driver/mysql"
)

var (
	// 就绪状态标记，原子操作保证并发安全
	ready   atomic.Bool
	// 启动完成标记
	started atomic.Bool
)

var (
	db  *sql.DB
	rdb *redis.Client
)

func main() {
	r := gin.New()
	r.Use(gin.Recovery())

	// 业务路由
	r.GET("/api/v1/data", handleGetData)

	// 探针端点（独立于业务路由，不应加认证中间件）
	r.GET("/healthz", livenessHandler)
	r.GET("/readyz", readinessHandler)
	r.GET("/startupz", startupHandler)

	srv := &http.Server{Addr: ":8080", Handler: r}

	// 后台执行初始化
	go initialize()

	// 优雅退出
	go func() {
		sigCh := make(chan os.Signal, 1)
		signal.Notify(sigCh, syscall.SIGTERM, syscall.SIGINT)
		<-sigCh

		log.Println("received shutdown signal")

		// 先标记为未就绪，Kubernetes 会将 Pod 从 Service Endpoints 移除
		ready.Store(false)

		// 等待一段时间让 kube-proxy/iptables 规则更新传播
		time.Sleep(5 * time.Second)

		// 优雅关闭 HTTP 服务器，等待存量请求处理完毕
		ctx, cancel := context.WithTimeout(context.Background(), 15*time.Second)
		defer cancel()
		if err := srv.Shutdown(ctx); err != nil {
			log.Printf("server shutdown error: %v", err)
		}
	}()

	log.Println("server starting on :8080")
	if err := srv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
		log.Fatalf("listen error: %v", err)
	}
	log.Println("server exited")
}

// initialize 模拟服务启动时的初始化流程
func initialize() {
	log.Println("initializing...")

	// 连接 MySQL
	var err error
	db, err = sql.Open("mysql", os.Getenv("MYSQL_DSN"))
	if err != nil {
		log.Fatalf("mysql open error: %v", err)
	}
	db.SetMaxOpenConns(20)
	db.SetMaxIdleConns(10)
	for i := 0; i < 30; i++ {
		if err := db.Ping(); err == nil {
			break
		}
		time.Sleep(time.Second)
	}

	// 连接 Redis
	rdb = redis.NewClient(&redis.Options{
		Addr: os.Getenv("REDIS_ADDR"),
	})
	for i := 0; i < 30; i++ {
		if err := rdb.Ping(context.Background()).Err(); err == nil {
			break
		}
		time.Sleep(time.Second)
	}

	// 标记启动完成和就绪
	started.Store(true)
	ready.Store(true)
	log.Println("initialization completed, service is ready")
}

// livenessHandler - Liveness 探针
// 只检查进程内部状态，不依赖外部服务（避免外部故障导致级联重启）
func livenessHandler(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"status": "alive"})
}

// readinessHandler - Readiness 探针
// 检查外部依赖是否可用，不可用时从 Service 中摘除（但不重启）
func readinessHandler(c *gin.Context) {
	if !ready.Load() {
		c.JSON(http.StatusServiceUnavailable, gin.H{"status": "not ready"})
		return
	}
	// 检查 MySQL 连接
	if err := db.Ping(); err != nil {
		c.JSON(http.StatusServiceUnavailable, gin.H{
			"status": "not ready", "reason": "mysql unavailable",
		})
		return
	}
	// 检查 Redis 连接
	if err := rdb.Ping(c.Request.Context()).Err(); err != nil {
		c.JSON(http.StatusServiceUnavailable, gin.H{
			"status": "not ready", "reason": "redis unavailable",
		})
		return
	}
	c.JSON(http.StatusOK, gin.H{"status": "ready"})
}

// startupHandler - Startup 探针
// 检查初始化是否完成（配置加载、数据库迁移、缓存预热等）
func startupHandler(c *gin.Context) {
	if !started.Load() {
		c.JSON(http.StatusServiceUnavailable, gin.H{"status": "starting"})
		return
	}
	c.JSON(http.StatusOK, gin.H{"status": "started"})
}

func handleGetData(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"data": "hello"})
}
```

#### 完整 Deployment YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gin-apiserver
  labels:
    app: gin-apiserver
spec:
  replicas: 3
  selector:
    matchLabels:
      app: gin-apiserver
  template:
    metadata:
      labels:
        app: gin-apiserver
    spec:
      # 优雅退出等待时间，应大于 preStop sleep + 业务处理时间
      terminationGracePeriodSeconds: 30
      containers:
      - name: gin-apiserver
        image: your-registry/gin-apiserver:latest
        ports:
        - containerPort: 8080
          name: http
        env:
        - name: MYSQL_DSN
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: dsn
        - name: REDIS_ADDR
          value: "redis-svc:6379"
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 256Mi

        # Startup Probe：启动探针
        # 最多等待 30 * 10s = 300s（5 分钟）完成启动
        # 成功之前 Liveness/Readiness 不会执行
        startupProbe:
          httpGet:
            path: /startupz
            port: 8080
          periodSeconds: 10
          failureThreshold: 30
          timeoutSeconds: 3

        # Liveness Probe：存活探针
        # 只检查进程是否存活，不依赖外部服务
        # 连续 3 次失败（3 * 10s = 30s）后重启容器
        livenessProbe:
          httpGet:
            path: /healthz
            port: 8080
          periodSeconds: 10
          timeoutSeconds: 3
          failureThreshold: 3

        # Readiness Probe：就绪探针
        # 检查外部依赖，失败时从 Service Endpoints 移除
        # 恢复后自动加回，不会重启容器
        readinessProbe:
          httpGet:
            path: /readyz
            port: 8080
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 3
          successThreshold: 1

        lifecycle:
          preStop:
            exec:
              # 等待 5s 让 kube-proxy 更新 iptables 规则
              # 避免在 Endpoints 移除传播完成前就关闭连接
              command: ["sh", "-c", "sleep 5"]

---
apiVersion: v1
kind: Service
metadata:
  name: gin-apiserver
spec:
  selector:
    app: gin-apiserver
  ports:
  - port: 80
    targetPort: 8080
    name: http
```

##  0x04  Kubernetes 中的优雅退出

本小节详细介绍 Kubernetes 中的 Pod 优雅退出步骤，以及它与探针的配合关系

Kubernetes 终止一个完全健康的容器有很多原因，常见的有：
1. 滚动更新部署时，Kubernetes 会在启动新 Pod 时慢慢终止旧 Pod
2. 节点驱逐，Kubernetes 将终止该节点上的所有 Pod；如果节点资源不足，Kubernetes 将终止 Pod 以释放资源

优雅退出是 Kubernetes 在完全清理掉一个 Pod 之前，会发送信号通知 Pod 中的进程，并且预留了一个等待期。在这段时间，服务可以实现优雅退出：不再接受新连接，有序释放掉已存在的连接，保存相关的数据，完成剩下的收尾工作

facebook 开源的库 [grace](https://github.com/facebookarchive/grace) 可以实现 httpserver 的优雅退出

#### Pod 终止的 5 个步骤

1. Pod 被设置为**终止**状态，并从所有服务的端点列表中删除，此时 Pod 停止获得新的流量。在 Pod 中运行的容器不会受到影响

2. `preStop Hook` 被执行：`preStop Hook` 是一个特殊命令或 HTTP 请求，发送到 Pod 中的容器。如果应用程序在接收 `SIGTERM` 时没有正常关闭，可以使用此 Hook 来触发正常关闭。`preStop Hook` 是在不修改应用程序的情况下触发正常关闭的好方法

3. `SIGTERM` 信号被发送到 Pod：此时 Kubernetes 将向 Pod 中的容器发送 `SIGTERM` 信号，这个信号让容器知道它们很快就会被关闭。我们的代码应该监听此事件并在此时开始执行收尾工作、清理资源及优雅退出

4. Kubernetes 优雅等待期：此时 Kubernetes 等待指定的时间称为优雅终止等待期，默认情况为 `30` 秒（可以视程序的逻辑处理适当延长）。值得注意的是，这与 `preStop Hook` 和 `SIGTERM` 信号**并行**发生。Kubernetes 不会等待 `preStop Hook` 完成。如果应用程序完成关闭并在 `terminationGracePeriod` 完成之前退出，Kubernetes 会立即进入下一步

5. `SIGKILL` 信号被发送到 Pod，并删除 Pod：如果容器在优雅等待期结束后仍在运行，则会发送 `SIGKILL` 信号并强制删除。至此，Kubernetes 清理 Pod 的整个流程结束

#### 优雅退出与探针的时序关系

在生产环境中，优雅退出需要与探针配合才能真正做到零停机。以下时序图展示了 Pod 终止时各组件的协作过程：

```mermaid
sequenceDiagram
    participant K8s as Kubernetes
    participant EP as Endpoints Controller
    participant KP as kube-proxy
    participant Pod as Pod
    participant App as Application

    K8s->>Pod: 标记为 Terminating
    K8s->>EP: 从 Endpoints 中移除 Pod
    EP->>KP: 更新 iptables/IPVS 规则
    K8s->>Pod: 执行 preStop hook
    Note over Pod: preStop: sleep 5s<br/>等待 iptables 规则传播完成
    K8s->>App: 发送 SIGTERM
    App->>App: ready.Store(false)<br/>停止接受新连接
    App->>App: 等待存量请求处理完毕
    Note over K8s,App: terminationGracePeriodSeconds 倒计时
    App->>K8s: 进程正常退出
    K8s->>Pod: 如超时则 SIGKILL
```

为什么需要 `preStop: sleep 5s`？因为步骤 1（从 Endpoints 移除）和步骤 2（执行 preStop）是**并行**发生的。iptables 规则的更新需要时间传播到所有节点，如果应用在规则传播完成之前就关闭了，已经发出的请求会收到 Connection Refused。`sleep 5s` 给了 kube-proxy 足够的时间完成规则更新

##  0x05  探针最佳实践与常见陷阱

#### Liveness Probe 的危险性

**核心原则：Liveness 探针绝不应该依赖外部服务**。这是生产环境中最常见也最严重的探针配置错误

考虑以下场景：Liveness 探针检查 MySQL 连接，当 MySQL 发生短暂故障时：
1. 所有 Pod 的 Liveness 探针失败
2. Kubernetes 同时重启所有 Pod
3. 新 Pod 启动后 MySQL 仍然不可用，继续被重启
4. 形成**重启风暴**，服务完全不可用

正确做法：
- Liveness 只检查进程内部状态（如是否发生死锁、goroutine 泄漏等）
- 外部依赖的健康状态交给 Readiness 探针处理（失败只会从 Service 摘除，不会重启）
- 甚至可以不配置 Liveness 探针——如果你的应用不会出现进程存在但无法处理请求的情况

#### Readiness vs Liveness 的本质区别

| 对比项 | Liveness Probe | Readiness Probe |
|--------|---------------|-----------------|
| 失败后果 | **重启**容器（破坏性） | 从 Service Endpoints **移除**（非破坏性） |
| 恢复行为 | 容器重新创建和启动 | 恢复后**自动加回** Service |
| 检查范围 | 仅进程内部状态 | 可包含外部依赖（MySQL/Redis/下游服务） |
| 是否必须配置 | 可选（进程不会假死时可不配） | 强烈推荐 |

#### 常见配置错误

1. **`initialDelaySeconds` 猜不准启动时间**：慢启动应用应使用 Startup Probe 替代固定的 `initialDelaySeconds`。Startup Probe 成功后 Liveness/Readiness 才开始工作，既不会误杀也不会浪费等待时间

2. **`timeoutSeconds` 设置过短**：默认值 `1s` 对于需要检查数据库连接的 Readiness 探针可能不够，在高负载时数据库 Ping 可能超过 1 秒。建议 Readiness 探针的 `timeoutSeconds` 设为 `3-5s`

3. **Liveness 和 Readiness 使用相同端点**：这意味着外部依赖故障会同时触发容器重启，违背了上述"Liveness 不依赖外部服务"的原则。应该为两种探针实现不同的检查逻辑

4. **探针端点本身有性能问题**：探针处理函数不应包含耗时操作（如复杂的数据库查询）。建议使用简单的 Ping 或状态标志位检查

5. **忘记配置 Readiness 探针**：导致 Pod 还在初始化时就接收到流量，用户看到 `5xx` 错误

##  0x06  gRPC 服务的健康检查

对于 gRPC 服务，健康检查有其专门的协议和实现方式

#### 健康检查的方式

- 端口检测（TCP Socket），判断服务端口是否存活
- API（gRPC Health Checking Protocol），发出 gRPC 健康检查请求
- 执行命令（exec），使用 `grpc-health-probe` 工具
- K8s 1.24+ 原生 gRPC 探针

#### gRPC 健康检查协议

gRPC 中提供了标准的健康检查协议，[文档在此](https://github.com/grpc/grpc/blob/master/doc/health-checking.md)。服务需要实现 `Check` 和 `Watch` 两个方法。官方建议的 service name 格式如下：
> The suggested format of service name is package_names.ServiceName, such as grpc.health.v1.Health.

健康检查的协议定义如下：

```protobuf
syntax = "proto3";

package grpc.health.v1;

message HealthCheckRequest {
  string service = 1;
}

message HealthCheckResponse {
  enum ServingStatus {
    UNKNOWN = 0;
    SERVING = 1;
    NOT_SERVING = 2;
  }
  ServingStatus status = 1;
}

service Health {
  rpc Check(HealthCheckRequest) returns (HealthCheckResponse);
  rpc Watch(HealthCheckRequest) returns (stream HealthCheckResponse);
}
```

在后端逻辑的实现中，需要在 gRPC-Server 端实现这个健康检查的协议：

```go
import (
    "google.golang.org/grpc/health/grpc_health_v1"
)

type HealthService struct{}

func (h *HealthService) Check(ctx context.Context, req *grpc_health_v1.HealthCheckRequest) (*grpc_health_v1.HealthCheckResponse, error) {
    // 在实际中可以加入更复杂的健康检查策略
    return &grpc_health_v1.HealthCheckResponse{
        Status: grpc_health_v1.HealthCheckResponse_SERVING,
    }, nil
}

func main() {
    server := grpc.NewServer()
    grpc_health_v1.RegisterHealthServer(server, &HealthService{})
    // ...
}
```

客户端健康检查代码如下：

```go
import (
    healthpb "google.golang.org/grpc/health/grpc_health_v1"
)

healthClient := healthpb.NewHealthClient(conn)
req := &healthpb.HealthCheckRequest{
    Service: "grpc.health.v1.Health",
}

ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()
resp, err := healthClient.Check(ctx, req)
if err != nil {
    log.Printf("health check failed: %v", err)
    return
}
log.Printf("health check status: %v", resp.Status)
```

#### K8s 1.24+ 原生 gRPC 探针

自 Kubernetes 1.24 起，gRPC 探针作为内置功能正式 GA，**不再需要** `grpc-health-probe` 工具。可以直接在 YAML 中使用 `grpc` 字段配置探针：

```yaml
# K8s 1.24+ 原生 gRPC 探针（推荐）
spec:
  containers:
  - name: grpc-server
    image: your-registry/grpc-server:latest
    ports:
    - containerPort: 50051
    startupProbe:
      grpc:
        port: 50051
      failureThreshold: 30
      periodSeconds: 10
    livenessProbe:
      grpc:
        port: 50051
      periodSeconds: 10
      failureThreshold: 3
    readinessProbe:
      grpc:
        port: 50051
        service: "my.package.MyService"    # 可选，指定检查特定服务
      periodSeconds: 5
      failureThreshold: 3
```

与旧方式（需要 `grpc-health-probe` 工具）的对比：

| 对比项 | grpc-health-probe（旧） | 原生 gRPC 探针（K8s 1.24+） |
|--------|----------------------|--------------------------|
| 需要额外工具 | 是，需打包到镜像中 | 否，Kubelet 内置支持 |
| YAML 配置方式 | `exec.command` | `grpc.port` |
| 镜像体积影响 | 增加约 10MB | 无影响 |
| K8s 版本要求 | 任意版本 | 1.24+ |
| 服务端要求 | 实现 gRPC Health 协议 | 实现 gRPC Health 协议（相同） |

注意：无论使用哪种方式，gRPC 服务端都必须实现标准的 gRPC Health Checking Protocol

##  0x07  Consul 的健康检查支持

在微服务架构中，服务注册中心（如 Consul）也需要对注册的服务进行健康检查。比如在 [grpclb2consul](https://github.com/pandaychen/grpclb2consul/blob/master/consul_discovery/register.go#L161) 项目中，使用 Consul 接口注册服务，可以选择以 gRPC 健康检查的方式：

```go
registerfunc := func() error {
    healthcheck := &consulapi.AgentServiceCheck{
        Interval:                       DefaultCheckInterval,
        GRPC:                           fmt.Sprintf("%s:%d/%s", c.GeneNodeData.Ip, c.GeneNodeData.Port, c.GeneNodeData.ServiceName),
        DeregisterCriticalServiceAfter: DefaultDeregisterCriticalServiceAfter,
    }

    crs := &consulapi.AgentServiceRegistration{
        ID:      c.GeneNodeData.UniqID,
        Name:    c.GeneNodeData.ServiceName,
        Address: c.GeneNodeData.Ip,
        Port:    c.GeneNodeData.Port,
        Tags:    tags,
        Meta:    c.GeneNodeData.Metadata,
        Check:   healthcheck,
    }
    err := c.ConsulAgent.Agent().ServiceRegister(crs)
    if err != nil {
        c.Logger.Error("Register with consul error", zap.String("errmsg", err.Error()))
        return fmt.Errorf("register with consul error: %s", err.Error())
    }
    return nil
}
```

服务注册后，Consul Agent 会使用上述 `AgentServiceCheck` 参数来进行健康检查（使用 gRPC 标准健康检查协议），同时服务端要实现健康检查的 [接口](https://github.com/pandaychen/grpclb2consul/blob/master/example/server.go#L71)：

```go
func (h *HealthyCheck) Check(ctx context.Context, in *pb.HealthCheckRequest) (*pb.HealthCheckResponse, error) {
    return &pb.HealthCheckResponse{Status: pb.HealthCheckResponse_SERVING}, nil
}
```

如果 `Check` 方法持续返回 `pb.HealthCheckResponse_NOT_SERVING`，Consul Agent 会启动 `DeregisterCriticalServiceAfter` 机制，在指定时间后把服务标记为下线并注销，达到健康检查的效果

##  0x08  官方 gRPC 探针工具

对于 Kubernetes 1.24 之前的版本，[grpc-health-probe](https://github.com/grpc-ecosystem/grpc-health-probe) 是官方推荐的 gRPC 客户端健康检查工具，可以直接编译并打包到镜像中使用：

![grpc-health-probe](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/grpc/health-probe.jpg)

```yaml
spec:
  containers:
  - name: server
    image: "[YOUR-DOCKER-IMAGE]"
    ports:
    - containerPort: 5000
    readinessProbe:
      exec:
        command: ["/bin/grpc_health_probe", "-addr=:5000"]
      initialDelaySeconds: 5
    livenessProbe:
      exec:
        command: ["/bin/grpc_health_probe", "-addr=:5000"]
      initialDelaySeconds: 10
```

如果你的集群已升级到 K8s 1.24+，建议迁移到原生 gRPC 探针（参见 0x06 章节），可以减少镜像体积并简化配置

##  0x09  参考文档
- [GRPC Health Checking Protocol](https://github.com/grpc/grpc/blob/master/doc/health-checking.md)
- [A command-line tool to perform health-checks for gRPC applications in Kubernetes etc.](https://github.com/grpc-ecosystem/grpc-health-probe)
- [LIVENESS PROBES ARE DANGEROUS](https://srcco.de/posts/kubernetes-liveness-probes-are-dangerous.html)
- [Health checking gRPC servers on Kubernetes](https://kubernetes.io/blog/2018/10/01/health-checking-grpc-servers-on-kubernetes/)
- [健康检查功能相关的一些备忘](https://mozillazg.com/2019/01/notes-about-design-health-checking.html)
- [Kubernetes best practices: Setting up health checks with readiness and liveness probes](https://cloud.google.com/blog/products/gcp/kubernetes-best-practices-setting-up-health-checks-with-readiness-and-liveness-probes)
- [Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Pod Lifecycle - Kubernetes](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)

转载请注明出处，本文采用 [CC4.0](http://creativecommons.org/licenses/by-nc-nd/4.0/) 协议授权

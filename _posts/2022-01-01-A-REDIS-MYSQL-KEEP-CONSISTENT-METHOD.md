---
layout:     post
title:      微服务中的缓存（三）：缓存一致性原理 && 实践
subtitle:   一道美团的面试题：Redis 与 MySQL 双写一致性如何保证？
date:       2022-01-01
author:     pandaychen
header-img:
catalog: true
category:   false
tags:
    - 缓存
    - Redis
    - MySQL
    - Cache
    - Go-Zero
---


##  0x00    前言
前两篇文章介绍了微服务中的缓存常用概念及一致性的问题解决，本文以 go-zero 项目为例，看下其针对于多级缓存的实现分析。本文基于 [go-zero v1.10.0](https://github.com/zeromicro/go-zero/releases/tag/v1.10.0) 版本源码分析，涉及的核心源码文件如下：

-   `core/stores/sqlc/cachedsql.go`：CachedConn / Exec / QueryRow / QueryRowIndex
-   `core/stores/cache/cachenode.go`：TakeCtx / doTake / SingleFlight / placeholder
-   `core/stores/cache/cache.go`：Cache 接口 / cacheCluster 一致性哈希
-   `core/stores/cache/cleaner.go`：asyncRetryDelCache / TimingWheel 重试

其他相关文章：

-   [微服务中的缓存（一）：Cache 使用与优化](https://pandaychen.github.io/2020/02/22/A-CACHE-STUDY/)
-   [微服务中的缓存（二）：微服务基础之多级服务缓存（Cache）](https://pandaychen.github.io/2020/04/10/MICROSVC-CACHE-INTRO/)

##  0x01    问题
本文汇总下微服务的缓存使用原理，再结合go-zero框架分析下如何优雅的针对一致性问题的实践。

##  0x02    再回首：经典的 Cache 模式（读写策略）
本小节以标准的 Cache&&DB 回顾下经典读写策略，如有用户表，属性如下：
-   `userId`：用户 id
-   `phone`：用户电话
-  `avatar`：用户头像 url

在 Cache 中使用 `phone` 作为 key，存储 `avatar`。问题如下，当用户修改 `avatar` 时该如何操作 DB 以及 Cache？

####    Cache Aside 模式

关于 DB 和 Cache 的操作，**优先更新 DB、其次操作 Cache 的方式**，又分为两种：
-   先更新 DB 数据，再更新 Cache 数据（不推荐）
-   **先更新 DB 数据，再删除 Cache 数据（推荐）**

为什么推荐后一种方式呢？首先变更 DB 数据库和变更 Cache 缓存是两个独立操作，而这里并没有对操作做任何的并发控制。那么当两（多）个线程并发更新操作的时候，就会因为写入顺序的不同造成数据不一致。所以更推荐后一种方式（Cache Aside）：

-   更新数据时不更新 Cache，而是直接删除缓存 Cache
-   而后续的请求发现 Cache Miss，再触发查询 DB 数据库，此时再将结果 load 到缓存 Cache

Cache Aside 策略数据以数据库中的数据为准，缓存中的数据是按需加载的，分为读策略和写策略两种。但是可见的问题也就出现了：频繁的读写操作会导致 Cache 反复地替换，导致缓存命中率降低。当然如果在业务中对命中率有监控报警时，考虑以下优化策略：

1.  更新数据时同时更新缓存 Cache，但是在更新缓存前加个分布式锁（后抢到锁的后更新，先抢到的先更新Cache），如此解决并发修改 Cache 的问题。同时在后续读请求中时读到最新的缓存，解决了不一致的问题
2.  更新数据时同时更新缓存 Cache，但是给 Cache 缓存一个较短的 TTL，让其快速的过期

Cache Aside 模式的流程如下图：
![cache-aside](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/cache/go-zero/CacheAside.png)

####    Write Through 模式
Write Through 核心原则是用户只与缓存Cache打交道，由缓存组件和DB通信，写入或者读取数据。先查询写入数据key是否命中缓存Cache，如果命中则更新缓存Cache，同时缓存组件同步数据至DB；不存在，则触发 Write Miss。适用场景是本地进程缓存组件

Write Through 模式的流程如下：

![Write-Through](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/cache/go-zero/cache-WriteThrough.png)

而针对上述 Write Miss 有两种方式：
1.  Write Allocate机制：写时直接分配 Cache line
2.  No-write allocate机制：写时不写入缓存，直接写入DB后Return

在 Write Through 模式中，一般采取 No-write allocate机制。因为无论哪种，最终数据都会持久化到DB中，省去一步缓存的写入，提升写性能。而缓存由 Read Through 写入缓存

Write Through 模式的缺点是：由于写数据时缓存和数据库DB同步，写入性能可能会受影响（存储介质的速度差几个数量级）

####    Write Back 模式
Write back 模式就是在写数据时只更新该 Cache Line 对应的数据，并把该行标记为 Dirty。在读数据时或是在缓存满时换出（缓存替换策略）时，将 Dirty 写入存储。需要注意的是：在 Write Miss 情况下，采取的是 Write Allocate，即写入存储同时写入缓存，这样在之后的写请求只需要更新缓存

![write-back](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/cache/go-zero/cache-WriteBack.png)

上述三者中，使用最广泛的还是Cache Aside模式。

##  0x03    微服务中的Redis：旁路缓存
在应用中，需要增加对Redis的操作代码，包含：
1.  读取缓存Cache
2.  读取数据库Db
3.  更新缓存

####    Redis缓存的问题与应对
-   缓存的容量限制与淘汰：通过监控解决
-   上游并发请求对Redis冲击，防止缓存击穿：[singleflight机制](https://pandaychen.github.io/2020/02/22/A-CACHE-STUDY/#singleflight-%E6%9C%BA%E5%88%B6)、go-zero的[ShardCalls机制](https://talkgo.org/t/topic/1505)（类似）
-   Redis缓存与后端存储的数据一致性问题

关于一致性实践，项目中遵循这几点：
1.  一切数据应该以DB数据库为准，对缓存的更新应该滞后于DB数据库更新
2.  缓存写入应该交给读请求来完成
3.  写DB数据库请求尽可能保证数据一致性
4.  Redis缓存必须要有TTL机制，TTL的时长可视业务场景设置长或者短，防止误删除/更新导致的Redis脏缓存
5.  对缓存的命中率做统计（Cache Miss过高就需要重新设计Cache机制了）


##  0x04    Cache模式的现网应用
针对笔者项目中，通常按照下面的逻辑来使用 Cache：
-   针对不会更新或少更新的数据（如配置表、字典表），通常采用独立的旁路逻辑，定期把 Mysql-DB 中的数据全量缓存到 Redis，读取的时候优先走 Redis 读，CacheMiss 之后会触发一次 DB 读取
-   针对读多写少的热点数据（如用户信息、商品详情），使用 Cache Aside 模式，读请求优先走缓存，CacheMiss 后回源 DB 并回填缓存；写请求先更新 DB 再删除缓存
-   针对写多读少的数据（如日志、行为记录），不使用缓存，直接读写 DB
-   针对需要强一致性的场景（如余额、库存），缓存仅作为加速层，核心逻辑以 DB 为准，使用较短的 TTL，并在写操作时立即删除缓存

```mermaid
flowchart LR
    A[数据类型] --> B{更新频率?}
    B -->|几乎不更新| C["全量缓存 + 定期刷新"]
    B -->|读多写少| D["Cache Aside（go-zero CachedConn）"]
    B -->|写多读少| E[不使用缓存]
    B -->|强一致要求| F["短TTL + 写后立即删缓存"]
```

##  0x05    缓存的一致性：到底使用何种更新顺序？
为了方便理解，这里缓存代指 Redis，数据库代指 Mysql

####    场景 1：先删缓存再更新数据库

先删除 Redis 缓存，再更新 Mysql 数据库。在单线程/低并发场景下看似没有问题，但在并发场景下会导致缓存脏数据：

```mermaid
sequenceDiagram
    participant A as 写请求A
    participant Cache as Redis
    participant DB as MySQL
    participant B as 读请求B

    A->>Cache: 1. 删除缓存 key
    Cache-->>A: 删除成功
    Note over A: 还未更新DB...
    B->>Cache: 2. 读取缓存 key
    Cache-->>B: Cache Miss
    B->>DB: 3. 查询DB（读到旧值 V1）
    DB-->>B: 返回旧值 V1
    B->>Cache: 4. 将旧值 V1 写入缓存
    A->>DB: 5. 更新DB为新值 V2
    DB-->>A: 更新成功
    Note over Cache,DB: 此时缓存中是旧值V1，DB中是新值V2，数据不一致！
```

**问题分析**：写请求 A 删除缓存后、更新 DB 前，读请求 B 读到 Cache Miss，回源到 DB 读到旧值并回填缓存。之后写请求 A 才更新 DB，导致缓存中一直保留脏数据（旧值），直到 TTL 过期或下一次写删除缓存为止。这种不一致窗口可能持续整个 TTL 周期，**在读多写少的场景中尤其危险**

**延迟双删**是针对此场景的一种补救策略：写请求先删缓存，再更新 DB，然后 sleep 一段时间（需大于一次读请求回源的耗时），再次删除缓存。但这种方式有明显的缺点：
-   sleep 时间难以精确评估，设置过短则无效，过长则增加写请求延迟
-   增加了写请求的响应时间
-   仍然无法保证强一致，只是缩短了不一致窗口

####    场景 2：先更新数据库再删除缓存（推荐）

先更新 Mysql 数据库，再删除 Redis 缓存。这是 **Cache Aside 的标准写操作流程**，也是业界推荐的方案：

```mermaid
sequenceDiagram
    participant A as 写请求A
    participant Cache as Redis
    participant DB as MySQL
    participant B as 读请求B

    A->>DB: 1. 更新DB为新值 V2
    DB-->>A: 更新成功
    A->>Cache: 2. 删除缓存 key
    Cache-->>A: 删除成功
    B->>Cache: 3. 读取缓存 key
    Cache-->>B: Cache Miss
    B->>DB: 4. 查询DB（读到新值 V2）
    DB-->>B: 返回新值 V2
    B->>Cache: 5. 将新值 V2 写入缓存
    Note over Cache,DB: 缓存和DB均为新值V2，数据一致
```

此方案的主要风险有两个：

**风险一：删除缓存失败**。DB 更新成功但 Redis 删除操作失败（网络抖动、Redis 故障等），导致缓存中仍为旧值。解决方案：
-   **异步重试删除**：将删除失败的 key 投递到消息队列或基于时间轮做延迟重试（go-zero 即采用此方案）
-   **设置合理 TTL**：即使删除失败，缓存也会在 TTL 过期后被淘汰

**风险二：极端并发场景下的短暂不一致**（概率极低）：

```mermaid
sequenceDiagram
    participant B as 读请求B
    participant Cache as Redis
    participant DB as MySQL
    participant A as 写请求A

    Note over Cache: 缓存key恰好过期
    B->>Cache: 1. 读取缓存 key
    Cache-->>B: Cache Miss
    B->>DB: 2. 查询DB（读到旧值 V1）
    DB-->>B: 返回旧值 V1
    A->>DB: 3. 更新DB为新值 V2
    DB-->>A: 更新成功
    A->>Cache: 4. 删除缓存 key（此时缓存本就不存在）
    B->>Cache: 5. 将旧值 V1 写入缓存
    Note over Cache,DB: 缓存是旧值V1，DB是新值V2，数据不一致！
```

但这种情况要求**读请求的 DB 查询耗时 > 写请求的 DB 更新耗时**（即步骤 2 的执行时间 > 步骤 3 的执行时间），在实际业务中概率极低，因为数据库写操作通常比读操作慢。即使发生，也只影响当次写入缓存的值，后续写操作会再次触发删缓存

####    场景 3：并发读写

在高并发场景下，读写请求交织是常态。以下分析两种常见的并发读写组合：

**组合 A：多个写请求并发（先更新 DB 再删缓存）**

```mermaid
sequenceDiagram
    participant A as 写请求A（V1->V2）
    participant Cache as Redis
    participant DB as MySQL
    participant B as 写请求B（V2->V3）

    A->>DB: 1. 更新DB为 V2
    B->>DB: 2. 更新DB为 V3
    DB-->>B: 更新成功
    B->>Cache: 3. 删除缓存
    DB-->>A: 更新成功
    A->>Cache: 4. 删除缓存
    Note over Cache,DB: DB最终值为V3，缓存已删除，下次读取时回源DB拿到V3，一致
```

在先更新 DB 再删缓存的策略下，多个写请求无论以什么顺序到达，最终缓存都会被删除，后续读请求回源时会拿到 DB 中的最新值，因此**写写并发不会导致不一致**

**组合 B：读写并发（先更新 DB 再删缓存）+ SingleFlight**

```mermaid
sequenceDiagram
    participant R1 as 读请求R1
    participant R2 as 读请求R2
    participant SF as SingleFlight
    participant Cache as Redis
    participant DB as MySQL
    participant W as 写请求W

    R1->>Cache: 1. 读缓存 Cache Miss
    R2->>Cache: 2. 读缓存 Cache Miss
    R1->>SF: 3. 发起 SingleFlight
    R2->>SF: 4. 合并到同一个 Flight
    SF->>DB: 5. 只发一次DB查询
    W->>DB: 6. 更新DB
    DB-->>SF: 7. 返回查询结果
    SF-->>R1: 8. 返回结果
    SF-->>R2: 9. 返回相同结果
    SF->>Cache: 10. 写入缓存
    W->>Cache: 11. 删除缓存
    Note over Cache,DB: 写请求最后删了缓存，后续读请求回源拿到最新值
```

通过 SingleFlight 机制，多个并发读请求只会触发一次 DB 查询，有效防止了缓存击穿。而写请求在最后删除缓存，保证了后续读请求能从 DB 拿到最新数据

####    场景 4：删除缓存失败的重试机制

在"先更新 DB 再删缓存"方案中，删缓存失败是最需要兜底的场景。业界常见的解决方案有：

**方案 1：消息队列异步重试**

```mermaid
flowchart LR
    A[写请求] --> B[更新DB]
    B --> C{删除缓存}
    C -->|成功| D[返回成功]
    C -->|失败| E[投递到MQ]
    E --> F[消费者重试删除]
    F -->|成功| G[完成]
    F -->|失败| E
```

将删除失败的 key 投递到消息队列（如 Kafka/RocketMQ），由消费者异步重试删除。优点是可靠性高、支持重试，缺点是引入了 MQ 依赖，增加了系统复杂度

**方案 2：基于 Binlog 的异步删除（Canal）**

```mermaid
flowchart LR
    A[写请求] --> B[更新DB]
    B --> C[返回成功]
    B --> D[MySQL Binlog]
    D --> E[Canal 监听]
    E --> F[解析变更记录]
    F --> G[删除对应缓存Key]
    G -->|失败| H[投递到MQ重试]
```

通过 Canal 等中间件订阅 MySQL 的 Binlog，解析出数据变更对应的缓存 key，异步删除。优点是对业务代码无侵入，缺点是架构复杂度高、存在 Binlog 同步延迟

**方案 3：go-zero 的 TimingWheel 异步重试（推荐）**

go-zero 框架内置了基于时间轮的异步重试删除机制，无需依赖外部 MQ，在框架层面自动处理删除失败：

```mermaid
flowchart TD
    A[删除缓存失败] --> B[asyncRetryDelCache]
    B --> C[投递到 TimingWheel]
    C --> D{1s后重试删除}
    D -->|成功| E[完成]
    D -->|失败| F{5s后重试}
    F -->|成功| E
    F -->|失败| G{1min后重试}
    G -->|成功| E
    G -->|失败| H{5min后重试}
    H -->|成功| E
    H -->|失败| I{1h后重试}
    I -->|成功| E
    I -->|失败| J[记录日志并上报]
```

退避策略为 `1s -> 5s -> 1min -> 5min -> 1h`，最多重试 `5` 次。如果所有重试都失败，记录错误日志并上报统计，最终依赖 TTL 兜底。这种方案的优势：
-   **零外部依赖**：不需要额外的 MQ 组件
-   **自动退避**：避免对 Redis 造成重试风暴
-   **优雅关闭**：进程退出时会 Drain 时间轮中的所有任务，确保尽力执行

##  0x06  go-zero 的缓存层设计分析
本小节摘自原文 [微服务缓存原理与最佳实践](https://talkgo.org/t/topic/1505)，接口的设计原则是调用者只需要负责业务逻辑，缓存写入和删除对调用方透明

代码[见此](https://github.com/zeromicro/go-zero/blob/master/core/stores/sqlc/cachedsql.go#L75)，封装基于两点：
-   将业务逻辑和缓存操作分离，给外部提供写入逻辑的hook
-   缓存操作支持流量冲击，缓存策略的优化

####    Exec实现：写过程
写请求，使用的就是之前缓存策略中的 Cache Aside 模式，即**先写数据库，再删除缓存**

调用方代码示例（v1.10.0）：
```golang
_, err := m.ExecCtx(ctx, func(ctx context.Context, conn sqlx.SqlConn) (sql.Result, error) {
    execSQL := fmt.Sprintf("update %s set avatar=? where phone=?", m.table)
    return conn.ExecCtx(ctx, execSQL, newAvatar, phone)
}, cacheKey)
```

框架实现代码（`core/stores/sqlc/cachedsql.go`）：

```golang
// ExecCtx 先执行 DB 操作，成功后删除缓存
// 如果 DB 操作失败，直接返回错误，不会触发缓存删除
// 如果 DB 操作成功但缓存删除失败，返回 DB 执行结果和缓存删除的错误
func (cc CachedConn) ExecCtx(ctx context.Context, exec ExecCtxFn, keys ...string) (
    sql.Result, error) {
    // 第一步：执行 DB 操作
    res, err := exec(ctx, cc.db)
    if err != nil {
        return nil, err
    }

    // 第二步：删除缓存（内部包含异步重试机制）
    return res, cc.DelCacheCtx(ctx, keys...)
}

// DelCacheCtx 删除缓存，底层调用 cacheNode.DelCtx
func (cc CachedConn) DelCacheCtx(ctx context.Context, keys ...string) error {
    return cc.cache.DelCtx(ctx, keys...)
}
```

缓存删除的底层实现（`core/stores/cache/cachenode.go`）中，如果删除失败会自动触发异步重试：
```golang
func (c cacheNode) DelCtx(ctx context.Context, keys ...string) error {
    if len(keys) == 0 {
        return nil
    }

    logger := logx.WithContext(ctx)
    // Redis Cluster 模式下逐个删除（不同 key 可能在不同 slot）
    if len(keys) > 1 && c.rds.Type == redis.ClusterType {
        for _, key := range keys {
            if _, err := c.rds.DelCtx(ctx, key); err != nil {
                logger.Errorf("failed to clear cache with key: %q, error: %v", key, err)
                // 删除失败时，投递到 TimingWheel 进行异步重试（注意）
                c.asyncRetryDelCache(key)
            }
        }
    } else if _, err := c.rds.DelCtx(ctx, keys...); err != nil {
        logger.Errorf("failed to clear cache with keys: %q, error: %v", formatKeys(keys), err)
        c.asyncRetryDelCache(keys...)
    }

    return nil
}
```

`Exec` 写过程的完整流程图：

```mermaid
flowchart TD
    A[调用 ExecCtx] --> B[执行DB操作 exec]
    B -->|DB失败| C[返回错误,不删缓存]
    B -->|DB成功| D[调用 DelCacheCtx 删除缓存]
    D --> E{Redis Cluster?}
    E -->|是| F[逐个key删除]
    E -->|否| G[批量删除]
    F --> H{删除成功?}
    G --> H
    H -->|成功| I[返回DB执行结果]
    H -->|失败| J[asyncRetryDelCache]
    J --> K[投递到TimingWheel异步重试]
    K --> I
```


####    QueryRow实现：读过程
`QueryRow` 对应缓存策略中的 Read Through 模式。用户只需传入 `cacheKey` 和查询逻辑（无需考虑缓存后续操作逻辑），缓存的读取、回填、防击穿、防穿透等机制由框架自动完成

最后把查询结果 `res` 返回

调用方代码（v1.10.0）如下：

```golang
// res: query result
// cacheKey: redis key
var res UserInfo
err := m.QueryRowCtx(ctx, &res, cacheKey, func(ctx context.Context, conn sqlx.SqlConn, v any) error {
    querySQL := `select * from your_table where campus_id = ? and student_id = ?`
    return conn.QueryRowCtx(ctx, v, querySQL, campusId, studentId)
})
```

框架入口代码（`core/stores/sqlc/cachedsql.go`）如下：

```golang
// QueryRowCtx 将用户的查询逻辑包装后交给 cache.TakeCtx
// cache.TakeCtx 内部实现了完整的 Read Through + SingleFlight + Placeholder 机制
func (cc CachedConn) QueryRowCtx(ctx context.Context, v any, key string, query QueryCtxFn) error {
    // essence
    return cc.cache.TakeCtx(ctx, v, key, func(v any) error {
        return query(ctx, cc.db, v)
    })
}
```

核心实现在 `cacheNode.doTake`（`core/stores/cache/cachenode.go`），这是 go-zero 缓存读取的精华所在：
```golang
func (c cacheNode) doTake(ctx context.Context, v any, key string,
    query func(v any) error, cacheVal func(v any) error) error {
    logger := logx.WithContext(ctx)

    // 关键：通过 SingleFlight (barrier) 确保同一 key 的并发请求只执行一次查询
    // fresh=true 表示当前 goroutine 是实际执行者，false 表示复用了其他 goroutine 的结果
    val, fresh, err := c.barrier.DoEx(key, func() (any, error) {
        // 第一步：尝试从缓存读取
        if err := c.doGetCache(ctx, key, v); err != nil {
            // 命中 placeholder（之前 DB 查询返回 NotFound 时设置的占位符 "*"）
            // 直接返回 NotFound，避免缓存穿透
            if errors.Is(err, errPlaceholder) {
                return nil, c.errNotFound
            } else if !errors.Is(err, c.errNotFound) {
                // Redis 出错时直接返回错误，不回源 DB（fail fast，防止雪崩压垮 DB）
                return nil, err
            }

            // 第二步：Cache Miss，回源查询 DB
            if err = query(v); errors.Is(err, c.errNotFound) {
                // DB 也查不到数据，写入 placeholder 防穿透
                // placeholder 使用较短的 TTL（notFoundExpiry），避免长时间占用
                if err = c.setCacheWithNotFound(ctx, key); err != nil {
                    logger.Error(err)
                }
                return nil, c.errNotFound
            } else if err != nil {
                c.stat.IncrementDbFails()
                return nil, err
            }

            // 第三步：DB 查询成功，将结果写入缓存
            // TTL 使用 unstableExpiry（在基础过期时间上加 [0.95, 1.05] 的随机扰动，防雪崩）
            if err = cacheVal(v); err != nil {
                logger.Error(err)
            }
        }

        // 将结果序列化，供其他 SingleFlight 等待者反序列化使用
        return jsonx.Marshal(v)
    })
    if err != nil {
        return err
    }
    if fresh {
        return nil
    }

    // 当前 goroutine 是 SingleFlight 的等待者，需要从序列化结果中反序列化
    c.stat.IncrementTotal()
    c.stat.IncrementHit()
    return jsonx.Unmarshal(val.([]byte), v)
}
```

小节下，**核心防护机制**：

| 机制 | 解决的问题 | 实现方式 |
|------|-----------|---------|
| `SingleFlight (barrier.DoEx)` | 缓存击穿 | 同一 key 的并发请求只执行一次 DB 查询，其余请求复用结果 |
| `notFoundPlaceholder ("*")` | 缓存穿透 | DB 查不到数据时缓存占位符，短 TTL 后自动过期 |
| `unstableExpiry` | 缓存雪崩 | TTL = baseTTL * random(0.95, 1.05)，避免大量 key 同时过期 |

`doTake` 的完整流程图：

```mermaid
flowchart TD
    A[调用 TakeCtx] --> B[SingleFlight barrier.DoEx]
    B -->|已有相同key在执行| C[等待结果,反序列化返回]
    B -->|首个请求| D[doGetCache 读缓存]
    D -->|Cache Hit| E[返回缓存数据]
    D -->|命中 Placeholder| F["返回 errNotFound（防穿透）"]
    D -->|Redis 异常| G["返回错误（fail fast 保护DB）"]
    D -->|Cache Miss| H[执行 query 回源DB]
    H -->|DB NotFound| I["setCacheWithNotFound 写入占位符'*'"]
    I --> F
    H -->|DB 异常| J[IncrementDbFails,返回错误]
    H -->|DB 查询成功| K["cacheVal 写入缓存（unstable TTL）"]
    K --> L[Marshal结果,供等待者使用]
    L --> E
```

![queryRow](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/cache/go-zero/ReadThrough-app.png)


##  0x07   go-zero 的缓存机制

####    DB 层缓存机制（持久层）
go-zero 中的机制如下：
-   对缓存是只做删除操作，不做更新，一旦 DB 里数据被修改，会直接删除对应的缓存，而不更新
-   更新的操作仅仅发生在读取时，按照 Primary-Key 更新缓存

####    业务层缓存机制（业务视角）

业务层缓存（biz cache）与 DB 层缓存（持久层缓存）的区别在于：DB 层缓存是对单行数据的自动缓存，缓存的 key/value/TTL 由框架自动管理；而业务层缓存是对业务聚合数据的缓存，缓存的 key 命名、value 结构、TTL 策略完全由调用方自行管理

go-zero 中业务层缓存的特点：
-   **调用方自行管理 key**：key 的命名规则由业务决定，例如 `biz:user:list:page:1`，框架不感知 key 的语义
-   **调用方自行管理 TTL**：根据业务数据的变更频率设置不同的过期时间
-   **框架提供基础能力**：通过 `SetCache`/`GetCache`/`DelCache` 方法操作缓存，底层复用 `cacheNode` 的序列化、统计等能力
-   **一致性由调用方保证**：业务方需要在数据变更时主动删除或更新相关缓存

适用场景举例：
-   列表查询结果缓存（如分页列表、排行榜）
-   聚合计算结果缓存（如用户的统计数据）
-   跨表 join 查询结果缓存（DB 层缓存只针对单行，无法覆盖 join 场景）
-   配置数据缓存（变更频率低、读取频率高）

```mermaid
flowchart LR
    subgraph bizCache [业务层缓存]
        A1[调用方管理Key/TTL]
        A2["缓存聚合数据（列表/统计/Join）"]
        A3[一致性由业务方保证]
    end
    subgraph dbCache [DB层缓存]
        B1[框架自动管理Key/TTL]
        B2["缓存单行数据（PK/UniqueKey）"]
        B3[一致性由框架保证]
    end
    bizCache -.->|"共享底层 cacheNode"| dbCache
```

##  0x08    go-zero 的 DB 缓存机制：Mysql 的行缓存
[GoZero 文档](https://go-zero.dev/cn/docs/blog/cache/cache) 给出了其 `QueryRowIndex`，基于 Mysql 行缓存的实现方式，**核心思路是把 MYSQL 的主键/uniqueKey 映射到 Redis 的 key-value 结构**，采用**两层缓存**设计：

```
第一层：index key -> primary key（查询条件到主键的映射）
第二层：primary key -> row data（主键到行数据的映射）
```

####    双层缓存的设计原因

为什么不直接用 `index key -> row data` 一层缓存？因为一张表可能有多个唯一索引（如 `phone`、`email` 都是唯一索引），如果每个索引都独立缓存行数据，当数据更新时需要删除所有索引对应的缓存，维护成本高且容易遗漏。而通过两层映射，所有索引最终都指向同一个 `primary key -> row data` 缓存，更新时只需删除 primary key 对应的缓存即可

####    QueryRowIndexCtx 源码分析

```golang
// cacheSafeGapBetweenIndexAndPrimary 保证 primary key 缓存的 TTL
// 比 index key 缓存的 TTL 多 5s，避免 index 缓存还在但 primary 缓存已过期的尴尬窗口
const cacheSafeGapBetweenIndexAndPrimary = time.Second * 5

func (cc CachedConn) QueryRowIndexCtx(ctx context.Context, v any, key string,
    keyer func(primary any) string, indexQuery IndexQueryCtxFn,
    primaryQuery PrimaryQueryCtxFn) error {
    var primaryKey any
    var found bool

    // 第一步：通过 TakeWithExpireCtx 查询 index key -> primary key 映射
    // 如果 index 缓存命中，直接拿到 primaryKey
    // 如果 index 缓存未命中，执行 indexQuery 回源查询
    if err := cc.cache.TakeWithExpireCtx(ctx, &primaryKey, key,
        func(val any, expire time.Duration) (err error) {
            // index 缓存未命中，执行 indexQuery 查询 DB
            // indexQuery 同时返回 primaryKey 和填充 v（行数据）
            primaryKey, err = indexQuery(ctx, cc.db, v)
            if err != nil {
                return
            }

            found = true
            // 将 primary key -> row data 写入缓存
            // TTL = index 缓存的 expire + 5s（cacheSafeGap）
            // 确保 primary 缓存比 index 缓存活得更久
            return cc.cache.SetWithExpireCtx(ctx, keyer(primaryKey), v,
                expire+cacheSafeGapBetweenIndexAndPrimary)
        }); err != nil {
        return err
    }

    // 如果是通过 indexQuery 获取的数据，说明行数据已经拿到且缓存已写入
    if found {
        return nil
    }

    // 第二步：index 缓存命中了 primaryKey，但还需要查 primary key -> row data
    // 通过 TakeCtx 查询（内部同样有 SingleFlight + Placeholder 机制）
    return cc.cache.TakeCtx(ctx, v, keyer(primaryKey), func(v any) error {
        return primaryQuery(ctx, cc.db, v, primaryKey)
    })
}
```

####    双层缓存查询流程

具体的步骤如下：

1.  若没有查询条件到 Primary-Key 映射的缓存（index 缓存未命中）
    -   通过 `indexQuery` 到 Mysql-DB 去查询行记录，然后做两件事情
        -   a）把 Primary-Key 到行记录的缓存写到 Redis 里，TTL = index TTL + `5s`
        -   b）把查询条件到 Primary-Key 的映射保存到 Redis 里，由框架的 `TakeWithExpireCtx` 自动完成
    -   可能的过期顺序，又分为两种情况：
        -   a）查询条件到 Primary-Key 的映射缓存未过期
            -   Primary-Key 到行记录的缓存未过期：直接返回缓存行记录
            -   Primary-Key 到行记录的缓存已过期：通过 `primaryQuery` 到 Mysql-DB 获取行记录并写入缓存。由于 `cacheSafeGap = 5s`，primary 缓存总是比 index 缓存晚过期，这个场景出现的概率极低
        -   b）查询条件到 Primary-Key 的映射缓存已过期：不管 Primary-Key 到行记录的缓存是否过期，都会重新执行 `indexQuery`，两层缓存的 TTL 都被重新刷新

2.  有查询条件到 Primary-Key 映射的缓存（index 缓存命中）
    -   没有 Primary-Key 到行记录的缓存：通过 `primaryQuery` 查询 DB 并写入缓存
    -   有 Primary-Key 到行记录的缓存：直接返回缓存结果

原理如下图：

```mermaid
flowchart TD
    A["QueryRowIndexCtx(key, keyer, indexQuery, primaryQuery)"] --> B["TakeWithExpireCtx: 查询 index key"]
    B -->|index 缓存命中| C[拿到 primaryKey]
    B -->|index 缓存未命中| D["执行 indexQuery 查 DB"]
    D -->|查询成功| E["写入 primary key -> row data 缓存（TTL+5s）"]
    E --> F["TakeWithExpireCtx 自动写入 index key -> primary key 缓存"]
    F --> G["found=true, 直接返回行数据"]
    D -->|DB NotFound| H["写入 placeholder, 返回 NotFound"]
    C --> I["TakeCtx: 查询 primary key -> row data"]
    I -->|primary 缓存命中| J[直接返回行数据]
    I -->|primary 缓存未命中| K["执行 primaryQuery 查 DB"]
    K --> L[写入缓存并返回]
```

####    cacheSafeGap 的设计精妙之处

`cacheSafeGapBetweenIndexAndPrimary = 5s` 的作用是确保 `primary key -> row data` 的缓存 TTL 始终比 `index key -> primary key` 的 TTL 长 `5` 秒。这样做的目的是：

-   当 index 缓存还存活时，primary 缓存一定也存活（因为 primary TTL 更长）
-   避免了"index 缓存命中但 primary 缓存已过期"的情况，减少了一次不必要的 DB 回源
-   即使出现 primary 缓存先过期的极端情况（如手动删除），`TakeCtx` 内部的 SingleFlight 也能正确处理

##  0x09    go-zero 缓存删除兜底：asyncRetryDelCache

在 `0x05` 章节中提到了删除缓存失败的重试机制，go-zero 的实现方案是基于**时间轮（TimingWheel）的异步重试删除**，代码位于 `core/stores/cache/cleaner.go`，本小节简单分析下其实现

####    核心实现

```golang
// 时间轮配置：300 个 slot，每个 slot 1 秒，总跨度 5 分钟
const (
    timingWheelSlots = 300
    cleanWorkers     = 5  // 并发执行清理任务的 worker 数
    taskKeyLen       = 8  // 随机生成的任务 key 长度
)

var (
    timingWheel atomic.Value
    taskRunner  = threading.NewTaskRunner(cleanWorkers)
)

func init() {
    tw, err := collection.NewTimingWheel(time.Second, timingWheelSlots, clean)
    logx.Must(err)
    timingWheel.Store(tw)

    // 进程退出时，Drain 时间轮中所有未执行的任务，确保尽力删除
    proc.AddShutdownListener(func() {
        if err := tw.Drain(clean); err != nil {
            logx.Errorf("failed to drain timing wheel: %v", err)
        }
    })
}

// AddCleanTask 将删除任务投递到时间轮，1 秒后首次执行
func AddCleanTask(task func() error, keys ...string) {
    tw := timingWheel.Load().(*collection.TimingWheel)
    if err := tw.SetTimer(stringx.Randn(taskKeyLen), delayTask{
        delay: time.Second,
        task:  task,
        keys:  keys,
    }, time.Second); err != nil {
        logx.Errorf("failed to set timer for keys: %q, error: %v", formatKeys(keys), err)
    }
}

// clean 是时间轮的回调函数，每当定时器触发时执行
func clean(key, value any) {
    taskRunner.Schedule(func() {
        dt := value.(delayTask)
        err := dt.task()
        if err == nil {
            return  // 删除成功，结束
        }

        // 删除失败，计算下一次重试延迟
        next, ok := nextDelay(dt.delay)
        if ok {
            dt.delay = next
            tw := timingWheel.Load().(*collection.TimingWheel)
            if err = tw.SetTimer(key, dt, next); err != nil {
                logx.Errorf("failed to set timer for key: %s, error: %v", key, err)
            }
        } else {
            // 所有重试都失败，记录日志并上报统计
            msg := fmt.Sprintf("retried but failed to clear cache with keys: %q, error: %v",
                formatKeys(dt.keys), err)
            logx.Error(msg)
            stat.Report(msg)
        }
    })
}

// nextDelay 退避策略：1s -> 5s -> 1min -> 5min -> 1h
func nextDelay(delay time.Duration) (time.Duration, bool) {
    switch delay {
    case time.Second:
        return time.Second * 5, true
    case time.Second * 5:
        return time.Minute, true
    case time.Minute:
        return time.Minute * 5, true
    case time.Minute * 5:
        return time.Hour, true
    default:
        return 0, false  // 已达最大重试次数
    }
}
```

####    asyncRetryDelCache 调用链路

在 `cacheNode.DelCtx` 中，当 Redis 删除操作失败时，会调用 `asyncRetryDelCache` 将失败的 key 投递到时间轮：

```golang
func (c cacheNode) asyncRetryDelCache(keys ...string) {
    AddCleanTask(func() error {
        _, err := c.rds.Del(keys...)
        return err
    }, keys...)
}
```

完整的删除重试链路如下图：

```mermaid
sequenceDiagram
    participant App as 业务代码
    participant CC as CachedConn
    participant CN as cacheNode
    participant Redis as Redis
    participant TW as TimingWheel
    participant TR as TaskRunner

    App->>CC: ExecCtx（先写DB成功）
    CC->>CN: DelCtx(keys)
    CN->>Redis: Del(keys)
    Redis-->>CN: 删除失败（网络抖动等）
    CN->>CN: asyncRetryDelCache(keys)
    CN->>TW: AddCleanTask（1s后触发）
    Note over TW: 1s后...
    TW->>TR: 调度 clean 回调
    TR->>Redis: Del(keys) 重试
    Redis-->>TR: 仍然失败
    TR->>TW: SetTimer（5s后重试）
    Note over TW: 5s后...
    TW->>TR: 调度 clean 回调
    TR->>Redis: Del(keys) 重试
    Redis-->>TR: 删除成功
    Note over TR: 任务完成
```

####    小结

-   **零外部依赖**：基于进程内的 TimingWheel 实现，不需要额外的 MQ 组件
-   **指数退避**：`1s -> 5s -> 1min -> 5min -> 1h`，避免对 Redis 造成重试风暴
-   **有限重试**：最多重试 5 次（5 级退避），失败后记录日志上报，最终依赖 TTL 兜底
-   **优雅关闭**：通过 `proc.AddShutdownListener` 注册 shutdown hook，进程退出时会 `Drain` 时间轮中所有待执行的任务
-   **并发控制**：通过 `TaskRunner`（限制 `5` 个 worker）控制重试并发度，防止重试任务堆积

##  0x0A    go-zero 缓存设计核心特点总结

总结 go-zero 在缓存一致性方面的核心设计：

| 特点 | 解决的问题 | 实现机制 | 源码位置 |
|------|-----------|---------|---------|
| **SingleFlight** | 缓存击穿 | 同一 key 的并发请求只查一次 DB，其余复用结果 | `cachenode.go: doTake` 中的 `barrier.DoEx` |
| **notFoundPlaceholder** | 缓存穿透 | DB 查不到时缓存占位符 `*`，使用较短 `notFoundExpiry` | `cachenode.go: setCacheWithNotFound` |
| **unstableExpiry** | 缓存雪崩 | TTL = baseTTL * random(0.95, 1.05)，避免同时过期 | `cachenode.go: aroundDuration` |
| **asyncRetryDelCache** | 删除缓存失败 | TimingWheel + 指数退避（1s->5s->1min->5min->1h） | `cleaner.go: AddCleanTask` |
| **一致性哈希分布** | 多 Redis 节点分片 | `cacheCluster` 通过 `ConsistentHash` 分发请求 | `cache.go: cacheCluster` |
| **事务缓存隔离** | 事务一致性 | 不建议在事务中操作缓存，`WithSession` 明确标注风险 | `cachedsql.go: WithSession` |

```mermaid
flowchart TD
    subgraph readPath [读路径防护]
        SF[SingleFlight 防击穿]
        PH[Placeholder 防穿透]
        UE[UnstableExpiry 防雪崩]
    end
    subgraph writePath [写路径防护]
        CA[Cache Aside: 先写DB再删缓存]
        AR[asyncRetryDelCache 删除兜底]
    end
    subgraph infra [基础设施]
        CH[ConsistentHash 分片]
        TI[事务缓存隔离]
    end
    readPath --> |"TakeCtx/doTake"| QueryResult[返回查询结果]
    writePath --> |"ExecCtx/DelCtx"| WriteResult[返回写入结果]
    infra --> |"支撑读写路径"| readPath
    infra --> |"支撑读写路径"| writePath
```

关于 `QueryRowsNoCache`：go-zero 对**多行查询（list 查询）不提供缓存支持**，源码注释写道：`It doesn't use cache, because it might cause consistency problem`。这是一个务实的设计决策——多行查询的缓存 key 管理复杂（分页、筛选条件组合），数据变更时难以精确失效，因此交给业务层自行管理

##  0x0B    总结

####    缓存一致性方案选型

一般推荐使用**更新数据库 + 删除缓存（Cache Aside）**的方案，这也是 go-zero 框架采用的策略。具体推荐**先更新数据库，再删除缓存**，原因如下：

-   先删缓存再更新 DB：在并发场景下，删缓存后、写 DB 前的窗口期内，读请求会将旧值回填到缓存，导致长时间脏数据
-   延迟双删：sleep 时间难以评估，增加写请求延迟，仍无法保证强一致
-   先更新 DB 再删缓存：极端并发场景下的不一致概率极低（要求读比写慢），且可通过重试机制兜底

如果业务场景中热点数据较多、缓存命中率要求极高，可以考虑**更新数据库 + 更新缓存（加分布式锁）**策略，但实现复杂度更高

####    缓存实践要点

结合 go-zero 的源码分析，总结以下工程实践要点：

1.  **缓存只删不更新**：写请求不更新缓存，只删除缓存，由下一次读请求触发回填。这是最简单也最可靠的一致性保障
2.  **框架透明化**：通过 `CachedConn` 封装，调用方只写业务 SQL，缓存的读取、回填、删除、重试对业务完全透明
3.  **三层防护**：SingleFlight 防击穿 + Placeholder 防穿透 + UnstableExpiry 防雪崩，覆盖了缓存失效的三大经典问题
4.  **删除兜底**：asyncRetryDelCache 基于 TimingWheel 做指数退避重试，进程退出时 Drain 保证尽力删除
5.  **双层缓存**：QueryRowIndex 通过 `index key -> primary key -> row data` 两层映射，以 `5s` 的 cacheSafeGap 保证缓存层级间的 TTL 安全
6.  **事务隔离**：框架明确不建议在事务中操作缓存，避免未提交数据被缓存导致的一致性问题
7.  **多行查询不缓存**：QueryRowsNoCache 明确不提供缓存，将复杂的 list 缓存交给业务层自行管理
8.  **TTL 是最终兜底**：无论采用何种策略，Redis 缓存必须设置 TTL，作为所有异常场景的最终一致性兜底

##  0x0C 参考
-   [go-zero 微服务实战系列（五、缓存代码怎么写）](https://segmentfault.com/a/1190000042018127)
-   [go-zero 微服务实战系列（六、缓存的一致性如何保证）](https://learnku.com/articles/69446)
-   [美团二面：Redis 与 MySQL 双写一致性如何保证？](https://juejin.cn/post/6964531365643550751)
-   [【原创】分布式之数据库和缓存双写一致性方案解析](https://www.cnblogs.com/rjzheng/p/9041659.html)
-   [微服务缓存原理与最佳实践](https://talkgo.org/t/topic/1505/4)
-   [DB 缓存机制](https://go-zero.dev/cn/docs/blog/cache/cache)
-   [go-zero v1.10.0 Release](https://github.com/zeromicro/go-zero/releases/tag/v1.10.0)
-   [go-zero cachedsql.go 源码](https://github.com/zeromicro/go-zero/blob/v1.10.0/core/stores/sqlc/cachedsql.go)
-   [go-zero cachenode.go 源码](https://github.com/zeromicro/go-zero/blob/v1.10.0/core/stores/cache/cachenode.go)
-   [go-zero cleaner.go 源码](https://github.com/zeromicro/go-zero/blob/v1.10.0/core/stores/cache/cleaner.go)
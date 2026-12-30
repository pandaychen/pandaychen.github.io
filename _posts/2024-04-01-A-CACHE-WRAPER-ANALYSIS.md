---
layout:     post
title:      eko/gocache：一个缓存管理通用工具库的实现
subtitle:
date:       2024-04-01
author:     pandaychen
catalog:    true
tags:
    - Cache
---


##  0x00    前言
[gocache](https://github.com/eko/gocache) 是一个可扩展的缓存库（非缓存实现），它将不同的缓存后端统一抽象为一套接口，并在此基础上提供了多种高级缓存语义

-	作为上层封装了众多开源 cache 库 / redis 的实现
-	缓存语义的包装，比如 chain cache，loadable cache 等
-	支持 cache 类通用指标的采集（Prometheus）
-	v4 版本全面使用 Go 1.18+ 泛型封装

版本分析基于 [lib/v4.1.6](https://github.com/eko/gocache/releases)分析

####	整体架构

eko/gocache 的分层架构如下，自底向上分为 Store（存储适配器）、Codec（编解码 + 统计）、Cache（基础缓存）、高级模式（Chain/Loadable/Metric）四层：

```mermaid
flowchart TB
    subgraph application ["Application Layer"]
        App["用户代码"]
    end

    subgraph cacheAdapters ["Cache Adapters - 核心缓存模式"]
        Chain["ChainCache<br/>链式多级缓存"]
        Loadable["LoadableCache<br/>自动加载缓存"]
        Metric["MetricCache<br/>指标采集装饰器"]
        BasicCache["Cache<br/>基础缓存"]
    end

    subgraph codecLayer ["Codec Layer - 编解码 + 统计"]
        Codec["Codec<br/>Hit/Miss/Set/Del 统计"]
    end

    subgraph storeAdapters ["Store Adapters - 存储适配器"]
        Bigcache["BigcacheStore"]
        Ristretto["RistrettoStore"]
        GoCache["GoCacheStore"]
        RedisStore["RedisStore"]
        Memcache["MemcacheStore"]
        Freecache["FreecacheStore"]
        Rueidis["RueidisStore"]
    end

    App --> Chain
    App --> Loadable
    App --> Metric
    Chain --> BasicCache
    Loadable --> BasicCache
    Loadable --> Chain
    Metric --> BasicCache
    Metric --> Chain
    Metric --> Loadable
    BasicCache --> Codec
    Codec --> Bigcache
    Codec --> Ristretto
    Codec --> GoCache
    Codec --> RedisStore
    Codec --> Memcache
    Codec --> Freecache
    Codec --> Rueidis
```

其中高级模式可以任意嵌套组合，例如 `Metric` → `Loadable` → `Chain` → 多个 `Cache`，形成灵活的缓存拓扑

##	0x01	核心接口

####	StoreInterface：存储适配器接口

该 `interface` 表示可以在存储上执行的所有操作，并且每个操作都调用客户端库中的必要方法（屏蔽了各类库的底层接口）。v4 版本所有方法都接收 `context.Context`，使用 `any` 替代旧版的 `interface{}`，Option 改为函数式选项模式（variadic `...Option`）：

```GO
// store/interface.go
type StoreInterface interface {
	Get(ctx context.Context, key any) (any, error)
	GetWithTTL(ctx context.Context, key any) (any, time.Duration, error)
	Set(ctx context.Context, key any, value any, options ...Option) error
	Delete(ctx context.Context, key any) error
	Invalidate(ctx context.Context, options ...InvalidateOption) error
	Clear(ctx context.Context) error
	GetType() string
}
```

支持的 store adapters 如下：

* [Memory (bigcache)](https://github.com/allegro/bigcache) (allegro/bigcache)
* [Memory (ristretto)](https://github.com/dgraph-io/ristretto) (dgraph-io/ristretto)
* [Memory (go-cache)](https://github.com/patrickmn/go-cache) (patrickmn/go-cache)
* [Memcache](https://github.com/bradfitz/gomemcache) (bradfitz/memcache)
* [Redis](https://github.com/go-redis/redis) (go-redis/redis)
* [Redis (rueidis)](https://github.com/redis/rueidis) (redis/rueidis)
* [Freecache](https://github.com/coocood/freecache) (coocood/freecache)
* [Pegasus](https://pegasus.apache.org/) ([apache/incubator-pegasus](https://github.com/apache/incubator-pegasus)) [benchmark](https://pegasus.apache.org/overview/benchmark/)
* [Hazelcast](https://github.com/hazelcast/hazelcast-go-client) (hazelcast-go-client/hazelcast)

####	CacheInterface 与 SetterCacheInterface

`CacheInterface` 定义了对缓存项执行的所有必要操作：设置、获取、删除、使数据无效、清除所有缓存等方法。`SetterCacheInterface` 在此基础上增加了 `GetWithTTL`（返回 TTL 信息）和 `GetCodec`（获取底层编解码器），是 Chain 模式需要的接口：

```GO
// cache/interface.go
type CacheInterface[T any] interface {
	Get(ctx context.Context, key any) (T, error)
	Set(ctx context.Context, key any, object T, options ...store.Option) error
	Delete(ctx context.Context, key any) error
	Invalidate(ctx context.Context, options ...store.InvalidateOption) error
	Clear(ctx context.Context) error
	GetType() string	// 获取当前缓存类型是什么
}

// SetterCacheInterface 扩展了 CacheInterface，Chain 模式中每一层都需要实现该接口
type SetterCacheInterface[T any] interface {
	Get(ctx context.Context, key any) (T, error)
	Set(ctx context.Context, key any, object T, options ...store.Option) error
	Delete(ctx context.Context, key any) error
	Invalidate(ctx context.Context, options ...store.InvalidateOption) error
	Clear(ctx context.Context) error
	GetType() string	// 获取当前缓存类型是什么

	GetWithTTL(ctx context.Context, key any) (T, time.Duration, error)
	GetCodec() codec.CodecInterface
}
```

####	CacheKeyGenerator

对于非 `string` 类型的 key，gocache 支持通过 `CacheKeyGenerator` 接口自定义 key 的字符串化方式，否则默认用 MD5 哈希：

```GO
type CacheKeyGenerator interface {
	GetCacheKey() string
}
```

####	`CacheInterface` 的四种实现

-	`Cache`：基础缓存，通过 Codec 操作某个具体的 Store
-	`Chain`：链式缓存适配器，将多个缓存层串联，实现自动回填的多级缓存（如内存 + Redis，可利用内存缓存 + redis 构造一个分层缓存）
-	`Loadable`：自动加载缓存适配器，可设置回调函数，在数据过期或缓存 miss 时自动从数据源加载并写入缓存，内置 singleflight 防击穿（以便在数据过期 OR 无效时自动将其重新加载到缓存中）
-	`Metric`：指标采集装饰器，包装任意 `CacheInterface`，在每次操作后记录 Prometheus 指标。允许存储有关缓存数据的指标: 设置、获取、无效、成功或失败的项目数

##	0x02	Cache 基础模式与 Codec 层

####	Cache 结构

`Cache` 是最基本的缓存实现，它通过内部的 `Codec` 与具体的 `Store` 交互：

```GO
// cache/cache.go
type Cache[T any] struct {
	codec codec.CodecInterface
}

func New[T any](store store.StoreInterface) *Cache[T] {
	return &Cache[T]{
		codec: codec.New(store),
	}
}
```

`Cache` 的 `Get`/`Set` 等方法内部都先将 key 统一转为字符串（string 类型直接使用，`CacheKeyGenerator` 接口调用 `GetCacheKey()`，其他类型用 MD5 哈希），然后委托给 `Codec` 执行：

```GO
func (c *Cache[T]) Get(ctx context.Context, key any) (T, error) {
	cacheKey := c.getCacheKey(key)
	value, err := c.codec.Get(ctx, cacheKey)
	if err != nil {
		return *new(T), err
	}
	if v, ok := value.(T); ok {
		return v, nil
	}
	return *new(T), nil
}

func (c *Cache[T]) Set(ctx context.Context, key any, object T, options ...store.Option) error {
	cacheKey := c.getCacheKey(key)
	return c.codec.Set(ctx, cacheKey, object, options...)
}

func (c *Cache[T]) getCacheKey(key any) string {
	switch v := key.(type) {
	case string:
		return v
	case CacheKeyGenerator:
		return v.GetCacheKey()
	default:
		return checksum(key)  // MD5 哈希
	}
}
```

####	Codec 层：统计中间层

`Codec` 是连接 `Cache` 和 `Store` 的关键中间层，它不做任何数据变换，主要职责是**透传操作到 Store 并记录每种操作的统计数据**（命中次数、未命中次数、设置成功 / 失败次数等）：

```GO
// codec/codec.go
type Stats struct {
	Hits              int
	Miss              int
	SetSuccess        int
	SetError          int
	DeleteSuccess     int
	DeleteError       int
	InvalidateSuccess int
	InvalidateError   int
	ClearSuccess      int
	ClearError        int
}

type Codec struct {
	store    store.StoreInterface
	stats    *Stats
	statsMtx sync.Mutex
}
```

以 `Get` 和 `Set` 为例，Codec 在每次操作后更新统计：

```GO
func (c *Codec) Get(ctx context.Context, key any) (any, error) {
	val, err := c.store.Get(ctx, key)
	c.statsMtx.Lock()
	defer c.statsMtx.Unlock()
	if err == nil {
		c.stats.Hits++
	} else {
		c.stats.Miss++
	}
	return val, err
}

func (c *Codec) Set(ctx context.Context, key any, value any, options ...store.Option) error {
	err := c.store.Set(ctx, key, value, options...)
	c.statsMtx.Lock()
	defer c.statsMtx.Unlock()
	if err == nil {
		c.stats.SetSuccess++
	} else {
		c.stats.SetError++
	}
	return err
}
```

这些统计数据会被 `MetricCache` 读取并暴露为 Prometheus 指标，形成了 **Store → Codec(统计) → Cache → Metric(暴露)** 的完整可观测链路

##	0x03	Chain 模式详解

Chain 是 eko/gocache 实现多级缓存的核心模式。它将多个缓存层（如 L1 本地缓存 + L2 Redis）串联起来，读取时从前往后逐层查询，命中后异步回填前面的缓存层

####	核心结构

```GO
// cache/chain.go
type chainKeyValue[T any] struct {
	key          any
	value        T
	ttl          time.Duration
	cacheAddress *string    // 命中的缓存层的内存地址（用于回填时识别断点）
}

// ChainCache represents the configuration needed by a cache aggregator
type ChainCache[T any] struct {
	caches     []SetterCacheInterface[T]   // 有序的缓存层列表
	setChannel chan *chainKeyValue[T]       // 异步回填通道（缓冲区 10000）
}

func NewChain[T any](caches ...SetterCacheInterface[T]) *ChainCache[T] {
	chain := &ChainCache[T]{
		caches:     caches,
		setChannel: make(chan *chainKeyValue[T], 10000),
	}
	go chain.setter()   // 启动后台 goroutine 处理异步回填
	return chain
}
```

`setChannel` 缓冲区大小为 `10000`，这是一个权衡：过小会在高并发场景下阻塞 `Get` 调用方，过大则占用更多内存。生产环境中如果缓存 miss 率很高，需关注该 channel 是否成为瓶颈

####	Get：逐层查询 + 异步回填

```GO
// Get returns the object stored in cache if it exists
func (c *ChainCache[T]) Get(ctx context.Context, key any) (T, error) {
	var object T
	var err error
	var ttl time.Duration

	for _, cache := range c.caches {
		// 用缓存实例的内存地址作为标识（而非 storeType 字符串，因为同类型可能有多个实例）
		cacheAddress := fmt.Sprintf("%p", cache)

		object, ttl, err = cache.GetWithTTL(ctx, key)
		if err == nil {
			// 命中后将数据发送到异步回填通道
			// 如果查询到了，那么会异步设置
			c.setChannel <- &chainKeyValue[T]{key, object, ttl, &cacheAddress}
			return object, nil
		}
	}
	// 所有层都未命中
	return object, err
}
```

####	setter：异步回填机制

`setter` 是一个常驻后台 goroutine，它从 `setChannel` 中消费数据，将命中的值回填到**命中层之前的所有缓存层**：

```GO
// setter sets a value in available caches, until a given cache layer
func (c *ChainCache[T]) setter() {
	for item := range c.setChannel {
		for _, cache := range c.caches {
			cacheAddress := fmt.Sprintf("%p", cache)
			// 遍历到命中层时停止，不需要回填命中层自身及其后面的层
			if item.cacheAddress != nil && *item.cacheAddress == cacheAddress {
				break
			}
			cache.Set(context.Background(), item.key, item.value, store.WithExpiration(item.ttl))
		}
	}
}
```

这里使用**内存地址比较**（`fmt.Sprintf("%p", cache)`）而非 `storeType` 字符串比较，原因是：当链中有多个相同类型的 store 实例（如两个不同的 Redis 节点）时，`storeType` 无法区分它们

异步回填的完整流程如下：

```mermaid
sequenceDiagram
    participant App as Application
    participant Chain as ChainCache
    participant L1 as "L1: Ristretto Cache"
    participant L2 as "L2: Redis Cache"
    participant SetCh as "setChannel (buffer=10000)"
    participant Setter as "setter goroutine"

    App->>Chain: Get(ctx, key)
    Chain->>L1: GetWithTTL(ctx, key)
    alt L1 命中
        L1-->>Chain: return (value, ttl, nil)
        Note over Chain: cacheAddress = L1 的地址<br/>回填通道：无需回填（已是第一层）
        Chain-->>App: return value
    else L1 未命中
        L1-->>Chain: error
        Chain->>L2: GetWithTTL(ctx, key)
        alt L2 命中
            L2-->>Chain: return (value, ttl, nil)
            Chain->>SetCh: push {key, value, ttl, L2_addr}
            Chain-->>App: return value
            Note over Setter: 异步消费
            Setter->>SetCh: pop item
            Setter->>L1: Set(key, value, ttl)
            Note over Setter: 遍历到 L2_addr 时 break<br/>L2 自身不需要回填
        else L2 也未命中
            L2-->>Chain: error
            Chain-->>App: return error
        end
    end
```

####	Set：同步写入所有层

与 `Get` 的异步回填不同，**`Set` 是同步写入所有缓存层的，确保数据在所有层都被设置**：

```GO
func (c *ChainCache[T]) Set(ctx context.Context, key any, object T, options ...store.Option) error {
	errs := []error{}
	for _, cache := range c.caches {
		err := cache.Set(ctx, key, object, options...)
		if err != nil {
			storeType := cache.GetCodec().GetStore().GetType()
			errs = append(errs, fmt.Errorf(
				"unable to set item into cache with store '%s': %w", storeType, err,
			))
		}
	}
	return errors.Join(errs...)
}
```

注意 `Set` 不会因为某一层失败就停止，而是继续写入其他层，最终合并所有错误返回

####	Delete / Invalidate / Clear：遍历所有层

删除和清空操作遍历所有缓存层执行，确保数据在所有层都被清除：

```GO
func (c *ChainCache[T]) Delete(ctx context.Context, key any) error {
	for _, cache := range c.caches {
		cache.Delete(ctx, key)
	}
	return nil
}

func (c *ChainCache[T]) Invalidate(ctx context.Context, options ...store.InvalidateOption) error {
	for _, cache := range c.caches {
		cache.Invalidate(ctx, options...)
	}
	return nil
}

func (c *ChainCache[T]) Clear(ctx context.Context) error {
	for _, cache := range c.caches {
		cache.Clear(ctx)
	}
	return nil
}
```

####	Chain 模式的设计特点

| 操作 | 行为 | 同步/异步 |
|------|------|-----------|
| `Get` | 从前到后逐层查询，命中后回填前面的层 | 查询同步，回填异步 |
| `Set` | 写入所有缓存层 | 同步 |
| `Delete` | 删除所有缓存层 | 同步 |
| `Invalidate` | 使所有层的相关缓存失效 | 同步 |
| `Clear` | 清空所有缓存层 | 同步 |

##	0x04	Loadable 模式详解

Loadable 是 eko/gocache 中实现缓存 **Read-Through** 语义的核心模式。它包装一个 `CacheInterface`（可以是 `Cache`，也可以是 `ChainCache`），当缓存 miss 时自动调用用户提供的 `loadFunc` 从数据源加载数据，并异步写入缓存。内置 `singleflight` 防止缓存击穿

####	核心结构

```GO
// cache/loadable.go
type LoadFunction[T any] func(ctx context.Context, key any) (T, []store.Option, error)

type loadableKeyValue[T any] struct {
	key     any
	value   T
	options []store.Option
}

type LoadableCache[T any] struct {
	singleFlight singleflight.Group       // 防击穿：同一 key 同一时刻只有一个请求执行
	loadFunc     LoadFunction[T]          // 用户提供的数据加载函数
	cache        CacheInterface[T]        // 被包装的缓存（可以是 Cache、ChainCache 等）
	setChannel   chan *loadableKeyValue[T] // 异步写入缓存的通道（缓冲区 10000）
	setCache     sync.Map                 // 临时缓存：在异步写入完成前暂存数据
	setterWg     *sync.WaitGroup          // 用于 Close() 时等待 setter goroutine 退出
}

func NewLoadable[T any](loadFunc LoadFunction[T], cache CacheInterface[T]) *LoadableCache[T] {
	loadable := &LoadableCache[T]{
		loadFunc:   loadFunc,
		cache:      cache,
		setChannel: make(chan *loadableKeyValue[T], 10000),
		setterWg:   &sync.WaitGroup{},
	}
	loadable.setterWg.Add(1)
	go loadable.setter()   // 启动后台 goroutine 异步写缓存
	return loadable
}
```

####	Get 流程：singleflight + 三级查找 + 异步写入

`Get` 方法是 Loadable 模式的核心，其内部逻辑如下：

```mermaid
flowchart TB
    Start["Get(ctx, key)"] --> SF["singleflight.Do(cacheKey, fn)"]
    SF --> CheckSetCache{"setCache 中<br/>是否有临时数据?"}
    CheckSetCache -->|"有"| ReturnTemp["返回临时数据"]
    CheckSetCache -->|"没有"| CheckCache{"底层 cache.Get<br/>是否命中?"}
    CheckCache -->|"命中"| ReturnCache["返回缓存数据"]
    CheckCache -->|"未命中"| LoadFn["执行 loadFunc<br/>从数据源加载"]
    LoadFn --> LoadOK{"加载成功?"}
    LoadOK -->|"是"| StoreTemp["存入 setCache 临时缓存"]
    StoreTemp --> PushCh["推入 setChannel 异步写缓存"]
    PushCh --> ReturnLoad["返回加载的数据"]
    LoadOK -->|"否"| ReturnErr["返回错误"]

    ReturnTemp --> TypeAssert["类型断言 T"]
    ReturnCache --> TypeAssert
    ReturnLoad --> TypeAssert
    TypeAssert --> Done["返回给调用方"]
```

对应的源码如下：

```GO
func (c *LoadableCache[T]) Get(ctx context.Context, key any) (T, error) {
	cacheKey := c.getCacheKey(key)

	if value, err, _ := c.singleFlight.Do(
		cacheKey,
		func() (any, error) {
			// 第一级：检查 setCache 临时缓存（setter 还未写入底层 cache 的数据）
			if v, ok := c.setCache.Load(cacheKey); ok {
				return v, nil
			}

			// 第二级：查询底层 cache（可能是 Cache、ChainCache 等）
			if v, err := c.cache.Get(ctx, key); err == nil {
				return v, err
			}

			// 第三级：调用 loadFunc 从数据源加载
			if value, options, err := c.loadFunc(ctx, key); err == nil {
				// 先存入 setCache，让后续的并发请求能立即读到
				c.setCache.Store(cacheKey, value)
				// 异步写入底层 cache
				c.setChannel <- &loadableKeyValue[T]{
					key:     key,
					value:   value,
					options: options,
				}
				return value, err
			} else {
				return *new(T), err
			}
		},
	); err != nil {
		return *new(T), err
	} else if value, ok := value.(T); ok {
		return value, err
	} else {
		// 类型断言失败（理论上不应该发生）
		zero := *new(T)
		return zero, errors.New(fmt.Sprintf(
			"type assertion failed: expected %s, got %s",
			reflect.TypeOf(zero), reflect.TypeOf(value),
		))
	}
}
```

这里有几个关键的设计点：

1. **singleflight 防击穿**：同一 `cacheKey` 的并发请求只有一个会真正执行 `loadFunc`，其余等待并共享结果
2. **setCache 临时缓存**：在异步 `setter` 将数据写入底层 cache 之前，`setCache`（sync.Map）提供了一个临时的数据暂存，防止在 setter 处理延迟期间其他请求再次触发 `loadFunc`
3. **异步写缓存**：通过 `setChannel` 将写操作推到后台 goroutine，`Get` 方法本身不阻塞在缓存写入上

####	setter：异步写入 + 清理临时缓存

```GO
func (c *LoadableCache[T]) setter() {
	defer c.setterWg.Done()
	for item := range c.setChannel {
		// 写入底层 cache
		c.Set(context.Background(), item.key, item.value, item.options...)
		// 写入完成后删除 setCache 中的临时数据
		cacheKey := c.getCacheKey(item.key)
		c.setCache.Delete(cacheKey)
	}
}
```

`setCache` 的生命周期是：`loadFunc` 返回时写入 → `setter` 成功写入底层 cache 后删除。这保证了在异步写入的窗口期内，并发请求仍然能读到正确的数据

####	Close：优雅关闭

```GO
func (c *LoadableCache[T]) Close() error {
	close(c.setChannel)    // 关闭通道，setter goroutine 会在处理完剩余数据后退出
	c.setterWg.Wait()      // 等待 setter goroutine 退出
	return nil
}
```

####	Loadable 模式的时序图

完整的请求时序如下：

```mermaid
sequenceDiagram
    participant App as Application
    participant SF as Singleflight
    participant SC as setCache(sync.Map)
    participant Cache as 底层 Cache/Chain
    participant LF as loadFunc(数据源)
    participant SetCh as setChannel
    participant Setter as setter goroutine

    App->>SF: Do(cacheKey, fn)
    Note over SF: 相同 key 的并发请求<br/>只有一个执行，其余等待

    SF->>SC: Load(cacheKey)
    alt setCache 命中
        SC-->>SF: return value
    else setCache 未命中
        SF->>Cache: Get(ctx, key)
        alt Cache 命中
            Cache-->>SF: return value
        else Cache 也未命中
            SF->>LF: loadFunc(ctx, key)
            LF-->>SF: return (value, options)
            SF->>SC: Store(cacheKey, value)
            SF->>SetCh: push {key, value, options}
        end
    end

    SF-->>App: return value

    Note over Setter: 异步处理
    Setter->>SetCh: pop item
    Setter->>Cache: Set(key, value, options)
    Setter->>SC: Delete(cacheKey)
```


##	0x05	Metric 模式详解

Metric 是一个**装饰器模式**的实现，它包装任意 `CacheInterface`，在每次 `Get` 操作后读取底层 `Codec` 的统计数据并上报为 Prometheus 指标

####	核心结构

```GO
// cache/metric.go
type MetricCache[T any] struct {
	metrics metrics.MetricsInterface   // Prometheus 指标上报接口
	cache   CacheInterface[T]          // 被装饰的缓存
}

func NewMetric[T any](metrics metrics.MetricsInterface, cache CacheInterface[T]) *MetricCache[T] {
	metricCache := &MetricCache[T]{
		metrics: metrics,
		cache:   cache,
	}
	metricCache.updateMetrics(cache)
	return metricCache
}
```

####	Get + 指标更新

```GO
func (c *MetricCache[T]) Get(ctx context.Context, key any) (T, error) {
	result, err := c.cache.Get(ctx, key)
	c.updateMetrics(c.cache)
	return result, err
}
```

####	递归统计：支持 ChainCache 多层指标

`updateMetrics` 的关键设计在于它能**递归地遍历 ChainCache 内部的每个缓存层**，分别收集每一层的 Codec 统计：

```GO
func (c *MetricCache[T]) updateMetrics(cache CacheInterface[T]) {
	switch current := cache.(type) {
	case *ChainCache[T]:
		// Chain 模式：递归遍历每一层
		for _, cache := range current.GetCaches() {
			c.updateMetrics(cache)
		}
	case SetterCacheInterface[T]:
		// 基础 Cache：从 Codec 读取统计并上报
		c.metrics.RecordFromCodec(current.GetCodec())
	}
}
```

这意味着当 `Metric` 包装一个 `Chain(ristretto, redis)` 时，Prometheus 中会分别看到 ristretto 和 redis 两个 store 的命中率、设置次数等独立指标

####	Metric + Chain 的指标采集流程

```mermaid
flowchart TB
    subgraph metric ["MetricCache"]
        updateMetrics["updateMetrics()"]
    end

    subgraph chain ["ChainCache"]
        L1Cache["Cache-Ristretto"]
        L2Cache["Cache-Redis"]
    end

    subgraph codecStats ["Codec Stats"]
        L1Codec["Codec(Ristretto)<br/>Hits: 950, Miss: 50"]
        L2Codec["Codec(Redis)<br/>Hits: 45, Miss: 5"]
    end

    subgraph prom ["Prometheus"]
        RistrettoMetrics["ristretto_hits: 950<br/>ristretto_miss: 50"]
        RedisMetrics["redis_hits: 45<br/>redis_miss: 5"]
    end

    updateMetrics -->|"type switch: ChainCache"| chain
    chain --> L1Cache
    chain --> L2Cache
    L1Cache --> L1Codec
    L2Cache --> L2Codec
    L1Codec -->|"RecordFromCodec"| RistrettoMetrics
    L2Codec -->|"RecordFromCodec"| RedisMetrics
```

####	其他方法

`Set`/`Delete`/`Invalidate`/`Clear` 均直接委托给被包装的缓存，不做额外处理：

```GO
func (c *MetricCache[T]) Set(ctx context.Context, key any, object T, options ...store.Option) error {
	return c.cache.Set(ctx, key, object, options...)
}

func (c *MetricCache[T]) Delete(ctx context.Context, key any) error {
	return c.cache.Delete(ctx, key)
}
```

##	0x06	组合使用与经典示例

eko/gocache 的强大之处在于四种模式可以任意嵌套组合。以下是三种典型的使用场景

####	示例 1：基础 Chain 多级缓存（L1 ristretto + L2 Redis）

最常见的使用场景（链式缓存），本地缓存作为 L1 降低 Redis 访问量，Redis 作为 L2 提供跨实例共享缓存。当 L1 miss 但 L2 命中时，数据自动回填到 L1：

```GO
package main

import (
	"context"
	"fmt"
	"time"

	"github.com/dgraph-io/ristretto"
	"github.com/redis/go-redis/v9"

	"github.com/eko/gocache/lib/v4/cache"
	"github.com/eko/gocache/lib/v4/store"
	ristretto_store "github.com/eko/gocache/store/ristretto/v4"
	redis_store "github.com/eko/gocache/store/redis/v4"
)

func main() {
	ristrettoCache, _ := ristretto.NewCache(&ristretto.Config{
		NumCounters: 1000,
		MaxCost:     100,
		BufferItems: 64,
	})

	redisClient := redis.NewClient(&redis.Options{Addr: "127.0.0.1:6379"})

	ristrettoStore := ristretto_store.NewRistretto(ristrettoCache)
	redisStore := redis_store.NewRedis(redisClient, store.WithExpiration(5*time.Minute))

	// 构建链式缓存：L1(ristretto) -> L2(redis)
	chainCache := cache.NewChain[any](
		cache.New[any](ristrettoStore),
		cache.New[any](redisStore),
	)

	ctx := context.Background()

	// 写入时同步写入两层
	chainCache.Set(ctx, "user:1001", map[string]any{
		"name": "pandaychen",
		"role": "admin",
	}, store.WithExpiration(10*time.Minute))

	// 读取：先查 L1，miss 则查 L2，命中后自动回填 L1
	value, err := chainCache.Get(ctx, "user:1001")
	if err == nil {
		fmt.Printf("got: %v\n", value)
	}
}
```

####	示例 2：Loadable + Chain 组合（L1 + L2 + DB 三级缓存）

在 Chain 多级缓存的基础上，用 Loadable 包装，实现完整的 L1 → L2 → DB 的 Read-Through 语义。缓存全部 miss 时自动从 DB 加载并回填所有缓存层：

```GO
package main

import (
	"context"
	"database/sql"
	"fmt"
	"time"

	"github.com/dgraph-io/ristretto"
	"github.com/redis/go-redis/v9"

	"github.com/eko/gocache/lib/v4/cache"
	"github.com/eko/gocache/lib/v4/store"
	ristretto_store "github.com/eko/gocache/store/ristretto/v4"
	redis_store "github.com/eko/gocache/store/redis/v4"
)

var db *sql.DB // 假设已初始化

func main() {
	ristrettoCache, _ := ristretto.NewCache(&ristretto.Config{
		NumCounters: 10000,
		MaxCost:     1000,
		BufferItems: 64,
	})

	redisClient := redis.NewClient(&redis.Options{Addr: "127.0.0.1:6379"})

	ristrettoStore := ristretto_store.NewRistretto(ristrettoCache)
	redisStore := redis_store.NewRedis(redisClient, store.WithExpiration(30*time.Minute))

	// 第一步：构建链式缓存
	chainCache := cache.NewChain[string](
		cache.New[string](ristrettoStore),
		cache.New[string](redisStore),
	)

	// 第二步：用 Loadable 包装，提供 DB 加载函数
	loadableCache := cache.NewLoadable[string](
		func(ctx context.Context, key any) (string, []store.Option, error) {
			// 从 DB 加载数据
			userID := key.(string)
			var name string
			err := db.QueryRowContext(ctx,
				"SELECT name FROM users WHERE id = ?", userID,
			).Scan(&name)
			if err != nil {
				return "", nil, err
			}
			// 返回值和缓存选项（如 TTL）
			return name, []store.Option{store.WithExpiration(1 * time.Hour)}, nil
		},
		chainCache,
	)
	defer loadableCache.Close()

	ctx := context.Background()

	// 首次调用：L1 miss → L2 miss → loadFunc 从 DB 加载 → 异步写入 L1+L2
	name, err := loadableCache.Get(ctx, "user:1001")
	if err == nil {
		fmt.Printf("user name: %s\n", name)
	}

	// 后续调用：直接命中 L1（或 L2），不再访问 DB
	name, _ = loadableCache.Get(ctx, "user:1001")
	fmt.Printf("cached: %s\n", name)
}
```

该组合的数据流如下：

```mermaid
flowchart LR
    App["Application"] --> Loadable["LoadableCache<br/>singleflight 防击穿"]
    Loadable -->|"Get"| Chain["ChainCache"]
    Chain --> L1["L1: Ristretto<br/>TTL: 5min"]
    Chain --> L2["L2: Redis<br/>TTL: 30min"]
    Loadable -->|"cache 全部 miss"| DB["loadFunc<br/>查询 MySQL"]
    DB -->|"异步回填"| Chain
```

####	示例 3：Metric + Loadable + Chain 全功能组合

在示例 2 的基础上再包一层 Metric，实现完整的可观测性。这是生产环境推荐的完整组合：

```GO
package main

import (
	"context"
	"fmt"
	"time"

	"github.com/dgraph-io/ristretto"
	"github.com/prometheus/client_golang/prometheus"
	"github.com/redis/go-redis/v9"

	"github.com/eko/gocache/lib/v4/cache"
	"github.com/eko/gocache/lib/v4/metrics"
	"github.com/eko/gocache/lib/v4/store"
	ristretto_store "github.com/eko/gocache/store/ristretto/v4"
	redis_store "github.com/eko/gocache/store/redis/v4"
)

func main() {
	ristrettoCache, _ := ristretto.NewCache(&ristretto.Config{
		NumCounters: 10000,
		MaxCost:     1000,
		BufferItems: 64,
	})
	redisClient := redis.NewClient(&redis.Options{Addr: "127.0.0.1:6379"})

	ristrettoStore := ristretto_store.NewRistretto(ristrettoCache)
	redisStore := redis_store.NewRedis(redisClient, store.WithExpiration(30*time.Minute))

	// 第一层：Chain 多级缓存
	chainCache := cache.NewChain[any](
		cache.New[any](ristrettoStore),
		cache.New[any](redisStore),
	)

	// 第二层：Loadable 自动加载
	loadableCache := cache.NewLoadable[any](
		func(ctx context.Context, key any) (any, []store.Option, error) {
			// 模拟从数据源加载
			return fmt.Sprintf("value-for-%v", key),
				[]store.Option{store.WithExpiration(1 * time.Hour)}, nil
		},
		chainCache,
	)
	defer loadableCache.Close()

	// 第三层：Metric 指标采集
	promMetrics := metrics.NewPrometheus("my_service")
	metricCache := cache.NewMetric[any](promMetrics, loadableCache)

	// 注册到 Prometheus（配合 HTTP handler 暴露 /metrics）
	_ = prometheus.DefaultRegisterer

	ctx := context.Background()
	value, _ := metricCache.Get(ctx, "config:feature_flags")
	fmt.Printf("value: %v\n", value)
}
```

嵌套层次为 `Metric → Loadable → Chain → [Cache(ristretto), Cache(redis)]`，对应的请求路径：

```mermaid
flowchart LR
    App["Application"] --> Metric["MetricCache<br/>Prometheus 指标"]
    Metric --> Loadable["LoadableCache<br/>singleflight + loadFunc"]
    Loadable --> Chain["ChainCache<br/>异步回填"]
    Chain --> L1["Cache-Ristretto"]
    Chain --> L2["Cache-Redis"]
    Metric -.->|"每次 Get 后采集"| Prom["Prometheus<br/>hits/miss/set 指标"]
```


##  0x07    参考
-   [I wrote Gocache: a complete and extensible Go cache library](https://vincent.composieux.fr/article/i-wrote-gocache-a-complete-and-extensible-go-cache-library)
-   [eko/gocache 源码](https://github.com/eko/gocache)
-   [eko/gocache v4 GoDoc](https://pkg.go.dev/github.com/eko/gocache/lib/v4)
-   [微服务中的缓存（二）：微服务基础之多级服务缓存](https://pandaychen.github.io/2020/04/10/MICROSVC-CACHE-INTRO/)

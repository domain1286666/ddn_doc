# Moka 缓存库

Moka 是一个快速、并发的 Rust 缓存库，灵感来自 Java 的 Caffeine 库。

## 概述

### 特点

| 特性 | 描述 |
|------|------|
| 高并发 | 基于哈希映射的无锁并发缓存 |
| 多种缓存类型 | 同步和异步实现 |
| 智能淘汰 | TinyLFU 和 LRU 策略 |
| 过期支持 | TTL、TTI 和变量过期 |
| 监听器 | 淘汰事件回调 |

## 缓存类型

### 1. 同步缓存 (sync 模块)

```rust
use moka::sync::Cache;
use std::time::Duration;

// 创建缓存
let cache: Cache<String, String> = Cache::builder()
    .max_capacity(10_000)
    .time_to_live(Duration::from_secs(3600))
    .time_to_idle(Duration::from_secs(600))
    .build();

// 插入
cache.insert("key".to_string(), "value".to_string());

// 获取
if let Some(value) = cache.get(&"key".to_string()) {
    println!("Found: {}", value);
}

// 获取或插入
let value = cache.get_with("key2".to_string(), || {
    // 只在缓存未命中时执行
    expensive_computation()
});

// 移除
cache.invalidate(&"key".to_string());

// 清空
cache.invalidate_all();
```

### 2. 分段缓存 (SegmentedCache)

适用于更高并发场景：

```rust
use moka::sync::SegmentedCache;

let cache: SegmentedCache<String, Vec<u8>> = SegmentedCache::builder(16) // 16 段
    .max_capacity(100_000)
    .build();
```

### 3. 异步缓存 (future 模块)

```rust
use moka::future::Cache;
use std::time::Duration;

// 需要 feature = "future"
let cache: Cache<String, String> = Cache::builder()
    .max_capacity(10_000)
    .time_to_live(Duration::from_secs(3600))
    .build();

// 异步操作
cache.insert("key".to_string(), "value".to_string()).await;

let value = cache.get(&"key".to_string()).await;

// 获取或异步计算
let value = cache.get_with("key".to_string(), async {
    async_expensive_computation().await
}).await;
```

## 容量限制

### 按条目数限制

```rust
let cache: Cache<String, String> = Cache::builder()
    .max_capacity(10_000)  // 最多 10,000 条目
    .build();
```

### 按权重限制 (Size-Aware Eviction)

```rust
use moka::sync::Cache;

let cache: Cache<String, Vec<u8>> = Cache::builder()
    .weigher(|_key, value: &Vec<u8>| -> u32 {
        // 根据值的大小计算权重
        value.len().try_into().unwrap_or(u32::MAX)
    })
    .max_capacity(100_000_000)  // 最大总权重 ~100MB
    .build();
```

## 淘汰策略

### TinyLFU (默认)

结合 LRU 淘汰和 LFU 准入的混合策略：

```rust
// TinyLFU 是默认策略，无需额外配置
let cache: Cache<String, String> = Cache::builder()
    .max_capacity(10_000)
    .build();
```

**TinyLFU 特点**:
- 基于访问频率决定是否准入新条目
- 使用 Count-Min Sketch 估算频率
- 内存开销极小
- 适合数据库、搜索、分析等工作负载

### LRU

简单的最近最少使用策略：

```rust
use moka::sync::Cache;
use moka::policy::EvictionPolicy;

let cache: Cache<String, String> = Cache::builder()
    .max_capacity(10_000)
    .eviction_policy(EvictionPolicy::lru())
    .build();
```

**LRU 适用场景**:
- 偏重时效性的工作负载
- 作业队列
- 事件流

## 过期配置

### Time To Live (TTL)

条目在插入后固定时间过期：

```rust
let cache: Cache<String, String> = Cache::builder()
    .time_to_live(Duration::from_secs(3600))  // 1 小时后过期
    .build();
```

### Time To Idle (TTI)

条目在最后访问后固定时间过期：

```rust
let cache: Cache<String, String> = Cache::builder()
    .time_to_idle(Duration::from_secs(600))  // 10 分钟无访问则过期
    .build();
```

### 组合使用

```rust
let cache: Cache<String, String> = Cache::builder()
    .time_to_live(Duration::from_secs(3600))   // 最多存活 1 小时
    .time_to_idle(Duration::from_secs(600))    // 或 10 分钟无访问
    .build();
```

### 变量过期 (Per-Entry Expiration)

```rust
use moka::sync::Cache;
use moka::Expiry;
use std::time::{Duration, Instant};

struct MyExpiry;

impl Expiry<String, String> for MyExpiry {
    fn expire_after_create(
        &self,
        _key: &String,
        value: &String,
        _current_time: Instant,
    ) -> Option<Duration> {
        // 根据值长度设置不同过期时间
        if value.len() > 100 {
            Some(Duration::from_secs(60))
        } else {
            Some(Duration::from_secs(300))
        }
    }

    fn expire_after_read(
        &self,
        _key: &String,
        _value: &String,
        _current_time: Instant,
        _current_duration: Option<Duration>,
        _last_modified_at: Instant,
    ) -> Option<Duration> {
        // 读取后不改变过期时间
        None
    }

    fn expire_after_update(
        &self,
        _key: &String,
        _value: &String,
        _current_time: Instant,
        _current_duration: Option<Duration>,
    ) -> Option<Duration> {
        // 更新后重置过期时间
        Some(Duration::from_secs(300))
    }
}

let cache: Cache<String, String> = Cache::builder()
    .max_capacity(10_000)
    .expire_after(MyExpiry)
    .build();
```

## 淘汰监听器

```rust
use moka::sync::Cache;
use moka::notification::RemovalCause;

let cache: Cache<String, String> = Cache::builder()
    .max_capacity(100)
    .eviction_listener(|key, value, cause| {
        match cause {
            RemovalCause::Expired => {
                println!("Key {} expired", key);
            }
            RemovalCause::Explicit => {
                println!("Key {} explicitly removed", key);
            }
            RemovalCause::Replaced => {
                println!("Key {} replaced", key);
            }
            RemovalCause::Size => {
                println!("Key {} evicted due to size", key);
            }
        }
    })
    .build();
```

## 并发架构

### 内部工作原理

```
┌─────────────────────────────────────────────────────────┐
│                      Cache                              │
│  ┌───────────────────────────────────────────────────┐  │
│  │              Concurrent HashMap                   │  │
│  │  (DashMap / 分段锁)                               │  │
│  └───────────────────────────────────────────────────┘  │
│                          │                              │
│                          ▼                              │
│  ┌───────────────────────────────────────────────────┐  │
│  │           Bounded Channel (读/写操作)             │  │
│  │  批量处理: 64 操作 或 300ms 间隔                  │  │
│  └───────────────────────────────────────────────────┘  │
│                          │                              │
│                          ▼                              │
│  ┌───────────────────────────────────────────────────┐  │
│  │         Policy Data (Lock-guarded)                │  │
│  │  - 访问顺序队列                                   │  │
│  │  - 写入顺序队列                                   │  │
│  │  - TinyLFU 频率估算器                            │  │
│  │  - 定时器轮 (过期)                               │  │
│  └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### 最终一致性

策略数据异步更新，减少锁竞争。这意味着：
- 容量限制是"软性"的，可能短暂超出
- 高并发下性能更好

## 实用方法

### 获取或计算

```rust
// 同步版本
let value = cache.get_with(key, || compute_value());

// 异步版本
let value = cache.get_with(key, async { async_compute_value().await }).await;

// 可失败版本
let result = cache.try_get_with(key, || -> Result<Value, Error> {
    compute_value_or_fail()
});
```

### 批量操作

```rust
// 批量失效
cache.invalidate_all();

// 条件失效
cache.invalidate_entries_if(|key, _value| {
    key.starts_with("temp_")
});
```

### 统计信息

```rust
// 需要 feature = "sync" 或 "future"
let entry_count = cache.entry_count();
let weighted_size = cache.weighted_size();
```

## Cargo 配置

```toml
[dependencies]
# 同步缓存
moka = { version = "0.12", features = ["sync"] }

# 异步缓存
moka = { version = "0.12", features = ["future"] }

# 两者都要
moka = { version = "0.12", features = ["sync", "future"] }
```

## 性能优化建议

### 1. 选择合适的缓存类型

```rust
// 单线程或低并发
use moka::sync::Cache;

// 高并发
use moka::sync::SegmentedCache;

// 异步应用
use moka::future::Cache;
```

### 2. 合理设置容量

```rust
// 预估最大条目数
let estimated_max_entries = 10_000;

// 预留 20% 余量
let cache: Cache<K, V> = Cache::builder()
    .max_capacity((estimated_max_entries as f64 * 1.2) as u64)
    .build();
```

### 3. 使用权重避免大对象问题

```rust
let cache: Cache<String, Vec<u8>> = Cache::builder()
    .weigher(|_k, v: &Vec<u8>| v.len() as u32)
    .max_capacity(100 * 1024 * 1024)  // 100MB
    .build();
```

## 与其他缓存库对比

| 特性 | moka | cached | lru | quick_cache |
|------|------|--------|-----|-------------|
| 并发安全 | ✅ | ✅ | 需封装 | ✅ |
| 异步支持 | ✅ | ✅ | ❌ | ❌ |
| TinyLFU | ✅ | ❌ | ❌ | ❌ |
| TTL/TTI | ✅ | ✅ | ❌ | ✅ |
| 淘汰监听 | ✅ | ❌ | ❌ | ❌ |

## MSRV

- sync 和 future: Rust 1.70.0+
- 滚动 6 个月 MSRV 策略

---

**来源**:
- https://docs.rs/moka
- https://github.com/moka-rs/moka

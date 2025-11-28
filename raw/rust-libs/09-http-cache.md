# HTTP 缓存中间件

本文档介绍 Rust 生态系统中用于 HTTP 缓存的库和实现方法。

## http-cache 库

http-cache 是一个符合 RFC 9111 规范的 HTTP 缓存中间件。

### 核心特性

| 特性 | 描述 |
|------|------|
| RFC 9111 合规 | 遵循 HTTP 缓存语义规范 |
| 可插拔存储 | 支持多种缓存后端 |
| 中间件集成 | 支持 reqwest、surf 等客户端 |
| 条件请求 | 自动处理 ETag/Last-Modified |

### 基础使用

```rust
use http_cache_reqwest::{Cache, CacheMode, HttpCache, HttpCacheOptions, MokaManager};
use reqwest::Client;
use reqwest_middleware::{ClientBuilder, ClientWithMiddleware};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = ClientBuilder::new(Client::new())
        .with(Cache(HttpCache {
            mode: CacheMode::Default,
            manager: MokaManager::default(),
            options: HttpCacheOptions::default(),
        }))
        .build();

    // 第一次请求 - 从源获取
    let response = client.get("https://api.example.com/data").send().await?;

    // 第二次请求 - 可能从缓存获取
    let response = client.get("https://api.example.com/data").send().await?;

    Ok(())
}
```

### 缓存模式

```rust
use http_cache_reqwest::CacheMode;

// 默认模式 - 遵循 HTTP 缓存语义
let mode = CacheMode::Default;

// 强制缓存 - 始终使用缓存（如果存在）
let mode = CacheMode::ForceCache;

// 仅缓存 - 只从缓存读取，不发送网络请求
let mode = CacheMode::OnlyIfCached;

// 不存储 - 发送请求但不缓存响应
let mode = CacheMode::NoStore;

// 重新验证 - 始终重新验证缓存
let mode = CacheMode::NoCache;

// 刷新 - 强制从网络获取
let mode = CacheMode::Reload;
```

### 缓存管理器

#### Moka 管理器（内存）

```rust
use http_cache_reqwest::MokaManager;

// 默认配置
let manager = MokaManager::default();

// 自定义配置
use moka::future::Cache;

let cache = Cache::builder()
    .max_capacity(1000)
    .time_to_live(Duration::from_secs(3600))
    .build();

let manager = MokaManager::new(cache);
```

#### Cacache 管理器（磁盘）

```rust
use http_cache_reqwest::CACacheManager;

let manager = CACacheManager {
    path: "./http_cache".to_string(),
};
```

### 缓存选项

```rust
use http_cache_reqwest::HttpCacheOptions;

let options = HttpCacheOptions {
    // 共享缓存（多用户）还是私有缓存（单用户）
    shared: false,
    // 缓存键生成策略
    cache_key: None,
    // 缓存选项
    cache_options: None,
    // 缓存模式覆盖器
    cache_mode_fn: None,
};
```

## 自定义缓存实现

### 缓存键策略

```rust
use http::Request;

fn custom_cache_key<T>(request: &Request<T>) -> String {
    format!(
        "{}:{}:{}",
        request.method(),
        request.uri().host().unwrap_or(""),
        request.uri().path_and_query().map(|pq| pq.as_str()).unwrap_or("")
    )
}
```

### 条件请求处理

```rust
use http::{Request, Response, HeaderMap, header};

fn add_conditional_headers(
    request: &mut Request<()>,
    cached_response: &CachedResponse,
) {
    // 添加 If-None-Match (ETag)
    if let Some(etag) = cached_response.headers.get(header::ETAG) {
        request.headers_mut().insert(
            header::IF_NONE_MATCH,
            etag.clone(),
        );
    }

    // 添加 If-Modified-Since
    if let Some(last_modified) = cached_response.headers.get(header::LAST_MODIFIED) {
        request.headers_mut().insert(
            header::IF_MODIFIED_SINCE,
            last_modified.clone(),
        );
    }
}

fn handle_304_response(
    response: Response<()>,
    cached_response: CachedResponse,
) -> Response<Vec<u8>> {
    if response.status() == http::StatusCode::NOT_MODIFIED {
        // 使用缓存的响应体
        Response::builder()
            .status(http::StatusCode::OK)
            .body(cached_response.body)
            .unwrap()
    } else {
        // 使用新响应
        response
    }
}
```

## RFC 9111 缓存语义

### 缓存控制头解析

```rust
use std::time::Duration;

struct CacheControl {
    pub max_age: Option<Duration>,
    pub s_maxage: Option<Duration>,
    pub no_cache: bool,
    pub no_store: bool,
    pub private: bool,
    pub public: bool,
    pub must_revalidate: bool,
    pub proxy_revalidate: bool,
    pub immutable: bool,
    pub stale_while_revalidate: Option<Duration>,
    pub stale_if_error: Option<Duration>,
}

fn parse_cache_control(header: &str) -> CacheControl {
    let mut cc = CacheControl::default();

    for directive in header.split(',').map(|s| s.trim()) {
        let parts: Vec<&str> = directive.splitn(2, '=').collect();
        match parts[0].to_lowercase().as_str() {
            "max-age" => {
                if let Some(secs) = parts.get(1).and_then(|s| s.parse().ok()) {
                    cc.max_age = Some(Duration::from_secs(secs));
                }
            }
            "s-maxage" => {
                if let Some(secs) = parts.get(1).and_then(|s| s.parse().ok()) {
                    cc.s_maxage = Some(Duration::from_secs(secs));
                }
            }
            "no-cache" => cc.no_cache = true,
            "no-store" => cc.no_store = true,
            "private" => cc.private = true,
            "public" => cc.public = true,
            "must-revalidate" => cc.must_revalidate = true,
            "immutable" => cc.immutable = true,
            "stale-while-revalidate" => {
                if let Some(secs) = parts.get(1).and_then(|s| s.parse().ok()) {
                    cc.stale_while_revalidate = Some(Duration::from_secs(secs));
                }
            }
            _ => {}
        }
    }

    cc
}
```

### 新鲜度计算

```rust
use std::time::{Duration, SystemTime};

struct CacheEntry {
    response_time: SystemTime,
    date: Option<SystemTime>,
    expires: Option<SystemTime>,
    cache_control: CacheControl,
    age: Option<Duration>,
}

impl CacheEntry {
    fn freshness_lifetime(&self, is_shared: bool) -> Option<Duration> {
        // s-maxage 优先（共享缓存）
        if is_shared {
            if let Some(s_maxage) = self.cache_control.s_maxage {
                return Some(s_maxage);
            }
        }

        // max-age 次之
        if let Some(max_age) = self.cache_control.max_age {
            return Some(max_age);
        }

        // Expires 头
        if let (Some(expires), Some(date)) = (self.expires, self.date) {
            if let Ok(duration) = expires.duration_since(date) {
                return Some(duration);
            }
        }

        None
    }

    fn current_age(&self) -> Duration {
        let now = SystemTime::now();

        // 计算 age_value
        let age_value = self.age.unwrap_or(Duration::ZERO);

        // 计算响应延迟
        let response_delay = self.date
            .and_then(|d| self.response_time.duration_since(d).ok())
            .unwrap_or(Duration::ZERO);

        // 计算 corrected_initial_age
        let corrected_initial_age = std::cmp::max(age_value, response_delay);

        // 计算 resident_time
        let resident_time = now.duration_since(self.response_time)
            .unwrap_or(Duration::ZERO);

        corrected_initial_age + resident_time
    }

    fn is_fresh(&self, is_shared: bool) -> bool {
        if let Some(lifetime) = self.freshness_lifetime(is_shared) {
            self.current_age() < lifetime
        } else {
            false
        }
    }
}
```

### 缓存决策

```rust
fn is_cacheable(response: &Response<()>, is_shared: bool) -> bool {
    // no-store 不可缓存
    if parse_cache_control_from_response(response).no_store {
        return false;
    }

    // private 响应不可被共享缓存存储
    if is_shared && parse_cache_control_from_response(response).private {
        return false;
    }

    // 检查状态码
    let status = response.status();
    let cacheable_statuses = [
        200, 203, 204, 206, 300, 301, 308, 404, 405, 410, 414, 501
    ];

    if !cacheable_statuses.contains(&status.as_u16()) {
        return false;
    }

    true
}
```

## 缓存风暴防护

### 请求合并

```rust
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::{Mutex, broadcast};

struct CacheWithCoalescing<T> {
    cache: moka::future::Cache<String, T>,
    pending: Arc<Mutex<HashMap<String, broadcast::Sender<T>>>>,
}

impl<T: Clone + Send + 'static> CacheWithCoalescing<T> {
    async fn get_or_fetch<F, Fut>(&self, key: &str, fetch: F) -> T
    where
        F: FnOnce() -> Fut,
        Fut: std::future::Future<Output = T>,
    {
        // 检查缓存
        if let Some(value) = self.cache.get(key).await {
            return value;
        }

        let mut pending = self.pending.lock().await;

        // 检查是否有正在进行的请求
        if let Some(tx) = pending.get(key) {
            let mut rx = tx.subscribe();
            drop(pending);
            return rx.recv().await.unwrap();
        }

        // 创建广播通道
        let (tx, _) = broadcast::channel(1);
        pending.insert(key.to_string(), tx.clone());
        drop(pending);

        // 执行获取
        let value = fetch().await;

        // 存入缓存
        self.cache.insert(key.to_string(), value.clone()).await;

        // 通知等待者
        let _ = tx.send(value.clone());

        // 清理 pending
        self.pending.lock().await.remove(key);

        value
    }
}
```

### 锁机制

```rust
use tokio::sync::RwLock;
use std::collections::HashMap;

struct LockingCache<V> {
    cache: RwLock<HashMap<String, V>>,
    locks: RwLock<HashMap<String, Arc<tokio::sync::Mutex<()>>>>,
}

impl<V: Clone> LockingCache<V> {
    async fn get_or_compute<F, Fut>(&self, key: &str, compute: F) -> V
    where
        F: FnOnce() -> Fut,
        Fut: std::future::Future<Output = V>,
    {
        // 快速路径：读取缓存
        {
            let cache = self.cache.read().await;
            if let Some(value) = cache.get(key) {
                return value.clone();
            }
        }

        // 获取或创建锁
        let lock = {
            let mut locks = self.locks.write().await;
            locks.entry(key.to_string())
                .or_insert_with(|| Arc::new(tokio::sync::Mutex::new(())))
                .clone()
        };

        // 获取锁
        let _guard = lock.lock().await;

        // 双重检查
        {
            let cache = self.cache.read().await;
            if let Some(value) = cache.get(key) {
                return value.clone();
            }
        }

        // 计算值
        let value = compute().await;

        // 存入缓存
        {
            let mut cache = self.cache.write().await;
            cache.insert(key.to_string(), value.clone());
        }

        value
    }
}
```

## 条件请求

### ETag 验证

```rust
use http::{Request, Response, StatusCode, header};

async fn conditional_get<C: HttpClient>(
    client: &C,
    url: &str,
    cached: Option<&CachedResponse>,
) -> Response<Vec<u8>> {
    let mut request = Request::get(url);

    // 添加条件头
    if let Some(cached) = cached {
        if let Some(etag) = &cached.etag {
            request = request.header(header::IF_NONE_MATCH, etag);
        }
        if let Some(last_modified) = &cached.last_modified {
            request = request.header(header::IF_MODIFIED_SINCE, last_modified);
        }
    }

    let response = client.send(request.body(()).unwrap()).await;

    if response.status() == StatusCode::NOT_MODIFIED {
        // 返回缓存的响应
        Response::builder()
            .status(StatusCode::OK)
            .body(cached.unwrap().body.clone())
            .unwrap()
    } else {
        response
    }
}
```

### Last-Modified 验证

```rust
fn should_revalidate(cached: &CachedResponse) -> bool {
    let cc = &cached.cache_control;

    // must-revalidate 总是需要重新验证
    if cc.must_revalidate {
        return true;
    }

    // no-cache 需要验证
    if cc.no_cache {
        return true;
    }

    // 检查是否过期
    !cached.is_fresh()
}
```

## Cargo 配置

```toml
[dependencies]
# HTTP 缓存中间件
http-cache = "0.18"
http-cache-reqwest = "0.13"

# 缓存后端
moka = { version = "0.12", features = ["future"] }
cacache = "12"

# HTTP 客户端
reqwest = { version = "0.12", features = ["json"] }
reqwest-middleware = "0.3"

# 序列化
serde = { version = "1", features = ["derive"] }
```

## 最佳实践

### 1. 选择合适的缓存模式

```rust
// API 响应：通常使用默认模式
let mode = CacheMode::Default;

// 静态资源：可以使用更激进的缓存
let mode = CacheMode::ForceCache;

// 敏感数据：禁用缓存
let mode = CacheMode::NoStore;
```

### 2. 合理设置缓存大小

```rust
use moka::future::Cache;

let cache = Cache::builder()
    .max_capacity(10_000)  // 最大条目数
    .weigher(|_, v: &CachedResponse| v.body.len() as u32)  // 按大小计算
    .max_capacity(100 * 1024 * 1024)  // 100MB
    .build();
```

### 3. 监控缓存命中率

```rust
struct CacheMetrics {
    hits: AtomicU64,
    misses: AtomicU64,
}

impl CacheMetrics {
    fn hit_rate(&self) -> f64 {
        let hits = self.hits.load(Ordering::Relaxed);
        let total = hits + self.misses.load(Ordering::Relaxed);
        if total == 0 { 0.0 } else { hits as f64 / total as f64 }
    }
}
```

---

**来源**:
- https://docs.rs/http-cache
- https://docs.rs/http-cache-reqwest
- https://www.rfc-editor.org/rfc/rfc9111.html

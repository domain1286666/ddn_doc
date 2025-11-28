# Rust 缓存代理实现指南

本指南介绍如何使用 Rust 实现一个带缓存功能的反向代理服务器。

## 架构设计

### 整体架构

```
                        ┌─────────────────────────────────┐
                        │         Rust 缓存代理            │
                        │                                 │
    客户端请求          │  ┌─────────────────────────┐    │
    ────────────────────▶  │      请求处理层          │    │
                        │  │  - URL 解析              │    │
                        │  │  - 头部处理              │    │
                        │  │  - 缓存键生成            │    │
                        │  └───────────┬─────────────┘    │
                        │              │                  │
                        │              ▼                  │
                        │  ┌─────────────────────────┐    │
                        │  │       缓存层            │    │
                        │  │  - 内存缓存             │    │
                        │  │  - 缓存查找             │    │
                        │  │  - TTL 管理             │    │
                        │  └───────────┬─────────────┘    │
                        │              │                  │
                        │      ┌───────┴───────┐         │
                        │      │               │         │
                        │      ▼               ▼         │
                        │  [缓存命中]     [缓存未命中]    │
                        │      │               │         │
                        │      │               ▼         │
                        │      │   ┌─────────────────┐   │
                        │      │   │    上游请求     │   │
                        │      │   │  - 连接池      │   │
                        │      │   │  - 负载均衡    │   │
                        │      │   └───────┬─────────┘   │
                        │      │           │             │
                        │      │           ▼             │
                        │      │   ┌─────────────────┐   │
                        │      │   │   响应处理      │   │
                        │      │   │  - 缓存存储    │   │
                        │      │   └───────┬─────────┘   │
                        │      │           │             │
                        │      └─────┬─────┘             │
                        │            │                   │
                        │            ▼                   │
                        │  ┌─────────────────────────┐   │
    ◀───────────────────│  │      响应返回           │   │
    客户端响应          │  └─────────────────────────┘   │
                        └─────────────────────────────────┘
```

## 核心依赖

```toml
[dependencies]
# 异步运行时
tokio = { version = "1", features = ["full"] }

# HTTP 库
hyper = { version = "1.8", features = ["full"] }
hyper-util = { version = "0.1", features = ["full"] }
http-body-util = "0.1"

# 缓存
moka = { version = "0.12", features = ["future"] }

# TLS
rustls = { version = "0.23", features = ["ring"] }
tokio-rustls = "0.26"

# 工具
bytes = "1.5"
tracing = "0.1"
tracing-subscriber = "0.3"
```

## 基础实现

### 1. 缓存结构

```rust
use bytes::Bytes;
use moka::future::Cache;
use std::sync::Arc;
use std::time::Duration;

#[derive(Clone)]
pub struct CachedResponse {
    pub status: u16,
    pub headers: Vec<(String, String)>,
    pub body: Bytes,
    pub cached_at: std::time::Instant,
}

pub struct ProxyCache {
    cache: Cache<String, Arc<CachedResponse>>,
}

impl ProxyCache {
    pub fn new(max_capacity: u64, ttl_secs: u64) -> Self {
        let cache = Cache::builder()
            .max_capacity(max_capacity)
            .time_to_live(Duration::from_secs(ttl_secs))
            .build();

        Self { cache }
    }

    pub async fn get(&self, key: &str) -> Option<Arc<CachedResponse>> {
        self.cache.get(key).await
    }

    pub async fn insert(&self, key: String, response: CachedResponse) {
        self.cache.insert(key, Arc::new(response)).await;
    }

    pub async fn invalidate(&self, key: &str) {
        self.cache.invalidate(key).await;
    }
}
```

### 2. 缓存键生成

```rust
use http::Request;
use std::hash::{Hash, Hasher};
use std::collections::hash_map::DefaultHasher;

pub fn generate_cache_key<B>(req: &Request<B>) -> String {
    let mut hasher = DefaultHasher::new();

    // 基于方法、URI 和重要头部生成键
    req.method().hash(&mut hasher);
    req.uri().path().hash(&mut hasher);

    if let Some(query) = req.uri().query() {
        query.hash(&mut hasher);
    }

    // 可选：包含 Accept 头部用于内容协商
    if let Some(accept) = req.headers().get("accept") {
        accept.hash(&mut hasher);
    }

    format!("{:x}", hasher.finish())
}

// 更详细的缓存键
pub fn generate_detailed_cache_key<B>(req: &Request<B>) -> String {
    let method = req.method().as_str();
    let path = req.uri().path();
    let query = req.uri().query().unwrap_or("");

    format!("{}:{}?{}", method, path, query)
}
```

### 3. 缓存控制解析

```rust
use std::time::Duration;

#[derive(Debug, Default)]
pub struct CacheControl {
    pub max_age: Option<Duration>,
    pub s_maxage: Option<Duration>,
    pub no_cache: bool,
    pub no_store: bool,
    pub private: bool,
    pub public: bool,
    pub must_revalidate: bool,
}

impl CacheControl {
    pub fn parse(header_value: &str) -> Self {
        let mut cc = CacheControl::default();

        for directive in header_value.split(',').map(|s| s.trim()) {
            let parts: Vec<&str> = directive.splitn(2, '=').collect();
            let name = parts[0].to_lowercase();

            match name.as_str() {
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
                _ => {}
            }
        }

        cc
    }

    pub fn is_cacheable(&self) -> bool {
        !self.no_store && !self.private
    }

    pub fn get_ttl(&self) -> Option<Duration> {
        self.s_maxage.or(self.max_age)
    }
}
```

### 4. 代理服务器

```rust
use hyper::{Request, Response, StatusCode};
use hyper::body::Incoming;
use hyper_util::client::legacy::Client;
use hyper_util::rt::TokioExecutor;
use http_body_util::{BodyExt, Full};
use bytes::Bytes;
use std::sync::Arc;

pub struct CachingProxy {
    cache: ProxyCache,
    client: Client<hyper_util::client::legacy::connect::HttpConnector, Full<Bytes>>,
    upstream: String,
}

impl CachingProxy {
    pub fn new(upstream: String, cache_capacity: u64, ttl_secs: u64) -> Self {
        let client = Client::builder(TokioExecutor::new())
            .pool_idle_timeout(Duration::from_secs(30))
            .pool_max_idle_per_host(32)
            .build_http();

        Self {
            cache: ProxyCache::new(cache_capacity, ttl_secs),
            client,
            upstream,
        }
    }

    pub async fn handle_request(
        &self,
        req: Request<Incoming>,
    ) -> Result<Response<Full<Bytes>>, hyper::Error> {
        // 只缓存 GET 和 HEAD 请求
        if req.method() != hyper::Method::GET && req.method() != hyper::Method::HEAD {
            return self.proxy_request(req).await;
        }

        let cache_key = generate_cache_key(&req);

        // 检查缓存
        if let Some(cached) = self.cache.get(&cache_key).await {
            tracing::info!("Cache HIT: {}", cache_key);
            return Ok(self.build_response_from_cache(&cached));
        }

        tracing::info!("Cache MISS: {}", cache_key);

        // 回源请求
        let response = self.proxy_request(req).await?;

        // 检查是否可缓存
        if self.is_response_cacheable(&response) {
            let cached = self.cache_response(&response).await;
            self.cache.insert(cache_key, cached).await;
        }

        Ok(response)
    }

    async fn proxy_request(
        &self,
        req: Request<Incoming>,
    ) -> Result<Response<Full<Bytes>>, hyper::Error> {
        // 构建上游请求
        let (parts, body) = req.into_parts();
        let body_bytes = body.collect().await?.to_bytes();

        let upstream_uri = format!("{}{}", self.upstream, parts.uri.path_and_query()
            .map(|pq| pq.as_str())
            .unwrap_or("/"));

        let mut upstream_req = Request::builder()
            .method(parts.method)
            .uri(upstream_uri);

        // 复制头部
        for (key, value) in parts.headers.iter() {
            if key != "host" {
                upstream_req = upstream_req.header(key, value);
            }
        }

        let upstream_req = upstream_req
            .body(Full::new(body_bytes))
            .unwrap();

        // 发送请求
        let response = self.client.request(upstream_req).await?;

        // 收集响应体
        let (parts, body) = response.into_parts();
        let body_bytes = body.collect().await?.to_bytes();

        Ok(Response::from_parts(parts, Full::new(body_bytes)))
    }

    fn is_response_cacheable(&self, response: &Response<Full<Bytes>>) -> bool {
        // 只缓存成功响应
        if !response.status().is_success() {
            return false;
        }

        // 检查 Cache-Control
        if let Some(cc_header) = response.headers().get("cache-control") {
            if let Ok(cc_str) = cc_header.to_str() {
                let cc = CacheControl::parse(cc_str);
                return cc.is_cacheable();
            }
        }

        // 默认可缓存
        true
    }

    async fn cache_response(&self, response: &Response<Full<Bytes>>) -> CachedResponse {
        let headers: Vec<(String, String)> = response
            .headers()
            .iter()
            .map(|(k, v)| (k.to_string(), v.to_str().unwrap_or("").to_string()))
            .collect();

        CachedResponse {
            status: response.status().as_u16(),
            headers,
            body: response.body().clone().collect().await.unwrap().to_bytes(),
            cached_at: std::time::Instant::now(),
        }
    }

    fn build_response_from_cache(&self, cached: &CachedResponse) -> Response<Full<Bytes>> {
        let mut builder = Response::builder()
            .status(StatusCode::from_u16(cached.status).unwrap());

        for (key, value) in &cached.headers {
            builder = builder.header(key.as_str(), value.as_str());
        }

        // 添加缓存命中头
        builder = builder.header("X-Cache", "HIT");

        builder.body(Full::new(cached.body.clone())).unwrap()
    }
}
```

### 5. 主函数

```rust
use hyper::server::conn::http1;
use hyper::service::service_fn;
use hyper_util::rt::TokioIo;
use std::net::SocketAddr;
use tokio::net::TcpListener;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // 初始化日志
    tracing_subscriber::fmt::init();

    // 创建代理
    let proxy = Arc::new(CachingProxy::new(
        "http://backend:8080".to_string(),
        10000,  // 缓存容量
        3600,   // TTL 秒数
    ));

    // 绑定地址
    let addr = SocketAddr::from(([0, 0, 0, 0], 8080));
    let listener = TcpListener::bind(addr).await?;

    tracing::info!("Listening on http://{}", addr);

    loop {
        let (stream, _) = listener.accept().await?;
        let io = TokioIo::new(stream);
        let proxy = proxy.clone();

        tokio::spawn(async move {
            let service = service_fn(move |req| {
                let proxy = proxy.clone();
                async move { proxy.handle_request(req).await }
            });

            if let Err(err) = http1::Builder::new()
                .serve_connection(io, service)
                .await
            {
                tracing::error!("Error serving connection: {:?}", err);
            }
        });
    }
}
```

## 高级功能

### 1. 防止缓存风暴

```rust
use tokio::sync::Mutex;
use std::collections::HashMap;

pub struct StampedeProtection {
    pending: Mutex<HashMap<String, tokio::sync::broadcast::Sender<Arc<CachedResponse>>>>,
}

impl StampedeProtection {
    pub fn new() -> Self {
        Self {
            pending: Mutex::new(HashMap::new()),
        }
    }

    pub async fn get_or_fetch<F, Fut>(
        &self,
        cache: &ProxyCache,
        key: &str,
        fetch: F,
    ) -> Arc<CachedResponse>
    where
        F: FnOnce() -> Fut,
        Fut: std::future::Future<Output = CachedResponse>,
    {
        // 先检查缓存
        if let Some(cached) = cache.get(key).await {
            return cached;
        }

        let mut pending = self.pending.lock().await;

        // 检查是否有其他请求正在获取
        if let Some(tx) = pending.get(key) {
            let mut rx = tx.subscribe();
            drop(pending);

            // 等待其他请求完成
            if let Ok(response) = rx.recv().await {
                return response;
            }
        }

        // 创建广播通道
        let (tx, _) = tokio::sync::broadcast::channel(1);
        pending.insert(key.to_string(), tx.clone());
        drop(pending);

        // 执行获取
        let response = fetch().await;
        let response = Arc::new(response);

        // 存入缓存
        cache.insert(key.to_string(), (*response).clone()).await;

        // 通知等待的请求
        let _ = tx.send(response.clone());

        // 清理
        let mut pending = self.pending.lock().await;
        pending.remove(key);

        response
    }
}
```

### 2. 条件请求 (ETag/Last-Modified)

```rust
use http::{Request, Response, StatusCode};

pub fn handle_conditional_request<B>(
    req: &Request<B>,
    cached: &CachedResponse,
) -> Option<Response<Full<Bytes>>> {
    // 检查 If-None-Match
    if let Some(if_none_match) = req.headers().get("if-none-match") {
        if let Some(etag) = cached.headers.iter()
            .find(|(k, _)| k.eq_ignore_ascii_case("etag"))
            .map(|(_, v)| v.as_str())
        {
            if if_none_match.to_str().ok()? == etag {
                return Some(
                    Response::builder()
                        .status(StatusCode::NOT_MODIFIED)
                        .header("ETag", etag)
                        .body(Full::new(Bytes::new()))
                        .unwrap()
                );
            }
        }
    }

    // 检查 If-Modified-Since
    if let Some(if_modified) = req.headers().get("if-modified-since") {
        if let Some(last_modified) = cached.headers.iter()
            .find(|(k, _)| k.eq_ignore_ascii_case("last-modified"))
            .map(|(_, v)| v.as_str())
        {
            // 简化的时间比较
            if if_modified.to_str().ok()? == last_modified {
                return Some(
                    Response::builder()
                        .status(StatusCode::NOT_MODIFIED)
                        .header("Last-Modified", last_modified)
                        .body(Full::new(Bytes::new()))
                        .unwrap()
                );
            }
        }
    }

    None
}
```

### 3. 缓存清除 API

```rust
use hyper::{Method, StatusCode};

impl CachingProxy {
    pub async fn handle_purge(&self, req: Request<Incoming>) -> Response<Full<Bytes>> {
        // 验证 PURGE 方法或特殊头部
        if req.method() != Method::from_bytes(b"PURGE").unwrap() {
            return Response::builder()
                .status(StatusCode::METHOD_NOT_ALLOWED)
                .body(Full::new(Bytes::from("Method not allowed")))
                .unwrap();
        }

        // 验证授权
        if !self.verify_purge_auth(&req) {
            return Response::builder()
                .status(StatusCode::FORBIDDEN)
                .body(Full::new(Bytes::from("Forbidden")))
                .unwrap();
        }

        let path = req.uri().path();

        // 支持通配符清除
        if path.ends_with("/*") {
            let prefix = &path[..path.len() - 2];
            self.cache.invalidate_prefix(prefix).await;
        } else {
            let key = generate_cache_key(&req);
            self.cache.invalidate(&key).await;
        }

        Response::builder()
            .status(StatusCode::OK)
            .body(Full::new(Bytes::from("Purged")))
            .unwrap()
    }

    fn verify_purge_auth(&self, req: &Request<Incoming>) -> bool {
        req.headers()
            .get("x-purge-token")
            .and_then(|v| v.to_str().ok())
            .map(|token| token == "secret-token")
            .unwrap_or(false)
    }
}
```

### 4. 负载均衡

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

pub struct LoadBalancer {
    backends: Vec<String>,
    current: AtomicUsize,
}

impl LoadBalancer {
    pub fn new(backends: Vec<String>) -> Self {
        Self {
            backends,
            current: AtomicUsize::new(0),
        }
    }

    // 轮询
    pub fn round_robin(&self) -> &str {
        let idx = self.current.fetch_add(1, Ordering::Relaxed) % self.backends.len();
        &self.backends[idx]
    }

    // 随机
    pub fn random(&self) -> &str {
        use rand::Rng;
        let idx = rand::thread_rng().gen_range(0..self.backends.len());
        &self.backends[idx]
    }

    // 一致性哈希
    pub fn consistent_hash(&self, key: &str) -> &str {
        use std::hash::{Hash, Hasher};
        use std::collections::hash_map::DefaultHasher;

        let mut hasher = DefaultHasher::new();
        key.hash(&mut hasher);
        let idx = (hasher.finish() as usize) % self.backends.len();
        &self.backends[idx]
    }
}
```

## 性能优化

### 1. 连接池配置

```rust
use hyper_util::client::legacy::Client;
use hyper_util::rt::TokioExecutor;

let client = Client::builder(TokioExecutor::new())
    .pool_idle_timeout(Duration::from_secs(30))  // 空闲超时
    .pool_max_idle_per_host(32)                  // 每主机最大空闲连接
    .retry_canceled_requests(true)               // 重试取消的请求
    .set_host(true)                              // 自动设置 Host 头
    .build_http();
```

### 2. 缓存预热

```rust
impl CachingProxy {
    pub async fn warmup(&self, urls: Vec<String>) {
        let semaphore = Arc::new(tokio::sync::Semaphore::new(10)); // 并发限制

        let tasks: Vec<_> = urls.into_iter().map(|url| {
            let proxy = self.clone();
            let semaphore = semaphore.clone();

            tokio::spawn(async move {
                let _permit = semaphore.acquire().await.unwrap();

                let req = Request::builder()
                    .method("GET")
                    .uri(&url)
                    .body(Full::new(Bytes::new()))
                    .unwrap();

                if let Err(e) = proxy.handle_request(req).await {
                    tracing::warn!("Warmup failed for {}: {:?}", url, e);
                }
            })
        }).collect();

        futures::future::join_all(tasks).await;
    }
}
```

### 3. 压缩支持

```rust
use flate2::read::GzDecoder;
use flate2::write::GzEncoder;
use flate2::Compression;

pub fn compress_body(body: &[u8]) -> Vec<u8> {
    let mut encoder = GzEncoder::new(Vec::new(), Compression::default());
    encoder.write_all(body).unwrap();
    encoder.finish().unwrap()
}

pub fn decompress_body(body: &[u8]) -> Vec<u8> {
    let mut decoder = GzDecoder::new(body);
    let mut decompressed = Vec::new();
    decoder.read_to_end(&mut decompressed).unwrap();
    decompressed
}
```

## 监控指标

```rust
use std::sync::atomic::{AtomicU64, Ordering};

pub struct Metrics {
    pub requests_total: AtomicU64,
    pub cache_hits: AtomicU64,
    pub cache_misses: AtomicU64,
    pub upstream_errors: AtomicU64,
}

impl Metrics {
    pub fn new() -> Self {
        Self {
            requests_total: AtomicU64::new(0),
            cache_hits: AtomicU64::new(0),
            cache_misses: AtomicU64::new(0),
            upstream_errors: AtomicU64::new(0),
        }
    }

    pub fn hit_rate(&self) -> f64 {
        let hits = self.cache_hits.load(Ordering::Relaxed) as f64;
        let total = hits + self.cache_misses.load(Ordering::Relaxed) as f64;
        if total > 0.0 { hits / total } else { 0.0 }
    }
}
```

---

**参考资源**:
- https://docs.rs/hyper
- https://docs.rs/moka
- https://github.com/cloudflare/pingora
- https://github.com/algodex/reverse-proxy-rust

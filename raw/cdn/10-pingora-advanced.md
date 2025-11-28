# Pingora 高级特性与最佳实践

本文档深入探讨 Pingora 的高级特性、设计模式和生产环境最佳实践。

## 高级请求处理

### 完整的 ProxyHttp 生命周期

```rust
#[async_trait]
impl ProxyHttp for MyProxy {
    type CTX = RequestContext;

    fn new_ctx(&self) -> Self::CTX {
        RequestContext::default()
    }

    // ==================== 请求阶段 ====================

    /// 早期请求过滤（连接建立后，读取请求前）
    async fn early_request_filter(
        &self,
        session: &mut Session,
        ctx: &mut Self::CTX,
    ) -> Result<()> {
        // 基于 IP 的早期过滤
        let client_ip = session.client_addr();
        if self.is_blocked_ip(client_ip) {
            return Err(Error::new(ErrorType::HTTPStatus(403)));
        }
        Ok(())
    }

    /// 请求过滤（读取请求头后）
    async fn request_filter(
        &self,
        session: &mut Session,
        ctx: &mut Self::CTX,
    ) -> Result<bool> {
        // 记录请求开始时间
        ctx.request_start = Instant::now();

        // 请求头验证
        let headers = session.req_header();
        if !self.validate_headers(headers) {
            session.respond_error(400).await;
            return Ok(true);  // 跳过上游
        }

        // 速率限制检查
        if self.rate_limiter.is_limited(ctx.client_id()) {
            session.respond_error(429).await;
            return Ok(true);
        }

        Ok(false)  // 继续处理
    }

    /// 请求体过滤
    fn request_body_filter(
        &self,
        session: &mut Session,
        body: &mut Option<Bytes>,
        end_of_stream: bool,
        ctx: &mut Self::CTX,
    ) -> Result<()> {
        if let Some(ref data) = body {
            // 请求体大小限制
            ctx.request_body_size += data.len();
            if ctx.request_body_size > MAX_BODY_SIZE {
                return Err(Error::new(ErrorType::HTTPStatus(413)));
            }

            // 请求体检查（如恶意内容检测）
            if self.contains_malicious_content(data) {
                return Err(Error::new(ErrorType::HTTPStatus(400)));
            }
        }
        Ok(())
    }

    // ==================== 上游选择 ====================

    /// 选择上游服务器
    async fn upstream_peer(
        &self,
        session: &mut Session,
        ctx: &mut Self::CTX,
    ) -> Result<Box<HttpPeer>> {
        let path = session.req_header().uri.path();

        // 基于路径的路由
        let backend = match path {
            p if p.starts_with("/api/v1") => &self.backends.api_v1,
            p if p.starts_with("/api/v2") => &self.backends.api_v2,
            p if p.starts_with("/static") => &self.backends.static_files,
            _ => &self.backends.default,
        };

        // 负载均衡选择
        let server = backend.select(session.req_header())?;
        ctx.selected_backend = Some(server.clone());

        Ok(Box::new(server.into_peer()))
    }

    /// 修改上游请求
    async fn upstream_request_filter(
        &self,
        session: &mut Session,
        upstream_request: &mut RequestHeader,
        ctx: &mut Self::CTX,
    ) -> Result<()> {
        // 添加追踪头
        upstream_request.insert_header(
            "X-Request-ID",
            &ctx.request_id,
        )?;

        // 添加真实 IP 头
        upstream_request.insert_header(
            "X-Forwarded-For",
            &ctx.client_ip.to_string(),
        )?;

        // 删除敏感头
        upstream_request.remove_header("X-Internal-Token")?;

        // 修改 Host 头
        if let Some(backend) = &ctx.selected_backend {
            upstream_request.insert_header("Host", &backend.host)?;
        }

        Ok(())
    }

    // ==================== 响应阶段 ====================

    /// 响应头过滤
    fn response_filter(
        &self,
        session: &mut Session,
        upstream_response: &mut ResponseHeader,
        ctx: &mut Self::CTX,
    ) -> Result<()>
    where
        Self::CTX: Send + Sync,
    {
        // 添加安全头
        upstream_response.insert_header("X-Content-Type-Options", "nosniff")?;
        upstream_response.insert_header("X-Frame-Options", "DENY")?;

        // 添加缓存控制
        if session.req_header().uri.path().starts_with("/static") {
            upstream_response.insert_header(
                "Cache-Control",
                "public, max-age=31536000, immutable",
            )?;
        }

        // 删除敏感头
        upstream_response.remove_header("X-Powered-By")?;
        upstream_response.remove_header("Server")?;

        Ok(())
    }

    /// 响应体过滤
    fn response_body_filter(
        &self,
        session: &mut Session,
        body: &mut Option<Bytes>,
        end_of_stream: bool,
        ctx: &mut Self::CTX,
    ) -> Result<Option<Duration>> {
        if let Some(ref data) = body {
            ctx.response_body_size += data.len();
        }

        if end_of_stream {
            // 记录响应完成
            ctx.response_complete = true;
        }

        Ok(None)  // 不设置额外延迟
    }

    // ==================== 错误处理 ====================

    /// 上游连接失败时调用
    fn fail_to_connect(
        &self,
        session: &mut Session,
        peer: &HttpPeer,
        ctx: &mut Self::CTX,
        e: Box<Error>,
    ) -> Box<Error> {
        // 记录失败
        tracing::error!(
            peer = %peer.address(),
            error = %e,
            "Failed to connect to upstream"
        );

        // 标记后端不健康
        if let Some(backend) = &ctx.selected_backend {
            self.health_checker.mark_unhealthy(backend);
        }

        e
    }

    /// 处理上游错误
    fn error_while_proxy(
        &self,
        peer: &HttpPeer,
        session: &mut Session,
        e: Box<Error>,
        ctx: &mut Self::CTX,
        client_reused: bool,
    ) -> Box<Error> {
        ctx.had_error = true;

        // 记录错误指标
        self.metrics.upstream_errors.inc();

        e
    }

    /// 决定是否重试
    fn should_serve_stale(
        &self,
        session: &mut Session,
        ctx: &mut Self::CTX,
        error: Option<&Error>,
    ) -> bool {
        // 如果有缓存的过期内容，在错误时使用
        error.is_some() && ctx.has_stale_cache
    }

    // ==================== 日志和清理 ====================

    /// 请求完成时的日志
    async fn logging(
        &self,
        session: &mut Session,
        error: Option<&Error>,
        ctx: &mut Self::CTX,
    ) {
        let duration = ctx.request_start.elapsed();

        tracing::info!(
            request_id = %ctx.request_id,
            method = %session.req_header().method,
            path = %session.req_header().uri.path(),
            status = ?session.response_written().map(|r| r.status.as_u16()),
            duration_ms = duration.as_millis() as u64,
            request_bytes = ctx.request_body_size,
            response_bytes = ctx.response_body_size,
            backend = ?ctx.selected_backend.as_ref().map(|b| &b.address),
            error = ?error,
            "Request completed"
        );

        // 更新指标
        self.metrics.request_duration.observe(duration.as_secs_f64());
        self.metrics.requests_total.inc();
    }
}
```

### 请求上下文设计

```rust
use std::net::IpAddr;
use std::time::Instant;
use uuid::Uuid;

#[derive(Default)]
pub struct RequestContext {
    // 请求标识
    pub request_id: String,
    pub client_ip: Option<IpAddr>,

    // 时间追踪
    pub request_start: Instant,
    pub upstream_connect_time: Option<Duration>,
    pub upstream_first_byte_time: Option<Duration>,

    // 大小追踪
    pub request_body_size: usize,
    pub response_body_size: usize,

    // 路由信息
    pub selected_backend: Option<Backend>,
    pub retry_count: u32,

    // 缓存信息
    pub cache_status: CacheStatus,
    pub has_stale_cache: bool,

    // 状态
    pub had_error: bool,
    pub response_complete: bool,
}

impl RequestContext {
    pub fn new() -> Self {
        Self {
            request_id: Uuid::new_v4().to_string(),
            request_start: Instant::now(),
            ..Default::default()
        }
    }

    pub fn client_id(&self) -> String {
        self.client_ip
            .map(|ip| ip.to_string())
            .unwrap_or_else(|| "unknown".to_string())
    }
}

#[derive(Default, Clone, Copy)]
pub enum CacheStatus {
    #[default]
    Miss,
    Hit,
    Stale,
    Bypass,
    Expired,
}
```

## 高级缓存策略

### 自定义缓存键

```rust
use pingora_cache::{CacheKey, CacheMeta, RespCacheable};
use pingora_proxy::Session;

pub struct CacheKeyGenerator;

impl CacheKeyGenerator {
    /// 生成缓存键
    pub fn generate(session: &Session, ctx: &RequestContext) -> CacheKey {
        let req = session.req_header();
        let mut key_parts = Vec::new();

        // 基础部分：方法 + 主机 + 路径
        key_parts.push(req.method.as_str().to_string());
        key_parts.push(req.uri.host().unwrap_or("").to_string());
        key_parts.push(req.uri.path().to_string());

        // 处理查询参数（排序以保证一致性）
        if let Some(query) = req.uri.query() {
            let mut params: Vec<_> = query.split('&').collect();
            params.sort();
            key_parts.push(params.join("&"));
        }

        // 可选：包含 Vary 头部指定的值
        if let Some(vary) = ctx.vary_headers.as_ref() {
            for header_name in vary {
                if let Some(value) = req.headers.get(header_name) {
                    key_parts.push(format!(
                        "{}:{}",
                        header_name,
                        value.to_str().unwrap_or("")
                    ));
                }
            }
        }

        // 可选：设备类型区分
        if ctx.should_vary_by_device {
            let device = detect_device_type(req);
            key_parts.push(format!("device:{}", device));
        }

        CacheKey::new(key_parts.join("|"))
    }
}

fn detect_device_type(req: &RequestHeader) -> &'static str {
    let ua = req.headers
        .get("user-agent")
        .and_then(|v| v.to_str().ok())
        .unwrap_or("");

    if ua.contains("Mobile") || ua.contains("Android") {
        "mobile"
    } else if ua.contains("Tablet") || ua.contains("iPad") {
        "tablet"
    } else {
        "desktop"
    }
}
```

### 缓存控制逻辑

```rust
use pingora_cache::{CacheMeta, RespCacheable};
use http::StatusCode;
use std::time::Duration;

pub struct CachePolicy {
    pub default_ttl: Duration,
    pub max_ttl: Duration,
    pub min_ttl: Duration,
    pub stale_while_revalidate: Duration,
    pub stale_if_error: Duration,
}

impl CachePolicy {
    /// 判断响应是否可缓存
    pub fn is_cacheable(&self, response: &ResponseHeader, ctx: &RequestContext) -> RespCacheable {
        // 检查状态码
        let status = response.status;
        if !self.is_cacheable_status(status) {
            return RespCacheable::Uncacheable(NoCacheReason::StatusCode);
        }

        // 检查 Cache-Control
        if let Some(cc) = response.headers.get("cache-control") {
            let cc_str = cc.to_str().unwrap_or("");

            if cc_str.contains("no-store") {
                return RespCacheable::Uncacheable(NoCacheReason::NoStore);
            }

            if cc_str.contains("private") && ctx.is_shared_cache {
                return RespCacheable::Uncacheable(NoCacheReason::Private);
            }
        }

        // 检查 Set-Cookie
        if response.headers.contains_key("set-cookie") {
            return RespCacheable::Uncacheable(NoCacheReason::SetCookie);
        }

        // 计算 TTL
        let ttl = self.calculate_ttl(response);
        if ttl < self.min_ttl {
            return RespCacheable::Uncacheable(NoCacheReason::TooShort);
        }

        RespCacheable::Cacheable(CacheMeta {
            fresh_until: SystemTime::now() + ttl,
            stale_while_revalidate: self.stale_while_revalidate,
            stale_if_error: self.stale_if_error,
            ..Default::default()
        })
    }

    fn is_cacheable_status(&self, status: StatusCode) -> bool {
        matches!(
            status,
            StatusCode::OK
                | StatusCode::NON_AUTHORITATIVE_INFORMATION
                | StatusCode::NO_CONTENT
                | StatusCode::PARTIAL_CONTENT
                | StatusCode::MULTIPLE_CHOICES
                | StatusCode::MOVED_PERMANENTLY
                | StatusCode::NOT_FOUND
                | StatusCode::METHOD_NOT_ALLOWED
                | StatusCode::GONE
                | StatusCode::REQUEST_URI_TOO_LONG
                | StatusCode::NOT_IMPLEMENTED
        )
    }

    fn calculate_ttl(&self, response: &ResponseHeader) -> Duration {
        // 优先使用 s-maxage（共享缓存）
        if let Some(secs) = self.parse_s_maxage(response) {
            return Duration::from_secs(secs).min(self.max_ttl);
        }

        // 其次使用 max-age
        if let Some(secs) = self.parse_max_age(response) {
            return Duration::from_secs(secs).min(self.max_ttl);
        }

        // 使用 Expires
        if let Some(expires) = self.parse_expires(response) {
            let now = SystemTime::now();
            if expires > now {
                return expires.duration_since(now).unwrap().min(self.max_ttl);
            }
        }

        // 默认 TTL
        self.default_ttl
    }

    fn parse_s_maxage(&self, response: &ResponseHeader) -> Option<u64> {
        response.headers
            .get("cache-control")?
            .to_str().ok()?
            .split(',')
            .find(|d| d.trim().starts_with("s-maxage="))?
            .trim()
            .strip_prefix("s-maxage=")?
            .parse().ok()
    }

    fn parse_max_age(&self, response: &ResponseHeader) -> Option<u64> {
        response.headers
            .get("cache-control")?
            .to_str().ok()?
            .split(',')
            .find(|d| d.trim().starts_with("max-age="))?
            .trim()
            .strip_prefix("max-age=")?
            .parse().ok()
    }

    fn parse_expires(&self, response: &ResponseHeader) -> Option<SystemTime> {
        let expires = response.headers.get("expires")?.to_str().ok()?;
        httpdate::parse_http_date(expires).ok()
    }
}
```

## 高级负载均衡

### 自定义负载均衡器

```rust
use pingora_load_balancing::{Backend, Backends, LoadBalancer, selection::BackendSelection};
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::Arc;

/// 加权最少连接负载均衡
pub struct WeightedLeastConn {
    backends: Vec<WeightedBackend>,
}

struct WeightedBackend {
    backend: Backend,
    weight: u32,
    active_connections: AtomicUsize,
}

impl BackendSelection for WeightedLeastConn {
    type Iter = std::iter::Once<Backend>;

    fn iter(&self) -> Self::Iter {
        // 选择加权连接数最少的后端
        let selected = self.backends
            .iter()
            .min_by_key(|b| {
                let conns = b.active_connections.load(Ordering::Relaxed);
                // 加权：连接数 / 权重
                (conns as f64 / b.weight as f64 * 1000.0) as u64
            })
            .map(|b| b.backend.clone())
            .expect("No backends available");

        std::iter::once(selected)
    }
}

/// 一致性哈希带虚拟节点
pub struct ConsistentHashRing {
    ring: Vec<(u64, Backend)>,  // (hash, backend)
    replicas: usize,
}

impl ConsistentHashRing {
    pub fn new(backends: Vec<Backend>, replicas: usize) -> Self {
        let mut ring = Vec::with_capacity(backends.len() * replicas);

        for backend in &backends {
            for i in 0..replicas {
                let key = format!("{}:{}", backend.addr, i);
                let hash = Self::hash(&key);
                ring.push((hash, backend.clone()));
            }
        }

        ring.sort_by_key(|(hash, _)| *hash);

        Self { ring, replicas }
    }

    pub fn get(&self, key: &[u8]) -> Option<&Backend> {
        if self.ring.is_empty() {
            return None;
        }

        let hash = Self::hash(&String::from_utf8_lossy(key));

        // 二分查找
        let idx = match self.ring.binary_search_by_key(&hash, |(h, _)| *h) {
            Ok(i) => i,
            Err(i) => i % self.ring.len(),
        };

        Some(&self.ring[idx].1)
    }

    fn hash(key: &str) -> u64 {
        use std::hash::{Hash, Hasher};
        let mut hasher = std::collections::hash_map::DefaultHasher::new();
        key.hash(&mut hasher);
        hasher.finish()
    }
}
```

### 高级健康检查

```rust
use std::sync::Arc;
use tokio::sync::RwLock;
use std::time::{Duration, Instant};

pub struct HealthChecker {
    backends: Arc<RwLock<Vec<BackendHealth>>>,
    config: HealthCheckConfig,
}

pub struct HealthCheckConfig {
    pub interval: Duration,
    pub timeout: Duration,
    pub healthy_threshold: u32,
    pub unhealthy_threshold: u32,
    pub http_path: String,
    pub expected_status: Vec<u16>,
}

struct BackendHealth {
    backend: Backend,
    healthy: bool,
    consecutive_successes: u32,
    consecutive_failures: u32,
    last_check: Instant,
    last_status: Option<u16>,
    avg_response_time: Duration,
}

impl HealthChecker {
    /// 后台健康检查循环
    pub async fn run(&self) {
        let mut interval = tokio::time::interval(self.config.interval);

        loop {
            interval.tick().await;
            self.check_all_backends().await;
        }
    }

    async fn check_all_backends(&self) {
        let backends = self.backends.read().await;
        let checks: Vec<_> = backends.iter()
            .map(|b| self.check_backend(&b.backend))
            .collect();

        let results = futures::future::join_all(checks).await;

        drop(backends);

        let mut backends = self.backends.write().await;
        for (i, result) in results.into_iter().enumerate() {
            self.update_health(&mut backends[i], result);
        }
    }

    async fn check_backend(&self, backend: &Backend) -> HealthCheckResult {
        let start = Instant::now();

        let result = tokio::time::timeout(
            self.config.timeout,
            self.do_health_check(backend),
        ).await;

        let duration = start.elapsed();

        match result {
            Ok(Ok(status)) => HealthCheckResult {
                success: self.config.expected_status.contains(&status),
                status: Some(status),
                duration,
                error: None,
            },
            Ok(Err(e)) => HealthCheckResult {
                success: false,
                status: None,
                duration,
                error: Some(e.to_string()),
            },
            Err(_) => HealthCheckResult {
                success: false,
                status: None,
                duration: self.config.timeout,
                error: Some("Timeout".to_string()),
            },
        }
    }

    async fn do_health_check(&self, backend: &Backend) -> Result<u16, Box<dyn std::error::Error>> {
        let client = reqwest::Client::new();
        let url = format!("http://{}{}", backend.addr, self.config.http_path);

        let response = client.get(&url).send().await?;
        Ok(response.status().as_u16())
    }

    fn update_health(&self, backend: &mut BackendHealth, result: HealthCheckResult) {
        backend.last_check = Instant::now();
        backend.last_status = result.status;

        // 更新平均响应时间（指数移动平均）
        let alpha = 0.3;
        backend.avg_response_time = Duration::from_secs_f64(
            alpha * result.duration.as_secs_f64() +
            (1.0 - alpha) * backend.avg_response_time.as_secs_f64()
        );

        if result.success {
            backend.consecutive_failures = 0;
            backend.consecutive_successes += 1;

            if !backend.healthy &&
               backend.consecutive_successes >= self.config.healthy_threshold {
                backend.healthy = true;
                tracing::info!(
                    backend = %backend.backend.addr,
                    "Backend marked healthy"
                );
            }
        } else {
            backend.consecutive_successes = 0;
            backend.consecutive_failures += 1;

            if backend.healthy &&
               backend.consecutive_failures >= self.config.unhealthy_threshold {
                backend.healthy = false;
                tracing::warn!(
                    backend = %backend.backend.addr,
                    error = ?result.error,
                    "Backend marked unhealthy"
                );
            }
        }
    }
}

struct HealthCheckResult {
    success: bool,
    status: Option<u16>,
    duration: Duration,
    error: Option<String>,
}
```

## 连接池优化

### 高级连接池配置

```rust
use pingora_core::connectors::http::Connector;
use std::time::Duration;

pub fn create_optimized_connector() -> Connector {
    let mut connector = Connector::new(None);

    // 连接池大小
    connector.set_max_idle_per_host(100);
    connector.set_max_idle(500);

    // 超时设置
    connector.set_connect_timeout(Duration::from_secs(5));
    connector.set_read_timeout(Duration::from_secs(30));
    connector.set_write_timeout(Duration::from_secs(30));
    connector.set_idle_timeout(Duration::from_secs(90));

    // TCP 优化
    connector.set_nodelay(true);
    connector.set_keepalive(Some(Duration::from_secs(60)));

    // HTTP/2 设置
    connector.set_http2_max_concurrent_streams(100);
    connector.set_http2_initial_window_size(1024 * 1024);

    connector
}
```

### 连接复用监控

```rust
use std::sync::atomic::{AtomicU64, Ordering};

pub struct ConnectionPoolMetrics {
    pub connections_created: AtomicU64,
    pub connections_reused: AtomicU64,
    pub connections_closed: AtomicU64,
    pub pool_size: AtomicU64,
    pub idle_connections: AtomicU64,
}

impl ConnectionPoolMetrics {
    pub fn reuse_rate(&self) -> f64 {
        let created = self.connections_created.load(Ordering::Relaxed);
        let reused = self.connections_reused.load(Ordering::Relaxed);
        let total = created + reused;

        if total == 0 { 0.0 } else { reused as f64 / total as f64 }
    }

    pub fn report(&self) {
        tracing::info!(
            created = self.connections_created.load(Ordering::Relaxed),
            reused = self.connections_reused.load(Ordering::Relaxed),
            closed = self.connections_closed.load(Ordering::Relaxed),
            pool_size = self.pool_size.load(Ordering::Relaxed),
            idle = self.idle_connections.load(Ordering::Relaxed),
            reuse_rate = format!("{:.2}%", self.reuse_rate() * 100.0),
            "Connection pool stats"
        );
    }
}
```

## 安全最佳实践

### 请求验证

```rust
pub struct SecurityFilter {
    max_header_size: usize,
    max_uri_length: usize,
    blocked_paths: Vec<String>,
    blocked_user_agents: Vec<String>,
}

impl SecurityFilter {
    pub fn validate_request(&self, session: &Session) -> Result<()> {
        let req = session.req_header();

        // URI 长度检查
        if req.uri.to_string().len() > self.max_uri_length {
            return Err(Error::new(ErrorType::HTTPStatus(414)));
        }

        // 路径遍历检查
        let path = req.uri.path();
        if path.contains("..") || path.contains("//") {
            return Err(Error::new(ErrorType::HTTPStatus(400)));
        }

        // 阻止的路径
        for blocked in &self.blocked_paths {
            if path.starts_with(blocked) {
                return Err(Error::new(ErrorType::HTTPStatus(403)));
            }
        }

        // User-Agent 检查
        if let Some(ua) = req.headers.get("user-agent") {
            let ua_str = ua.to_str().unwrap_or("");
            for blocked in &self.blocked_user_agents {
                if ua_str.contains(blocked) {
                    return Err(Error::new(ErrorType::HTTPStatus(403)));
                }
            }
        }

        Ok(())
    }
}
```

### 速率限制

```rust
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::RwLock;
use std::time::{Duration, Instant};

pub struct RateLimiter {
    limits: Arc<RwLock<HashMap<String, TokenBucket>>>,
    config: RateLimitConfig,
}

pub struct RateLimitConfig {
    pub requests_per_second: u32,
    pub burst_size: u32,
    pub key_prefix: String,
}

struct TokenBucket {
    tokens: f64,
    last_update: Instant,
    capacity: f64,
    refill_rate: f64,  // tokens per second
}

impl RateLimiter {
    pub async fn is_allowed(&self, key: &str) -> bool {
        let mut limits = self.limits.write().await;
        let full_key = format!("{}:{}", self.config.key_prefix, key);

        let bucket = limits.entry(full_key).or_insert_with(|| {
            TokenBucket {
                tokens: self.config.burst_size as f64,
                last_update: Instant::now(),
                capacity: self.config.burst_size as f64,
                refill_rate: self.config.requests_per_second as f64,
            }
        });

        // 补充令牌
        let now = Instant::now();
        let elapsed = now.duration_since(bucket.last_update).as_secs_f64();
        bucket.tokens = (bucket.tokens + elapsed * bucket.refill_rate).min(bucket.capacity);
        bucket.last_update = now;

        // 消费令牌
        if bucket.tokens >= 1.0 {
            bucket.tokens -= 1.0;
            true
        } else {
            false
        }
    }
}
```

## Cargo.toml 配置

```toml
[dependencies]
pingora = "0.3"
pingora-core = "0.3"
pingora-proxy = "0.3"
pingora-http = "0.3"
pingora-cache = "0.3"
pingora-load-balancing = "0.3"
pingora-memory-cache = "0.3"
pingora-timeout = "0.3"
tinyufo = "0.3"

async-trait = "0.1"
tokio = { version = "1", features = ["full"] }
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter"] }
serde = { version = "1", features = ["derive"] }
uuid = { version = "1", features = ["v4"] }
```

---

**来源**:
- https://github.com/cloudflare/pingora
- https://blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cloudflare-to-the-internet/
- Pingora 源码分析

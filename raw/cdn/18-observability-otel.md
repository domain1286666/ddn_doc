# OpenTelemetry 与 Rust 可观测性

本文档介绍如何在 Rust CDN/代理项目中实现全面的可观测性，包括分布式追踪、指标和日志。

## 可观测性概述

### 三大支柱

```
┌─────────────────────────────────────────────────────────────────┐
│                      可观测性三大支柱                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   追踪 (Traces)           指标 (Metrics)         日志 (Logs)     │
│   ┌─────────────┐        ┌─────────────┐        ┌─────────────┐ │
│   │ 请求路径    │        │ 计数器      │        │ 事件记录    │ │
│   │ 服务间调用  │        │ 仪表盘      │        │ 错误详情    │ │
│   │ 延迟分析    │        │ 直方图      │        │ 调试信息    │ │
│   └─────────────┘        └─────────────┘        └─────────────┘ │
│         │                       │                      │        │
│         └───────────────────────┼──────────────────────┘        │
│                                 │                                │
│                                 ▼                                │
│                    ┌─────────────────────┐                      │
│                    │   OpenTelemetry     │                      │
│                    │   (统一标准)         │                      │
│                    └─────────────────────┘                      │
│                                 │                                │
│            ┌────────────────────┼────────────────────┐          │
│            ▼                    ▼                    ▼          │
│      ┌──────────┐        ┌──────────┐        ┌──────────┐      │
│      │  Jaeger  │        │Prometheus│        │   Loki   │      │
│      │  Zipkin  │        │ Grafana  │        │Elasticsearch│   │
│      └──────────┘        └──────────┘        └──────────┘      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### OpenTelemetry 简介

OpenTelemetry 是一个可观测性框架和工具包，用于创建和管理遥测数据（追踪、指标和日志）。它是 CNCF 项目，提供跨语言的统一标准。

## Rust OpenTelemetry 生态

### 核心 Crates

```toml
[dependencies]
# OpenTelemetry 核心
opentelemetry = "0.21"
opentelemetry_sdk = { version = "0.21", features = ["rt-tokio"] }

# 追踪导出器
opentelemetry-jaeger = { version = "0.20", features = ["rt-tokio"] }
opentelemetry-otlp = { version = "0.14", features = ["tonic"] }

# 指标导出器
opentelemetry-prometheus = "0.14"

# Rust 追踪生态集成
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter", "json"] }
tracing-opentelemetry = "0.22"
```

## 分布式追踪

### 基础配置

```rust
use opentelemetry::global;
use opentelemetry_sdk::trace::{self, TracerProvider, Sampler};
use opentelemetry_sdk::Resource;
use opentelemetry::KeyValue;
use opentelemetry_otlp::WithExportConfig;

/// 初始化 OpenTelemetry 追踪
pub fn init_tracer(service_name: &str, otlp_endpoint: &str) -> Result<()> {
    // 创建 OTLP 导出器
    let exporter = opentelemetry_otlp::new_exporter()
        .tonic()
        .with_endpoint(otlp_endpoint);

    // 配置追踪器提供者
    let tracer_provider = opentelemetry_otlp::new_pipeline()
        .tracing()
        .with_exporter(exporter)
        .with_trace_config(
            trace::config()
                .with_sampler(Sampler::AlwaysOn)
                .with_resource(Resource::new(vec![
                    KeyValue::new("service.name", service_name.to_string()),
                    KeyValue::new("service.version", env!("CARGO_PKG_VERSION")),
                ])),
        )
        .install_batch(opentelemetry_sdk::runtime::Tokio)?;

    global::set_tracer_provider(tracer_provider);

    Ok(())
}

/// 与 tracing crate 集成
pub fn init_tracing(service_name: &str) -> Result<()> {
    use tracing_subscriber::layer::SubscriberExt;
    use tracing_subscriber::util::SubscriberInitExt;

    // OpenTelemetry 层
    let tracer = global::tracer(service_name);
    let otel_layer = tracing_opentelemetry::layer().with_tracer(tracer);

    // 控制台输出层
    let fmt_layer = tracing_subscriber::fmt::layer()
        .with_target(true)
        .with_level(true);

    // 环境过滤器
    let filter = tracing_subscriber::EnvFilter::try_from_default_env()
        .unwrap_or_else(|_| "info".into());

    tracing_subscriber::registry()
        .with(filter)
        .with(fmt_layer)
        .with(otel_layer)
        .init();

    Ok(())
}
```

### 手动追踪

```rust
use opentelemetry::{global, trace::{Tracer, SpanKind, Status}};
use opentelemetry::KeyValue;

/// 手动创建 Span
pub async fn process_request(request: &Request) -> Response {
    let tracer = global::tracer("cdn-proxy");

    // 创建父 Span
    let span = tracer
        .span_builder("process_request")
        .with_kind(SpanKind::Server)
        .with_attributes(vec![
            KeyValue::new("http.method", request.method().to_string()),
            KeyValue::new("http.url", request.uri().to_string()),
            KeyValue::new("http.target", request.uri().path().to_string()),
        ])
        .start(&tracer);

    // 在 Span 上下文中执行
    let cx = opentelemetry::Context::current_with_span(span);
    let _guard = cx.attach();

    // 处理请求
    let response = handle_request(request).await;

    // 记录响应信息
    let current_span = cx.span();
    current_span.set_attribute(KeyValue::new(
        "http.status_code",
        response.status().as_u16() as i64,
    ));

    if response.status().is_server_error() {
        current_span.set_status(Status::error("Server error"));
    }

    response
}

/// 子 Span
async fn handle_request(request: &Request) -> Response {
    let tracer = global::tracer("cdn-proxy");

    // 缓存查找 Span
    let cache_span = tracer
        .span_builder("cache_lookup")
        .with_kind(SpanKind::Internal)
        .start(&tracer);

    let cx = opentelemetry::Context::current_with_span(cache_span);
    let _guard = cx.attach();

    let cached = lookup_cache(request).await;
    cx.span().set_attribute(KeyValue::new("cache.hit", cached.is_some()));

    if let Some(response) = cached {
        return response;
    }

    // 上游请求 Span
    let upstream_span = tracer
        .span_builder("upstream_request")
        .with_kind(SpanKind::Client)
        .start(&tracer);

    let cx = opentelemetry::Context::current_with_span(upstream_span);
    let _guard = cx.attach();

    fetch_from_upstream(request).await
}
```

### 使用 tracing 宏

```rust
use tracing::{instrument, info, warn, error, debug, span, Level};

/// 使用 #[instrument] 自动追踪
#[instrument(
    name = "handle_http_request",
    skip(request),
    fields(
        method = %request.method(),
        path = %request.uri().path(),
        client_ip = %request.client_ip(),
    )
)]
pub async fn handle_http_request(request: Request) -> Response {
    info!("Processing request");

    // 缓存检查
    let cache_result = check_cache(&request).await;

    match cache_result {
        Some(cached) => {
            info!(cache_hit = true, "Serving from cache");
            cached
        }
        None => {
            debug!(cache_hit = false, "Cache miss, fetching from upstream");
            let response = fetch_upstream(&request).await;

            if response.status().is_success() {
                store_cache(&request, &response).await;
            } else {
                warn!(status = %response.status(), "Upstream returned error");
            }

            response
        }
    }
}

/// 手动创建 span
pub async fn complex_operation() {
    let span = span!(Level::INFO, "complex_operation", operation_id = 12345);
    let _enter = span.enter();

    // 嵌套 span
    {
        let inner = span!(Level::DEBUG, "step_1");
        let _inner_enter = inner.enter();
        step_1().await;
    }

    {
        let inner = span!(Level::DEBUG, "step_2");
        let _inner_enter = inner.enter();
        step_2().await;
    }
}
```

### 上下文传播

```rust
use opentelemetry::propagation::{TextMapPropagator, Injector, Extractor};
use opentelemetry::global;
use http::{HeaderMap, HeaderName, HeaderValue};

/// HTTP 头注入器
struct HeaderInjector<'a>(&'a mut HeaderMap);

impl<'a> Injector for HeaderInjector<'a> {
    fn set(&mut self, key: &str, value: String) {
        if let Ok(name) = HeaderName::try_from(key) {
            if let Ok(val) = HeaderValue::from_str(&value) {
                self.0.insert(name, val);
            }
        }
    }
}

/// HTTP 头提取器
struct HeaderExtractor<'a>(&'a HeaderMap);

impl<'a> Extractor for HeaderExtractor<'a> {
    fn get(&self, key: &str) -> Option<&str> {
        self.0.get(key).and_then(|v| v.to_str().ok())
    }

    fn keys(&self) -> Vec<&str> {
        self.0.keys().map(|k| k.as_str()).collect()
    }
}

/// 从入站请求提取上下文
pub fn extract_context(headers: &HeaderMap) -> opentelemetry::Context {
    let propagator = global::get_text_map_propagator(|p| p.extract(&HeaderExtractor(headers)));
    propagator
}

/// 向出站请求注入上下文
pub fn inject_context(headers: &mut HeaderMap) {
    let cx = opentelemetry::Context::current();
    global::get_text_map_propagator(|propagator| {
        propagator.inject_context(&cx, &mut HeaderInjector(headers));
    });
}

/// 代理请求示例
pub async fn proxy_request(mut request: Request) -> Response {
    // 提取入站上下文
    let parent_cx = extract_context(request.headers());

    // 创建新 span，继承父上下文
    let tracer = global::tracer("proxy");
    let span = tracer
        .span_builder("proxy_request")
        .with_parent_context(parent_cx)
        .start(&tracer);

    let cx = opentelemetry::Context::current_with_span(span);
    let _guard = cx.attach();

    // 构建上游请求
    let mut upstream_headers = HeaderMap::new();

    // 注入追踪上下文到上游请求
    inject_context(&mut upstream_headers);

    // 发送请求
    send_upstream(request, upstream_headers).await
}
```

## 指标收集

### Prometheus 集成

```rust
use opentelemetry::metrics::{Counter, Histogram, UpDownCounter};
use opentelemetry_prometheus::PrometheusExporter;
use prometheus::{Encoder, TextEncoder, Registry};

/// 指标注册表
pub struct Metrics {
    /// Prometheus 注册表
    registry: Registry,
    /// 请求计数器
    pub requests_total: Counter<u64>,
    /// 请求延迟直方图
    pub request_duration: Histogram<f64>,
    /// 活跃连接数
    pub active_connections: UpDownCounter<i64>,
    /// 缓存命中计数器
    pub cache_hits: Counter<u64>,
    /// 缓存未命中计数器
    pub cache_misses: Counter<u64>,
    /// 上游请求延迟
    pub upstream_latency: Histogram<f64>,
}

impl Metrics {
    pub fn new() -> Self {
        let registry = Registry::new();

        // 创建 OpenTelemetry 指标
        let exporter = opentelemetry_prometheus::exporter()
            .with_registry(registry.clone())
            .build()
            .expect("Failed to create Prometheus exporter");

        let meter = exporter.meter_provider().unwrap().meter("cdn-proxy");

        // 定义指标
        let requests_total = meter
            .u64_counter("http_requests_total")
            .with_description("Total HTTP requests")
            .init();

        let request_duration = meter
            .f64_histogram("http_request_duration_seconds")
            .with_description("HTTP request duration in seconds")
            .init();

        let active_connections = meter
            .i64_up_down_counter("active_connections")
            .with_description("Number of active connections")
            .init();

        let cache_hits = meter
            .u64_counter("cache_hits_total")
            .with_description("Cache hit count")
            .init();

        let cache_misses = meter
            .u64_counter("cache_misses_total")
            .with_description("Cache miss count")
            .init();

        let upstream_latency = meter
            .f64_histogram("upstream_request_duration_seconds")
            .with_description("Upstream request duration")
            .init();

        Self {
            registry,
            requests_total,
            request_duration,
            active_connections,
            cache_hits,
            cache_misses,
            upstream_latency,
        }
    }

    /// 导出 Prometheus 格式指标
    pub fn export(&self) -> String {
        let encoder = TextEncoder::new();
        let metric_families = self.registry.gather();
        let mut buffer = Vec::new();
        encoder.encode(&metric_families, &mut buffer).unwrap();
        String::from_utf8(buffer).unwrap()
    }
}

/// 请求指标记录
pub async fn record_request<F, Fut, R>(
    metrics: &Metrics,
    method: &str,
    path: &str,
    handler: F,
) -> R
where
    F: FnOnce() -> Fut,
    Fut: std::future::Future<Output = R>,
{
    use opentelemetry::KeyValue;

    let start = std::time::Instant::now();

    // 增加活跃连接
    metrics.active_connections.add(
        1,
        &[
            KeyValue::new("method", method.to_string()),
        ],
    );

    let result = handler().await;

    // 减少活跃连接
    metrics.active_connections.add(
        -1,
        &[
            KeyValue::new("method", method.to_string()),
        ],
    );

    // 记录延迟
    let duration = start.elapsed().as_secs_f64();
    metrics.request_duration.record(
        duration,
        &[
            KeyValue::new("method", method.to_string()),
            KeyValue::new("path", path.to_string()),
        ],
    );

    // 增加请求计数
    metrics.requests_total.add(
        1,
        &[
            KeyValue::new("method", method.to_string()),
            KeyValue::new("path", path.to_string()),
        ],
    );

    result
}
```

### 自定义指标

```rust
use opentelemetry::metrics::MeterProvider;
use std::sync::Arc;

/// CDN 特定指标
pub struct CdnMetrics {
    /// 带宽使用
    pub bytes_sent: Counter<u64>,
    pub bytes_received: Counter<u64>,

    /// 缓存指标
    pub cache_size_bytes: ObservableGauge<u64>,
    pub cache_objects: ObservableGauge<u64>,
    pub cache_evictions: Counter<u64>,

    /// 上游健康
    pub upstream_healthy: ObservableGauge<i64>,
    pub upstream_errors: Counter<u64>,

    /// TLS 指标
    pub tls_handshake_duration: Histogram<f64>,
    pub tls_handshake_errors: Counter<u64>,
}

impl CdnMetrics {
    pub fn new(meter: &Meter, cache: Arc<Cache>, upstreams: Arc<UpstreamPool>) -> Self {
        // 可观察仪表（自动采集）
        let cache_clone = cache.clone();
        let cache_size_bytes = meter
            .u64_observable_gauge("cache_size_bytes")
            .with_description("Current cache size in bytes")
            .with_callback(move |observer| {
                observer.observe(cache_clone.size_bytes(), &[]);
            })
            .init();

        let cache_clone = cache.clone();
        let cache_objects = meter
            .u64_observable_gauge("cache_objects")
            .with_description("Number of cached objects")
            .with_callback(move |observer| {
                observer.observe(cache_clone.object_count() as u64, &[]);
            })
            .init();

        let upstreams_clone = upstreams.clone();
        let upstream_healthy = meter
            .i64_observable_gauge("upstream_healthy")
            .with_description("Number of healthy upstreams")
            .with_callback(move |observer| {
                let healthy = upstreams_clone.healthy_count();
                let total = upstreams_clone.total_count();
                observer.observe(healthy as i64, &[KeyValue::new("status", "healthy")]);
                observer.observe((total - healthy) as i64, &[KeyValue::new("status", "unhealthy")]);
            })
            .init();

        // ... 其他指标初始化

        Self {
            // ...
        }
    }
}
```

## 结构化日志

### tracing 与结构化日志

```rust
use tracing::{info, warn, error, debug, trace};
use tracing_subscriber::fmt::format::FmtSpan;

/// 配置结构化日志
pub fn init_logging() {
    let subscriber = tracing_subscriber::fmt()
        // JSON 格式输出
        .json()
        // 包含 span 事件
        .with_span_events(FmtSpan::CLOSE)
        // 包含目标（模块路径）
        .with_target(true)
        // 包含文件和行号
        .with_file(true)
        .with_line_number(true)
        // 时间戳格式
        .with_timer(tracing_subscriber::fmt::time::UtcTime::rfc_3339())
        .finish();

    tracing::subscriber::set_global_default(subscriber)
        .expect("Failed to set subscriber");
}

/// 结构化日志示例
pub async fn process_with_logging(request: &Request) {
    // 结构化字段
    info!(
        method = %request.method(),
        path = %request.uri().path(),
        client_ip = %request.client_ip(),
        user_agent = request.headers().get("user-agent").map(|v| v.to_str().unwrap_or("")),
        "Request received"
    );

    match process(request).await {
        Ok(response) => {
            info!(
                status = response.status().as_u16(),
                size = response.body().len(),
                "Request completed"
            );
        }
        Err(e) => {
            error!(
                error = %e,
                error_type = std::any::type_name_of_val(&e),
                "Request failed"
            );
        }
    }
}
```

### 日志与追踪关联

```rust
use tracing_subscriber::layer::SubscriberExt;
use tracing_subscriber::util::SubscriberInitExt;

/// 设置日志、追踪和指标的统一初始化
pub fn init_observability(config: &ObservabilityConfig) -> Result<()> {
    // OpenTelemetry 追踪层
    let tracer = init_tracer(&config.service_name, &config.otlp_endpoint)?;
    let otel_layer = tracing_opentelemetry::layer().with_tracer(tracer);

    // JSON 日志层
    let json_layer = tracing_subscriber::fmt::layer()
        .json()
        .with_span_events(FmtSpan::NEW | FmtSpan::CLOSE);

    // 环境过滤器
    let filter = tracing_subscriber::EnvFilter::try_from_default_env()
        .unwrap_or_else(|_| config.log_level.clone().into());

    // 组合所有层
    tracing_subscriber::registry()
        .with(filter)
        .with(json_layer)
        .with(otel_layer)
        .init();

    Ok(())
}

/// 日志输出示例（自动包含 trace_id）
// 输出:
// {
//   "timestamp": "2024-01-15T10:30:00.000Z",
//   "level": "INFO",
//   "target": "cdn_proxy::handler",
//   "message": "Request completed",
//   "trace_id": "abc123...",
//   "span_id": "def456...",
//   "method": "GET",
//   "path": "/api/users",
//   "status": 200,
//   "duration_ms": 45
// }
```

## 完整集成示例

### CDN 代理可观测性

```rust
use std::sync::Arc;
use tracing::{instrument, info, error, Instrument};

/// 完整可观测性的 CDN 代理
pub struct ObservableCdnProxy {
    config: ProxyConfig,
    metrics: Arc<Metrics>,
    cache: Arc<Cache>,
    upstreams: Arc<UpstreamPool>,
}

impl ObservableCdnProxy {
    /// 处理请求（完整可观测性）
    #[instrument(
        name = "handle_request",
        skip(self, request),
        fields(
            request_id = %generate_request_id(),
            method = %request.method(),
            path = %request.uri().path(),
        )
    )]
    pub async fn handle_request(&self, request: Request) -> Response {
        let start = std::time::Instant::now();

        // 从请求头提取追踪上下文
        let parent_cx = extract_context(request.headers());
        let span = tracing::Span::current();

        // 增加活跃请求
        self.metrics.active_connections.add(1, &[]);

        // 处理请求
        let response = self.process_request(request)
            .instrument(span.clone())
            .await;

        // 记录指标
        let duration = start.elapsed();
        let status = response.status().as_u16().to_string();

        self.metrics.request_duration.record(
            duration.as_secs_f64(),
            &[
                KeyValue::new("status", status.clone()),
            ],
        );

        self.metrics.requests_total.add(
            1,
            &[
                KeyValue::new("status", status),
            ],
        );

        // 减少活跃请求
        self.metrics.active_connections.add(-1, &[]);

        // 结构化日志
        info!(
            status = response.status().as_u16(),
            duration_ms = duration.as_millis() as u64,
            body_size = response.body().len(),
            "Request completed"
        );

        response
    }

    #[instrument(skip(self, request))]
    async fn process_request(&self, request: Request) -> Response {
        // 1. 缓存检查
        let cache_result = self.check_cache(&request).await;

        if let Some(cached) = cache_result {
            self.metrics.cache_hits.add(1, &[]);
            info!(cache_hit = true, "Serving from cache");
            return cached;
        }

        self.metrics.cache_misses.add(1, &[]);

        // 2. 上游请求
        let upstream = self.select_upstream(&request).await;

        let upstream_start = std::time::Instant::now();
        let response = self.fetch_upstream(&request, &upstream).await;

        // 记录上游延迟
        self.metrics.upstream_latency.record(
            upstream_start.elapsed().as_secs_f64(),
            &[KeyValue::new("upstream", upstream.address.clone())],
        );

        // 3. 缓存响应
        if response.status().is_success() && self.is_cacheable(&response) {
            self.store_cache(&request, &response).await;
        }

        response
    }

    #[instrument(skip(self, request))]
    async fn check_cache(&self, request: &Request) -> Option<Response> {
        let key = self.cache_key(request);
        self.cache.get(&key).await
    }

    #[instrument(skip(self, request, upstream), fields(upstream = %upstream.address))]
    async fn fetch_upstream(&self, request: &Request, upstream: &Upstream) -> Response {
        // 创建上游请求
        let mut upstream_request = self.build_upstream_request(request, upstream);

        // 注入追踪上下文
        inject_context(upstream_request.headers_mut());

        // 发送请求
        match self.send_request(upstream_request).await {
            Ok(response) => response,
            Err(e) => {
                error!(error = %e, "Upstream request failed");
                self.metrics.upstream_errors.add(1, &[
                    KeyValue::new("upstream", upstream.address.clone()),
                    KeyValue::new("error_type", e.type_name()),
                ]);
                Response::builder()
                    .status(502)
                    .body("Bad Gateway")
                    .unwrap()
            }
        }
    }
}
```

### Prometheus 端点

```rust
use axum::{Router, routing::get, response::IntoResponse};

/// 创建指标端点
pub fn metrics_router(metrics: Arc<Metrics>) -> Router {
    Router::new()
        .route("/metrics", get(move || {
            let metrics = metrics.clone();
            async move {
                metrics.export()
            }
        }))
        .route("/health", get(health_check))
        .route("/ready", get(readiness_check))
}

async fn health_check() -> impl IntoResponse {
    "OK"
}

async fn readiness_check() -> impl IntoResponse {
    // 检查依赖服务
    "OK"
}
```

## 最佳实践

### 采样策略

```rust
use opentelemetry_sdk::trace::Sampler;

/// 生产环境采样配置
pub fn production_sampler() -> Sampler {
    // 基于概率采样
    Sampler::TraceIdRatioBased(0.1) // 采样 10%
}

/// 自适应采样
pub struct AdaptiveSampler {
    base_rate: f64,
    error_rate: f64,
}

impl AdaptiveSampler {
    /// 错误请求总是采样
    pub fn should_sample(&self, is_error: bool) -> bool {
        if is_error {
            rand::random::<f64>() < self.error_rate
        } else {
            rand::random::<f64>() < self.base_rate
        }
    }
}
```

### 敏感数据过滤

```rust
/// 过滤敏感信息
pub fn sanitize_headers(headers: &HeaderMap) -> Vec<(String, String)> {
    const SENSITIVE_HEADERS: &[&str] = &[
        "authorization",
        "cookie",
        "x-api-key",
        "x-auth-token",
    ];

    headers.iter()
        .map(|(name, value)| {
            let name = name.to_string();
            let value = if SENSITIVE_HEADERS.contains(&name.to_lowercase().as_str()) {
                "[REDACTED]".to_string()
            } else {
                value.to_str().unwrap_or("[BINARY]").to_string()
            };
            (name, value)
        })
        .collect()
}
```

### 资源清理

```rust
/// 优雅关闭时清理
pub async fn shutdown_observability() {
    // 刷新所有 span
    opentelemetry::global::shutdown_tracer_provider();

    // 等待指标导出完成
    tokio::time::sleep(Duration::from_secs(2)).await;

    tracing::info!("Observability shutdown complete");
}
```

## 参考资源

### 官方文档
- [OpenTelemetry Rust](https://opentelemetry.io/docs/instrumentation/rust/)
- [tracing crate](https://docs.rs/tracing)
- [tracing-opentelemetry](https://docs.rs/tracing-opentelemetry)

### 教程
- [Getting Started with OpenTelemetry in Rust (Last9)](https://last9.io/blog/opentelemetry-in-rust/)
- [Monitor Rust with OpenTelemetry (Datadog)](https://www.datadoghq.com/blog/monitor-rust-otel/)
- [Composing an Observable Rust Application (LogRocket)](https://blog.logrocket.com/composing-underpinnings-observable-rust-application/)

### 后端集成
- [Jaeger](https://www.jaegertracing.io/)
- [Prometheus](https://prometheus.io/)
- [Grafana](https://grafana.com/)

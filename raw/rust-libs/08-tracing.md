# tracing 可观测性框架

tracing 是一个用于收集结构化、事件驱动诊断信息的 Rust 框架。

## 概述

### 核心特性

| 特性 | 描述 |
|------|------|
| 结构化日志 | 键值对格式，便于机器处理 |
| Span 上下文 | 跟踪操作的持续时间和嵌套关系 |
| 异步感知 | 正确处理异步代码的上下文传播 |
| 订阅者模式 | 可插拔的日志收集后端 |

### 核心概念

| 概念 | 描述 |
|------|------|
| Span | 表示一个时间段内的操作 |
| Event | 单个时间点的日志事件 |
| Subscriber | 收集和处理诊断数据 |
| Layer | 可组合的订阅者组件 |

## 基础使用

### 事件 (Events)

```rust
use tracing::{info, warn, error, debug, trace};

fn main() {
    // 简单日志
    info!("Application started");
    debug!("Debug message");
    warn!("Warning message");
    error!("Error occurred");
    trace!("Trace message");

    // 结构化字段
    info!(user = "john", action = "login", "User logged in");

    // 使用 % 显示 Display trait
    let user = "john";
    info!(%user, "Processing request");

    // 使用 ? 显示 Debug trait
    let config = Config { port: 8080 };
    info!(?config, "Configuration loaded");
}
```

### Span (跨度)

```rust
use tracing::{info_span, instrument, Span};

fn process_request(request_id: u64) {
    // 创建 span
    let span = info_span!("process_request", request_id);
    let _guard = span.enter();

    // 在 span 内部的所有日志都会关联到这个 span
    info!("Processing request");
    validate_request();
    handle_request();
}

// 使用 #[instrument] 宏自动创建 span
#[instrument]
fn validate_request() {
    info!("Validating request");
}

#[instrument(skip(password), fields(username))]
fn authenticate(username: &str, password: &str) {
    // password 不会被记录
    info!("Authenticating user");
}
```

### 异步 Span

```rust
use tracing::instrument;

#[instrument]
async fn async_operation() {
    // span 会正确跨越 await 点
    tokio::time::sleep(Duration::from_millis(100)).await;
    info!("Operation completed");
}

// 手动处理异步 span
async fn manual_async() {
    let span = info_span!("manual_async");

    async {
        info!("Inside span");
    }
    .instrument(span)
    .await;
}
```

## 订阅者设置

### 使用 tracing-subscriber

```rust
use tracing_subscriber::{fmt, prelude::*, EnvFilter};

fn main() {
    // 简单设置
    tracing_subscriber::fmt::init();

    // 带环境过滤器
    tracing_subscriber::fmt()
        .with_env_filter(EnvFilter::from_default_env())
        .init();

    // 完整配置
    tracing_subscriber::fmt()
        .with_max_level(tracing::Level::DEBUG)
        .with_target(true)
        .with_thread_ids(true)
        .with_file(true)
        .with_line_number(true)
        .json()  // JSON 格式输出
        .init();
}
```

### 使用 Layer

```rust
use tracing_subscriber::{layer::SubscriberExt, util::SubscriberInitExt, Layer};

fn main() {
    let fmt_layer = tracing_subscriber::fmt::layer()
        .with_target(true);

    let filter = EnvFilter::try_from_default_env()
        .unwrap_or_else(|_| EnvFilter::new("info"));

    tracing_subscriber::registry()
        .with(fmt_layer.with_filter(filter))
        .init();
}
```

### 多层组合

```rust
use tracing_subscriber::{layer::SubscriberExt, util::SubscriberInitExt};

fn main() {
    // 控制台输出层
    let console_layer = tracing_subscriber::fmt::layer()
        .with_target(true)
        .with_filter(EnvFilter::new("info"));

    // 文件输出层
    let file = std::fs::File::create("app.log").unwrap();
    let file_layer = tracing_subscriber::fmt::layer()
        .with_writer(file)
        .with_ansi(false)
        .with_filter(EnvFilter::new("debug"));

    tracing_subscriber::registry()
        .with(console_layer)
        .with(file_layer)
        .init();
}
```

## #[instrument] 宏

### 基础用法

```rust
use tracing::instrument;

#[instrument]
fn simple_function(arg: &str) {
    // 自动创建名为 "simple_function" 的 span
    // 自动记录 arg 参数
}

#[instrument(level = "debug")]
fn debug_function() {}

#[instrument(name = "custom_name")]
fn renamed_function() {}
```

### 跳过字段

```rust
#[instrument(skip(password))]
fn login(username: &str, password: &str) {
    // password 不会被记录
}

#[instrument(skip_all)]
fn sensitive_operation(data: SensitiveData) {
    // 所有参数都不记录
}
```

### 自定义字段

```rust
#[instrument(fields(request_id = %uuid::Uuid::new_v4()))]
fn handle_request() {}

#[instrument(fields(otel.name = "custom_span_name"))]
fn otel_compatible() {}
```

### 条件记录

```rust
#[instrument(ret)]  // 记录返回值
fn compute() -> i32 {
    42
}

#[instrument(err)]  // 记录错误
fn fallible() -> Result<(), Error> {
    Err(Error::new("failed"))
}

#[instrument(ret, err)]  // 两者都记录
fn both() -> Result<i32, Error> {
    Ok(42)
}
```

## 日志级别过滤

### EnvFilter

```rust
use tracing_subscriber::EnvFilter;

// 从环境变量 RUST_LOG 读取
let filter = EnvFilter::from_default_env();

// 手动指定
let filter = EnvFilter::new("info");
let filter = EnvFilter::new("my_crate=debug,tower_http=trace");

// 带指令
let filter = EnvFilter::new("info,my_crate::module=trace");

// 复杂过滤
let filter = EnvFilter::try_new(
    "warn,my_crate=info,my_crate::verbose_module=warn"
)?;
```

### 环境变量格式

```bash
# 全局级别
RUST_LOG=info

# 模块级别
RUST_LOG=my_crate=debug

# 多模块
RUST_LOG=my_crate=debug,tower_http=trace

# Span 过滤
RUST_LOG="my_crate[span_name]=debug"

# 字段过滤
RUST_LOG="my_crate[{field=value}]=debug"
```

## 与 Tower-HTTP 集成

### HTTP 请求追踪

```rust
use tower_http::trace::{TraceLayer, DefaultMakeSpan, DefaultOnResponse};
use tracing::Level;

let service = ServiceBuilder::new()
    .layer(
        TraceLayer::new_for_http()
            .make_span_with(DefaultMakeSpan::new().level(Level::INFO))
            .on_response(DefaultOnResponse::new().level(Level::INFO))
    )
    .service(my_service);
```

### 自定义追踪

```rust
use tower_http::trace::{TraceLayer, MakeSpan, OnRequest, OnResponse};
use http::Request;
use tracing::Span;

#[derive(Clone)]
struct MyMakeSpan;

impl<B> MakeSpan<B> for MyMakeSpan {
    fn make_span(&mut self, request: &Request<B>) -> Span {
        tracing::info_span!(
            "http_request",
            method = %request.method(),
            path = %request.uri().path(),
            version = ?request.version(),
        )
    }
}
```

## OpenTelemetry 集成

```rust
use tracing_opentelemetry::OpenTelemetryLayer;
use opentelemetry::sdk::trace::TracerProvider;

fn init_tracing() {
    let tracer = TracerProvider::builder()
        .build()
        .tracer("my-app");

    let telemetry = OpenTelemetryLayer::new(tracer);

    tracing_subscriber::registry()
        .with(telemetry)
        .with(tracing_subscriber::fmt::layer())
        .init();
}
```

## 常用模式

### 请求 ID 传播

```rust
use tracing::Instrument;
use uuid::Uuid;

async fn handle_request(request: Request) {
    let request_id = Uuid::new_v4();
    let span = tracing::info_span!("request", %request_id);

    async move {
        // 所有日志都包含 request_id
        process_request(request).await;
    }
    .instrument(span)
    .await;
}
```

### 错误追踪

```rust
use tracing::{error, instrument};

#[instrument(err)]
fn operation() -> Result<(), MyError> {
    // 错误会自动记录
    Err(MyError::new("something went wrong"))
}

fn manual_error_tracking() {
    if let Err(e) = risky_operation() {
        error!(error = ?e, "Operation failed");
    }
}
```

### 计时

```rust
use tracing::info_span;
use std::time::Instant;

fn timed_operation() {
    let span = info_span!("timed_operation");
    let _guard = span.enter();

    let start = Instant::now();
    // ... 操作 ...
    let duration = start.elapsed();

    tracing::info!(duration_ms = duration.as_millis(), "Operation completed");
}
```

### 条件日志

```rust
use tracing::{enabled, Level, info};

fn conditional_logging() {
    if enabled!(Level::DEBUG) {
        // 只在 DEBUG 级别启用时执行昂贵操作
        let debug_info = expensive_debug_info();
        tracing::debug!(?debug_info, "Debug information");
    }
}
```

## 输出格式

### 文本格式（默认）

```rust
tracing_subscriber::fmt()
    .pretty()  // 美化输出
    // 或
    .compact()  // 紧凑输出
    .init();
```

### JSON 格式

```rust
tracing_subscriber::fmt()
    .json()
    .with_current_span(true)
    .with_span_list(true)
    .init();
```

### 自定义格式

```rust
use tracing_subscriber::fmt::format::{Format, Full};

tracing_subscriber::fmt()
    .event_format(Format::default().compact())
    .init();
```

## 写入器配置

### 写入文件

```rust
use std::fs::File;

let file = File::create("app.log")?;

tracing_subscriber::fmt()
    .with_writer(file)
    .with_ansi(false)  // 文件不需要 ANSI 颜色
    .init();
```

### 滚动日志

```rust
use tracing_appender::rolling::{RollingFileAppender, Rotation};

let file_appender = RollingFileAppender::new(
    Rotation::DAILY,
    "/var/log/myapp",
    "app.log",
);

let (non_blocking, _guard) = tracing_appender::non_blocking(file_appender);

tracing_subscriber::fmt()
    .with_writer(non_blocking)
    .init();

// 保持 _guard 存活以确保日志被写入
```

## Cargo 配置

```toml
[dependencies]
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter", "json"] }

# 可选
tracing-appender = "0.2"  # 文件追加器
tracing-opentelemetry = "0.22"  # OpenTelemetry 集成
tracing-futures = "0.2"  # Futures 集成
```

## 功能标志

### tracing

| Feature | 描述 |
|---------|------|
| `std` | 标准库支持 (默认) |
| `log` | 与 log crate 兼容 |
| `attributes` | #[instrument] 宏 |
| `async-await` | 异步支持 |

### tracing-subscriber

| Feature | 描述 |
|---------|------|
| `fmt` | 格式化输出 |
| `env-filter` | 环境变量过滤 |
| `json` | JSON 输出 |
| `ansi` | ANSI 颜色 |
| `registry` | Layer 注册表 |

## 最佳实践

### 1. 使用结构化字段

```rust
// 好
info!(user_id = 123, action = "login", "User action");

// 差
info!("User 123 performed login");
```

### 2. 合理使用日志级别

```rust
error!("Unrecoverable error: {}", e);  // 需要立即关注
warn!("Potential issue: {}", warning);  // 可能的问题
info!("Request processed");             // 正常操作
debug!("Cache hit for key: {}", key);   // 调试信息
trace!("Entering function");            // 详细追踪
```

### 3. 保护敏感信息

```rust
#[instrument(skip(password, token))]
fn authenticate(username: &str, password: &str, token: &str) {
    // 敏感字段不会被记录
}
```

### 4. 使用 Span 而非频繁日志

```rust
// 好：使用 span
#[instrument]
async fn process_batch(items: Vec<Item>) {
    for item in items {
        process_item(item).await;
    }
}

// 差：每个项目都记录日志
async fn process_batch_verbose(items: Vec<Item>) {
    for item in items {
        info!("Processing item {:?}", item);
        process_item(item).await;
        info!("Finished item {:?}", item);
    }
}
```

---

**来源**:
- https://docs.rs/tracing
- https://docs.rs/tracing-subscriber
- https://github.com/tokio-rs/tracing

# Tower-HTTP 中间件

Tower-HTTP 提供了一系列专门为 HTTP 服务设计的 Tower 中间件。

## 概述

### 核心特性

| 特性 | 描述 |
|------|------|
| HTTP 专用 | 专为 HTTP 请求/响应设计 |
| 可组合 | 基于 Tower 的 Layer/Service 模式 |
| 功能丰富 | 压缩、CORS、追踪、认证等 |
| 框架无关 | 适用于任何基于 Tower 的 HTTP 框架 |

## 压缩中间件

### 响应压缩

```rust
use tower_http::compression::CompressionLayer;
use tower::ServiceBuilder;

let service = ServiceBuilder::new()
    .layer(CompressionLayer::new())
    .service(my_service);
```

### 配置压缩算法

```rust
use tower_http::compression::CompressionLayer;

let layer = CompressionLayer::new()
    .gzip(true)
    .br(true)
    .zstd(true)
    .deflate(true);
```

### 设置压缩级别

```rust
use tower_http::compression::{CompressionLayer, CompressionLevel};

let layer = CompressionLayer::new()
    .quality(CompressionLevel::Best);  // 或 Fastest, Default
```

### 请求解压

```rust
use tower_http::decompression::RequestDecompressionLayer;

let service = ServiceBuilder::new()
    .layer(RequestDecompressionLayer::new())
    .service(my_service);
```

## CORS 中间件

### 基本配置

```rust
use tower_http::cors::{CorsLayer, Any};

let cors = CorsLayer::new()
    .allow_origin(Any)
    .allow_methods(Any)
    .allow_headers(Any);
```

### 详细配置

```rust
use tower_http::cors::{CorsLayer, AllowOrigin, AllowMethods, AllowHeaders};
use http::{Method, HeaderName};

let cors = CorsLayer::new()
    .allow_origin(AllowOrigin::exact("https://example.com".parse().unwrap()))
    .allow_methods([Method::GET, Method::POST, Method::PUT, Method::DELETE])
    .allow_headers([
        HeaderName::from_static("content-type"),
        HeaderName::from_static("authorization"),
    ])
    .allow_credentials(true)
    .max_age(Duration::from_secs(3600));
```

### 动态 Origin 验证

```rust
use tower_http::cors::{CorsLayer, AllowOrigin};
use http::HeaderValue;

let cors = CorsLayer::new()
    .allow_origin(AllowOrigin::predicate(|origin: &HeaderValue, _request_parts| {
        origin.as_bytes().ends_with(b".example.com")
    }));
```

## 追踪中间件

### 基本追踪

```rust
use tower_http::trace::TraceLayer;

let service = ServiceBuilder::new()
    .layer(TraceLayer::new_for_http())
    .service(my_service);
```

### 自定义追踪

```rust
use tower_http::trace::{TraceLayer, DefaultMakeSpan, DefaultOnResponse};
use tracing::Level;

let layer = TraceLayer::new_for_http()
    .make_span_with(DefaultMakeSpan::new().level(Level::INFO))
    .on_response(DefaultOnResponse::new().level(Level::INFO));
```

### 完全自定义

```rust
use tower_http::trace::{TraceLayer, MakeSpan, OnRequest, OnResponse};
use http::{Request, Response};
use tracing::Span;
use std::time::Duration;

#[derive(Clone)]
struct MyMakeSpan;

impl<B> MakeSpan<B> for MyMakeSpan {
    fn make_span(&mut self, request: &Request<B>) -> Span {
        tracing::info_span!(
            "http_request",
            method = %request.method(),
            uri = %request.uri(),
            version = ?request.version(),
        )
    }
}

#[derive(Clone)]
struct MyOnResponse;

impl<B> OnResponse<B> for MyOnResponse {
    fn on_response(self, response: &Response<B>, latency: Duration, span: &Span) {
        tracing::info!(
            parent: span,
            status = %response.status(),
            latency = ?latency,
            "finished processing request"
        );
    }
}
```

## 请求/响应体限制

### 请求体大小限制

```rust
use tower_http::limit::RequestBodyLimitLayer;

let service = ServiceBuilder::new()
    .layer(RequestBodyLimitLayer::new(1024 * 1024))  // 1MB
    .service(my_service);
```

### 响应体大小限制

```rust
use tower_http::limit::ResponseBodyLimitLayer;

let service = ServiceBuilder::new()
    .layer(ResponseBodyLimitLayer::new(10 * 1024 * 1024))  // 10MB
    .service(my_service);
```

## 超时

### 请求超时

```rust
use tower_http::timeout::TimeoutLayer;
use std::time::Duration;

let service = ServiceBuilder::new()
    .layer(TimeoutLayer::new(Duration::from_secs(30)))
    .service(my_service);
```

### 响应体超时

```rust
use tower_http::timeout::ResponseBodyTimeoutLayer;

let service = ServiceBuilder::new()
    .layer(ResponseBodyTimeoutLayer::new(Duration::from_secs(60)))
    .service(my_service);
```

## 静态文件服务

### 服务目录

```rust
use tower_http::services::ServeDir;

let service = ServeDir::new("static");
```

### 带回退处理

```rust
use tower_http::services::{ServeDir, ServeFile};

let service = ServeDir::new("static")
    .not_found_service(ServeFile::new("static/404.html"));
```

### 服务单个文件

```rust
use tower_http::services::ServeFile;

let service = ServeFile::new("index.html");
```

### 添加缓存头

```rust
use tower_http::services::ServeDir;
use tower_http::set_header::SetResponseHeaderLayer;
use http::header::CACHE_CONTROL;

let service = ServiceBuilder::new()
    .layer(SetResponseHeaderLayer::if_not_present(
        CACHE_CONTROL,
        HeaderValue::from_static("max-age=3600"),
    ))
    .service(ServeDir::new("static"));
```

## 敏感头处理

### 设置敏感请求头

```rust
use tower_http::sensitive_headers::SetSensitiveRequestHeadersLayer;
use http::header::{AUTHORIZATION, COOKIE};

let service = ServiceBuilder::new()
    .layer(SetSensitiveRequestHeadersLayer::new([
        AUTHORIZATION,
        COOKIE,
    ]))
    .service(my_service);
```

### 设置敏感响应头

```rust
use tower_http::sensitive_headers::SetSensitiveResponseHeadersLayer;
use http::header::SET_COOKIE;

let service = ServiceBuilder::new()
    .layer(SetSensitiveResponseHeadersLayer::new([SET_COOKIE]))
    .service(my_service);
```

## 设置头部

### 设置响应头

```rust
use tower_http::set_header::SetResponseHeaderLayer;
use http::header::{HeaderName, HeaderValue};

let service = ServiceBuilder::new()
    .layer(SetResponseHeaderLayer::overriding(
        HeaderName::from_static("x-custom-header"),
        HeaderValue::from_static("custom-value"),
    ))
    .service(my_service);
```

### 条件设置

```rust
// 仅在头部不存在时设置
SetResponseHeaderLayer::if_not_present(header_name, header_value)

// 仅在头部已存在时覆盖
SetResponseHeaderLayer::overriding(header_name, header_value)

// 追加到现有值
SetResponseHeaderLayer::appending(header_name, header_value)
```

## 请求 ID

### 传播请求 ID

```rust
use tower_http::request_id::{
    MakeRequestId, PropagateRequestIdLayer, RequestId, SetRequestIdLayer,
};
use http::{Request, HeaderName};
use uuid::Uuid;

#[derive(Clone)]
struct MyMakeRequestId;

impl MakeRequestId for MyMakeRequestId {
    fn make_request_id<B>(&mut self, _request: &Request<B>) -> Option<RequestId> {
        let id = Uuid::new_v4().to_string();
        Some(RequestId::new(id.parse().unwrap()))
    }
}

let x_request_id = HeaderName::from_static("x-request-id");

let service = ServiceBuilder::new()
    .layer(SetRequestIdLayer::new(x_request_id.clone(), MyMakeRequestId))
    .layer(PropagateRequestIdLayer::new(x_request_id))
    .service(my_service);
```

## 认证

### 基于 Bearer Token

```rust
use tower_http::auth::RequireAuthorizationLayer;
use tower_http::validate_request::ValidateRequestHeaderLayer;

// 简单 Bearer token 验证
let service = ServiceBuilder::new()
    .layer(RequireAuthorizationLayer::bearer("my-secret-token"))
    .service(my_service);
```

### 基本认证

```rust
use tower_http::auth::RequireAuthorizationLayer;

let service = ServiceBuilder::new()
    .layer(RequireAuthorizationLayer::basic("admin", "password"))
    .service(my_service);
```

### 自定义认证

```rust
use tower_http::validate_request::{ValidateRequest, ValidateRequestHeaderLayer};
use http::{Request, StatusCode};

#[derive(Clone)]
struct MyAuth;

impl<B> ValidateRequest<B> for MyAuth {
    type ResponseBody = String;

    fn validate(&mut self, request: &mut Request<B>) -> Result<(), Response<Self::ResponseBody>> {
        if let Some(auth) = request.headers().get("authorization") {
            if validate_token(auth) {
                return Ok(());
            }
        }
        Err(Response::builder()
            .status(StatusCode::UNAUTHORIZED)
            .body("Unauthorized".to_string())
            .unwrap())
    }
}

let service = ServiceBuilder::new()
    .layer(ValidateRequestHeaderLayer::custom(MyAuth))
    .service(my_service);
```

## 跟随重定向

```rust
use tower_http::follow_redirect::{FollowRedirectLayer, RequestUri};

let service = ServiceBuilder::new()
    .layer(FollowRedirectLayer::new())
    .service(my_client);
```

### 限制重定向次数

```rust
use tower_http::follow_redirect::policy::Limited;

let policy = Limited::new(10);  // 最多 10 次重定向
```

## 请求体缓冲

```rust
use tower_http::map_request_body::MapRequestBodyLayer;
use http_body_util::Full;
use bytes::Bytes;

// 将流式 body 转换为完整缓冲
let service = ServiceBuilder::new()
    .layer(MapRequestBodyLayer::new(|body| {
        // 转换 body 类型
        Full::new(Bytes::from("buffered"))
    }))
    .service(my_service);
```

## Cargo 配置

```toml
[dependencies]
tower-http = { version = "0.5", features = ["full"] }

# 或选择特定功能
tower-http = { version = "0.5", features = [
    "compression-gzip",
    "compression-br",
    "compression-zstd",
    "cors",
    "trace",
    "timeout",
    "limit",
    "fs",
    "auth",
    "request-id",
    "set-header",
    "sensitive-headers",
] }
```

## 功能标志

| Feature | 描述 |
|---------|------|
| `full` | 启用所有功能 |
| `compression-gzip` | Gzip 压缩 |
| `compression-br` | Brotli 压缩 |
| `compression-zstd` | Zstd 压缩 |
| `compression-deflate` | Deflate 压缩 |
| `decompression-gzip` | Gzip 解压 |
| `decompression-br` | Brotli 解压 |
| `cors` | CORS 支持 |
| `trace` | 请求追踪 |
| `timeout` | 超时处理 |
| `limit` | 体大小限制 |
| `fs` | 静态文件服务 |
| `auth` | 认证中间件 |
| `request-id` | 请求 ID |
| `set-header` | 设置头部 |
| `sensitive-headers` | 敏感头处理 |
| `follow-redirect` | 跟随重定向 |
| `map-request-body` | 请求体映射 |
| `map-response-body` | 响应体映射 |
| `util` | 工具函数 |

## 与 Axum 集成

```rust
use axum::{routing::get, Router};
use tower_http::{
    compression::CompressionLayer,
    cors::CorsLayer,
    trace::TraceLayer,
};
use std::time::Duration;

let app = Router::new()
    .route("/", get(handler))
    .layer(
        ServiceBuilder::new()
            .layer(TraceLayer::new_for_http())
            .layer(CompressionLayer::new())
            .layer(CorsLayer::permissive())
    );
```

## 与 Hyper 集成

```rust
use hyper::server::conn::Http;
use tower::ServiceBuilder;
use tower_http::{compression::CompressionLayer, trace::TraceLayer};

let service = ServiceBuilder::new()
    .layer(TraceLayer::new_for_http())
    .layer(CompressionLayer::new())
    .service(my_service);

// 使用 hyper 服务
Http::new().serve_connection(io, service).await?;
```

## 中间件组合示例

```rust
use tower::ServiceBuilder;
use tower_http::{
    compression::CompressionLayer,
    cors::CorsLayer,
    limit::RequestBodyLimitLayer,
    request_id::{MakeRequestUuid, PropagateRequestIdLayer, SetRequestIdLayer},
    sensitive_headers::SetSensitiveRequestHeadersLayer,
    timeout::TimeoutLayer,
    trace::TraceLayer,
};
use http::header::{AUTHORIZATION, HeaderName};
use std::time::Duration;

let x_request_id = HeaderName::from_static("x-request-id");

let service = ServiceBuilder::new()
    // 最外层：请求追踪
    .layer(TraceLayer::new_for_http())
    // 设置请求 ID
    .layer(SetRequestIdLayer::new(x_request_id.clone(), MakeRequestUuid))
    .layer(PropagateRequestIdLayer::new(x_request_id))
    // 敏感头处理
    .layer(SetSensitiveRequestHeadersLayer::new([AUTHORIZATION]))
    // CORS
    .layer(CorsLayer::permissive())
    // 超时
    .layer(TimeoutLayer::new(Duration::from_secs(30)))
    // 请求体限制
    .layer(RequestBodyLimitLayer::new(1024 * 1024))
    // 响应压缩
    .layer(CompressionLayer::new())
    // 内层服务
    .service(my_service);
```

---

**来源**:
- https://docs.rs/tower-http
- https://github.com/tower-rs/tower-http

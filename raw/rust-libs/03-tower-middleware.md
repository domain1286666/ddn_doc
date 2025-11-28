# Tower 中间件框架

Tower 是一个模块化、可复用的网络服务组件库，提供了构建可靠网络客户端和服务器的基础设施。

## 概述

### 核心特性

| 特性 | 描述 |
|------|------|
| Service trait | 异步请求/响应抽象 |
| Layer trait | 中间件组合机制 |
| 零成本抽象 | 编译时优化 |
| 协议无关 | 适用于任何请求/响应模式 |

## 核心概念

### Service Trait

```rust
pub trait Service<Request> {
    type Response;
    type Error;
    type Future: Future<Output = Result<Self::Response, Self::Error>>;

    fn poll_ready(&mut self, cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>>;
    fn call(&mut self, req: Request) -> Self::Future;
}
```

**关键方法**:
- `poll_ready`: 检查服务是否准备好处理请求（背压机制）
- `call`: 处理请求并返回 Future

### Layer Trait

```rust
pub trait Layer<S> {
    type Service;
    fn layer(&self, inner: S) -> Self::Service;
}
```

Layer 用于包装服务，添加中间件功能。

## 基础使用

### 实现简单 Service

```rust
use tower::Service;
use std::task::{Context, Poll};
use std::future::Future;
use std::pin::Pin;

struct HelloService;

impl Service<String> for HelloService {
    type Response = String;
    type Error = std::convert::Infallible;
    type Future = Pin<Box<dyn Future<Output = Result<String, Self::Error>> + Send>>;

    fn poll_ready(&mut self, _cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>> {
        Poll::Ready(Ok(()))
    }

    fn call(&mut self, req: String) -> Self::Future {
        Box::pin(async move {
            Ok(format!("Hello, {}!", req))
        })
    }
}
```

### 使用 service_fn

```rust
use tower::service_fn;

let service = service_fn(|req: String| async move {
    Ok::<_, std::convert::Infallible>(format!("Hello, {}!", req))
});
```

## 内置中间件

### 超时 (Timeout)

```rust
use tower::timeout::TimeoutLayer;
use std::time::Duration;

let layer = TimeoutLayer::new(Duration::from_secs(10));
let service = layer.layer(my_service);
```

### 重试 (Retry)

```rust
use tower::retry::{Retry, Policy};

#[derive(Clone)]
struct RetryPolicy {
    attempts: usize,
}

impl<Req: Clone, Res, E> Policy<Req, Res, E> for RetryPolicy {
    type Future = futures::future::Ready<Self>;

    fn retry(&self, _req: &Req, result: Result<&Res, &E>) -> Option<Self::Future> {
        match result {
            Ok(_) => None,
            Err(_) if self.attempts > 0 => {
                Some(futures::future::ready(RetryPolicy {
                    attempts: self.attempts - 1,
                }))
            }
            Err(_) => None,
        }
    }

    fn clone_request(&self, req: &Req) -> Option<Req> {
        Some(req.clone())
    }
}
```

### 并发限制 (Concurrency Limit)

```rust
use tower::limit::ConcurrencyLimitLayer;

let layer = ConcurrencyLimitLayer::new(100);
let service = layer.layer(my_service);
```

### 速率限制 (Rate Limit)

```rust
use tower::limit::RateLimitLayer;
use std::time::Duration;

// 每秒最多 100 个请求
let layer = RateLimitLayer::new(100, Duration::from_secs(1));
```

### 负载均衡 (Load Balancing)

```rust
use tower::balance::p2c::Balance;
use tower::discover::ServiceList;

let services = vec![service1, service2, service3];
let discover = ServiceList::new(services);
let balance = Balance::new(discover);
```

### 缓冲 (Buffer)

```rust
use tower::buffer::BufferLayer;

// 创建带缓冲的服务，允许 100 个并发请求排队
let layer = BufferLayer::new(100);
let service = layer.layer(my_service);
```

## 组合中间件

### 使用 ServiceBuilder

```rust
use tower::ServiceBuilder;
use std::time::Duration;

let service = ServiceBuilder::new()
    // 最外层：超时
    .timeout(Duration::from_secs(30))
    // 并发限制
    .concurrency_limit(100)
    // 速率限制
    .rate_limit(1000, Duration::from_secs(1))
    // 缓冲
    .buffer(100)
    // 内层服务
    .service(my_service);
```

### Layer 组合顺序

```
请求流向: Client -> Timeout -> RateLimit -> ConcurrencyLimit -> Service
响应流向: Service -> ConcurrencyLimit -> RateLimit -> Timeout -> Client

ServiceBuilder 从上到下：外层 -> 内层
```

## 背压 (Backpressure)

### poll_ready 机制

```rust
use tower::Service;
use std::task::{Context, Poll};

struct BackpressureService {
    in_flight: usize,
    max_in_flight: usize,
}

impl Service<Request> for BackpressureService {
    // ...

    fn poll_ready(&mut self, _cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>> {
        if self.in_flight < self.max_in_flight {
            Poll::Ready(Ok(()))
        } else {
            // 服务繁忙，需要等待
            Poll::Pending
        }
    }
}
```

### 使用 ReadyCache

```rust
use tower::ready_cache::ReadyCache;

let mut cache = ReadyCache::new();
cache.push("service1", service1);
cache.push("service2", service2);

// 等待任一服务就绪
let key = cache.poll_pending(cx)?;
let service = cache.get_ready_mut(&key).unwrap();
```

## 服务发现 (Service Discovery)

### Discover Trait

```rust
use tower::discover::{Change, Discover};
use std::pin::Pin;
use std::task::{Context, Poll};

impl Discover for MyDiscovery {
    type Key = String;
    type Service = MyService;
    type Error = std::convert::Infallible;

    fn poll_discover(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
    ) -> Poll<Result<Change<Self::Key, Self::Service>, Self::Error>> {
        // 返回服务变更事件
        Poll::Ready(Ok(Change::Insert("new-service".to_string(), MyService)))
    }
}
```

### Change 类型

```rust
pub enum Change<K, V> {
    Insert(K, V),  // 添加新服务
    Remove(K),     // 移除服务
}
```

## 负载感知

### Load Trait

```rust
use tower::load::Load;

impl Load for MyService {
    type Metric = usize;

    fn load(&self) -> Self::Metric {
        self.pending_requests
    }
}
```

### Peak EWMA

```rust
use tower::load::PeakEwmaDiscover;
use std::time::Duration;

let discover = PeakEwmaDiscover::new(
    my_discover,
    Duration::from_secs(10),  // 衰减时间
    Duration::from_millis(100), // 初始 RTT
    tower::load::CompleteOnResponse::default(),
);
```

## 实用工具

### ServiceExt

```rust
use tower::ServiceExt;

// 等待服务就绪
let response = service.ready().await?.call(request).await?;

// 一次性调用
let response = service.oneshot(request).await?;

// 映射响应
let mapped = service.map_response(|resp| resp.into_body());

// 映射错误
let mapped = service.map_err(|err| MyError::from(err));
```

### 超时包装

```rust
use tower::timeout::Timeout;
use std::time::Duration;

let service = Timeout::new(my_service, Duration::from_secs(30));
```

## Cargo 配置

```toml
[dependencies]
tower = { version = "0.4", features = ["full"] }

# 或选择特定功能
tower = { version = "0.4", features = [
    "timeout",
    "retry",
    "limit",
    "buffer",
    "balance",
    "discover",
    "load",
    "util",
] }
```

## 功能标志

| Feature | 描述 |
|---------|------|
| `full` | 启用所有功能 |
| `timeout` | 超时中间件 |
| `retry` | 重试中间件 |
| `limit` | 并发和速率限制 |
| `buffer` | 请求缓冲 |
| `balance` | 负载均衡 |
| `discover` | 服务发现 |
| `load` | 负载追踪 |
| `util` | ServiceExt 等工具 |
| `make` | MakeService 支持 |
| `hedge` | 对冲请求 |
| `steer` | 请求路由 |
| `filter` | 请求过滤 |
| `spawn-ready` | 后台 poll_ready |
| `ready-cache` | 就绪服务缓存 |

## 与 Hyper 集成

```rust
use hyper::{Body, Request, Response, Server};
use tower::ServiceBuilder;
use std::convert::Infallible;

async fn handle(_req: Request<Body>) -> Result<Response<Body>, Infallible> {
    Ok(Response::new(Body::from("Hello, World!")))
}

#[tokio::main]
async fn main() {
    let service = ServiceBuilder::new()
        .timeout(Duration::from_secs(30))
        .service_fn(handle);

    let make_service = tower::make::Shared::new(service);

    Server::bind(&"0.0.0.0:3000".parse().unwrap())
        .serve(make_service)
        .await
        .unwrap();
}
```

## 最佳实践

### 1. 正确使用 poll_ready

```rust
// 正确：先检查就绪状态
futures::future::poll_fn(|cx| service.poll_ready(cx)).await?;
let response = service.call(request).await?;

// 或使用 ServiceExt
let response = service.ready().await?.call(request).await?;
```

### 2. 合理设置超时

```rust
let service = ServiceBuilder::new()
    // 外层超时：总体请求时间
    .timeout(Duration::from_secs(60))
    // 内层可以有更短的超时用于重试
    .service(inner_service_with_retry);
```

### 3. 避免死锁

```rust
// 不要在 call 中持有锁等待 poll_ready
// 使用 Buffer 来解耦
let service = ServiceBuilder::new()
    .buffer(100)
    .service(my_service);
```

---

**来源**:
- https://docs.rs/tower
- https://github.com/tower-rs/tower

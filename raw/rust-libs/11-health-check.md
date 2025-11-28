# 健康检查实现指南

本文档介绍在 Rust 网络服务中实现健康检查的各种方法和最佳实践。

## 概述

### 健康检查类型

| 类型 | 描述 | 用途 |
|------|------|------|
| 存活检查 (Liveness) | 服务是否在运行 | 重启崩溃的服务 |
| 就绪检查 (Readiness) | 服务是否准备好接收流量 | 负载均衡器路由 |
| 启动检查 (Startup) | 服务是否完成启动 | 避免过早终止 |
| 深度检查 (Deep) | 依赖服务是否正常 | 诊断问题 |

## HTTP 健康检查端点

### 基础实现

```rust
use hyper::{Request, Response, StatusCode, body::Incoming};
use http_body_util::Full;
use bytes::Bytes;
use std::sync::Arc;
use tokio::sync::RwLock;

struct AppState {
    ready: bool,
    dependencies_healthy: bool,
}

async fn health_handler(
    req: Request<Incoming>,
    state: Arc<RwLock<AppState>>,
) -> Response<Full<Bytes>> {
    match req.uri().path() {
        "/health/live" => liveness_check(),
        "/health/ready" => readiness_check(state).await,
        "/health" => deep_health_check(state).await,
        _ => not_found(),
    }
}

fn liveness_check() -> Response<Full<Bytes>> {
    Response::builder()
        .status(StatusCode::OK)
        .body(Full::new(Bytes::from("OK")))
        .unwrap()
}

async fn readiness_check(state: Arc<RwLock<AppState>>) -> Response<Full<Bytes>> {
    let state = state.read().await;
    if state.ready {
        Response::builder()
            .status(StatusCode::OK)
            .body(Full::new(Bytes::from("Ready")))
            .unwrap()
    } else {
        Response::builder()
            .status(StatusCode::SERVICE_UNAVAILABLE)
            .body(Full::new(Bytes::from("Not Ready")))
            .unwrap()
    }
}
```

### 结构化健康响应

```rust
use serde::{Serialize, Deserialize};

#[derive(Serialize)]
struct HealthResponse {
    status: String,
    version: String,
    uptime_secs: u64,
    checks: Vec<HealthCheck>,
}

#[derive(Serialize)]
struct HealthCheck {
    name: String,
    status: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    message: Option<String>,
    #[serde(skip_serializing_if = "Option::is_none")]
    latency_ms: Option<u64>,
}

async fn deep_health_check(state: Arc<RwLock<AppState>>) -> Response<Full<Bytes>> {
    let start = std::time::Instant::now();

    let db_check = check_database().await;
    let cache_check = check_cache().await;
    let queue_check = check_message_queue().await;

    let checks = vec![db_check, cache_check, queue_check];
    let all_healthy = checks.iter().all(|c| c.status == "healthy");

    let response = HealthResponse {
        status: if all_healthy { "healthy" } else { "unhealthy" }.to_string(),
        version: env!("CARGO_PKG_VERSION").to_string(),
        uptime_secs: get_uptime_secs(),
        checks,
    };

    let status = if all_healthy {
        StatusCode::OK
    } else {
        StatusCode::SERVICE_UNAVAILABLE
    };

    let body = serde_json::to_string(&response).unwrap();

    Response::builder()
        .status(status)
        .header("Content-Type", "application/json")
        .body(Full::new(Bytes::from(body)))
        .unwrap()
}
```

## 依赖健康检查

### 数据库检查

```rust
use deadpool_postgres::Pool;
use std::time::{Duration, Instant};

async fn check_database(pool: &Pool) -> HealthCheck {
    let start = Instant::now();

    match pool.get().await {
        Ok(client) => {
            match client.execute("SELECT 1", &[]).await {
                Ok(_) => HealthCheck {
                    name: "database".to_string(),
                    status: "healthy".to_string(),
                    message: None,
                    latency_ms: Some(start.elapsed().as_millis() as u64),
                },
                Err(e) => HealthCheck {
                    name: "database".to_string(),
                    status: "unhealthy".to_string(),
                    message: Some(format!("Query failed: {}", e)),
                    latency_ms: Some(start.elapsed().as_millis() as u64),
                },
            }
        }
        Err(e) => HealthCheck {
            name: "database".to_string(),
            status: "unhealthy".to_string(),
            message: Some(format!("Connection failed: {}", e)),
            latency_ms: Some(start.elapsed().as_millis() as u64),
        },
    }
}
```

### Redis 检查

```rust
use deadpool_redis::Pool;

async fn check_redis(pool: &Pool) -> HealthCheck {
    let start = Instant::now();

    match pool.get().await {
        Ok(mut conn) => {
            match redis::cmd("PING").query_async::<_, String>(&mut conn).await {
                Ok(response) if response == "PONG" => HealthCheck {
                    name: "redis".to_string(),
                    status: "healthy".to_string(),
                    message: None,
                    latency_ms: Some(start.elapsed().as_millis() as u64),
                },
                Ok(response) => HealthCheck {
                    name: "redis".to_string(),
                    status: "unhealthy".to_string(),
                    message: Some(format!("Unexpected response: {}", response)),
                    latency_ms: Some(start.elapsed().as_millis() as u64),
                },
                Err(e) => HealthCheck {
                    name: "redis".to_string(),
                    status: "unhealthy".to_string(),
                    message: Some(format!("PING failed: {}", e)),
                    latency_ms: Some(start.elapsed().as_millis() as u64),
                },
            }
        }
        Err(e) => HealthCheck {
            name: "redis".to_string(),
            status: "unhealthy".to_string(),
            message: Some(format!("Connection failed: {}", e)),
            latency_ms: Some(start.elapsed().as_millis() as u64),
        },
    }
}
```

### 外部服务检查

```rust
use reqwest::Client;

async fn check_external_service(
    client: &Client,
    url: &str,
    name: &str,
) -> HealthCheck {
    let start = Instant::now();

    match client
        .get(url)
        .timeout(Duration::from_secs(5))
        .send()
        .await
    {
        Ok(response) if response.status().is_success() => HealthCheck {
            name: name.to_string(),
            status: "healthy".to_string(),
            message: None,
            latency_ms: Some(start.elapsed().as_millis() as u64),
        },
        Ok(response) => HealthCheck {
            name: name.to_string(),
            status: "unhealthy".to_string(),
            message: Some(format!("Status: {}", response.status())),
            latency_ms: Some(start.elapsed().as_millis() as u64),
        },
        Err(e) => HealthCheck {
            name: name.to_string(),
            status: "unhealthy".to_string(),
            message: Some(format!("Request failed: {}", e)),
            latency_ms: Some(start.elapsed().as_millis() as u64),
        },
    }
}
```

## 后端健康检查（负载均衡器）

### 被动健康检查

```rust
use std::sync::atomic::{AtomicU32, AtomicU64, Ordering};
use std::time::{Duration, Instant};

struct BackendHealth {
    consecutive_failures: AtomicU32,
    last_failure: AtomicU64,  // Unix timestamp
    total_requests: AtomicU64,
    failed_requests: AtomicU64,
}

impl BackendHealth {
    fn new() -> Self {
        Self {
            consecutive_failures: AtomicU32::new(0),
            last_failure: AtomicU64::new(0),
            total_requests: AtomicU64::new(0),
            failed_requests: AtomicU64::new(0),
        }
    }

    fn record_success(&self) {
        self.consecutive_failures.store(0, Ordering::SeqCst);
        self.total_requests.fetch_add(1, Ordering::SeqCst);
    }

    fn record_failure(&self) {
        self.consecutive_failures.fetch_add(1, Ordering::SeqCst);
        self.last_failure.store(
            std::time::SystemTime::now()
                .duration_since(std::time::UNIX_EPOCH)
                .unwrap()
                .as_secs(),
            Ordering::SeqCst,
        );
        self.total_requests.fetch_add(1, Ordering::SeqCst);
        self.failed_requests.fetch_add(1, Ordering::SeqCst);
    }

    fn is_healthy(&self, threshold: u32) -> bool {
        self.consecutive_failures.load(Ordering::SeqCst) < threshold
    }

    fn failure_rate(&self) -> f64 {
        let total = self.total_requests.load(Ordering::SeqCst);
        let failed = self.failed_requests.load(Ordering::SeqCst);
        if total == 0 { 0.0 } else { failed as f64 / total as f64 }
    }
}
```

### 主动健康检查

```rust
use tokio::time::{interval, Duration};
use std::sync::Arc;
use tokio::sync::RwLock;

struct Backend {
    address: String,
    health: BackendHealth,
    healthy: Arc<RwLock<bool>>,
}

async fn active_health_checker(
    backends: Vec<Arc<Backend>>,
    check_interval: Duration,
    timeout: Duration,
    unhealthy_threshold: u32,
    healthy_threshold: u32,
) {
    let client = reqwest::Client::builder()
        .timeout(timeout)
        .build()
        .unwrap();

    let mut interval = interval(check_interval);

    loop {
        interval.tick().await;

        for backend in &backends {
            let url = format!("http://{}/health", backend.address);

            match client.get(&url).send().await {
                Ok(response) if response.status().is_success() => {
                    backend.health.record_success();

                    // 如果连续成功次数达到阈值，标记为健康
                    let consecutive_success = backend.health.total_requests.load(Ordering::SeqCst)
                        - backend.health.failed_requests.load(Ordering::SeqCst);

                    if consecutive_success >= healthy_threshold as u64 {
                        let mut healthy = backend.healthy.write().await;
                        if !*healthy {
                            *healthy = true;
                            tracing::info!(
                                backend = %backend.address,
                                "Backend marked as healthy"
                            );
                        }
                    }
                }
                _ => {
                    backend.health.record_failure();

                    if backend.health.consecutive_failures.load(Ordering::SeqCst)
                        >= unhealthy_threshold
                    {
                        let mut healthy = backend.healthy.write().await;
                        if *healthy {
                            *healthy = false;
                            tracing::warn!(
                                backend = %backend.address,
                                "Backend marked as unhealthy"
                            );
                        }
                    }
                }
            }
        }
    }
}
```

### TCP 健康检查

```rust
use tokio::net::TcpStream;
use tokio::time::timeout;

async fn tcp_health_check(
    address: &str,
    check_timeout: Duration,
) -> Result<Duration, String> {
    let start = Instant::now();

    match timeout(check_timeout, TcpStream::connect(address)).await {
        Ok(Ok(_stream)) => Ok(start.elapsed()),
        Ok(Err(e)) => Err(format!("Connection failed: {}", e)),
        Err(_) => Err("Connection timeout".to_string()),
    }
}
```

## 熔断器模式

```rust
use std::sync::atomic::{AtomicU32, AtomicU64, Ordering};
use std::time::{Duration, Instant};

#[derive(Clone, Copy, PartialEq)]
enum CircuitState {
    Closed,
    Open,
    HalfOpen,
}

struct CircuitBreaker {
    state: RwLock<CircuitState>,
    failure_count: AtomicU32,
    success_count: AtomicU32,
    last_failure_time: AtomicU64,
    failure_threshold: u32,
    success_threshold: u32,
    timeout: Duration,
}

impl CircuitBreaker {
    fn new(failure_threshold: u32, success_threshold: u32, timeout: Duration) -> Self {
        Self {
            state: RwLock::new(CircuitState::Closed),
            failure_count: AtomicU32::new(0),
            success_count: AtomicU32::new(0),
            last_failure_time: AtomicU64::new(0),
            failure_threshold,
            success_threshold,
            timeout,
        }
    }

    async fn can_execute(&self) -> bool {
        let state = *self.state.read().await;

        match state {
            CircuitState::Closed => true,
            CircuitState::Open => {
                let last_failure = self.last_failure_time.load(Ordering::SeqCst);
                let now = std::time::SystemTime::now()
                    .duration_since(std::time::UNIX_EPOCH)
                    .unwrap()
                    .as_secs();

                if now - last_failure >= self.timeout.as_secs() {
                    // 转换为半开状态
                    let mut state = self.state.write().await;
                    *state = CircuitState::HalfOpen;
                    self.success_count.store(0, Ordering::SeqCst);
                    true
                } else {
                    false
                }
            }
            CircuitState::HalfOpen => true,
        }
    }

    async fn record_success(&self) {
        let state = *self.state.read().await;

        match state {
            CircuitState::Closed => {
                self.failure_count.store(0, Ordering::SeqCst);
            }
            CircuitState::HalfOpen => {
                let count = self.success_count.fetch_add(1, Ordering::SeqCst) + 1;
                if count >= self.success_threshold {
                    let mut state = self.state.write().await;
                    *state = CircuitState::Closed;
                    self.failure_count.store(0, Ordering::SeqCst);
                    tracing::info!("Circuit breaker closed");
                }
            }
            CircuitState::Open => {}
        }
    }

    async fn record_failure(&self) {
        let mut state = self.state.write().await;

        match *state {
            CircuitState::Closed => {
                let count = self.failure_count.fetch_add(1, Ordering::SeqCst) + 1;
                if count >= self.failure_threshold {
                    *state = CircuitState::Open;
                    self.last_failure_time.store(
                        std::time::SystemTime::now()
                            .duration_since(std::time::UNIX_EPOCH)
                            .unwrap()
                            .as_secs(),
                        Ordering::SeqCst,
                    );
                    tracing::warn!("Circuit breaker opened");
                }
            }
            CircuitState::HalfOpen => {
                *state = CircuitState::Open;
                self.last_failure_time.store(
                    std::time::SystemTime::now()
                        .duration_since(std::time::UNIX_EPOCH)
                        .unwrap()
                        .as_secs(),
                    Ordering::SeqCst,
                );
                tracing::warn!("Circuit breaker re-opened from half-open");
            }
            CircuitState::Open => {}
        }
    }
}
```

## Kubernetes 健康检查

### 配置示例

```yaml
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: app
    image: my-app
    ports:
    - containerPort: 8080
    livenessProbe:
      httpGet:
        path: /health/live
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 10
      timeoutSeconds: 3
      failureThreshold: 3
    readinessProbe:
      httpGet:
        path: /health/ready
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 5
      timeoutSeconds: 3
      failureThreshold: 3
    startupProbe:
      httpGet:
        path: /health/live
        port: 8080
      initialDelaySeconds: 0
      periodSeconds: 5
      timeoutSeconds: 3
      failureThreshold: 30  # 允许最多 150 秒启动时间
```

### Rust 实现

```rust
use std::sync::atomic::{AtomicBool, Ordering};
use std::sync::Arc;

struct KubernetesHealth {
    started: AtomicBool,
    ready: AtomicBool,
}

impl KubernetesHealth {
    fn new() -> Arc<Self> {
        Arc::new(Self {
            started: AtomicBool::new(false),
            ready: AtomicBool::new(false),
        })
    }

    fn mark_started(&self) {
        self.started.store(true, Ordering::SeqCst);
    }

    fn mark_ready(&self) {
        self.ready.store(true, Ordering::SeqCst);
    }

    fn mark_not_ready(&self) {
        self.ready.store(false, Ordering::SeqCst);
    }

    fn is_live(&self) -> bool {
        // 存活检查：只要进程在运行就返回 true
        true
    }

    fn is_ready(&self) -> bool {
        self.ready.load(Ordering::SeqCst)
    }

    fn is_started(&self) -> bool {
        self.started.load(Ordering::SeqCst)
    }
}

async fn kubernetes_health_handler(
    req: Request<Incoming>,
    health: Arc<KubernetesHealth>,
) -> Response<Full<Bytes>> {
    match req.uri().path() {
        "/health/live" | "/healthz" => {
            if health.is_live() {
                Response::builder()
                    .status(StatusCode::OK)
                    .body(Full::new(Bytes::from("OK")))
                    .unwrap()
            } else {
                Response::builder()
                    .status(StatusCode::SERVICE_UNAVAILABLE)
                    .body(Full::new(Bytes::from("Not Live")))
                    .unwrap()
            }
        }
        "/health/ready" | "/readyz" => {
            if health.is_ready() {
                Response::builder()
                    .status(StatusCode::OK)
                    .body(Full::new(Bytes::from("Ready")))
                    .unwrap()
            } else {
                Response::builder()
                    .status(StatusCode::SERVICE_UNAVAILABLE)
                    .body(Full::new(Bytes::from("Not Ready")))
                    .unwrap()
            }
        }
        "/health/startup" | "/startupz" => {
            if health.is_started() {
                Response::builder()
                    .status(StatusCode::OK)
                    .body(Full::new(Bytes::from("Started")))
                    .unwrap()
            } else {
                Response::builder()
                    .status(StatusCode::SERVICE_UNAVAILABLE)
                    .body(Full::new(Bytes::from("Starting")))
                    .unwrap()
            }
        }
        _ => not_found(),
    }
}
```

## 最佳实践

### 1. 分离健康检查端口

```rust
// 主服务端口
let main_listener = TcpListener::bind("0.0.0.0:8080").await?;

// 健康检查端口（内部网络）
let health_listener = TcpListener::bind("0.0.0.0:9090").await?;

tokio::select! {
    _ = serve_main(main_listener) => {},
    _ = serve_health(health_listener) => {},
}
```

### 2. 超时控制

```rust
async fn health_check_with_timeout(
    check: impl Future<Output = HealthCheck>,
    timeout_duration: Duration,
) -> HealthCheck {
    match tokio::time::timeout(timeout_duration, check).await {
        Ok(result) => result,
        Err(_) => HealthCheck {
            name: "timeout".to_string(),
            status: "unhealthy".to_string(),
            message: Some("Health check timed out".to_string()),
            latency_ms: Some(timeout_duration.as_millis() as u64),
        },
    }
}
```

### 3. 并发检查

```rust
async fn parallel_health_checks(
    checks: Vec<impl Future<Output = HealthCheck>>,
) -> Vec<HealthCheck> {
    futures::future::join_all(checks).await
}
```

---

**来源**:
- https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
- https://docs.rs/hyper
- https://microservices.io/patterns/observability/health-check-api.html

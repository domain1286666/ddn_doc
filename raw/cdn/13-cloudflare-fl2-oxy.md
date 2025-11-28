# Cloudflare FL2 与 Oxy 框架

本文档详细介绍 Cloudflare 于 2025 年推出的新一代代理架构 FL2，以及其底层框架 Oxy。

## 背景

### 从 FL1 到 FL2

Cloudflare 的请求处理架构经历了重大演进：

```
FL1 (2010-2025)                    FL2 (2025+)
┌─────────────────────┐            ┌─────────────────────┐
│       NGINX         │            │        Oxy          │
│    + OpenResty      │     →      │    (纯 Rust)        │
│    + LuaJIT         │            │                     │
│    + C 模块         │            │                     │
└─────────────────────┘            └─────────────────────┘
```

**为什么要重写？**

1. **性能瓶颈**: NGINX + Lua 组合存在数据转换开销
2. **安全隐患**: C/Lua 代码存在内存安全问题
3. **维护成本**: 多语言混合导致复杂性增加
4. **扩展性限制**: 难以适应新的协议和功能需求

## Oxy 框架概述

### 什么是 Oxy？

Oxy 是 Cloudflare 开发的下一代 Rust 代理框架，具有以下特点：

- **纯 Rust 实现**: 消除内存安全问题
- **高度可定制**: 每个组件都可以自定义
- **内置基础设施集成**: 与 Cloudflare 内部系统紧密集成
- **模块化架构**: 支持灵活的功能组合

### 核心组件

```
┌─────────────────────────────────────────────────────────────┐
│                        Oxy Framework                         │
├─────────────────────────────────────────────────────────────┤
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐│
│  │  协议解析  │  │  流量分析  │  │   路由    │  │  隧道逻辑 ││
│  │ Decapsul. │  │  Analysis  │  │  Routing  │  │ Tunneling ││
│  └───────────┘  └───────────┘  └───────────┘  └───────────┘│
├─────────────────────────────────────────────────────────────┤
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐│
│  │  DNS 解析  │  │   监控    │  │ 配置管理  │  │ 优雅重启  ││
│  │Resolution │  │Monitoring │  │  Config   │  │ Graceful  ││
│  └───────────┘  └───────────┘  └───────────┘  └───────────┘│
└─────────────────────────────────────────────────────────────┘
```

### Oxy 的应用场景

Oxy 已经是多个 Cloudflare 产品的基础：

| 产品 | 描述 |
|------|------|
| Zero Trust Gateway | 企业安全网关 |
| iCloud Private Relay | Apple 隐私中继第二跳 |
| 内部出口路由服务 | 内部流量管理 |
| FL2 | 主要 HTTP 代理层 |

## FL2 架构详解

### 请求处理流程

```
                        用户请求
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                      FL2 (Oxy-based)                         │
│  ┌─────────────────────────────────────────────────────────┐│
│  │                    L3-L7 处理                            ││
│  │  - IP 层处理                                             ││
│  │  - TCP/UDP 处理                                          ││
│  │  - TLS 终止                                              ││
│  │  - HTTP/1, HTTP/2, HTTP/3                               ││
│  │  - gRPC, WebSocket                                       ││
│  └─────────────────────────────────────────────────────────┘│
│  ┌─────────────────────────────────────────────────────────┐│
│  │                    模块框架                              ││
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐       ││
│  │  │ WAF     │ │ Cache   │ │ Workers │ │ Images  │ ...   ││
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘       ││
│  └─────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
                      Pingora (上游连接)
                            │
                            ▼
                        源站/缓存
```

### 多层流量处理

FL2 的一个关键特性是能够在不同层级处理和重新处理流量：

```rust
/// FL2 流量处理层级
pub enum TrafficLayer {
    /// L3: IP 层
    Network,
    /// L4: TCP/UDP
    Transport,
    /// L5: TLS
    Session,
    /// L7: HTTP/应用层
    Application,
}

/// 流量可以在层级间转换
pub struct FlowProcessor {
    layers: Vec<Box<dyn LayerHandler>>,
}

impl FlowProcessor {
    /// 解封装并在更高层重新处理
    pub async fn decapsulate_and_reprocess(
        &self,
        flow: Flow,
        target_layer: TrafficLayer,
    ) -> Result<Flow> {
        let mut current = flow;

        for layer in &self.layers {
            if layer.layer() == target_layer {
                break;
            }
            current = layer.decapsulate(current).await?;
        }

        // 在目标层重新处理
        self.process_at_layer(current, target_layer).await
    }
}
```

### 模块化设计

FL2 使用严格的模块框架来组织业务逻辑：

```rust
/// FL2 模块 trait
#[async_trait]
pub trait Fl2Module: Send + Sync {
    /// 模块名称
    fn name(&self) -> &str;

    /// 模块优先级（决定执行顺序）
    fn priority(&self) -> i32;

    /// 请求阶段处理
    async fn on_request(
        &self,
        ctx: &mut RequestContext,
    ) -> Result<ModuleAction>;

    /// 响应阶段处理
    async fn on_response(
        &self,
        ctx: &mut ResponseContext,
    ) -> Result<ModuleAction>;
}

/// 模块动作
pub enum ModuleAction {
    /// 继续到下一个模块
    Continue,
    /// 跳过剩余模块，直接响应
    Respond(Response),
    /// 重写请求
    Rewrite(Request),
    /// 错误
    Error(Error),
}

/// 模块注册表
pub struct ModuleRegistry {
    modules: Vec<Arc<dyn Fl2Module>>,
}

impl ModuleRegistry {
    pub fn register(&mut self, module: Arc<dyn Fl2Module>) {
        self.modules.push(module);
        // 按优先级排序
        self.modules.sort_by_key(|m| m.priority());
    }

    pub async fn process_request(&self, ctx: &mut RequestContext) -> Result<Response> {
        for module in &self.modules {
            match module.on_request(ctx).await? {
                ModuleAction::Continue => continue,
                ModuleAction::Respond(resp) => return Ok(resp),
                ModuleAction::Rewrite(req) => ctx.request = req,
                ModuleAction::Error(e) => return Err(e),
            }
        }

        // 所有模块处理完毕，继续到上游
        self.fetch_upstream(ctx).await
    }
}
```

## 内置功能

### 1. 优雅重启

Oxy 提供内置的优雅重启机制，这对代理服务至关重要：

```rust
/// 优雅重启管理器
pub struct GracefulRestart {
    /// 当前活跃连接
    active_connections: AtomicUsize,
    /// 是否正在关闭
    shutting_down: AtomicBool,
    /// 关闭信号
    shutdown_tx: broadcast::Sender<()>,
}

impl GracefulRestart {
    /// 启动优雅关闭
    pub async fn initiate_shutdown(&self, drain_timeout: Duration) {
        // 标记为关闭中
        self.shutting_down.store(true, Ordering::SeqCst);

        // 停止接受新连接
        self.stop_accepting_connections().await;

        // 通知所有连接开始排空
        let _ = self.shutdown_tx.send(());

        // 等待现有连接完成或超时
        let start = Instant::now();
        while self.active_connections.load(Ordering::SeqCst) > 0 {
            if start.elapsed() > drain_timeout {
                tracing::warn!(
                    remaining = self.active_connections.load(Ordering::SeqCst),
                    "Drain timeout reached, forcing shutdown"
                );
                break;
            }
            tokio::time::sleep(Duration::from_millis(100)).await;
        }

        tracing::info!("Graceful shutdown complete");
    }

    /// 连接包装器
    pub fn wrap_connection<C: Connection>(&self, conn: C) -> GracefulConnection<C> {
        self.active_connections.fetch_add(1, Ordering::SeqCst);

        GracefulConnection {
            inner: conn,
            manager: self.clone(),
            shutdown_rx: self.shutdown_tx.subscribe(),
        }
    }
}
```

### 2. 动态配置

```rust
/// 动态配置管理
pub struct DynamicConfig {
    /// 当前配置
    current: ArcSwap<Config>,
    /// 配置更新通知
    update_tx: broadcast::Sender<Arc<Config>>,
}

impl DynamicConfig {
    /// 热更新配置
    pub async fn update(&self, new_config: Config) -> Result<()> {
        // 验证新配置
        new_config.validate()?;

        let new_arc = Arc::new(new_config);

        // 原子交换
        self.current.store(new_arc.clone());

        // 通知所有订阅者
        let _ = self.update_tx.send(new_arc);

        tracing::info!("Configuration updated successfully");
        Ok(())
    }

    /// 获取当前配置
    pub fn get(&self) -> Arc<Config> {
        self.current.load_full()
    }

    /// 订阅配置更新
    pub fn subscribe(&self) -> broadcast::Receiver<Arc<Config>> {
        self.update_tx.subscribe()
    }
}
```

### 3. 监控与指标

```rust
/// 内置监控
pub struct OxyMetrics {
    // 请求指标
    requests_total: Counter,
    request_duration: Histogram,

    // 连接指标
    active_connections: Gauge,
    connection_duration: Histogram,

    // 上游指标
    upstream_requests: CounterVec,
    upstream_latency: HistogramVec,

    // 模块指标
    module_duration: HistogramVec,
}

impl OxyMetrics {
    /// 记录请求
    pub fn record_request(&self, duration: Duration, status: u16) {
        self.requests_total.inc();
        self.request_duration.observe(duration.as_secs_f64());
    }

    /// 记录模块执行时间
    pub fn record_module(&self, module_name: &str, duration: Duration) {
        self.module_duration
            .with_label_values(&[module_name])
            .observe(duration.as_secs_f64());
    }
}
```

## 性能提升

### 与 FL1 对比

| 指标 | FL1 | FL2 | 改进 |
|------|-----|-----|------|
| CPU 使用率 | 基准 | 50% | -50% |
| 内存使用 | 基准 | <50% | >50% 减少 |
| 响应延迟 | 基准 | -10ms | 10ms 降低 |
| 整体性能 | 基准 | +25% | 25% 提升 |

### 性能优化技术

```rust
/// 1. 零拷贝缓冲区
pub struct ZeroCopyBuffer {
    inner: Bytes,
}

impl ZeroCopyBuffer {
    /// 分割缓冲区，不复制数据
    pub fn split_at(&self, pos: usize) -> (Bytes, Bytes) {
        let left = self.inner.slice(..pos);
        let right = self.inner.slice(pos..);
        (left, right)
    }
}

/// 2. 连接复用
pub struct ConnectionPool {
    pools: DashMap<UpstreamKey, Pool<HttpConnection>>,
}

impl ConnectionPool {
    pub async fn get_connection(&self, key: &UpstreamKey) -> Result<PooledConnection> {
        let pool = self.pools
            .entry(key.clone())
            .or_insert_with(|| Pool::new(self.config.clone()));

        pool.get().await
    }
}

/// 3. 请求流水线
pub struct RequestPipeline {
    stages: Vec<Box<dyn PipelineStage>>,
}

impl RequestPipeline {
    /// 并行执行独立阶段
    pub async fn execute(&self, ctx: Context) -> Result<Response> {
        // 分析阶段依赖关系
        let (parallel, sequential) = self.analyze_dependencies();

        // 并行执行独立阶段
        let parallel_results = futures::future::join_all(
            parallel.iter().map(|stage| stage.execute(&ctx))
        ).await;

        // 顺序执行依赖阶段
        let mut result = ctx;
        for stage in sequential {
            result = stage.execute(result).await?;
        }

        Ok(result.into_response())
    }
}
```

## 安全增强

### Rust 带来的安全保证

```rust
/// 内存安全：编译时防止常见漏洞
///
/// 1. 无 use-after-free
/// 2. 无 buffer overflow
/// 3. 无 data race
/// 4. 无 null pointer dereference

/// 类型安全的请求处理
pub struct SafeRequest {
    /// 验证过的 headers（类型系统保证）
    headers: ValidatedHeaders,
    /// 安全的 body 访问
    body: BoundedBody,
}

impl SafeRequest {
    /// 编译时强制的大小限制
    pub fn body(&self) -> &BoundedBody {
        &self.body
    }
}

/// 有界缓冲区，防止 DoS
pub struct BoundedBody {
    data: Bytes,
    max_size: usize,
}

impl BoundedBody {
    pub fn new(data: Bytes, max_size: usize) -> Result<Self, BodyTooLarge> {
        if data.len() > max_size {
            return Err(BodyTooLarge);
        }
        Ok(Self { data, max_size })
    }
}
```

### 错误处理最佳实践

2025 年 11 月的事故教训——未捕获的异常导致服务中断：

```rust
/// 正确的错误处理模式
pub async fn handle_request(req: Request) -> Response {
    // 使用 Result 类型确保所有错误都被处理
    match process_request(req).await {
        Ok(response) => response,
        Err(e) => {
            // 记录错误
            tracing::error!(error = %e, "Request processing failed");

            // 返回安全的错误响应
            Response::builder()
                .status(500)
                .body("Internal Server Error")
                .unwrap()
        }
    }
}

/// 永远不要让 panic 传播到请求处理边界
pub async fn safe_handler(req: Request) -> Response {
    // 使用 catch_unwind 捕获 panic
    match std::panic::catch_unwind(AssertUnwindSafe(|| {
        tokio::runtime::Handle::current().block_on(handle_request(req))
    })) {
        Ok(response) => response,
        Err(panic) => {
            tracing::error!(?panic, "Handler panicked");
            Response::builder()
                .status(500)
                .body("Internal Server Error")
                .unwrap()
        }
    }
}
```

## 迁移策略

### 渐进式迁移

Cloudflare 采用的迁移策略：

```
阶段 1: 兼容层
┌─────────────┐
│    FL1      │
│  ┌───────┐  │
│  │ Rust  │  │  ← Rust 模块在 FL1 内运行
│  │模块桥 │  │
│  └───────┘  │
└─────────────┘

阶段 2: 流量分割
           请求
             │
      ┌──────┴──────┐
      ▼             ▼
┌─────────┐   ┌─────────┐
│   FL1   │   │   FL2   │
│  (90%)  │   │  (10%)  │
└─────────┘   └─────────┘

阶段 3: 完全迁移 (2026)
┌─────────────┐
│    FL2      │
│   (100%)    │
└─────────────┘
```

### Flamingo 测试系统

```rust
/// 端到端测试框架
pub struct FlamingoTest {
    fl1_endpoint: Url,
    fl2_endpoint: Url,
    test_cases: Vec<TestCase>,
}

impl FlamingoTest {
    /// 并行测试两个系统
    pub async fn run_comparison(&self) -> ComparisonReport {
        let mut results = Vec::new();

        for case in &self.test_cases {
            let (fl1_result, fl2_result) = tokio::join!(
                self.send_request(&self.fl1_endpoint, case),
                self.send_request(&self.fl2_endpoint, case),
            );

            results.push(ComparisonResult {
                test_case: case.clone(),
                fl1: fl1_result,
                fl2: fl2_result,
                matches: Self::compare(&fl1_result, &fl2_result),
            });
        }

        ComparisonReport { results }
    }
}
```

## 与 Pingora 的关系

```
┌─────────────────────────────────────────────────────────────┐
│                    Cloudflare 代理栈                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   ┌─────────────────────────────────────────────────────┐   │
│   │                   FL2 (Oxy)                          │   │
│   │  - 入站流量处理                                       │   │
│   │  - 产品模块（WAF, Cache, Workers 等）                │   │
│   │  - L3-L7 全栈处理                                    │   │
│   └──────────────────────┬──────────────────────────────┘   │
│                          │                                   │
│                          ▼                                   │
│   ┌─────────────────────────────────────────────────────┐   │
│   │                  Pingora                             │   │
│   │  - 上游连接管理                                       │   │
│   │  - 连接池                                            │   │
│   │  - 负载均衡                                          │   │
│   │  - 健康检查                                          │   │
│   └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

- **Oxy/FL2**: 处理入站请求，运行业务逻辑
- **Pingora**: 处理出站连接，管理上游通信

两者都是 Rust 实现，但职责不同。

## 参考资源

### 官方博客
- [Cloudflare just got faster and more secure, powered by Rust](https://blog.cloudflare.com/20-percent-internet-upgrade/)
- [Introducing Oxy](https://blog.cloudflare.com/introducing-oxy/)

### 技术分析
- [InfoQ: Rust Rewrite Enables Cloudflare to Boost CDN Performance](https://www.infoq.com/news/2025/10/cloudflare-rust-proxy/)
- [Hackaday: How One Uncaught Rust Exception Took Out Cloudflare](https://hackaday.com/2025/11/20/how-one-uncaught-rust-exception-took-out-cloudflare/)

### 相关项目
- [Pingora GitHub](https://github.com/cloudflare/pingora)

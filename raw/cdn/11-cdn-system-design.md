# CDN 系统设计模式

本文档探讨 CDN 系统的核心设计模式、架构决策和实现策略。

## 系统架构

### 分层架构

```
                        用户请求
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                      DNS 层 (智能解析)                           │
│  - Anycast DNS                                                   │
│  - GeoDNS / Latency-based Routing                               │
│  - 健康检查驱动的路由                                            │
└─────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                      边缘层 (Edge Layer)                         │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐    │
│  │   PoP 1   │  │   PoP 2   │  │   PoP 3   │  │   PoP N   │    │
│  │  (北京)   │  │  (上海)   │  │  (深圳)   │  │   (...)   │    │
│  └───────────┘  └───────────┘  └───────────┘  └───────────┘    │
│  - L7 负载均衡                                                   │
│  - TLS 终止                                                      │
│  - 边缘缓存 (热点内容)                                          │
│  - WAF / DDoS 防护                                              │
│  - 边缘计算                                                      │
└─────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                      中间层 (Mid-Tier / Shield)                  │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐ │
│  │   Shield 1      │  │   Shield 2      │  │   Shield 3      │ │
│  │  (区域中心)     │  │  (区域中心)     │  │  (区域中心)     │ │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘ │
│  - 二级缓存 (更大容量)                                          │
│  - 源站保护 (减少回源)                                          │
│  - 请求合并 (Request Coalescing)                                │
└─────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                      源站层 (Origin Layer)                       │
│  ┌─────────────────┐  ┌─────────────────┐                       │
│  │   Origin 1      │  │   Origin 2      │                       │
│  │  (主源站)       │  │  (备用源站)     │                       │
│  └─────────────────┘  └─────────────────┘                       │
└─────────────────────────────────────────────────────────────────┘
```

### 单个 PoP 内部架构

```
                    入站流量
                        │
                        ▼
┌────────────────────────────────────────────────────┐
│                  L4 负载均衡                        │
│            (DSR / IPVS / Maglev)                   │
└───────────────────────┬────────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        │               │               │
        ▼               ▼               ▼
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│  L7 Proxy 1 │  │  L7 Proxy 2 │  │  L7 Proxy N │
│  (Pingora)  │  │  (Pingora)  │  │  (Pingora)  │
└──────┬──────┘  └──────┬──────┘  └──────┬──────┘
       │                │                │
       └────────────────┼────────────────┘
                        │
                        ▼
┌────────────────────────────────────────────────────┐
│                   缓存层                            │
│  ┌──────────────┐  ┌──────────────────────────┐   │
│  │  内存缓存    │  │      磁盘缓存            │   │
│  │  (热点数据)  │  │   (大容量存储)           │   │
│  │  TinyUFO     │  │   SSD/NVMe              │   │
│  └──────────────┘  └──────────────────────────┘   │
└────────────────────────────────────────────────────┘
```

## 请求路由策略

### DNS 路由

```rust
/// GeoDNS 路由决策
pub struct GeoDnsRouter {
    pop_locations: HashMap<String, PopLocation>,
    latency_db: LatencyDatabase,
}

impl GeoDnsRouter {
    /// 选择最优 PoP
    pub fn select_pop(&self, client_ip: IpAddr) -> &PopLocation {
        let client_geo = self.geoip_lookup(client_ip);

        // 策略 1: 地理距离最近
        let by_distance = self.nearest_by_distance(&client_geo);

        // 策略 2: 网络延迟最低
        let by_latency = self.lowest_latency(client_ip);

        // 策略 3: 综合考虑（距离 + 延迟 + 容量）
        self.select_optimal(client_ip, &client_geo)
    }

    fn select_optimal(&self, client_ip: IpAddr, geo: &GeoLocation) -> &PopLocation {
        let mut candidates: Vec<_> = self.pop_locations.values()
            .filter(|pop| pop.is_healthy && pop.has_capacity())
            .map(|pop| {
                let distance_score = self.distance_score(geo, &pop.location);
                let latency_score = self.latency_score(client_ip, pop);
                let capacity_score = pop.available_capacity_ratio();

                let total_score = distance_score * 0.3
                    + latency_score * 0.5
                    + capacity_score * 0.2;

                (pop, total_score)
            })
            .collect();

        candidates.sort_by(|a, b| b.1.partial_cmp(&a.1).unwrap());
        candidates.first().map(|(pop, _)| *pop).unwrap()
    }
}
```

### Anycast 路由

```rust
/// Anycast 路由配置
pub struct AnycastConfig {
    /// 所有 PoP 共享同一 IP
    pub anycast_ip: IpAddr,
    /// BGP 社区标签
    pub bgp_communities: Vec<String>,
    /// 本地优先级
    pub local_pref: u32,
}

impl AnycastConfig {
    /// BGP 公告策略
    pub fn bgp_announcement(&self, pop: &PopLocation) -> BgpAnnouncement {
        BgpAnnouncement {
            prefix: self.anycast_ip,
            as_path: pop.as_path.clone(),
            local_pref: if pop.is_healthy {
                self.local_pref
            } else {
                0  // 不健康时降低优先级
            },
            communities: self.bgp_communities.clone(),
        }
    }
}
```

## 缓存层设计

### 分层缓存架构

```rust
use std::sync::Arc;

/// 分层缓存管理器
pub struct TieredCache {
    /// L1: 内存缓存（最热数据）
    l1: Arc<MemoryCache>,
    /// L2: SSD 缓存（大容量）
    l2: Arc<DiskCache>,
    /// L3: 远程缓存（区域共享）
    l3: Option<Arc<RemoteCache>>,
}

impl TieredCache {
    pub async fn get(&self, key: &CacheKey) -> Option<CachedResponse> {
        // L1 查找
        if let Some(response) = self.l1.get(key).await {
            return Some(response);
        }

        // L2 查找
        if let Some(response) = self.l2.get(key).await {
            // 提升到 L1
            self.l1.put(key.clone(), response.clone()).await;
            return Some(response);
        }

        // L3 查找（如果配置）
        if let Some(ref l3) = self.l3 {
            if let Some(response) = l3.get(key).await {
                // 提升到 L2 和 L1
                self.l2.put(key.clone(), response.clone()).await;
                self.l1.put(key.clone(), response.clone()).await;
                return Some(response);
            }
        }

        None
    }

    pub async fn put(&self, key: CacheKey, response: CachedResponse, meta: CacheMeta) {
        // 根据内容特征决定存储层级
        if meta.is_hot || response.size < HOT_CONTENT_SIZE_THRESHOLD {
            self.l1.put(key.clone(), response.clone()).await;
        }

        self.l2.put(key, response).await;
    }
}
```

### 缓存淘汰策略

```rust
/// TinyUFO 缓存淘汰（Pingora 使用）
pub struct TinyUfoCache<K, V> {
    /// 窗口 LRU（新条目）
    window: LruCache<K, V>,
    /// 主 LRU（频繁访问）
    main: LruCache<K, V>,
    /// 频率估算器
    frequency: FrequencySketch,
    /// 窗口大小占比
    window_ratio: f64,
}

impl<K: Hash + Eq, V> TinyUfoCache<K, V> {
    pub fn get(&mut self, key: &K) -> Option<&V> {
        // 增加频率计数
        self.frequency.increment(key);

        // 从窗口或主缓存获取
        if let Some(v) = self.window.get(key) {
            return Some(v);
        }
        self.main.get(key)
    }

    pub fn put(&mut self, key: K, value: V) {
        // 新条目先进入窗口
        if let Some(evicted) = self.window.put(key, value) {
            // 窗口满时，比较频率决定是否提升
            if let Some(main_victim) = self.main.peek_lru() {
                let evicted_freq = self.frequency.estimate(&evicted.0);
                let victim_freq = self.frequency.estimate(&main_victim.0);

                if evicted_freq > victim_freq {
                    // 提升到主缓存
                    self.main.put(evicted.0, evicted.1);
                }
                // 否则丢弃
            } else {
                // 主缓存未满，直接放入
                self.main.put(evicted.0, evicted.1);
            }
        }
    }
}
```

### 缓存预热

```rust
/// 缓存预热策略
pub struct CacheWarmer {
    urls: Vec<WarmUrl>,
    concurrency: usize,
}

#[derive(Clone)]
pub struct WarmUrl {
    pub url: String,
    pub priority: u32,
    pub headers: HashMap<String, String>,
}

impl CacheWarmer {
    /// 启动时预热
    pub async fn warm_on_startup(&self, client: &HttpClient) {
        let semaphore = Arc::new(Semaphore::new(self.concurrency));

        let tasks: Vec<_> = self.urls.iter()
            .sorted_by_key(|u| std::cmp::Reverse(u.priority))
            .map(|url| {
                let url = url.clone();
                let client = client.clone();
                let permit = semaphore.clone();

                tokio::spawn(async move {
                    let _permit = permit.acquire().await.unwrap();
                    Self::warm_url(&client, &url).await;
                })
            })
            .collect();

        futures::future::join_all(tasks).await;
    }

    /// 基于日志的智能预热
    pub async fn warm_from_access_log(&self, log_path: &str, client: &HttpClient) {
        // 解析访问日志，统计热点 URL
        let hot_urls = self.analyze_access_log(log_path).await;

        // 按访问频率预热
        for url in hot_urls.into_iter().take(TOP_URLS_TO_WARM) {
            Self::warm_url(client, &url).await;
        }
    }

    async fn warm_url(client: &HttpClient, url: &WarmUrl) {
        let mut request = client.get(&url.url);
        for (k, v) in &url.headers {
            request = request.header(k, v);
        }

        match request.send().await {
            Ok(response) if response.status().is_success() => {
                tracing::debug!(url = %url.url, "Warmed URL");
            }
            Ok(response) => {
                tracing::warn!(
                    url = %url.url,
                    status = %response.status(),
                    "Failed to warm URL"
                );
            }
            Err(e) => {
                tracing::error!(url = %url.url, error = %e, "Error warming URL");
            }
        }
    }
}
```

## 源站保护

### Request Coalescing（请求合并）

```rust
use tokio::sync::broadcast;
use std::collections::HashMap;

/// 请求合并器 - 防止缓存风暴
pub struct RequestCoalescer {
    pending: Arc<RwLock<HashMap<String, broadcast::Sender<CachedResponse>>>>,
}

impl RequestCoalescer {
    pub async fn get_or_fetch<F, Fut>(
        &self,
        key: &str,
        fetch_fn: F,
    ) -> Result<CachedResponse>
    where
        F: FnOnce() -> Fut,
        Fut: Future<Output = Result<CachedResponse>>,
    {
        // 快速路径：检查是否有进行中的请求
        {
            let pending = self.pending.read().await;
            if let Some(sender) = pending.get(key) {
                // 订阅现有请求
                let mut receiver = sender.subscribe();
                drop(pending);

                return receiver.recv().await
                    .map_err(|_| Error::new("Coalesced request failed"));
            }
        }

        // 慢路径：成为首个请求者
        let (tx, _) = broadcast::channel(1);
        {
            let mut pending = self.pending.write().await;
            // 双重检查
            if let Some(sender) = pending.get(key) {
                let mut receiver = sender.subscribe();
                drop(pending);
                return receiver.recv().await
                    .map_err(|_| Error::new("Coalesced request failed"));
            }
            pending.insert(key.to_string(), tx.clone());
        }

        // 执行实际请求
        let result = fetch_fn().await;

        // 通知所有等待者
        if let Ok(ref response) = result {
            let _ = tx.send(response.clone());
        }

        // 清理
        self.pending.write().await.remove(key);

        result
    }
}
```

### 源站故障转移

```rust
/// 源站故障转移管理器
pub struct OriginFailover {
    primary: Origin,
    secondaries: Vec<Origin>,
    health_checker: Arc<HealthChecker>,
}

impl OriginFailover {
    pub async fn fetch(&self, request: &Request) -> Result<Response> {
        // 尝试主源站
        if self.health_checker.is_healthy(&self.primary).await {
            match self.try_fetch(&self.primary, request).await {
                Ok(response) => return Ok(response),
                Err(e) => {
                    tracing::warn!(
                        origin = %self.primary.address,
                        error = %e,
                        "Primary origin failed"
                    );
                    self.health_checker.mark_failed(&self.primary).await;
                }
            }
        }

        // 尝试备用源站
        for secondary in &self.secondaries {
            if self.health_checker.is_healthy(secondary).await {
                match self.try_fetch(secondary, request).await {
                    Ok(response) => {
                        tracing::info!(
                            origin = %secondary.address,
                            "Using secondary origin"
                        );
                        return Ok(response);
                    }
                    Err(e) => {
                        tracing::warn!(
                            origin = %secondary.address,
                            error = %e,
                            "Secondary origin failed"
                        );
                        self.health_checker.mark_failed(secondary).await;
                    }
                }
            }
        }

        Err(Error::new("All origins failed"))
    }

    async fn try_fetch(&self, origin: &Origin, request: &Request) -> Result<Response> {
        let start = Instant::now();

        let response = tokio::time::timeout(
            origin.timeout,
            self.send_request(origin, request),
        ).await??;

        // 记录延迟
        self.health_checker.record_latency(origin, start.elapsed()).await;

        Ok(response)
    }
}
```

## 边缘计算

### 边缘 Worker

```rust
/// 边缘计算 Worker
pub struct EdgeWorker {
    script_cache: Arc<ScriptCache>,
    runtime: Arc<Runtime>,
}

impl EdgeWorker {
    /// 在边缘执行自定义逻辑
    pub async fn execute(
        &self,
        script_id: &str,
        request: Request,
        ctx: &mut EdgeContext,
    ) -> Result<EdgeAction> {
        // 获取脚本
        let script = self.script_cache.get(script_id)
            .ok_or_else(|| Error::new("Script not found"))?;

        // 准备运行时环境
        let env = self.prepare_environment(&request, ctx);

        // 执行脚本（带资源限制）
        let result = tokio::time::timeout(
            Duration::from_millis(50),  // 50ms 超时
            self.runtime.execute(script, env),
        ).await??;

        Ok(result)
    }
}

/// 边缘动作
pub enum EdgeAction {
    /// 继续到源站
    Continue(Request),
    /// 直接响应
    Respond(Response),
    /// 重定向
    Redirect { url: String, status: u16 },
    /// 修改请求
    ModifyRequest(Request),
    /// 错误
    Error { status: u16, message: String },
}
```

### A/B 测试

```rust
/// 边缘 A/B 测试
pub struct ABTester {
    experiments: HashMap<String, Experiment>,
}

pub struct Experiment {
    pub id: String,
    pub variants: Vec<Variant>,
    pub traffic_split: Vec<u32>,  // 百分比
}

pub struct Variant {
    pub id: String,
    pub backend: String,
    pub headers: HashMap<String, String>,
}

impl ABTester {
    pub fn assign_variant(&self, experiment_id: &str, user_id: &str) -> Option<&Variant> {
        let experiment = self.experiments.get(experiment_id)?;

        // 基于用户 ID 的稳定哈希
        let hash = Self::stable_hash(user_id, experiment_id);
        let bucket = (hash % 100) as u32;

        // 根据流量分配选择变体
        let mut cumulative = 0;
        for (i, split) in experiment.traffic_split.iter().enumerate() {
            cumulative += split;
            if bucket < cumulative {
                return experiment.variants.get(i);
            }
        }

        experiment.variants.last()
    }

    fn stable_hash(user_id: &str, experiment_id: &str) -> u64 {
        use std::hash::{Hash, Hasher};
        let mut hasher = std::collections::hash_map::DefaultHasher::new();
        user_id.hash(&mut hasher);
        experiment_id.hash(&mut hasher);
        hasher.finish()
    }
}
```

## 监控与可观测性

### 指标收集

```rust
use prometheus::{Counter, Histogram, Gauge, Registry};

pub struct CdnMetrics {
    // 请求指标
    pub requests_total: Counter,
    pub requests_by_status: CounterVec,
    pub request_duration: Histogram,

    // 缓存指标
    pub cache_hits: Counter,
    pub cache_misses: Counter,
    pub cache_size_bytes: Gauge,
    pub cache_evictions: Counter,

    // 上游指标
    pub upstream_requests: Counter,
    pub upstream_latency: Histogram,
    pub upstream_errors: CounterVec,

    // 连接指标
    pub active_connections: Gauge,
    pub connections_total: Counter,
    pub connection_errors: Counter,

    // 带宽指标
    pub bytes_received: Counter,
    pub bytes_sent: Counter,
}

impl CdnMetrics {
    pub fn new(registry: &Registry) -> Self {
        Self {
            requests_total: Counter::new(
                "cdn_requests_total",
                "Total number of requests"
            ).unwrap(),

            cache_hits: Counter::new(
                "cdn_cache_hits_total",
                "Total cache hits"
            ).unwrap(),

            cache_misses: Counter::new(
                "cdn_cache_misses_total",
                "Total cache misses"
            ).unwrap(),

            request_duration: Histogram::with_opts(
                HistogramOpts::new(
                    "cdn_request_duration_seconds",
                    "Request duration in seconds"
                ).buckets(vec![0.001, 0.005, 0.01, 0.05, 0.1, 0.5, 1.0, 5.0]),
            ).unwrap(),

            // ... 其他指标初始化
            ..Default::default()
        }
    }

    pub fn cache_hit_ratio(&self) -> f64 {
        let hits = self.cache_hits.get();
        let total = hits + self.cache_misses.get();
        if total == 0.0 { 0.0 } else { hits / total }
    }
}
```

### 分布式追踪

```rust
use tracing::{info_span, Instrument};

/// 请求追踪
pub async fn trace_request<F, Fut>(
    request: &Request,
    handler: F,
) -> Response
where
    F: FnOnce() -> Fut,
    Fut: Future<Output = Response>,
{
    let trace_id = extract_trace_id(request)
        .unwrap_or_else(|| Uuid::new_v4().to_string());

    let span = info_span!(
        "http_request",
        trace_id = %trace_id,
        method = %request.method(),
        path = %request.uri().path(),
        client_ip = %request.client_ip(),
    );

    async move {
        let response = handler().await;

        tracing::info!(
            status = response.status().as_u16(),
            duration_ms = span.elapsed().as_millis() as u64,
            "Request completed"
        );

        response
    }
    .instrument(span)
    .await
}
```

## 安全设计

### DDoS 防护层

```rust
/// 多层 DDoS 防护
pub struct DdosProtection {
    // L3/L4 防护
    ip_rate_limiter: IpRateLimiter,
    syn_flood_protector: SynFloodProtector,

    // L7 防护
    http_rate_limiter: HttpRateLimiter,
    bot_detector: BotDetector,

    // 挑战系统
    challenge_system: ChallengeSystem,
}

impl DdosProtection {
    pub async fn check(&self, request: &Request, ctx: &mut SecurityContext) -> SecurityDecision {
        let client_ip = request.client_ip();

        // L4 检查
        if self.ip_rate_limiter.is_blocked(client_ip).await {
            return SecurityDecision::Block(BlockReason::IpRateLimit);
        }

        // Bot 检测
        let bot_score = self.bot_detector.score(request).await;
        if bot_score > BOT_THRESHOLD {
            // 高风险：显示挑战
            return SecurityDecision::Challenge(ChallengeType::JavaScript);
        }

        // L7 速率限制
        let rate_key = self.rate_key(request);
        if self.http_rate_limiter.is_limited(&rate_key).await {
            return SecurityDecision::RateLimit;
        }

        SecurityDecision::Allow
    }
}

pub enum SecurityDecision {
    Allow,
    Block(BlockReason),
    RateLimit,
    Challenge(ChallengeType),
}
```

---

**来源**:
- Cloudflare 架构文档
- Fastly 技术博客
- NGINX 最佳实践
- Varnish 设计文档

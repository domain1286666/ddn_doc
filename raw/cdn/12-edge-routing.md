# 边缘路由与智能调度

本文档深入探讨 CDN 边缘节点的请求路由策略和智能调度算法。

## 请求路由概述

### 路由决策点

```
用户请求
    │
    ▼
┌─────────────────────────────────────────────────────────┐
│                   DNS 解析层                             │
│  决策: 将用户路由到哪个 PoP?                            │
│  输入: 用户 IP, 地理位置, 网络条件                      │
│  输出: 最优 PoP 的 IP 地址                              │
└─────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────┐
│                   L4 负载均衡                            │
│  决策: 将连接分发到哪台代理服务器?                      │
│  输入: 连接五元组, 服务器健康状态                       │
│  输出: 目标代理服务器                                   │
└─────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────┐
│                   L7 请求路由                            │
│  决策: 请求应该如何处理?                                │
│  输入: HTTP 请求详情, 路由规则                          │
│  输出: 缓存响应 / 代理到后端 / 重定向 / 边缘计算       │
└─────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────┐
│                   后端选择                               │
│  决策: 请求发送到哪个源站/后端?                         │
│  输入: 请求内容, 后端健康状态, 负载情况                 │
│  输出: 目标后端服务器                                   │
└─────────────────────────────────────────────────────────┘
```

## DNS 路由策略

### GeoDNS 实现

```rust
use maxminddb::Reader;
use std::net::IpAddr;
use std::sync::Arc;

/// GeoDNS 路由器
pub struct GeoDnsRouter {
    geoip_db: Arc<Reader<Vec<u8>>>,
    pop_registry: Arc<PopRegistry>,
    latency_monitor: Arc<LatencyMonitor>,
}

impl GeoDnsRouter {
    /// 根据客户端 IP 选择最优 PoP
    pub async fn resolve(&self, client_ip: IpAddr, hostname: &str) -> DnsResponse {
        // 1. 地理位置查询
        let client_location = self.lookup_location(client_ip);

        // 2. 获取候选 PoP 列表
        let candidates = self.get_candidate_pops(&client_location, hostname).await;

        // 3. 评分和排序
        let scored_pops = self.score_pops(&candidates, client_ip, &client_location).await;

        // 4. 选择最优
        let selected = scored_pops.first()
            .expect("No available PoPs");

        // 5. 构建 DNS 响应
        DnsResponse {
            answers: vec![DnsRecord::A {
                name: hostname.to_string(),
                ttl: 60,  // 较短 TTL 以便快速故障转移
                ip: selected.anycast_ip,
            }],
            // 返回多个以支持客户端故障转移
            additional: scored_pops.iter()
                .skip(1)
                .take(2)
                .map(|pop| DnsRecord::A {
                    name: hostname.to_string(),
                    ttl: 60,
                    ip: pop.anycast_ip,
                })
                .collect(),
        }
    }

    /// PoP 评分算法
    async fn score_pops(
        &self,
        candidates: &[Pop],
        client_ip: IpAddr,
        client_location: &GeoLocation,
    ) -> Vec<ScoredPop> {
        let mut scored: Vec<ScoredPop> = Vec::new();

        for pop in candidates {
            // 健康检查
            if !pop.is_healthy {
                continue;
            }

            // 计算各维度得分
            let distance_score = self.distance_score(client_location, &pop.location);
            let latency_score = self.latency_score(client_ip, pop).await;
            let capacity_score = pop.available_capacity_ratio();
            let cost_score = pop.cost_factor;

            // 加权总分
            let total_score =
                distance_score * 0.2 +
                latency_score * 0.4 +
                capacity_score * 0.25 +
                cost_score * 0.15;

            scored.push(ScoredPop {
                pop: pop.clone(),
                score: total_score,
            });
        }

        // 按得分降序排列
        scored.sort_by(|a, b| b.score.partial_cmp(&a.score).unwrap());
        scored
    }

    /// 基于历史数据的延迟评分
    async fn latency_score(&self, client_ip: IpAddr, pop: &Pop) -> f64 {
        // 查询该客户端 ASN 到 PoP 的历史延迟
        let client_asn = self.lookup_asn(client_ip);

        if let Some(latency) = self.latency_monitor.get_latency(client_asn, &pop.id).await {
            // 延迟转换为 0-1 分数，延迟越低分数越高
            let max_acceptable = 200.0; // 200ms
            (1.0 - (latency.as_millis() as f64 / max_acceptable)).max(0.0)
        } else {
            // 无历史数据，使用地理距离估算
            self.estimate_latency_by_distance(&pop.location)
        }
    }
}
```

### 延迟优化路由 (Latency-Based Routing)

```rust
/// 基于实时延迟的路由
pub struct LatencyBasedRouter {
    /// 延迟测量数据
    latency_data: Arc<RwLock<LatencyMatrix>>,
    /// 探测调度器
    prober: Arc<LatencyProber>,
}

/// 延迟矩阵：ASN -> PoP -> 延迟
pub struct LatencyMatrix {
    data: HashMap<u32, HashMap<String, LatencyStats>>,
}

#[derive(Clone)]
pub struct LatencyStats {
    pub p50: Duration,
    pub p95: Duration,
    pub p99: Duration,
    pub samples: u64,
    pub last_updated: Instant,
}

impl LatencyBasedRouter {
    /// 选择延迟最优的 PoP
    pub async fn select_best_pop(&self, client_asn: u32) -> Option<String> {
        let matrix = self.latency_data.read().await;

        let asn_data = matrix.data.get(&client_asn)?;

        // 选择 P50 延迟最低的 PoP
        asn_data.iter()
            .filter(|(pop_id, stats)| {
                // 过滤掉数据过旧的
                stats.last_updated.elapsed() < Duration::from_secs(300) &&
                stats.samples >= MIN_SAMPLES
            })
            .min_by_key(|(_, stats)| stats.p50)
            .map(|(pop_id, _)| pop_id.clone())
    }

    /// 后台延迟探测任务
    pub async fn run_probing(&self) {
        let mut interval = tokio::time::interval(Duration::from_secs(30));

        loop {
            interval.tick().await;

            // 对每个活跃 ASN 进行探测
            let active_asns = self.get_active_asns().await;

            for asn in active_asns {
                for pop in self.prober.get_pops() {
                    if let Some(latency) = self.prober.probe(asn, &pop).await {
                        self.update_latency(asn, &pop, latency).await;
                    }
                }
            }
        }
    }
}
```

## L7 请求路由

### 路由规则引擎

```rust
/// L7 路由规则
#[derive(Clone)]
pub enum RoutingRule {
    /// 路径前缀匹配
    PathPrefix {
        prefix: String,
        backend: BackendGroup,
    },
    /// 路径正则匹配
    PathRegex {
        pattern: Regex,
        backend: BackendGroup,
    },
    /// 头部匹配
    Header {
        name: String,
        value: HeaderMatcher,
        backend: BackendGroup,
    },
    /// 查询参数匹配
    QueryParam {
        name: String,
        value: String,
        backend: BackendGroup,
    },
    /// 主机名匹配
    Host {
        hostname: String,
        backend: BackendGroup,
    },
    /// Cookie 匹配
    Cookie {
        name: String,
        value: CookieMatcher,
        backend: BackendGroup,
    },
    /// 组合规则
    And(Vec<RoutingRule>),
    Or(Vec<RoutingRule>),
}

pub enum HeaderMatcher {
    Exact(String),
    Prefix(String),
    Regex(Regex),
    Present,
    Absent,
}

/// 路由规则引擎
pub struct RoutingEngine {
    rules: Vec<(RoutingRule, u32)>,  // (规则, 优先级)
    default_backend: BackendGroup,
}

impl RoutingEngine {
    pub fn route(&self, request: &Request) -> &BackendGroup {
        // 按优先级排序的规则匹配
        for (rule, _priority) in &self.rules {
            if self.matches(rule, request) {
                return self.get_backend(rule);
            }
        }

        &self.default_backend
    }

    fn matches(&self, rule: &RoutingRule, request: &Request) -> bool {
        match rule {
            RoutingRule::PathPrefix { prefix, .. } => {
                request.uri().path().starts_with(prefix)
            }
            RoutingRule::PathRegex { pattern, .. } => {
                pattern.is_match(request.uri().path())
            }
            RoutingRule::Header { name, value, .. } => {
                match request.headers().get(name) {
                    Some(header_value) => {
                        self.match_header(value, header_value.to_str().unwrap_or(""))
                    }
                    None => matches!(value, HeaderMatcher::Absent),
                }
            }
            RoutingRule::Host { hostname, .. } => {
                request.headers()
                    .get("host")
                    .map(|h| h.to_str().unwrap_or("") == hostname)
                    .unwrap_or(false)
            }
            RoutingRule::And(rules) => {
                rules.iter().all(|r| self.matches(r, request))
            }
            RoutingRule::Or(rules) => {
                rules.iter().any(|r| self.matches(r, request))
            }
            _ => false,
        }
    }
}
```

### 流量分割

```rust
/// 流量分割器（用于灰度发布、A/B 测试）
pub struct TrafficSplitter {
    splits: Vec<TrafficSplit>,
}

pub struct TrafficSplit {
    pub backend: BackendGroup,
    pub weight: u32,
    pub conditions: Option<SplitConditions>,
}

pub struct SplitConditions {
    /// 仅匹配特定用户群
    pub user_segments: Option<Vec<String>>,
    /// 仅匹配特定地区
    pub regions: Option<Vec<String>>,
    /// 仅匹配特定设备
    pub device_types: Option<Vec<DeviceType>>,
}

impl TrafficSplitter {
    /// 基于权重的流量分割
    pub fn select(&self, request: &Request, ctx: &RequestContext) -> &BackendGroup {
        // 过滤符合条件的分割
        let eligible: Vec<_> = self.splits.iter()
            .filter(|split| self.matches_conditions(split, request, ctx))
            .collect();

        if eligible.is_empty() {
            return &self.splits[0].backend;  // 默认
        }

        // 计算总权重
        let total_weight: u32 = eligible.iter().map(|s| s.weight).sum();

        // 使用稳定哈希选择（确保同一用户始终路由到同一后端）
        let hash = self.stable_hash(ctx.user_id.as_deref().unwrap_or(&ctx.client_ip));
        let bucket = (hash % total_weight as u64) as u32;

        // 选择对应的分割
        let mut cumulative = 0;
        for split in &eligible {
            cumulative += split.weight;
            if bucket < cumulative {
                return &split.backend;
            }
        }

        &eligible.last().unwrap().backend
    }

    fn stable_hash(&self, key: &str) -> u64 {
        use std::hash::{Hash, Hasher};
        let mut hasher = std::collections::hash_map::DefaultHasher::new();
        key.hash(&mut hasher);
        hasher.finish()
    }
}
```

## 负载均衡算法

### 加权轮询 (Weighted Round Robin)

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

pub struct WeightedRoundRobin {
    backends: Vec<WeightedBackend>,
    current: AtomicUsize,
    gcd: u32,
    max_weight: u32,
}

struct WeightedBackend {
    backend: Backend,
    weight: u32,
    current_weight: AtomicI32,
}

impl WeightedRoundRobin {
    /// Nginx 平滑加权轮询算法
    pub fn select(&self) -> &Backend {
        let mut total = 0;
        let mut best: Option<&WeightedBackend> = None;

        for backend in &self.backends {
            if !backend.backend.is_healthy() {
                continue;
            }

            // 增加当前权重
            let current = backend.current_weight
                .fetch_add(backend.weight as i32, Ordering::SeqCst)
                + backend.weight as i32;

            total += backend.weight;

            // 选择当前权重最高的
            if best.is_none() ||
               current > best.unwrap().current_weight.load(Ordering::SeqCst) {
                best = Some(backend);
            }
        }

        // 减少选中后端的当前权重
        if let Some(selected) = best {
            selected.current_weight.fetch_sub(total as i32, Ordering::SeqCst);
            return &selected.backend;
        }

        // 所有后端不健康时的回退
        &self.backends[0].backend
    }
}
```

### 最少连接 (Least Connections)

```rust
use std::sync::atomic::{AtomicU32, Ordering};

pub struct LeastConnections {
    backends: Vec<LcBackend>,
}

struct LcBackend {
    backend: Backend,
    active_connections: AtomicU32,
    weight: u32,
}

impl LeastConnections {
    pub fn select(&self) -> &Backend {
        let healthy: Vec<_> = self.backends.iter()
            .filter(|b| b.backend.is_healthy())
            .collect();

        if healthy.is_empty() {
            return &self.backends[0].backend;
        }

        // 选择加权连接数最少的后端
        // 加权连接数 = 活跃连接数 / 权重
        let selected = healthy.iter()
            .min_by_key(|b| {
                let conns = b.active_connections.load(Ordering::Relaxed);
                (conns as f64 / b.weight as f64 * 1000.0) as u64
            })
            .unwrap();

        // 增加连接计数
        selected.active_connections.fetch_add(1, Ordering::SeqCst);

        &selected.backend
    }

    pub fn release(&self, backend: &Backend) {
        if let Some(b) = self.backends.iter().find(|b| b.backend.addr == backend.addr) {
            b.active_connections.fetch_sub(1, Ordering::SeqCst);
        }
    }
}
```

### P2C (Power of Two Choices)

```rust
use rand::Rng;

/// P2C 负载均衡 - 两次随机选择中取最优
pub struct PowerOfTwoChoices {
    backends: Vec<P2CBackend>,
}

struct P2CBackend {
    backend: Backend,
    load: AtomicU64,  // EWMA 负载
    inflight: AtomicU32,
}

impl PowerOfTwoChoices {
    pub fn select(&self) -> &Backend {
        let healthy: Vec<_> = self.backends.iter()
            .filter(|b| b.backend.is_healthy())
            .collect();

        if healthy.len() <= 1 {
            return &healthy.first().map(|b| &b.backend)
                .unwrap_or(&self.backends[0].backend);
        }

        let mut rng = rand::thread_rng();

        // 随机选择两个候选
        let idx1 = rng.gen_range(0..healthy.len());
        let mut idx2 = rng.gen_range(0..healthy.len());
        while idx2 == idx1 {
            idx2 = rng.gen_range(0..healthy.len());
        }

        let candidate1 = &healthy[idx1];
        let candidate2 = &healthy[idx2];

        // 比较负载，选择较低的
        let load1 = candidate1.load.load(Ordering::Relaxed);
        let load2 = candidate2.load.load(Ordering::Relaxed);

        let selected = if load1 <= load2 { candidate1 } else { candidate2 };

        // 更新 inflight 计数
        selected.inflight.fetch_add(1, Ordering::SeqCst);

        &selected.backend
    }

    /// 请求完成时更新负载
    pub fn complete(&self, backend: &Backend, latency: Duration) {
        if let Some(b) = self.backends.iter().find(|b| b.backend.addr == backend.addr) {
            b.inflight.fetch_sub(1, Ordering::SeqCst);

            // EWMA 更新负载
            let alpha = 0.5;
            let old_load = b.load.load(Ordering::Relaxed);
            let new_sample = latency.as_micros() as u64;
            let new_load = (alpha * new_sample as f64 + (1.0 - alpha) * old_load as f64) as u64;
            b.load.store(new_load, Ordering::SeqCst);
        }
    }
}
```

### 一致性哈希

```rust
use std::collections::BTreeMap;

/// 一致性哈希环
pub struct ConsistentHash {
    ring: BTreeMap<u64, String>,  // hash -> backend_id
    replicas: usize,
    backends: HashMap<String, Backend>,
}

impl ConsistentHash {
    pub fn new(backends: Vec<Backend>, replicas: usize) -> Self {
        let mut ring = BTreeMap::new();
        let mut backend_map = HashMap::new();

        for backend in backends {
            let id = backend.id.clone();
            backend_map.insert(id.clone(), backend);

            // 添加虚拟节点
            for i in 0..replicas {
                let key = format!("{}:{}", id, i);
                let hash = Self::hash(&key);
                ring.insert(hash, id.clone());
            }
        }

        Self {
            ring,
            replicas,
            backends: backend_map,
        }
    }

    /// 根据键选择后端
    pub fn select(&self, key: &[u8]) -> Option<&Backend> {
        if self.ring.is_empty() {
            return None;
        }

        let hash = Self::hash(&String::from_utf8_lossy(key));

        // 找到第一个 >= hash 的节点
        let backend_id = self.ring.range(hash..)
            .next()
            .or_else(|| self.ring.iter().next())  // 绕回环首
            .map(|(_, id)| id)?;

        self.backends.get(backend_id)
            .filter(|b| b.is_healthy())
            .or_else(|| self.select_next(hash))  // 健康检查失败时选择下一个
    }

    /// 添加后端
    pub fn add_backend(&mut self, backend: Backend) {
        let id = backend.id.clone();
        self.backends.insert(id.clone(), backend);

        for i in 0..self.replicas {
            let key = format!("{}:{}", id, i);
            let hash = Self::hash(&key);
            self.ring.insert(hash, id.clone());
        }
    }

    /// 移除后端
    pub fn remove_backend(&mut self, backend_id: &str) {
        self.backends.remove(backend_id);

        for i in 0..self.replicas {
            let key = format!("{}:{}", backend_id, i);
            let hash = Self::hash(&key);
            self.ring.remove(&hash);
        }
    }

    fn hash(key: &str) -> u64 {
        // 使用 xxHash 或 MurmurHash 获得更好的分布
        use std::hash::{Hash, Hasher};
        use std::collections::hash_map::DefaultHasher;

        let mut hasher = DefaultHasher::new();
        key.hash(&mut hasher);
        hasher.finish()
    }

    fn select_next(&self, from_hash: u64) -> Option<&Backend> {
        // 从 hash 位置开始查找下一个健康的后端
        for (_, id) in self.ring.range(from_hash..).chain(self.ring.iter()) {
            if let Some(backend) = self.backends.get(id) {
                if backend.is_healthy() {
                    return Some(backend);
                }
            }
        }
        None
    }
}
```

## 智能调度

### 自适应负载均衡

```rust
/// 自适应负载均衡器
/// 根据实时性能数据自动调整路由策略
pub struct AdaptiveLoadBalancer {
    backends: Vec<AdaptiveBackend>,
    strategy: RwLock<LoadBalancingStrategy>,
    metrics_window: Duration,
}

struct AdaptiveBackend {
    backend: Backend,
    metrics: BackendMetrics,
}

struct BackendMetrics {
    latency_histogram: Histogram,
    error_rate: AtomicF64,
    success_count: AtomicU64,
    failure_count: AtomicU64,
    last_response_time: AtomicU64,
}

impl AdaptiveLoadBalancer {
    /// 周期性评估和调整策略
    pub async fn run_adaptation(&self) {
        let mut interval = tokio::time::interval(Duration::from_secs(10));

        loop {
            interval.tick().await;

            // 收集指标
            let metrics = self.collect_metrics().await;

            // 决定最优策略
            let new_strategy = self.determine_strategy(&metrics);

            // 更新策略
            *self.strategy.write().await = new_strategy;
        }
    }

    fn determine_strategy(&self, metrics: &ClusterMetrics) -> LoadBalancingStrategy {
        // 检测后端异构性
        let latency_variance = metrics.latency_variance();
        let load_variance = metrics.load_variance();

        if latency_variance > HIGH_VARIANCE_THRESHOLD {
            // 高延迟差异：使用最少连接或 P2C
            LoadBalancingStrategy::LeastConnections
        } else if load_variance > HIGH_VARIANCE_THRESHOLD {
            // 高负载差异：使用 P2C
            LoadBalancingStrategy::P2C
        } else {
            // 同构环境：简单轮询足够
            LoadBalancingStrategy::RoundRobin
        }
    }

    pub async fn select(&self) -> &Backend {
        let strategy = self.strategy.read().await;

        match *strategy {
            LoadBalancingStrategy::RoundRobin => self.round_robin(),
            LoadBalancingStrategy::LeastConnections => self.least_connections(),
            LoadBalancingStrategy::P2C => self.p2c(),
            LoadBalancingStrategy::WeightedRoundRobin => self.weighted_round_robin(),
        }
    }
}
```

### 预测性路由

```rust
/// 预测性路由 - 基于历史模式预测最优路由
pub struct PredictiveRouter {
    model: Arc<RwLock<RoutingModel>>,
    feature_extractor: FeatureExtractor,
}

struct RoutingModel {
    // 时间序列预测模型
    load_predictor: TimeSeriesPredictor,
    // 请求模式识别
    pattern_classifier: PatternClassifier,
}

impl PredictiveRouter {
    /// 预测性路由选择
    pub async fn select(&self, request: &Request, ctx: &RequestContext) -> Backend {
        let model = self.model.read().await;

        // 提取特征
        let features = self.feature_extractor.extract(request, ctx);

        // 预测各后端的预期响应时间
        let predictions: Vec<_> = self.backends.iter()
            .map(|b| {
                let predicted_load = model.load_predictor.predict(&b.id, ctx.timestamp);
                let predicted_latency = self.estimate_latency(b, predicted_load);
                (b, predicted_latency)
            })
            .collect();

        // 选择预期延迟最低的后端
        predictions.into_iter()
            .min_by_key(|(_, latency)| *latency as u64)
            .map(|(b, _)| b.clone())
            .unwrap()
    }

    /// 训练更新模型
    pub async fn update_model(&self, feedback: RoutingFeedback) {
        let mut model = self.model.write().await;

        // 更新时间序列模型
        model.load_predictor.update(&feedback.backend_id, feedback.load);

        // 更新模式分类器
        model.pattern_classifier.train(&feedback);
    }
}

struct RoutingFeedback {
    backend_id: String,
    actual_latency: Duration,
    load: f64,
    timestamp: SystemTime,
    success: bool,
}
```

---

**来源**:
- Cloudflare Argo 智能路由
- Google Maglev 论文
- NGINX Plus 负载均衡文档
- HAProxy 高级配置指南

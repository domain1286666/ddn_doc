# 负载均衡算法详解

本文档深入介绍 CDN 和代理服务器中使用的各种负载均衡算法及其 Rust 实现。

## 负载均衡概述

### 为什么需要负载均衡？

```
┌─────────────────────────────────────────────────────────────────┐
│                     负载均衡的作用                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   没有负载均衡                      有负载均衡                    │
│   ┌───────────┐                   ┌───────────┐                 │
│   │  客户端   │                   │  客户端   │                 │
│   └─────┬─────┘                   └─────┬─────┘                 │
│         │ 所有请求                       │                       │
│         ▼                               ▼                       │
│   ┌───────────┐                   ┌───────────┐                 │
│   │  服务器 1  │ ←── 过载          │ 负载均衡器 │                 │
│   └───────────┘                   └─────┬─────┘                 │
│   ┌───────────┐                   ┌─────┼─────┐                 │
│   │  服务器 2  │ ←── 空闲          ▼     ▼     ▼                 │
│   └───────────┘                 ┌───┐ ┌───┐ ┌───┐              │
│                                 │S1 │ │S2 │ │S3 │              │
│                                 └───┘ └───┘ └───┘              │
│                                 均匀分布                        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 负载均衡层级

| 层级 | 协议 | 决策依据 | 典型实现 |
|------|------|----------|----------|
| L3 | IP | 源/目标 IP | ECMP, Anycast |
| L4 | TCP/UDP | IP + 端口 | IPVS, Maglev |
| L7 | HTTP | 请求内容 | Nginx, Envoy, Pingora |

## 基础算法

### 1. 轮询（Round Robin）

最简单的算法，按顺序循环选择后端。

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

/// 简单轮询负载均衡器
pub struct RoundRobin<T> {
    backends: Vec<T>,
    current: AtomicUsize,
}

impl<T: Clone> RoundRobin<T> {
    pub fn new(backends: Vec<T>) -> Self {
        assert!(!backends.is_empty(), "At least one backend required");
        Self {
            backends,
            current: AtomicUsize::new(0),
        }
    }

    /// 获取下一个后端
    pub fn next(&self) -> T {
        let idx = self.current.fetch_add(1, Ordering::Relaxed) % self.backends.len();
        self.backends[idx].clone()
    }
}

// 使用示例
fn main() {
    let backends = vec!["server1:8080", "server2:8080", "server3:8080"];
    let lb = RoundRobin::new(backends);

    for i in 0..10 {
        println!("Request {}: {}", i, lb.next());
    }
    // 输出: server1, server2, server3, server1, server2, ...
}
```

**特点**：
- ✅ 简单易实现
- ✅ 公平分配
- ❌ 不考虑服务器能力差异
- ❌ 不考虑当前负载

### 2. 加权轮询（Weighted Round Robin）

考虑服务器处理能力的差异。

```rust
/// 加权轮询负载均衡器
pub struct WeightedRoundRobin {
    backends: Vec<Backend>,
    /// 当前权重
    current_weights: Vec<i32>,
    /// 有效权重
    effective_weights: Vec<i32>,
}

#[derive(Clone)]
pub struct Backend {
    pub address: String,
    pub weight: i32,
}

impl WeightedRoundRobin {
    pub fn new(backends: Vec<Backend>) -> Self {
        let effective_weights: Vec<i32> = backends.iter().map(|b| b.weight).collect();
        let current_weights = vec![0; backends.len()];

        Self {
            backends,
            current_weights,
            effective_weights,
        }
    }

    /// 平滑加权轮询算法 (Nginx 使用)
    pub fn next(&mut self) -> &Backend {
        let total: i32 = self.effective_weights.iter().sum();

        // 增加当前权重
        for (i, weight) in self.effective_weights.iter().enumerate() {
            self.current_weights[i] += weight;
        }

        // 选择权重最大的
        let mut best_idx = 0;
        let mut best_weight = self.current_weights[0];

        for (i, &weight) in self.current_weights.iter().enumerate().skip(1) {
            if weight > best_weight {
                best_weight = weight;
                best_idx = i;
            }
        }

        // 减少选中服务器的权重
        self.current_weights[best_idx] -= total;

        &self.backends[best_idx]
    }
}

// 使用示例
fn main() {
    let backends = vec![
        Backend { address: "server1:8080".into(), weight: 5 },  // 50%
        Backend { address: "server2:8080".into(), weight: 3 },  // 30%
        Backend { address: "server3:8080".into(), weight: 2 },  // 20%
    ];

    let mut lb = WeightedRoundRobin::new(backends);

    for _ in 0..10 {
        println!("{}", lb.next().address);
    }
    // 平滑分布: s1, s1, s2, s1, s3, s1, s2, s1, s2, s3
}
```

### 3. 最少连接（Least Connections）

将请求发送到当前连接数最少的服务器。

```rust
use std::sync::atomic::{AtomicU32, Ordering};
use std::sync::Arc;

/// 最少连接负载均衡器
pub struct LeastConnections {
    backends: Vec<LcBackend>,
}

pub struct LcBackend {
    pub address: String,
    pub weight: u32,
    /// 当前活跃连接数
    pub active_connections: AtomicU32,
}

impl LeastConnections {
    pub fn new(backends: Vec<LcBackend>) -> Self {
        Self { backends }
    }

    /// 选择连接数最少的后端
    pub fn select(&self) -> &LcBackend {
        self.backends
            .iter()
            .min_by_key(|b| {
                // 加权最少连接: connections / weight
                let conns = b.active_connections.load(Ordering::Relaxed);
                (conns * 100) / b.weight.max(1)
            })
            .expect("No backends available")
    }

    /// 连接开始时调用
    pub fn connection_start(&self, backend: &LcBackend) {
        backend.active_connections.fetch_add(1, Ordering::Relaxed);
    }

    /// 连接结束时调用
    pub fn connection_end(&self, backend: &LcBackend) {
        backend.active_connections.fetch_sub(1, Ordering::Relaxed);
    }
}

/// 连接生命周期管理器
pub struct ConnectionGuard<'a> {
    backend: &'a LcBackend,
}

impl<'a> ConnectionGuard<'a> {
    pub fn new(lb: &LeastConnections) -> Self {
        let backend = lb.select();
        lb.connection_start(backend);
        Self { backend }
    }
}

impl<'a> Drop for ConnectionGuard<'a> {
    fn drop(&mut self) {
        self.backend.active_connections.fetch_sub(1, Ordering::Relaxed);
    }
}
```

### 4. 加权最少连接（Weighted Least Connections）

```rust
impl LeastConnections {
    /// 加权最少连接选择
    pub fn select_weighted(&self) -> &LcBackend {
        self.backends
            .iter()
            .filter(|b| b.is_healthy())
            .min_by(|a, b| {
                // 计算加权比率
                let ratio_a = a.active_connections.load(Ordering::Relaxed) as f64
                    / a.weight as f64;
                let ratio_b = b.active_connections.load(Ordering::Relaxed) as f64
                    / b.weight as f64;

                ratio_a.partial_cmp(&ratio_b).unwrap_or(std::cmp::Ordering::Equal)
            })
            .expect("No healthy backends")
    }
}
```

## 高级算法

### 5. 一致性哈希（Consistent Hashing）

适用于需要会话亲和性或缓存场景。

```rust
use std::collections::BTreeMap;
use std::hash::{Hash, Hasher};
use siphasher::sip::SipHasher13;

/// 一致性哈希负载均衡器
pub struct ConsistentHash {
    /// 虚拟节点环
    ring: BTreeMap<u64, String>,
    /// 每个真实节点的虚拟节点数
    replicas: usize,
}

impl ConsistentHash {
    pub fn new(backends: Vec<String>, replicas: usize) -> Self {
        let mut ring = BTreeMap::new();

        for backend in &backends {
            for i in 0..replicas {
                let key = Self::hash(&format!("{}:{}", backend, i));
                ring.insert(key, backend.clone());
            }
        }

        Self { ring, replicas }
    }

    /// 计算哈希值
    fn hash(key: &str) -> u64 {
        let mut hasher = SipHasher13::new();
        key.hash(&mut hasher);
        hasher.finish()
    }

    /// 根据键选择后端
    pub fn get(&self, key: &str) -> Option<&String> {
        if self.ring.is_empty() {
            return None;
        }

        let hash = Self::hash(key);

        // 查找第一个大于等于 hash 的节点
        self.ring
            .range(hash..)
            .next()
            .or_else(|| self.ring.iter().next())
            .map(|(_, v)| v)
    }

    /// 添加后端
    pub fn add(&mut self, backend: String) {
        for i in 0..self.replicas {
            let key = Self::hash(&format!("{}:{}", backend, i));
            self.ring.insert(key, backend.clone());
        }
    }

    /// 移除后端
    pub fn remove(&mut self, backend: &str) {
        for i in 0..self.replicas {
            let key = Self::hash(&format!("{}:{}", backend, i));
            self.ring.remove(&key);
        }
    }
}

// 使用示例
fn main() {
    let backends = vec![
        "cache1:8080".to_string(),
        "cache2:8080".to_string(),
        "cache3:8080".to_string(),
    ];

    let ch = ConsistentHash::new(backends, 100);

    // 相同的 key 总是路由到相同的后端
    let key = "user:12345";
    println!("User {} -> {}", key, ch.get(key).unwrap());

    // 添加/移除节点时，大部分映射保持不变
}
```

**一致性哈希的优势**：

```
添加节点前:                        添加节点后:
    ┌─────────────────┐               ┌─────────────────┐
    │       A         │               │       A         │
    │   ┌───────┐     │               │   ┌───────┐     │
    │   │  所有  │     │               │   │ 部分  │     │
    │   │  数据  │     │               │   │ 数据  │     │
    │   └───────┘     │               │   └───────┘     │
    │       ↑         │               │       ↑   ↑     │
    │      key        │               │      key  key   │
    └─────────────────┘               │   ┌───────┐     │
                                      │   │   D   │ ← 新节点
                                      │   │ 部分  │   只需迁移
                                      │   │ 数据  │   部分数据
                                      │   └───────┘     │
                                      └─────────────────┘
```

### 6. 跳跃一致性哈希（Jump Consistent Hash）

Google 设计的更高效算法。

```rust
/// 跳跃一致性哈希
///
/// 优点:
/// - O(1) 空间复杂度
/// - O(ln n) 时间复杂度
/// - 完美的均匀分布
pub fn jump_consistent_hash(key: u64, num_buckets: i32) -> i32 {
    let mut k = key;
    let mut b: i64 = -1;
    let mut j: i64 = 0;

    while j < num_buckets as i64 {
        b = j;
        k = k.wrapping_mul(2862933555777941757).wrapping_add(1);
        j = ((b.wrapping_add(1) as f64) * (((1u64 << 31) as f64) / (((k >> 33) + 1) as f64))) as i64;
    }

    b as i32
}

/// 跳跃一致性哈希负载均衡器
pub struct JumpHash {
    backends: Vec<String>,
}

impl JumpHash {
    pub fn new(backends: Vec<String>) -> Self {
        Self { backends }
    }

    pub fn get(&self, key: &str) -> &str {
        let hash = Self::hash_key(key);
        let idx = jump_consistent_hash(hash, self.backends.len() as i32);
        &self.backends[idx as usize]
    }

    fn hash_key(key: &str) -> u64 {
        use std::hash::{Hash, Hasher};
        let mut hasher = std::collections::hash_map::DefaultHasher::new();
        key.hash(&mut hasher);
        hasher.finish()
    }
}
```

### 7. Maglev 哈希

Google 的高性能一致性哈希算法。

```rust
/// Maglev 哈希表
///
/// 用于 L4 负载均衡，提供极快的查找和良好的分布
pub struct Maglev {
    /// 查找表大小（应为素数）
    table_size: usize,
    /// 查找表
    lookup: Vec<usize>,
    /// 后端列表
    backends: Vec<String>,
}

impl Maglev {
    /// 推荐的表大小（素数）
    const DEFAULT_TABLE_SIZE: usize = 65537;

    pub fn new(backends: Vec<String>) -> Self {
        let table_size = Self::DEFAULT_TABLE_SIZE;
        let lookup = Self::build_lookup(&backends, table_size);

        Self {
            table_size,
            lookup,
            backends,
        }
    }

    fn build_lookup(backends: &[String], table_size: usize) -> Vec<usize> {
        let n = backends.len();
        if n == 0 {
            return vec![];
        }

        // 计算每个后端的偏移和跳跃
        let mut permutation: Vec<Vec<usize>> = Vec::with_capacity(n);

        for backend in backends {
            let offset = Self::hash1(backend) % table_size;
            let skip = (Self::hash2(backend) % (table_size - 1)) + 1;

            let perm: Vec<usize> = (0..table_size)
                .map(|j| (offset + j * skip) % table_size)
                .collect();
            permutation.push(perm);
        }

        // 填充查找表
        let mut lookup = vec![usize::MAX; table_size];
        let mut next = vec![0usize; n];
        let mut filled = 0;

        while filled < table_size {
            for (i, perm) in permutation.iter().enumerate() {
                let mut c = perm[next[i]];
                while lookup[c] != usize::MAX {
                    next[i] += 1;
                    c = perm[next[i]];
                }
                lookup[c] = i;
                next[i] += 1;
                filled += 1;

                if filled >= table_size {
                    break;
                }
            }
        }

        lookup
    }

    fn hash1(s: &str) -> usize {
        use std::hash::{Hash, Hasher};
        let mut hasher = std::collections::hash_map::DefaultHasher::new();
        s.hash(&mut hasher);
        hasher.finish() as usize
    }

    fn hash2(s: &str) -> usize {
        use siphasher::sip::SipHasher13;
        use std::hash::{Hash, Hasher};
        let mut hasher = SipHasher13::new();
        s.hash(&mut hasher);
        hasher.finish() as usize
    }

    /// O(1) 查找
    pub fn get(&self, key: &str) -> &str {
        let hash = Self::hash1(key) % self.table_size;
        let idx = self.lookup[hash];
        &self.backends[idx]
    }
}
```

### 8. 最短响应时间（Least Response Time）

```rust
use std::time::{Duration, Instant};

/// 响应时间负载均衡器
pub struct LeastResponseTime {
    backends: Vec<ResponseTimeBackend>,
    /// 指数移动平均衰减因子
    alpha: f64,
}

pub struct ResponseTimeBackend {
    pub address: String,
    pub weight: u32,
    /// 指数移动平均响应时间
    avg_response_time: AtomicU64,
    /// 活跃请求数
    active_requests: AtomicU32,
}

impl ResponseTimeBackend {
    /// 记录响应时间
    pub fn record_response_time(&self, duration: Duration, alpha: f64) {
        let new_time = duration.as_micros() as u64;
        let mut current = self.avg_response_time.load(Ordering::Relaxed);

        loop {
            let updated = if current == 0 {
                new_time
            } else {
                ((1.0 - alpha) * current as f64 + alpha * new_time as f64) as u64
            };

            match self.avg_response_time.compare_exchange_weak(
                current,
                updated,
                Ordering::Relaxed,
                Ordering::Relaxed,
            ) {
                Ok(_) => break,
                Err(v) => current = v,
            }
        }
    }

    /// 获取当前平均响应时间
    pub fn get_avg_response_time(&self) -> Duration {
        Duration::from_micros(self.avg_response_time.load(Ordering::Relaxed))
    }
}

impl LeastResponseTime {
    pub fn new(backends: Vec<ResponseTimeBackend>, alpha: f64) -> Self {
        Self { backends, alpha }
    }

    /// 选择响应时间最短的后端
    pub fn select(&self) -> &ResponseTimeBackend {
        self.backends
            .iter()
            .filter(|b| b.is_healthy())
            .min_by(|a, b| {
                let score_a = self.calculate_score(a);
                let score_b = self.calculate_score(b);
                score_a.partial_cmp(&score_b).unwrap()
            })
            .expect("No healthy backends")
    }

    /// 计算综合分数（响应时间 + 活跃请求）
    fn calculate_score(&self, backend: &ResponseTimeBackend) -> f64 {
        let rt = backend.get_avg_response_time().as_secs_f64();
        let active = backend.active_requests.load(Ordering::Relaxed) as f64;

        // 加权分数：响应时间 + 活跃请求惩罚
        rt * (1.0 + active * 0.1)
    }
}
```

### 9. 随机负载均衡

```rust
use rand::Rng;

/// 随机负载均衡器
pub struct Random {
    backends: Vec<Backend>,
}

impl Random {
    pub fn new(backends: Vec<Backend>) -> Self {
        Self { backends }
    }

    /// 简单随机
    pub fn select(&self) -> &Backend {
        let mut rng = rand::thread_rng();
        let idx = rng.gen_range(0..self.backends.len());
        &self.backends[idx]
    }

    /// 加权随机
    pub fn select_weighted(&self) -> &Backend {
        let total_weight: u32 = self.backends.iter().map(|b| b.weight as u32).sum();
        let mut rng = rand::thread_rng();
        let mut random = rng.gen_range(0..total_weight);

        for backend in &self.backends {
            if random < backend.weight as u32 {
                return backend;
            }
            random -= backend.weight as u32;
        }

        self.backends.last().unwrap()
    }
}

/// 两次随机选择（Power of Two Random Choices）
/// 从随机两个后端中选择负载较低的
pub struct P2C {
    backends: Vec<Arc<P2CBackend>>,
}

pub struct P2CBackend {
    pub address: String,
    pub active_requests: AtomicU32,
}

impl P2C {
    pub fn select(&self) -> Arc<P2CBackend> {
        let mut rng = rand::thread_rng();
        let n = self.backends.len();

        if n == 1 {
            return self.backends[0].clone();
        }

        // 随机选择两个不同的后端
        let idx1 = rng.gen_range(0..n);
        let mut idx2 = rng.gen_range(0..n);
        while idx2 == idx1 {
            idx2 = rng.gen_range(0..n);
        }

        let b1 = &self.backends[idx1];
        let b2 = &self.backends[idx2];

        // 选择负载较低的
        if b1.active_requests.load(Ordering::Relaxed)
            <= b2.active_requests.load(Ordering::Relaxed)
        {
            b1.clone()
        } else {
            b2.clone()
        }
    }
}
```

## 健康检查集成

### 主动健康检查

```rust
use tokio::time::{interval, Duration};

/// 健康检查管理器
pub struct HealthChecker {
    backends: Vec<Arc<HealthBackend>>,
    config: HealthCheckConfig,
}

pub struct HealthBackend {
    pub address: String,
    /// 是否健康
    pub healthy: AtomicBool,
    /// 连续失败次数
    pub consecutive_failures: AtomicU32,
    /// 连续成功次数
    pub consecutive_successes: AtomicU32,
}

pub struct HealthCheckConfig {
    /// 检查间隔
    pub interval: Duration,
    /// 检查超时
    pub timeout: Duration,
    /// 标记为不健康的阈值
    pub unhealthy_threshold: u32,
    /// 恢复健康的阈值
    pub healthy_threshold: u32,
    /// 检查路径
    pub check_path: String,
}

impl HealthChecker {
    pub async fn start(&self) {
        let mut interval = interval(self.config.interval);

        loop {
            interval.tick().await;

            let futures: Vec<_> = self.backends.iter()
                .map(|backend| self.check_backend(backend.clone()))
                .collect();

            futures::future::join_all(futures).await;
        }
    }

    async fn check_backend(&self, backend: Arc<HealthBackend>) {
        let result = self.perform_check(&backend).await;

        if result {
            // 成功
            backend.consecutive_failures.store(0, Ordering::Relaxed);
            let successes = backend.consecutive_successes.fetch_add(1, Ordering::Relaxed) + 1;

            if successes >= self.config.healthy_threshold {
                if !backend.healthy.swap(true, Ordering::Relaxed) {
                    tracing::info!(
                        address = %backend.address,
                        "Backend became healthy"
                    );
                }
            }
        } else {
            // 失败
            backend.consecutive_successes.store(0, Ordering::Relaxed);
            let failures = backend.consecutive_failures.fetch_add(1, Ordering::Relaxed) + 1;

            if failures >= self.config.unhealthy_threshold {
                if backend.healthy.swap(false, Ordering::Relaxed) {
                    tracing::warn!(
                        address = %backend.address,
                        failures = failures,
                        "Backend became unhealthy"
                    );
                }
            }
        }
    }

    async fn perform_check(&self, backend: &HealthBackend) -> bool {
        let url = format!("http://{}{}", backend.address, self.config.check_path);

        let result = tokio::time::timeout(
            self.config.timeout,
            reqwest::get(&url),
        ).await;

        match result {
            Ok(Ok(response)) => response.status().is_success(),
            _ => false,
        }
    }
}
```

### 被动健康检查

```rust
/// 被动健康检查（基于请求失败）
pub struct PassiveHealthCheck {
    backends: Vec<Arc<PassiveBackend>>,
    config: PassiveConfig,
}

pub struct PassiveBackend {
    pub address: String,
    pub healthy: AtomicBool,
    /// 滑动窗口内的失败次数
    pub failure_window: Mutex<VecDeque<Instant>>,
    /// 弹出时间
    pub ejected_until: Mutex<Option<Instant>>,
}

pub struct PassiveConfig {
    /// 窗口大小
    pub window: Duration,
    /// 失败阈值
    pub failure_threshold: usize,
    /// 弹出时间
    pub ejection_time: Duration,
    /// 最大弹出百分比
    pub max_ejection_percent: f64,
}

impl PassiveHealthCheck {
    /// 记录请求结果
    pub async fn record_result(&self, backend: &PassiveBackend, success: bool) {
        if success {
            return;
        }

        let now = Instant::now();
        let mut window = backend.failure_window.lock().await;

        // 清理过期记录
        while window.front().map_or(false, |&t| now - t > self.config.window) {
            window.pop_front();
        }

        // 添加新失败
        window.push_back(now);

        // 检查是否达到阈值
        if window.len() >= self.config.failure_threshold {
            if self.can_eject_more().await {
                self.eject(backend).await;
            }
        }
    }

    async fn eject(&self, backend: &PassiveBackend) {
        let until = Instant::now() + self.config.ejection_time;
        *backend.ejected_until.lock().await = Some(until);
        backend.healthy.store(false, Ordering::Relaxed);

        tracing::warn!(
            address = %backend.address,
            "Backend ejected due to failures"
        );
    }

    async fn can_eject_more(&self) -> bool {
        let total = self.backends.len();
        let unhealthy = self.backends.iter()
            .filter(|b| !b.healthy.load(Ordering::Relaxed))
            .count();

        (unhealthy as f64 / total as f64) < self.config.max_ejection_percent
    }
}
```

## 选择指南

### 算法比较

| 算法 | 复杂度 | 会话亲和 | 适用场景 |
|------|--------|----------|----------|
| 轮询 | O(1) | ❌ | 无状态服务 |
| 加权轮询 | O(1) | ❌ | 异构服务器 |
| 最少连接 | O(n) | ❌ | 长连接服务 |
| 一致性哈希 | O(log n) | ✅ | 缓存、有状态服务 |
| Maglev | O(1) | ✅ | L4 负载均衡 |
| P2C | O(1) | ❌ | 高性能场景 |

### 决策树

```
┌─────────────────────────────────────────────────────────────┐
│                    如何选择负载均衡算法？                     │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
            ┌─────────────────────────────┐
            │    需要会话亲和性吗？        │
            └─────────────────────────────┘
                    /              \
                  是                否
                  │                  │
                  ▼                  ▼
        ┌───────────────┐    ┌───────────────────┐
        │  一致性哈希    │    │  服务器能力相同吗？ │
        │  或 Maglev    │    └───────────────────┘
        └───────────────┘           /        \
                                  是          否
                                  │            │
                                  ▼            ▼
                         ┌────────────┐  ┌────────────┐
                         │ 连接是长   │  │ 加权轮询   │
                         │ 还是短？   │  │ 或加权最少 │
                         └────────────┘  │ 连接       │
                            /      \     └────────────┘
                          长        短
                          │          │
                          ▼          ▼
                   ┌──────────┐ ┌──────────┐
                   │最少连接  │ │轮询或P2C │
                   └──────────┘ └──────────┘
```

## 参考资源

### 论文
- [Maglev: A Fast and Reliable Software Network Load Balancer](https://research.google/pubs/pub44824/)
- [Consistent Hashing and Random Trees](https://www.cs.princeton.edu/courses/archive/fall09/cos518/papers/chash.pdf)

### 文档
- [Envoy 负载均衡器](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/load_balancers)
- [Nginx 负载均衡](https://docs.nginx.com/nginx/admin-guide/load-balancer/http-load-balancer/)

### 技术文章
- [ByteByteGo 负载均衡算法](https://blog.bytebytego.com/p/ep47-common-load-balancing-algorithms)
- [Round Robin vs Consistent Hashing](https://akashrajpurohit.com/blog/understanding-load-balancing-algorithms-roundrobin-and-consistent-hashing/)

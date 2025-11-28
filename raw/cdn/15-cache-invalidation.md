# CDN 缓存失效策略

本文档详细介绍 CDN 缓存失效（Cache Invalidation）的策略、模式和最佳实践。

## 概述

### 缓存失效的挑战

> "计算机科学中只有两件难事：缓存失效和命名。" — Phil Karlton

缓存失效是 CDN 运营中最复杂的问题之一：

```
┌─────────────────────────────────────────────────────────────┐
│                    缓存失效挑战                              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   1. 一致性 vs 性能                                          │
│      - 更频繁的失效 → 更高的源站负载                         │
│      - 更少的失效 → 可能提供过期内容                         │
│                                                              │
│   2. 分布式复杂性                                            │
│      - 全球数百个 PoP                                        │
│      - 网络延迟和分区                                        │
│      - 最终一致性                                            │
│                                                              │
│   3. 规模问题                                                │
│      - 数十亿缓存对象                                        │
│      - 每秒数百万请求                                        │
│      - 存储和带宽成本                                        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## 失效策略类型

### 1. 基于 TTL 的过期

最简单的失效策略，依赖 HTTP 缓存头：

```rust
/// TTL 缓存管理
pub struct TtlCache {
    storage: HashMap<String, CacheEntry>,
}

#[derive(Clone)]
pub struct CacheEntry {
    data: Bytes,
    created_at: Instant,
    /// 从 Cache-Control: max-age 或 Expires 头派生
    ttl: Duration,
    /// s-maxage 覆盖（共享缓存专用）
    s_maxage: Option<Duration>,
}

impl TtlCache {
    /// 检查条目是否过期
    pub fn is_fresh(&self, key: &str) -> bool {
        if let Some(entry) = self.storage.get(key) {
            let effective_ttl = entry.s_maxage.unwrap_or(entry.ttl);
            entry.created_at.elapsed() < effective_ttl
        } else {
            false
        }
    }

    /// 获取条目（仅当新鲜时）
    pub fn get(&self, key: &str) -> Option<&CacheEntry> {
        if self.is_fresh(key) {
            self.storage.get(key)
        } else {
            None
        }
    }
}
```

**Cache-Control 指令**：

```
Cache-Control: max-age=3600           # 浏览器和 CDN 缓存 1 小时
Cache-Control: s-maxage=86400         # CDN 缓存 1 天，覆盖 max-age
Cache-Control: public, max-age=31536000, immutable  # 不可变资源
Cache-Control: no-cache               # 必须重新验证
Cache-Control: no-store               # 禁止缓存
```

### 2. 主动清除（Purge）

立即从缓存中删除内容：

```rust
use std::sync::Arc;
use tokio::sync::broadcast;

/// 缓存清除管理器
pub struct PurgeManager {
    /// 本地缓存引用
    cache: Arc<Cache>,
    /// 清除事件广播
    purge_tx: broadcast::Sender<PurgeEvent>,
    /// 清除 API 速率限制
    rate_limiter: RateLimiter,
}

#[derive(Clone, Debug)]
pub enum PurgeEvent {
    /// 清除单个 URL
    Url(String),
    /// 清除 URL 前缀
    Prefix(String),
    /// 清除标签关联的内容
    Tag(String),
    /// 清除所有内容
    All,
}

impl PurgeManager {
    /// 清除单个 URL
    pub async fn purge_url(&self, url: &str) -> Result<PurgeResult> {
        // 速率限制检查
        self.rate_limiter.check()?;

        // 本地清除
        let removed = self.cache.remove(url).await;

        // 广播到其他节点
        let _ = self.purge_tx.send(PurgeEvent::Url(url.to_string()));

        Ok(PurgeResult {
            url: url.to_string(),
            removed,
            propagation_time: Duration::from_secs(10), // 估计传播时间
        })
    }

    /// 清除前缀匹配的所有 URL
    pub async fn purge_prefix(&self, prefix: &str) -> Result<PurgeResult> {
        self.rate_limiter.check()?;

        let count = self.cache.remove_by_prefix(prefix).await;

        let _ = self.purge_tx.send(PurgeEvent::Prefix(prefix.to_string()));

        Ok(PurgeResult {
            url: format!("{}*", prefix),
            removed: count > 0,
            propagation_time: Duration::from_secs(10),
        })
    }

    /// 基于标签清除
    pub async fn purge_by_tag(&self, tag: &str) -> Result<PurgeResult> {
        self.rate_limiter.check()?;

        let count = self.cache.remove_by_tag(tag).await;

        let _ = self.purge_tx.send(PurgeEvent::Tag(tag.to_string()));

        Ok(PurgeResult {
            url: format!("tag:{}", tag),
            removed: count > 0,
            propagation_time: Duration::from_secs(10),
        })
    }
}
```

### 3. 软清除（Soft Purge）

标记为过期但不立即删除，允许 stale-while-revalidate：

```rust
/// 软清除实现
pub struct SoftPurgeCache {
    storage: DashMap<String, SoftCacheEntry>,
}

pub struct SoftCacheEntry {
    data: Bytes,
    headers: HeaderMap,
    /// 原始 TTL
    ttl: Duration,
    /// 创建时间
    created_at: Instant,
    /// 软清除时间（如果已清除）
    soft_purged_at: Option<Instant>,
    /// stale-while-revalidate 窗口
    stale_while_revalidate: Duration,
}

impl SoftCacheEntry {
    /// 检查是否新鲜
    pub fn is_fresh(&self) -> bool {
        if self.soft_purged_at.is_some() {
            return false; // 已软清除
        }
        self.created_at.elapsed() < self.ttl
    }

    /// 检查是否可以在重新验证时提供
    pub fn can_serve_stale(&self) -> bool {
        if let Some(purged_at) = self.soft_purged_at {
            // 软清除后的 stale 窗口
            purged_at.elapsed() < self.stale_while_revalidate
        } else if self.created_at.elapsed() > self.ttl {
            // TTL 过期后的 stale 窗口
            self.created_at.elapsed() < self.ttl + self.stale_while_revalidate
        } else {
            false
        }
    }
}

impl SoftPurgeCache {
    /// 软清除 - 标记为过期但保留数据
    pub fn soft_purge(&self, key: &str) -> bool {
        if let Some(mut entry) = self.storage.get_mut(key) {
            entry.soft_purged_at = Some(Instant::now());
            true
        } else {
            false
        }
    }

    /// 获取条目（支持 stale 服务）
    pub async fn get_with_revalidation(
        &self,
        key: &str,
        revalidate_fn: impl Future<Output = Option<Bytes>>,
    ) -> Option<(Bytes, CacheStatus)> {
        if let Some(entry) = self.storage.get(key) {
            if entry.is_fresh() {
                return Some((entry.data.clone(), CacheStatus::Hit));
            }

            if entry.can_serve_stale() {
                // 后台重新验证
                let key = key.to_string();
                let cache = self.clone();
                tokio::spawn(async move {
                    if let Some(new_data) = revalidate_fn.await {
                        cache.update(&key, new_data);
                    }
                });

                return Some((entry.data.clone(), CacheStatus::Stale));
            }
        }

        None
    }
}

pub enum CacheStatus {
    Hit,
    Stale,
    Miss,
}
```

### 4. 标签失效（Surrogate Keys）

使用标签对相关内容进行分组失效：

```rust
/// 标签缓存系统
pub struct TaggedCache {
    /// 主缓存存储
    cache: DashMap<String, TaggedEntry>,
    /// 标签到 URL 的反向索引
    tag_index: DashMap<String, HashSet<String>>,
}

pub struct TaggedEntry {
    data: Bytes,
    headers: HeaderMap,
    /// 关联的标签
    tags: Vec<String>,
    created_at: Instant,
    ttl: Duration,
}

impl TaggedCache {
    /// 存储带标签的条目
    pub fn put(&self, url: &str, data: Bytes, headers: HeaderMap, tags: Vec<String>) {
        // 从 Surrogate-Key 头提取标签
        let all_tags = self.extract_tags(&headers, tags);

        // 更新标签索引
        for tag in &all_tags {
            self.tag_index
                .entry(tag.clone())
                .or_insert_with(HashSet::new)
                .insert(url.to_string());
        }

        let entry = TaggedEntry {
            data,
            headers,
            tags: all_tags,
            created_at: Instant::now(),
            ttl: self.compute_ttl(&headers),
        };

        self.cache.insert(url.to_string(), entry);
    }

    /// 按标签失效
    pub fn invalidate_by_tag(&self, tag: &str) -> usize {
        let mut count = 0;

        if let Some((_, urls)) = self.tag_index.remove(tag) {
            for url in urls {
                if let Some((_, entry)) = self.cache.remove(&url) {
                    // 从其他标签索引中移除
                    for other_tag in &entry.tags {
                        if other_tag != tag {
                            if let Some(mut urls) = self.tag_index.get_mut(other_tag) {
                                urls.remove(&url);
                            }
                        }
                    }
                    count += 1;
                }
            }
        }

        count
    }

    /// 从响应头提取标签
    fn extract_tags(&self, headers: &HeaderMap, extra_tags: Vec<String>) -> Vec<String> {
        let mut tags = extra_tags;

        // Surrogate-Key 头 (Fastly)
        if let Some(value) = headers.get("Surrogate-Key") {
            if let Ok(s) = value.to_str() {
                tags.extend(s.split_whitespace().map(String::from));
            }
        }

        // Cache-Tag 头 (Cloudflare)
        if let Some(value) = headers.get("Cache-Tag") {
            if let Ok(s) = value.to_str() {
                tags.extend(s.split(',').map(|s| s.trim().to_string()));
            }
        }

        tags.sort();
        tags.dedup();
        tags
    }
}
```

**使用示例**：

```
# 响应头设置标签
Surrogate-Key: product-123 category-electronics user-456
Cache-Tag: product-123, category-electronics

# 当产品更新时，清除所有相关页面
curl -X PURGE "https://api.cdn.com/purge/tag/product-123"
```

### 5. 版本化 URL（最佳实践）

避免失效问题的最佳方法：

```rust
/// 版本化资源管理
pub struct VersionedAssets {
    /// 内容哈希缓存
    hash_cache: DashMap<String, String>,
}

impl VersionedAssets {
    /// 生成版本化 URL
    pub fn versioned_url(&self, path: &str, content: &[u8]) -> String {
        // 计算内容哈希
        let hash = self.compute_hash(content);

        // 插入哈希到文件名
        // /static/app.js → /static/app.a1b2c3d4.js
        let (stem, ext) = self.split_extension(path);
        format!("{}.{}.{}", stem, &hash[..8], ext)
    }

    /// 生成 HTML 中的资源引用
    pub fn generate_asset_html(&self, assets: &[Asset]) -> String {
        let mut html = String::new();

        for asset in assets {
            let versioned = self.versioned_url(&asset.path, &asset.content);

            match asset.asset_type {
                AssetType::Js => {
                    html.push_str(&format!(
                        r#"<script src="{}" defer></script>"#,
                        versioned
                    ));
                }
                AssetType::Css => {
                    html.push_str(&format!(
                        r#"<link rel="stylesheet" href="{}">"#,
                        versioned
                    ));
                }
            }
        }

        html
    }

    fn compute_hash(&self, content: &[u8]) -> String {
        use sha2::{Sha256, Digest};
        let mut hasher = Sha256::new();
        hasher.update(content);
        hex::encode(hasher.finalize())
    }
}
```

**缓存策略**：

```
# 版本化资源（长期缓存）
Cache-Control: public, max-age=31536000, immutable

# HTML（短期或不缓存）
Cache-Control: no-cache
# 或
Cache-Control: max-age=60, stale-while-revalidate=86400
```

## RFC 9111 缓存控制

### stale-while-revalidate

```rust
/// stale-while-revalidate 实现
pub struct StaleWhileRevalidateCache {
    cache: Arc<DashMap<String, CacheEntry>>,
    http_client: Client,
}

#[derive(Clone)]
pub struct CacheEntry {
    response: CachedResponse,
    created_at: Instant,
    max_age: Duration,
    stale_while_revalidate: Duration,
    stale_if_error: Duration,
    /// 是否正在重新验证
    revalidating: Arc<AtomicBool>,
}

impl StaleWhileRevalidateCache {
    pub async fn get(&self, url: &str) -> Result<Response> {
        if let Some(entry) = self.cache.get(url) {
            let age = entry.created_at.elapsed();

            // 新鲜：直接返回
            if age < entry.max_age {
                return Ok(entry.response.clone().into_response());
            }

            // 在 stale-while-revalidate 窗口内
            if age < entry.max_age + entry.stale_while_revalidate {
                // 如果没有正在进行的重新验证，启动一个
                if !entry.revalidating.swap(true, Ordering::SeqCst) {
                    let url = url.to_string();
                    let cache = self.cache.clone();
                    let client = self.http_client.clone();

                    tokio::spawn(async move {
                        if let Ok(new_response) = client.get(&url).send().await {
                            // 更新缓存
                            let new_entry = CacheEntry::from_response(new_response);
                            cache.insert(url, new_entry);
                        }
                    });
                }

                // 返回过期内容
                return Ok(entry.response.clone().into_response());
            }
        }

        // 缓存未命中或过期太久，同步获取
        self.fetch_and_cache(url).await
    }
}
```

### stale-if-error

```rust
impl StaleWhileRevalidateCache {
    /// 带错误回退的获取
    pub async fn get_with_error_fallback(&self, url: &str) -> Result<Response> {
        // 先尝试正常获取
        match self.get(url).await {
            Ok(response) => Ok(response),
            Err(e) => {
                // 请求失败，尝试使用过期内容
                if let Some(entry) = self.cache.get(url) {
                    let age = entry.created_at.elapsed();

                    // 在 stale-if-error 窗口内
                    if age < entry.max_age + entry.stale_if_error {
                        tracing::warn!(
                            url = %url,
                            error = %e,
                            "Serving stale content due to error"
                        );
                        return Ok(entry.response.clone().into_response());
                    }
                }

                // 无法提供过期内容
                Err(e)
            }
        }
    }
}
```

## 分布式失效

### 全局清除传播

```rust
use tokio::sync::broadcast;
use std::time::Duration;

/// 分布式清除协调器
pub struct DistributedPurge {
    /// 本地缓存
    local_cache: Arc<Cache>,
    /// 其他 PoP 端点
    peer_endpoints: Vec<String>,
    /// HTTP 客户端
    client: Client,
    /// 清除确认超时
    confirmation_timeout: Duration,
}

impl DistributedPurge {
    /// 全局清除
    pub async fn global_purge(&self, event: PurgeEvent) -> PurgeReport {
        let start = Instant::now();

        // 1. 本地清除
        let local_result = self.local_purge(&event).await;

        // 2. 并行通知所有 peer
        let peer_results = self.notify_peers(&event).await;

        // 3. 生成报告
        PurgeReport {
            event,
            local_result,
            peer_results,
            total_time: start.elapsed(),
        }
    }

    async fn notify_peers(&self, event: &PurgeEvent) -> Vec<PeerPurgeResult> {
        let futures: Vec<_> = self.peer_endpoints.iter()
            .map(|endpoint| self.notify_peer(endpoint, event))
            .collect();

        futures::future::join_all(futures).await
    }

    async fn notify_peer(&self, endpoint: &str, event: &PurgeEvent) -> PeerPurgeResult {
        let url = format!("{}/internal/purge", endpoint);

        let result = tokio::time::timeout(
            self.confirmation_timeout,
            self.client.post(&url).json(event).send(),
        ).await;

        match result {
            Ok(Ok(response)) if response.status().is_success() => {
                PeerPurgeResult {
                    endpoint: endpoint.to_string(),
                    success: true,
                    latency: Some(response.elapsed()),
                    error: None,
                }
            }
            Ok(Ok(response)) => {
                PeerPurgeResult {
                    endpoint: endpoint.to_string(),
                    success: false,
                    latency: Some(response.elapsed()),
                    error: Some(format!("HTTP {}", response.status())),
                }
            }
            Ok(Err(e)) => {
                PeerPurgeResult {
                    endpoint: endpoint.to_string(),
                    success: false,
                    latency: None,
                    error: Some(e.to_string()),
                }
            }
            Err(_) => {
                PeerPurgeResult {
                    endpoint: endpoint.to_string(),
                    success: false,
                    latency: None,
                    error: Some("Timeout".to_string()),
                }
            }
        }
    }
}

#[derive(Debug)]
pub struct PurgeReport {
    pub event: PurgeEvent,
    pub local_result: LocalPurgeResult,
    pub peer_results: Vec<PeerPurgeResult>,
    pub total_time: Duration,
}

impl PurgeReport {
    pub fn success_rate(&self) -> f64 {
        let total = self.peer_results.len() + 1; // +1 for local
        let success = self.peer_results.iter().filter(|r| r.success).count()
            + if self.local_result.success { 1 } else { 0 };
        success as f64 / total as f64
    }
}
```

### 事件驱动失效

```rust
/// Webhook 触发的失效
pub struct WebhookPurgeHandler {
    cache: Arc<Cache>,
    purge_manager: Arc<PurgeManager>,
}

impl WebhookPurgeHandler {
    /// 处理 CMS webhook
    pub async fn handle_cms_webhook(&self, payload: CmsWebhook) -> Result<()> {
        match payload.event {
            CmsEvent::ContentUpdated { content_id, content_type } => {
                // 清除相关标签
                let tags = vec![
                    format!("content-{}", content_id),
                    format!("type-{}", content_type),
                ];

                for tag in tags {
                    self.purge_manager.purge_by_tag(&tag).await?;
                }
            }

            CmsEvent::ContentDeleted { content_id } => {
                self.purge_manager.purge_by_tag(&format!("content-{}", content_id)).await?;
            }

            CmsEvent::BulkUpdate { content_ids } => {
                // 批量清除
                for id in content_ids {
                    self.purge_manager.purge_by_tag(&format!("content-{}", id)).await?;
                }
            }
        }

        Ok(())
    }

    /// 处理电商 webhook
    pub async fn handle_ecommerce_webhook(&self, payload: EcommerceWebhook) -> Result<()> {
        match payload.event {
            EcommerceEvent::ProductUpdated { product_id, categories } => {
                // 清除产品页
                self.purge_manager.purge_by_tag(&format!("product-{}", product_id)).await?;

                // 清除分类页
                for category in categories {
                    self.purge_manager.purge_by_tag(&format!("category-{}", category)).await?;
                }

                // 清除首页（可能显示此产品）
                self.purge_manager.purge_by_tag("homepage").await?;
            }

            EcommerceEvent::InventoryChanged { product_id, in_stock } => {
                // 仅当库存状态改变时清除
                self.purge_manager.purge_by_tag(&format!("product-{}", product_id)).await?;
            }

            EcommerceEvent::PriceChanged { product_id } => {
                self.purge_manager.purge_by_tag(&format!("product-{}", product_id)).await?;
            }
        }

        Ok(())
    }
}
```

## CDN 提供商 API 示例

### Cloudflare

```rust
/// Cloudflare 清除 API
pub struct CloudflarePurge {
    zone_id: String,
    api_token: String,
    client: Client,
}

impl CloudflarePurge {
    const API_BASE: &'static str = "https://api.cloudflare.com/client/v4";

    /// 清除特定 URL
    pub async fn purge_urls(&self, urls: Vec<String>) -> Result<()> {
        let url = format!("{}/zones/{}/purge_cache", Self::API_BASE, self.zone_id);

        let response = self.client
            .post(&url)
            .header("Authorization", format!("Bearer {}", self.api_token))
            .json(&serde_json::json!({
                "files": urls
            }))
            .send()
            .await?;

        self.handle_response(response).await
    }

    /// 按标签清除
    pub async fn purge_tags(&self, tags: Vec<String>) -> Result<()> {
        let url = format!("{}/zones/{}/purge_cache", Self::API_BASE, self.zone_id);

        let response = self.client
            .post(&url)
            .header("Authorization", format!("Bearer {}", self.api_token))
            .json(&serde_json::json!({
                "tags": tags
            }))
            .send()
            .await?;

        self.handle_response(response).await
    }

    /// 清除所有
    pub async fn purge_everything(&self) -> Result<()> {
        let url = format!("{}/zones/{}/purge_cache", Self::API_BASE, self.zone_id);

        let response = self.client
            .post(&url)
            .header("Authorization", format!("Bearer {}", self.api_token))
            .json(&serde_json::json!({
                "purge_everything": true
            }))
            .send()
            .await?;

        self.handle_response(response).await
    }
}
```

### Fastly

```rust
/// Fastly 清除 API
pub struct FastlyPurge {
    service_id: String,
    api_key: String,
    client: Client,
}

impl FastlyPurge {
    /// 即时清除 URL
    pub async fn purge_url(&self, url: &str) -> Result<()> {
        let response = self.client
            .request(Method::from_bytes(b"PURGE").unwrap(), url)
            .header("Fastly-Key", &self.api_key)
            .send()
            .await?;

        self.handle_response(response).await
    }

    /// 软清除（标记为过期但可 stale 服务）
    pub async fn soft_purge_url(&self, url: &str) -> Result<()> {
        let response = self.client
            .request(Method::from_bytes(b"PURGE").unwrap(), url)
            .header("Fastly-Key", &self.api_key)
            .header("Fastly-Soft-Purge", "1")
            .send()
            .await?;

        self.handle_response(response).await
    }

    /// 按 Surrogate-Key 清除
    pub async fn purge_key(&self, key: &str) -> Result<()> {
        let url = format!(
            "https://api.fastly.com/service/{}/purge/{}",
            self.service_id, key
        );

        let response = self.client
            .post(&url)
            .header("Fastly-Key", &self.api_key)
            .send()
            .await?;

        self.handle_response(response).await
    }

    /// 批量按 Surrogate-Key 清除
    pub async fn purge_keys(&self, keys: Vec<String>) -> Result<()> {
        let url = format!(
            "https://api.fastly.com/service/{}/purge",
            self.service_id
        );

        let response = self.client
            .post(&url)
            .header("Fastly-Key", &self.api_key)
            .json(&serde_json::json!({
                "surrogate_keys": keys
            }))
            .send()
            .await?;

        self.handle_response(response).await
    }
}
```

## 最佳实践

### 1. 分层 TTL 策略

```rust
/// 按内容类型设置 TTL
pub fn cache_control_for_content_type(content_type: &str, path: &str) -> String {
    match content_type {
        // 静态资源（版本化）
        _ if path.contains(".") && is_hashed_filename(path) => {
            "public, max-age=31536000, immutable".to_string()
        }

        // JavaScript/CSS（未版本化）
        "application/javascript" | "text/css" => {
            "public, max-age=86400, stale-while-revalidate=604800".to_string()
        }

        // 图片
        "image/png" | "image/jpeg" | "image/webp" | "image/svg+xml" => {
            "public, max-age=604800, stale-while-revalidate=86400".to_string()
        }

        // 字体
        "font/woff2" | "font/woff" => {
            "public, max-age=31536000, immutable".to_string()
        }

        // HTML
        "text/html" => {
            "public, max-age=60, stale-while-revalidate=3600, stale-if-error=86400".to_string()
        }

        // API 响应
        "application/json" => {
            "public, max-age=10, stale-while-revalidate=60".to_string()
        }

        // 默认
        _ => {
            "public, max-age=3600".to_string()
        }
    }
}

fn is_hashed_filename(path: &str) -> bool {
    // 检查是否包含类似 .a1b2c3d4. 的哈希模式
    let re = regex::Regex::new(r"\.[a-f0-9]{8,}\.\w+$").unwrap();
    re.is_match(path)
}
```

### 2. 避免过度清除

```rust
/// 智能清除决策
pub struct SmartPurger {
    purge_log: DashMap<String, Vec<Instant>>,
    /// 短时间内的最大清除次数
    max_purges_per_minute: usize,
}

impl SmartPurger {
    /// 决定是否应该清除
    pub fn should_purge(&self, key: &str) -> PurgeDecision {
        let now = Instant::now();
        let one_minute_ago = now - Duration::from_secs(60);

        if let Some(mut history) = self.purge_log.get_mut(key) {
            // 清理旧记录
            history.retain(|&t| t > one_minute_ago);

            if history.len() >= self.max_purges_per_minute {
                // 清除过于频繁
                return PurgeDecision::Throttled {
                    reason: format!(
                        "Already purged {} times in the last minute",
                        history.len()
                    ),
                    retry_after: Duration::from_secs(60),
                };
            }

            history.push(now);
        } else {
            self.purge_log.insert(key.to_string(), vec![now]);
        }

        PurgeDecision::Proceed
    }
}

pub enum PurgeDecision {
    Proceed,
    Throttled { reason: String, retry_after: Duration },
}
```

### 3. 监控和告警

```rust
/// 清除指标
pub struct PurgeMetrics {
    purges_total: Counter,
    purges_by_type: CounterVec,
    purge_latency: Histogram,
    purge_failures: Counter,
    propagation_time: Histogram,
}

impl PurgeMetrics {
    pub fn record_purge(&self, event: &PurgeEvent, duration: Duration, success: bool) {
        self.purges_total.inc();

        let event_type = match event {
            PurgeEvent::Url(_) => "url",
            PurgeEvent::Prefix(_) => "prefix",
            PurgeEvent::Tag(_) => "tag",
            PurgeEvent::All => "all",
        };
        self.purges_by_type.with_label_values(&[event_type]).inc();

        self.purge_latency.observe(duration.as_secs_f64());

        if !success {
            self.purge_failures.inc();
        }
    }
}
```

## 参考资源

### RFC 和标准
- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html)
- [RFC 5861: HTTP Cache-Control Extensions for Stale Content](https://datatracker.ietf.org/doc/html/rfc5861)

### CDN 文档
- [Google Cloud CDN Cache Invalidation](https://cloud.google.com/cdn/docs/cache-invalidation-overview)
- [Cloudflare Purge API](https://developers.cloudflare.com/cache/how-to/purge-cache/)
- [Fastly Purging](https://docs.fastly.com/en/guides/purging)

### 技术文章
- [CDN Cache Mastery (DEV Community)](https://dev.to/t2c/cdn-cache-mastery-an-engineers-checklist-you-can-ship-with-5078)
- [Cache Invalidation Strategies (ioriver.io)](https://www.ioriver.io/terms/cache-invalidation)
- [Understanding stale-while-revalidate (DebugBear)](https://www.debugbear.com/docs/stale-while-revalidate)

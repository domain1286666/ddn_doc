# TLS 1.3 与 SSL Termination 优化

本文档详细介绍 CDN 环境中的 TLS/SSL 优化策略和最佳实践。

## TLS 1.3 概述

### 协议演进

```
TLS 1.2                              TLS 1.3
┌─────────────────────────────┐     ┌─────────────────────────────┐
│ 客户端                       │     │ 客户端                       │
│      ──── ClientHello ────→ │     │      ──── ClientHello ────→ │
│      ←─── ServerHello ────  │     │           + KeyShare        │
│      ←─── Certificate ────  │     │      ←─── ServerHello ────  │
│      ←─── ServerKeyExchange │     │           + KeyShare        │
│      ←─── ServerHelloDone ─ │     │      ←─── Certificate ────  │
│      ──── ClientKeyExchange │     │      ←─── Finished ────     │
│      ──── ChangeCipherSpec  │     │      ──── Finished ────→    │
│      ──── Finished ────→    │     │                              │
│      ←─── ChangeCipherSpec  │     │      应用数据开始             │
│      ←─── Finished ────     │     │                              │
│                              │     │                              │
│ 2-RTT 握手                   │     │ 1-RTT 握手                   │
└─────────────────────────────┘     └─────────────────────────────┘
```

### TLS 1.3 主要改进

| 特性 | TLS 1.2 | TLS 1.3 |
|------|---------|---------|
| 握手往返 | 2-RTT | 1-RTT |
| 恢复握手 | 1-RTT | 0-RTT |
| 密钥交换 | RSA, DH, ECDH | 仅 ECDHE, DHE |
| 密码套件 | 多种组合 | 精简为 5 个 |
| 前向保密 | 可选 | 强制 |
| 0-RTT | 不支持 | 支持 |

### TLS 1.3 密码套件

```rust
/// TLS 1.3 支持的密码套件
pub const TLS13_CIPHER_SUITES: &[&str] = &[
    "TLS_AES_256_GCM_SHA384",        // 首选
    "TLS_AES_128_GCM_SHA256",        // 广泛支持
    "TLS_CHACHA20_POLY1305_SHA256",  // 移动设备优化
    "TLS_AES_128_CCM_SHA256",        // IoT 设备
    "TLS_AES_128_CCM_8_SHA256",      // 受限环境
];
```

## CDN SSL Termination

### 架构模式

```
┌─────────────────────────────────────────────────────────────────┐
│                     SSL Termination 模式                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  模式 1: 边缘终止                                                 │
│  ┌─────────┐        ┌─────────┐        ┌─────────┐             │
│  │  客户端  │──TLS──→│  边缘   │──HTTP──→│  源站   │             │
│  └─────────┘        └─────────┘        └─────────┘             │
│  优点: 源站简单，边缘缓存有效                                      │
│  缺点: 边缘到源站不加密                                           │
│                                                                  │
│  模式 2: 端到端加密                                               │
│  ┌─────────┐        ┌─────────┐        ┌─────────┐             │
│  │  客户端  │──TLS──→│  边缘   │──TLS──→│  源站   │             │
│  └─────────┘        └─────────┘        └─────────┘             │
│  优点: 完全加密                                                  │
│  缺点: 双重 TLS 开销                                             │
│                                                                  │
│  模式 3: 重新加密                                                │
│  ┌─────────┐        ┌─────────┐        ┌─────────┐             │
│  │  客户端  │──TLS1──→│  边缘   │──TLS2──→│  源站   │             │
│  └─────────┘        └─────────┘        └─────────┘             │
│  优点: 可检查流量，独立证书管理                                    │
│  缺点: 最高开销                                                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Rust TLS 终止实现

```rust
use tokio::net::TcpListener;
use tokio_rustls::TlsAcceptor;
use rustls::{ServerConfig, Certificate, PrivateKey};
use std::sync::Arc;

/// TLS 终止代理
pub struct TlsTerminator {
    acceptor: TlsAcceptor,
    config: TerminatorConfig,
}

pub struct TerminatorConfig {
    /// 会话缓存大小
    pub session_cache_size: usize,
    /// 会话超时
    pub session_timeout: Duration,
    /// OCSP Stapling
    pub ocsp_stapling: bool,
    /// ALPN 协议
    pub alpn_protocols: Vec<String>,
}

impl TlsTerminator {
    pub fn new(
        cert_chain: Vec<Certificate>,
        private_key: PrivateKey,
        config: TerminatorConfig,
    ) -> Result<Self> {
        let mut server_config = ServerConfig::builder()
            .with_safe_defaults()
            .with_no_client_auth()
            .with_single_cert(cert_chain, private_key)?;

        // 配置会话恢复
        server_config.session_storage = rustls::server::ServerSessionMemoryCache::new(
            config.session_cache_size
        );

        // 配置 ALPN
        server_config.alpn_protocols = config.alpn_protocols
            .iter()
            .map(|s| s.as_bytes().to_vec())
            .collect();

        // 配置 TLS 1.3 0-RTT（谨慎使用）
        server_config.max_early_data_size = 16384;

        Ok(Self {
            acceptor: TlsAcceptor::from(Arc::new(server_config)),
            config,
        })
    }

    pub async fn accept(&self, stream: TcpStream) -> Result<TlsStream<TcpStream>> {
        self.acceptor.accept(stream).await.map_err(Into::into)
    }

    /// 运行 TLS 终止代理
    pub async fn run(&self, bind_addr: &str) -> Result<()> {
        let listener = TcpListener::bind(bind_addr).await?;
        println!("TLS terminator listening on {}", bind_addr);

        loop {
            let (stream, addr) = listener.accept().await?;
            let acceptor = self.acceptor.clone();

            tokio::spawn(async move {
                match acceptor.accept(stream).await {
                    Ok(tls_stream) => {
                        // 处理已解密的连接
                        handle_connection(tls_stream, addr).await;
                    }
                    Err(e) => {
                        tracing::warn!(
                            addr = %addr,
                            error = %e,
                            "TLS handshake failed"
                        );
                    }
                }
            });
        }
    }
}
```

## 性能优化

### 1. 会话恢复

```rust
/// TLS 会话缓存
pub struct SessionCache {
    cache: Arc<DashMap<Vec<u8>, SessionData>>,
    max_entries: usize,
    ttl: Duration,
}

struct SessionData {
    data: Vec<u8>,
    created_at: Instant,
}

impl SessionCache {
    pub fn new(max_entries: usize, ttl: Duration) -> Self {
        Self {
            cache: Arc::new(DashMap::new()),
            max_entries,
            ttl,
        }
    }

    pub fn get(&self, session_id: &[u8]) -> Option<Vec<u8>> {
        self.cache.get(session_id)
            .filter(|entry| entry.created_at.elapsed() < self.ttl)
            .map(|entry| entry.data.clone())
    }

    pub fn put(&self, session_id: Vec<u8>, data: Vec<u8>) {
        // 检查容量
        if self.cache.len() >= self.max_entries {
            self.evict_oldest();
        }

        self.cache.insert(session_id, SessionData {
            data,
            created_at: Instant::now(),
        });
    }

    fn evict_oldest(&self) {
        if let Some(oldest) = self.cache.iter()
            .min_by_key(|entry| entry.created_at)
        {
            self.cache.remove(oldest.key());
        }
    }
}

/// 实现 rustls 会话存储 trait
impl rustls::server::StoresServerSessions for SessionCache {
    fn put(&self, key: Vec<u8>, value: Vec<u8>) -> bool {
        SessionCache::put(self, key, value);
        true
    }

    fn get(&self, key: &[u8]) -> Option<Vec<u8>> {
        SessionCache::get(self, key)
    }

    fn take(&self, key: &[u8]) -> Option<Vec<u8>> {
        self.cache.remove(key).map(|(_, v)| v.data)
    }

    fn can_cache(&self) -> bool {
        true
    }
}
```

### 2. OCSP Stapling

```rust
use tokio::time::{interval, Duration};

/// OCSP Stapling 管理器
pub struct OcspStapler {
    /// 当前 OCSP 响应
    response: Arc<RwLock<Option<Vec<u8>>>>,
    /// 证书链
    cert_chain: Vec<Certificate>,
    /// OCSP 响应器 URL
    ocsp_responder: String,
    /// HTTP 客户端
    client: Client,
}

impl OcspStapler {
    pub fn new(cert_chain: Vec<Certificate>, ocsp_responder: String) -> Self {
        Self {
            response: Arc::new(RwLock::new(None)),
            cert_chain,
            ocsp_responder,
            client: Client::new(),
        }
    }

    /// 启动后台更新任务
    pub fn start_refresh_task(self: Arc<Self>) {
        tokio::spawn(async move {
            // 初始获取
            self.refresh_ocsp().await;

            // 定期更新（每小时）
            let mut interval = interval(Duration::from_secs(3600));
            loop {
                interval.tick().await;
                self.refresh_ocsp().await;
            }
        });
    }

    async fn refresh_ocsp(&self) {
        match self.fetch_ocsp_response().await {
            Ok(response) => {
                *self.response.write().await = Some(response);
                tracing::info!("OCSP response refreshed");
            }
            Err(e) => {
                tracing::error!(error = %e, "Failed to refresh OCSP response");
            }
        }
    }

    async fn fetch_ocsp_response(&self) -> Result<Vec<u8>> {
        // 构建 OCSP 请求
        let ocsp_request = self.build_ocsp_request()?;

        // 发送请求
        let response = self.client
            .post(&self.ocsp_responder)
            .header("Content-Type", "application/ocsp-request")
            .body(ocsp_request)
            .send()
            .await?;

        if !response.status().is_success() {
            return Err(anyhow::anyhow!("OCSP responder returned {}", response.status()));
        }

        let body = response.bytes().await?;
        Ok(body.to_vec())
    }

    /// 获取当前 OCSP 响应用于 stapling
    pub async fn get_response(&self) -> Option<Vec<u8>> {
        self.response.read().await.clone()
    }
}
```

### 3. 密码套件优化

```rust
/// 优化的密码套件配置
pub fn optimized_cipher_config() -> rustls::ServerConfig {
    use rustls::cipher_suite::*;

    let cipher_suites = vec![
        // TLS 1.3 - 按性能排序
        TLS13_AES_128_GCM_SHA256,        // 最佳平衡
        TLS13_AES_256_GCM_SHA384,        // 更高安全性
        TLS13_CHACHA20_POLY1305_SHA256,  // 无 AES-NI 时更快

        // TLS 1.2 兼容（如需要）
        TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,
        TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,
        TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256,
    ];

    rustls::ServerConfig::builder()
        .with_cipher_suites(&cipher_suites)
        .with_safe_default_kx_groups()
        .with_protocol_versions(&[
            &rustls::version::TLS13,
            &rustls::version::TLS12,
        ])
        .unwrap()
        .with_no_client_auth()
        // ... 继续配置
}

/// 检测硬件加速支持
pub fn detect_aes_ni() -> bool {
    #[cfg(target_arch = "x86_64")]
    {
        is_x86_feature_detected!("aes")
    }
    #[cfg(target_arch = "aarch64")]
    {
        // ARM 通常有硬件 AES
        true
    }
    #[cfg(not(any(target_arch = "x86_64", target_arch = "aarch64")))]
    {
        false
    }
}

/// 根据硬件选择最优密码套件
pub fn hardware_optimized_ciphers() -> Vec<rustls::SupportedCipherSuite> {
    use rustls::cipher_suite::*;

    if detect_aes_ni() {
        // 有 AES 硬件加速，优先 AES-GCM
        vec![
            TLS13_AES_128_GCM_SHA256,
            TLS13_AES_256_GCM_SHA384,
            TLS13_CHACHA20_POLY1305_SHA256,
        ]
    } else {
        // 无 AES 硬件，ChaCha20 更快
        vec![
            TLS13_CHACHA20_POLY1305_SHA256,
            TLS13_AES_128_GCM_SHA256,
            TLS13_AES_256_GCM_SHA384,
        ]
    }
}
```

### 4. 0-RTT 早期数据

```rust
/// 0-RTT 配置和处理
pub struct ZeroRttConfig {
    /// 最大早期数据大小
    max_early_data: u32,
    /// 是否接受早期数据
    accept_early_data: bool,
    /// 重放保护
    anti_replay: Arc<AntiReplay>,
}

/// 重放攻击保护
pub struct AntiReplay {
    /// 已见的客户端随机数
    seen_randoms: DashSet<[u8; 32]>,
    /// 时间窗口
    window: Duration,
}

impl AntiReplay {
    pub fn check(&self, client_random: &[u8; 32]) -> bool {
        if self.seen_randoms.contains(client_random) {
            // 重放检测
            return false;
        }

        self.seen_randoms.insert(*client_random);
        true
    }

    /// 清理过期条目
    pub fn cleanup(&self) {
        // 定期清理实现
    }
}

/// 处理 0-RTT 请求
pub async fn handle_early_data(
    stream: &mut TlsStream<TcpStream>,
    config: &ZeroRttConfig,
) -> Result<Option<Request>> {
    // 检查是否有早期数据
    let early_data = match stream.early_data() {
        Some(data) => data,
        None => return Ok(None),
    };

    // 读取早期数据
    let mut buf = vec![0u8; config.max_early_data as usize];
    let n = early_data.read(&mut buf).await?;

    if n == 0 {
        return Ok(None);
    }

    // 解析请求
    let request = parse_http_request(&buf[..n])?;

    // 安全检查：0-RTT 只应用于幂等请求
    if !is_safe_for_early_data(&request) {
        tracing::warn!("Rejecting non-idempotent request in 0-RTT");
        return Ok(None);
    }

    Ok(Some(request))
}

fn is_safe_for_early_data(request: &Request) -> bool {
    // 只有 GET 和 HEAD 是安全的
    matches!(request.method(), &Method::GET | &Method::HEAD)
}
```

## 证书管理

### 自动证书续期（ACME）

```rust
use acme_lib::{Account, Directory, DirectoryUrl};

/// ACME 证书管理器
pub struct AcmeCertManager {
    account: Account,
    domains: Vec<String>,
    /// 证书存储路径
    cert_path: PathBuf,
    /// 私钥存储路径
    key_path: PathBuf,
}

impl AcmeCertManager {
    pub async fn new(
        email: &str,
        domains: Vec<String>,
        staging: bool,
    ) -> Result<Self> {
        let url = if staging {
            DirectoryUrl::LetsEncryptStaging
        } else {
            DirectoryUrl::LetsEncrypt
        };

        let dir = Directory::fetch(url)?;
        let account = dir.account(email)?;

        Ok(Self {
            account,
            domains,
            cert_path: PathBuf::from("/etc/ssl/certs/server.crt"),
            key_path: PathBuf::from("/etc/ssl/private/server.key"),
        })
    }

    /// 获取或续期证书
    pub async fn ensure_certificate(&self) -> Result<(Vec<Certificate>, PrivateKey)> {
        // 检查现有证书
        if let Ok((cert, key)) = self.load_existing_certificate().await {
            if !self.is_near_expiry(&cert) {
                return Ok((cert, key));
            }
        }

        // 需要获取/续期证书
        self.obtain_certificate().await
    }

    async fn obtain_certificate(&self) -> Result<(Vec<Certificate>, PrivateKey)> {
        // 创建订单
        let mut order = self.account.new_order(
            &self.domains.iter().map(|s| s.as_str()).collect::<Vec<_>>()
        )?;

        // 完成 HTTP-01 验证
        for auth in order.authorizations()? {
            let challenge = auth.http_challenge()?;

            // 设置验证响应
            self.setup_http_challenge(&challenge).await?;

            // 验证
            challenge.validate(5000)?;
        }

        // 生成私钥
        let pkey = acme_lib::create_p384_key();

        // 完成订单
        order.finalize(&pkey)?;

        // 下载证书
        let cert = order.download_cert()?;

        // 保存
        self.save_certificate(&cert, &pkey).await?;

        // 转换格式
        self.parse_certificate(&cert, &pkey)
    }

    fn is_near_expiry(&self, cert: &[Certificate]) -> bool {
        // 检查证书是否在 30 天内过期
        // 实际实现需要解析 X.509 证书
        false
    }

    /// 启动自动续期任务
    pub fn start_renewal_task(self: Arc<Self>) {
        tokio::spawn(async move {
            let mut interval = tokio::time::interval(Duration::from_secs(86400)); // 每天检查

            loop {
                interval.tick().await;

                match self.ensure_certificate().await {
                    Ok(_) => tracing::info!("Certificate check/renewal successful"),
                    Err(e) => tracing::error!(error = %e, "Certificate renewal failed"),
                }
            }
        });
    }
}
```

### 多域名和通配符证书

```rust
/// SNI 多证书管理
pub struct SniResolver {
    /// 域名到证书的映射
    certs: DashMap<String, Arc<CertifiedKey>>,
    /// 默认证书
    default: Arc<CertifiedKey>,
}

impl SniResolver {
    pub fn new(default_cert: CertifiedKey) -> Self {
        Self {
            certs: DashMap::new(),
            default: Arc::new(default_cert),
        }
    }

    /// 添加域名证书
    pub fn add_cert(&self, domain: &str, cert: CertifiedKey) {
        self.certs.insert(domain.to_lowercase(), Arc::new(cert));
    }

    /// 添加通配符证书
    pub fn add_wildcard_cert(&self, base_domain: &str, cert: CertifiedKey) {
        let key = format!("*.{}", base_domain.to_lowercase());
        self.certs.insert(key, Arc::new(cert));
    }

    /// 查找证书
    fn find_cert(&self, server_name: &str) -> Option<Arc<CertifiedKey>> {
        let name = server_name.to_lowercase();

        // 精确匹配
        if let Some(cert) = self.certs.get(&name) {
            return Some(cert.clone());
        }

        // 通配符匹配
        if let Some(dot_pos) = name.find('.') {
            let wildcard = format!("*.{}", &name[dot_pos + 1..]);
            if let Some(cert) = self.certs.get(&wildcard) {
                return Some(cert.clone());
            }
        }

        None
    }
}

impl rustls::server::ResolvesServerCert for SniResolver {
    fn resolve(
        &self,
        client_hello: rustls::server::ClientHello<'_>,
    ) -> Option<Arc<CertifiedKey>> {
        match client_hello.server_name() {
            Some(name) => self.find_cert(name).or_else(|| Some(self.default.clone())),
            None => Some(self.default.clone()),
        }
    }
}
```

## 性能监控

### TLS 握手指标

```rust
use prometheus::{Counter, Histogram, CounterVec};

/// TLS 性能指标
pub struct TlsMetrics {
    /// 握手总数
    handshakes_total: Counter,
    /// 按版本分类的握手
    handshakes_by_version: CounterVec,
    /// 握手耗时
    handshake_duration: Histogram,
    /// 握手失败
    handshake_failures: CounterVec,
    /// 会话恢复
    session_resumptions: Counter,
    /// 0-RTT 使用
    zero_rtt_attempts: Counter,
    zero_rtt_accepted: Counter,
}

impl TlsMetrics {
    pub fn record_handshake(
        &self,
        version: &str,
        duration: Duration,
        resumed: bool,
        early_data: bool,
    ) {
        self.handshakes_total.inc();
        self.handshakes_by_version.with_label_values(&[version]).inc();
        self.handshake_duration.observe(duration.as_secs_f64());

        if resumed {
            self.session_resumptions.inc();
        }

        if early_data {
            self.zero_rtt_accepted.inc();
        }
    }

    pub fn record_failure(&self, reason: &str) {
        self.handshake_failures.with_label_values(&[reason]).inc();
    }
}

/// 握手计时包装器
pub struct TimedHandshake<'a> {
    metrics: &'a TlsMetrics,
    start: Instant,
}

impl<'a> TimedHandshake<'a> {
    pub fn new(metrics: &'a TlsMetrics) -> Self {
        Self {
            metrics,
            start: Instant::now(),
        }
    }

    pub fn complete(self, version: &str, resumed: bool, early_data: bool) {
        self.metrics.record_handshake(
            version,
            self.start.elapsed(),
            resumed,
            early_data,
        );
    }

    pub fn fail(self, reason: &str) {
        self.metrics.record_failure(reason);
    }
}
```

### SSL Labs 评级优化

```rust
/// 达到 SSL Labs A+ 评级的配置
pub fn ssl_labs_a_plus_config() -> rustls::ServerConfig {
    use rustls::cipher_suite::*;

    // 只允许强密码套件
    let cipher_suites = vec![
        // TLS 1.3
        TLS13_AES_256_GCM_SHA384,
        TLS13_AES_128_GCM_SHA256,
        TLS13_CHACHA20_POLY1305_SHA256,
        // TLS 1.2 (仅 ECDHE + AEAD)
        TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,
        TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,
        TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256,
    ];

    // 只允许强椭圆曲线
    let kx_groups = vec![
        rustls::kx_group::X25519,
        rustls::kx_group::SECP384R1,
        rustls::kx_group::SECP256R1,
    ];

    rustls::ServerConfig::builder()
        .with_cipher_suites(&cipher_suites)
        .with_kx_groups(&kx_groups)
        .with_protocol_versions(&[
            &rustls::version::TLS13,
            &rustls::version::TLS12,
        ])
        .unwrap()
        .with_no_client_auth()
        // ... 继续配置
}

/// 安全响应头
pub fn security_headers() -> HeaderMap {
    let mut headers = HeaderMap::new();

    // HSTS (HTTP Strict Transport Security)
    headers.insert(
        "Strict-Transport-Security",
        "max-age=31536000; includeSubDomains; preload".parse().unwrap(),
    );

    // 其他安全头
    headers.insert("X-Content-Type-Options", "nosniff".parse().unwrap());
    headers.insert("X-Frame-Options", "DENY".parse().unwrap());
    headers.insert("X-XSS-Protection", "1; mode=block".parse().unwrap());

    headers
}
```

## CDN 特定优化

### 边缘 TLS 终止

```rust
/// CDN 边缘 TLS 配置
pub struct EdgeTlsConfig {
    /// 会话票据密钥（跨 PoP 共享）
    ticket_keys: Arc<RwLock<Vec<SessionTicketKey>>>,
    /// 证书解析器
    cert_resolver: Arc<SniResolver>,
    /// OCSP 响应缓存
    ocsp_cache: Arc<OcspCache>,
}

impl EdgeTlsConfig {
    /// 配置跨 PoP 会话恢复
    pub fn with_distributed_sessions(mut self, key_server: &str) -> Self {
        // 从中央服务器获取会话票据密钥
        let keys = self.ticket_keys.clone();
        let server = key_server.to_string();

        tokio::spawn(async move {
            let mut interval = tokio::time::interval(Duration::from_secs(3600));

            loop {
                interval.tick().await;

                if let Ok(new_keys) = fetch_ticket_keys(&server).await {
                    *keys.write().await = new_keys;
                    tracing::info!("Session ticket keys rotated");
                }
            }
        });

        self
    }
}

/// 跨 PoP 会话票据密钥分发
pub struct SessionTicketKeyDistributor {
    /// 当前密钥
    current: SessionTicketKey,
    /// 历史密钥（用于解密旧票据）
    previous: Vec<SessionTicketKey>,
    /// 密钥生成时间
    generated_at: Instant,
}

impl SessionTicketKeyDistributor {
    /// 生成新密钥
    pub fn rotate(&mut self) {
        let new_key = SessionTicketKey::generate();

        // 保留旧密钥用于解密
        self.previous.insert(0, std::mem::replace(&mut self.current, new_key));

        // 只保留最近 2 个旧密钥
        self.previous.truncate(2);

        self.generated_at = Instant::now();
    }

    /// 检查是否需要轮换
    pub fn needs_rotation(&self) -> bool {
        self.generated_at.elapsed() > Duration::from_secs(3600)
    }
}
```

### TCP Fast Open + TLS

```rust
#[cfg(target_os = "linux")]
pub fn enable_tcp_fast_open(listener: &TcpListener) -> std::io::Result<()> {
    use std::os::unix::io::AsRawFd;

    let fd = listener.as_raw_fd();

    // 启用 TFO
    let enable: libc::c_int = 5; // 队列长度
    unsafe {
        let ret = libc::setsockopt(
            fd,
            libc::IPPROTO_TCP,
            libc::TCP_FASTOPEN,
            &enable as *const _ as *const libc::c_void,
            std::mem::size_of_val(&enable) as libc::socklen_t,
        );

        if ret != 0 {
            return Err(std::io::Error::last_os_error());
        }
    }

    Ok(())
}
```

## 最佳实践总结

### 性能清单

```markdown
□ 使用 TLS 1.3 作为首选协议
□ 启用会话恢复（会话票据）
□ 配置 OCSP Stapling
□ 使用 ECDSA 证书（比 RSA 更快）
□ 选择合适的密码套件（考虑硬件加速）
□ 考虑启用 0-RTT（仅限幂等请求）
□ 使用 TCP Fast Open
□ 启用 HTTP/2 和 HTTP/3
□ 配置适当的会话缓存大小
```

### 安全清单

```markdown
□ 禁用 TLS 1.0 和 1.1
□ 禁用弱密码套件
□ 启用前向保密（PFS）
□ 配置 HSTS
□ 实现证书自动续期
□ 监控证书过期
□ 实现 0-RTT 重放保护
□ 定期轮换会话票据密钥
```

## 参考资源

### 工具和测试
- [Is TLS Fast Yet?](https://istlsfastyet.com/)
- [SSL Labs Server Test](https://www.ssllabs.com/ssltest/)

### 文档
- [TLS 1.3 RFC 8446](https://www.rfc-editor.org/rfc/rfc8446)
- [rustls 文档](https://docs.rs/rustls)
- [Cloudflare TLS 博客](https://blog.cloudflare.com/tag/tls/)

### 技术文章
- [TLS Termination 解释 (ioriver.io)](https://www.ioriver.io/terms/tls-termination)
- [CDN SSL/TLS 握手优化 (Meegle)](https://www.meegle.com/en_us/topics/content-delivery-network/cdn-ssl_tls-handshake-optimization)
- [TLS 1.3 性能优化 (ThousandEyes)](https://www.thousandeyes.com/blog/optimizing-web-performance-tls-1-3)

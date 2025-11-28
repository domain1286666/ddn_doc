# 网络编程知识库 - 索引和资源汇总

## 文档结构

本知识库包含以下文档：

### 摘要文档 (docs/)

| 文件 | 主题 | 描述 |
|------|------|------|
| 01-tokio-tutorial.md | Tokio | Rust 异步运行时完整教程 |
| 02-hyper-guide.md | Hyper | Rust HTTP 库指南 |
| 03-openssl-documentation.md | OpenSSL | TLS/SSL 和密码学库文档 |
| 04-http1x-rfc9110-9112.md | HTTP/1.x | HTTP 语义和 HTTP/1.1 规范 |
| 05-http2-rfc9113.md | HTTP/2 | HTTP/2 协议规范 |
| 06-pingora-framework.md | Pingora | Cloudflare 代理框架 |
| 07-http3-rfc9114.md | HTTP/3 | HTTP/3 和 QPACK 规范 |
| 08-quinn-quic.md | Quinn | Rust QUIC 实现 |

### 原始文档 (docs/raw/)

```
raw/
├── pingora/          # 17 个文档 - 完整用户指南
├── tokio/            # 11 个文档 - 完整教程
├── hyper/            # 4 个文档 - 服务器和客户端指南
├── quinn/            # 4 个文档 - QUIC 实现指南
├── http-rfc/         # 7 个文档 - HTTP RFC 规范
├── cdn/              # 18 个文档 - CDN 技术原理 + 系统设计 + 高级主题
└── rust-libs/        # 11 个文档 - Rust 网络库参考
```

### CDN 专题文档 (docs/raw/cdn/)

| 文件 | 主题 | 描述 |
|------|------|------|
| 01-cloudflare-cdn-architecture.md | Cloudflare | CDN 架构概述 |
| 02-varnish-cache.md | Varnish | 缓存服务器配置 |
| 03-nginx-caching-proxy.md | NGINX | 缓存代理配置 |
| 04-fastly-vcl-edge.md | Fastly | VCL 边缘编程 |
| 05-cdn-fundamentals.md | CDN 基础 | 核心原理详解 |
| 06-pingora-deep-dive.md | Pingora | 深入学习 |
| 07-rust-proxy-projects.md | Rust 代理 | 开源项目概览 |
| 08-rust-caching-proxy-guide.md | 缓存代理 | Rust 实现指南 |
| 09-nginx-architecture.md | NGINX | 架构详解 |
| 10-pingora-advanced.md | Pingora | 高级特性 |
| 11-cdn-system-design.md | 系统设计 | CDN 设计模式 |
| 12-edge-routing.md | 边缘路由 | 智能调度算法 |
| **13-cloudflare-fl2-oxy.md** | FL2/Oxy | Cloudflare 新架构 (2025) |
| **14-io-uring-async.md** | io_uring | Linux 异步 I/O |
| **15-cache-invalidation.md** | 缓存失效 | 失效策略与模式 |
| **16-tls-optimization.md** | TLS 优化 | TLS 1.3 与 SSL 终止 |
| **17-load-balancing-algorithms.md** | 负载均衡 | 算法详解与实现 |
| **18-observability-otel.md** | 可观测性 | OpenTelemetry 集成 |

---

## 官方资源链接汇总

### Tokio
- 官方网站: https://tokio.rs/
- 教程: https://tokio.rs/tokio/tutorial
- Hello Tokio: https://tokio.rs/tokio/tutorial/hello-tokio
- Async 深入: https://tokio.rs/tokio/tutorial/async
- API 文档: https://docs.rs/tokio
- GitHub: https://github.com/tokio-rs/tokio

### Hyper
- 官方网站: https://hyper.rs/
- 入门指南: https://hyper.rs/guides/1/
- API 文档: https://docs.rs/hyper/latest/hyper/
- GitHub: https://github.com/hyperium/hyper

### OpenSSL
- 官方文档: https://openssl.org/docs
- OpenSSL 3.0 文档: https://docs.openssl.org/3.0/
- libcrypto 介绍: https://docs.openssl.org/master/man7/ossl-guide-libcrypto-introduction/
- 库介绍: https://docs.openssl.org/master/man7/ossl-guide-libraries-introduction/
- crypto 手册页: https://docs.openssl.org/3.0/man7/crypto
- ssl 手册页: https://docs.openssl.org/3.0/man7/ssl

### Rust OpenSSL
- API 文档: https://docs.rs/openssl/latest/openssl/
- SSL 模块: https://docs.rs/openssl/latest/openssl/ssl/index.html
- GitHub: https://github.com/sfackler/rust-openssl

### HTTP 规范 (RFC)
- HTTP 规范索引: https://httpwg.org/specs/
- RFC 9110 (HTTP 语义): https://www.rfc-editor.org/rfc/rfc9110.html
- RFC 9111 (HTTP 缓存): https://www.rfc-editor.org/rfc/rfc9111.html
- RFC 9112 (HTTP/1.1): https://www.rfc-editor.org/rfc/rfc9112.html
- RFC 9113 (HTTP/2): https://www.rfc-editor.org/rfc/rfc9113.html
- RFC 9113 PDF: https://www.ietf.org/rfc/rfc9113.pdf
- RFC 9114 (HTTP/3): https://www.rfc-editor.org/rfc/rfc9114.html
- RFC 7541 (HPACK): https://httpwg.org/specs/rfc7541.html
- RFC 9204 (QPACK): https://httpwg.org/specs/rfc9204.html

### Pingora
- GitHub: https://github.com/cloudflare/pingora
- 快速入门: https://github.com/cloudflare/pingora/blob/main/docs/quick_start.md
- 示例代码: https://github.com/cloudflare/pingora/blob/main/pingora-proxy/examples/load_balancer.rs
- 用户指南: https://github.com/cloudflare/pingora/tree/main/docs

### Quinn (QUIC)
- GitHub: https://github.com/quinn-rs/quinn
- 文档: https://quinn-rs.github.io/quinn/quinn.html
- 网络介绍: https://quinn-rs.github.io/quinn/networking-introduction.html
- API 文档: https://docs.rs/quinn
- 组织页面: https://github.com/quinn-rs

### QUIC 工作组
- IETF QUIC 工作组: https://quicwg.org/

### CDN 技术原理
- Cloudflare CDN 架构: https://developers.cloudflare.com/reference-architecture/architectures/cdn/
- Cloudflare CDN 白皮书 PDF: https://cf-assets.www.cloudflare.com/slt3lc6tev37/18dA4NLfq8oXY8EVZxPlpY/b9cab82be79ebefa80f08c09eaa3d93e/Cloudflare_CDN_Reference_Architecture.pdf
- Varnish Cache 官网: https://varnish-cache.org/intro/
- Varnish 文档: https://varnish-cache.readthedocs.io/
- NGINX 缓存指南: https://docs.nginx.com/nginx/admin-guide/content-cache/content-caching/
- NGINX 缓存博客: https://blog.nginx.org/blog/nginx-caching-guide
- Fastly VCL 文档: https://www.fastly.com/documentation/guides/vcl/
- Fastly VCL 参考: https://www.fastly.com/documentation/reference/vcl/
- KeyCDN 工作原理: https://www.keycdn.com/support/how-does-a-cdn-work

### Rust CDN/代理项目
- Pingora: https://github.com/cloudflare/pingora
- Pingora 博客: https://blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cloudflare-to-the-internet/
- Proksi (基于 Pingora): https://github.com/luizfonseca/proksi
- rust-rpxy: https://github.com/junkurihara/rust-rpxy
- Sōzu: https://www.sozu.io/
- Bloom: https://github.com/valeriansaliou/bloom
- Oxy 框架: https://blog.cloudflare.com/introducing-oxy/

### Cloudflare FL2/Oxy (2025 新架构)
- FL2 公告: https://blog.cloudflare.com/20-percent-internet-upgrade/
- Oxy 框架介绍: https://blog.cloudflare.com/introducing-oxy/
- InfoQ 分析: https://www.infoq.com/news/2025/10/cloudflare-rust-proxy/

### io_uring 异步 I/O
- io-uring crate: https://github.com/tokio-rs/io-uring
- tokio-uring: https://github.com/tokio-rs/tokio-uring
- Monoio (字节跳动): https://github.com/bytedance/monoio
- Glommio: https://docs.rs/glommio
- io_uring 网络扫描器: https://www.synacktiv.com/en/publications/building-a-iouring-based-network-scanner-in-rust

### CDN 缓存失效
- Google Cloud CDN 失效: https://cloud.google.com/cdn/docs/cache-invalidation-overview
- CDN Cache Mastery: https://dev.to/t2c/cdn-cache-mastery-an-engineers-checklist-you-can-ship-with-5078
- Cache Invalidation 策略: https://www.ioriver.io/terms/cache-invalidation

### TLS 优化
- Is TLS Fast Yet: https://istlsfastyet.com/
- SSL Labs 测试: https://www.ssllabs.com/ssltest/
- TLS Termination 解释: https://www.ioriver.io/terms/tls-termination
- CDN SSL/TLS 优化: https://www.meegle.com/en_us/topics/content-delivery-network/cdn-ssl_tls-handshake-optimization

### 负载均衡算法
- Envoy 负载均衡器: https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/load_balancers
- ByteByteGo 负载均衡: https://blog.bytebytego.com/p/ep47-common-load-balancing-algorithms
- Maglev 论文: https://research.google/pubs/pub44824/

### Anycast 与 BGP
- Cloudflare Anycast: https://www.cloudflare.com/learning/cdn/glossary/anycast-network/
- KeyCDN Anycast: https://www.keycdn.com/support/anycast
- CDN 架构与 Anycast: https://blog.paessler.com/cdn-architectures

### Origin Shield 多层缓存
- AWS CloudFront Origin Shield: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/origin-shield.html
- CDN Planet Origin Shield: https://www.cdnplanet.com/guides/origin-shield/
- Fastly Shielding: https://www.fastly.com/blog/let-the-edge-work-for-you-how-shielding-improves-performance

### OpenTelemetry 可观测性
- OpenTelemetry Rust: https://opentelemetry.io/docs/instrumentation/rust/
- OTel Rust 入门 (Last9): https://last9.io/blog/opentelemetry-in-rust/
- Datadog Rust OTel: https://www.datadoghq.com/blog/monitor-rust-otel/
- tracing-opentelemetry: https://docs.rs/tracing-opentelemetry

### Rust 网络库
- Tower 中间件: https://docs.rs/tower
- Tower-HTTP: https://docs.rs/tower-http
- Moka 缓存: https://docs.rs/moka
- bb8 连接池: https://docs.rs/bb8
- deadpool 连接池: https://docs.rs/deadpool
- async-compression: https://docs.rs/async-compression
- reqwest HTTP 客户端: https://docs.rs/reqwest
- tracing 可观测性: https://docs.rs/tracing
- http-cache: https://docs.rs/http-cache
- hyper-util: https://docs.rs/hyper-util

---

## PDF 资源

### OpenSSL
1. **OpenSSL Tutorial PDF** (多伦多大学):
   - https://www.cs.toronto.edu/~arnold/427/19s/427_19S/tool/ssl/notes.pdf

2. **RIP Tutorial OpenSSL PDF**:
   - https://riptutorial.com/Download/openssl.pdf

3. **OpenSSL Cookbook** (Feisty Duck):
   - https://www.feistyduck.com/books/openssl-cookbook/

4. **OpenSSL FIPS 用户指南**:
   - https://openssl.org/docs/fips/UserGuide-2.0.pdf

### HTTP 规范 PDF
- RFC 9113 (HTTP/2) PDF: https://www.ietf.org/rfc/rfc9113.pdf

---

## 相关扩展规范

### HTTP 方法
- RFC 5789 (PATCH)

### HTTP 状态码
- RFC 6585, 7725, 8297

### HTTP 缓存
- RFC 5861, 8246, 9211, 9213, 9875

### HTTP 内容
- RFC 6265 (Cookies)
- RFC 6266 (Content-Disposition)
- RFC 7694, 8144, 8288, 9842

### HTTP 连接/中介
- RFC 7639, 7838, 8336, 8441, 9209, 9218, 9220, 9298, 9412, 9440

### HTTP 安全
- RFC 7616, 7617, 8188, 8470, 9421, 9530, 9729

---

## 生态系统库

### Tokio 生态系统
| 库 | 描述 |
|----|------|
| hyper | HTTP/1.1 和 HTTP/2 实现 |
| tonic | gRPC over HTTP/2 |
| warp | 可组合的 Web 框架 |
| tower | 模块化网络组件 |
| tracing | 应用级跟踪和诊断 |
| axum | Web 应用框架 |
| reqwest | 高级 HTTP 客户端 |

### TLS/加密
| 库 | 描述 |
|----|------|
| rustls | 纯 Rust TLS 实现 |
| native-tls | 平台原生 TLS |
| openssl | OpenSSL 绑定 |
| ring | 密码学原语 |
| rcgen | 证书生成 |

### 中间件和工具
| 库 | 描述 |
|----|------|
| tower | 模块化网络服务组件 |
| tower-http | HTTP 专用中间件 |
| moka | 高性能并发缓存 |
| bb8 | Tokio 异步连接池 |
| deadpool | 运行时无关连接池 |
| async-compression | 异步压缩/解压 |
| tracing | 结构化日志和追踪 |
| http-cache | HTTP 缓存中间件 |

### QUIC 实现
| 库 | 描述 |
|----|------|
| quinn | 纯 Rust QUIC |
| quiche | Cloudflare QUIC |
| s2n-quic | AWS QUIC |

---

## 版本兼容性

### Rust 最低版本要求 (MSRV)
| 项目 | MSRV |
|------|------|
| Tokio | 1.63+ |
| Hyper | 1.63+ |
| Quinn | 1.80.0 |
| Pingora | 1.84 |
| openssl | 1.63+ |

### OpenSSL 版本支持
- rust-openssl 支持: OpenSSL 1.0.2 - 3.x.x
- LibreSSL 支持: 3.5 - 4.2.x

---

## 快速参考

### Cargo.toml 常用依赖

```toml
[dependencies]
# 异步运行时
tokio = { version = "1", features = ["full"] }

# HTTP
hyper = { version = "1.8", features = ["full"] }
hyper-util = { version = "0.1", features = ["full"] }
http-body-util = "0.1"
reqwest = { version = "0.12", features = ["json"] }

# TLS
rustls = { version = "0.23", default-features = false, features = ["ring", "std"] }
openssl = "0.10"

# QUIC
quinn = "0.11"

# 代理框架
pingora = { version = "0.3", features = ["lb"] }

# 中间件
tower = { version = "0.4", features = ["full"] }
tower-http = { version = "0.5", features = ["full"] }

# 缓存
moka = { version = "0.12", features = ["sync", "future"] }

# 连接池
bb8 = "0.8"
deadpool = "0.10"

# 压缩
async-compression = { version = "0.4", features = ["tokio", "gzip", "brotli", "zstd"] }

# 可观测性
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter", "json"] }

# 工具
async-trait = "0.1"
tokio-util = "0.7"
bytes = "1"
serde = { version = "1", features = ["derive"] }
```

---

## 学习路径建议

### 初学者路径
1. 学习 Rust async/await 基础
2. 阅读 Tokio 教程 (01-tokio-tutorial.md)
3. 理解 HTTP 语义 (04-http1x-rfc9110-9112.md)
4. 学习 Hyper 基础 (02-hyper-guide.md)

### 进阶路径
1. 深入 HTTP/2 协议 (05-http2-rfc9113.md)
2. 学习 TLS/OpenSSL (03-openssl-documentation.md)
3. 探索 HTTP/3 和 QUIC (07-http3-rfc9114.md, 08-quinn-quic.md)

### 高级路径
1. 构建代理服务器 (06-pingora-framework.md)
2. 实现自定义协议处理
3. 性能优化和调优

### CDN 专项路径
1. 理解 CDN 核心原理 (raw/cdn/05-cdn-fundamentals.md)
2. 学习 Cloudflare CDN 架构 (raw/cdn/01-cloudflare-cdn-architecture.md)
3. 掌握 Varnish Cache (raw/cdn/02-varnish-cache.md)
4. 配置 NGINX 缓存代理 (raw/cdn/03-nginx-caching-proxy.md)
5. 边缘计算 VCL 编程 (raw/cdn/04-fastly-vcl-edge.md)

### Rust CDN 开发路径
1. Pingora 深入学习 (raw/cdn/06-pingora-deep-dive.md)
2. Pingora 高级特性 (raw/cdn/10-pingora-advanced.md)
3. Rust 代理项目概览 (raw/cdn/07-rust-proxy-projects.md)
4. 缓存代理实现指南 (raw/cdn/08-rust-caching-proxy-guide.md)
5. 结合 Pingora 文档实践 (raw/pingora/)

### CDN 系统架构路径
1. CDN 核心原理 (raw/cdn/05-cdn-fundamentals.md)
2. NGINX 架构详解 (raw/cdn/09-nginx-architecture.md)
3. CDN 系统设计模式 (raw/cdn/11-cdn-system-design.md)
4. 边缘路由与智能调度 (raw/cdn/12-edge-routing.md)
5. Cloudflare CDN 架构 (raw/cdn/01-cloudflare-cdn-architecture.md)

### Rust 网络库学习路径
1. Tower 中间件基础 (raw/rust-libs/03-tower-middleware.md)
2. Tower-HTTP 使用 (raw/rust-libs/04-tower-http.md)
3. 连接池实现 (raw/rust-libs/05-connection-pools.md)
4. HTTP 缓存机制 (raw/rust-libs/09-http-cache.md)
5. 健康检查实现 (raw/rust-libs/11-health-check.md)
6. 可观测性配置 (raw/rust-libs/08-tracing.md)

### CDN 高级专题路径 (新增)
1. Cloudflare FL2/Oxy 新架构 (raw/cdn/13-cloudflare-fl2-oxy.md)
2. Linux io_uring 异步 I/O (raw/cdn/14-io-uring-async.md)
3. 缓存失效策略 (raw/cdn/15-cache-invalidation.md)
4. TLS 1.3 与 SSL 终止优化 (raw/cdn/16-tls-optimization.md)
5. 负载均衡算法详解 (raw/cdn/17-load-balancing-algorithms.md)
6. OpenTelemetry 可观测性 (raw/cdn/18-observability-otel.md)

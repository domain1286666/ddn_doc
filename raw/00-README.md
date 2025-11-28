# 原始文档资源索引

本文件夹包含从官方文档下载的原始资源。

## 文件夹结构

```
raw/
├── pingora/          # Cloudflare Pingora 框架文档
│   ├── 01-quick_start.md
│   ├── 02-user_guide_index.md
│   ├── 03-start_stop.md
│   ├── 04-graceful.md
│   ├── 05-conf.md
│   ├── 06-daemon.md
│   ├── 07-systemd.md
│   ├── 08-panic.md
│   ├── 09-error_log.md
│   ├── 10-phase.md
│   ├── 11-peer.md
│   ├── 12-ctx.md
│   ├── 13-errors.md
│   ├── 14-modify_filter.md
│   ├── 15-pooling.md
│   ├── 16-failover.md
│   └── 17-rate_limiter.md
│
├── tokio/            # Tokio 异步运行时教程
│   ├── 01-overview.md
│   ├── 02-setup.md
│   ├── 03-hello-tokio.md
│   ├── 04-spawning.md
│   ├── 05-shared-state.md
│   ├── 06-channels.md
│   ├── 07-io.md
│   ├── 08-framing.md
│   ├── 09-async-in-depth.md
│   ├── 10-select.md
│   └── 11-streams.md
│
├── hyper/            # Hyper HTTP 库指南
│   ├── 01-server-hello-world.md
│   ├── 02-server-echo.md
│   ├── 03-server-graceful-shutdown.md
│   └── 04-client-basic.md
│
├── quinn/            # Quinn QUIC 实现文档
│   ├── 01-networking-intro.md
│   ├── 02-certificates.md
│   ├── 03-connection-setup.md
│   └── 04-data-transfer.md
│
├── http-rfc/         # HTTP RFC 规范
│   ├── 01-rfc9110-http-semantics.md
│   ├── 02-rfc9111-http-caching.md
│   ├── 03-rfc9112-http1.1.md
│   ├── 04-rfc9113-http2.md
│   ├── 05-rfc9114-http3.md
│   ├── 06-rfc7541-hpack.md
│   └── 07-rfc9204-qpack.md
│
├── cdn/              # CDN 技术原理文档
│   ├── 01-cloudflare-cdn-architecture.md
│   ├── 02-varnish-cache.md
│   ├── 03-nginx-caching-proxy.md
│   ├── 04-fastly-vcl-edge.md
│   ├── 05-cdn-fundamentals.md
│   ├── 06-pingora-deep-dive.md
│   ├── 07-rust-proxy-projects.md
│   ├── 08-rust-caching-proxy-guide.md
│   ├── 09-nginx-architecture.md       # NGINX 架构与内部机制
│   ├── 10-pingora-advanced.md         # Pingora 高级特性
│   ├── 11-cdn-system-design.md        # CDN 系统设计模式
│   └── 12-edge-routing.md             # 边缘路由与智能调度
│
├── rust-libs/        # Rust 网络库文档
│   ├── 01-sozu-reverse-proxy.md
│   ├── 02-moka-cache.md
│   ├── 03-tower-middleware.md
│   ├── 04-tower-http.md
│   ├── 05-connection-pools.md
│   ├── 06-async-compression.md
│   ├── 07-reqwest-client.md
│   ├── 08-tracing.md
│   ├── 09-http-cache.md
│   ├── 10-hyper-util.md
│   └── 11-health-check.md
│
└── openssl/          # OpenSSL 文档 (参见在线链接)
```

## 官方资源链接

### Pingora
- GitHub: https://github.com/cloudflare/pingora
- 快速入门: https://github.com/cloudflare/pingora/blob/main/docs/quick_start.md
- 用户指南: https://github.com/cloudflare/pingora/tree/main/docs/user_guide

### Tokio
- 官方教程: https://tokio.rs/tokio/tutorial
- API 文档: https://docs.rs/tokio
- GitHub: https://github.com/tokio-rs/tokio

### Hyper
- 官方指南: https://hyper.rs/guides/1/
- API 文档: https://docs.rs/hyper
- GitHub: https://github.com/hyperium/hyper

### Quinn
- 文档: https://quinn-rs.github.io/quinn/quinn.html
- API 文档: https://docs.rs/quinn
- GitHub: https://github.com/quinn-rs/quinn

### HTTP RFC 规范
- RFC 9110 (HTTP 语义): https://www.rfc-editor.org/rfc/rfc9110.html
- RFC 9111 (HTTP 缓存): https://www.rfc-editor.org/rfc/rfc9111.html
- RFC 9112 (HTTP/1.1): https://www.rfc-editor.org/rfc/rfc9112.html
- RFC 9113 (HTTP/2): https://www.rfc-editor.org/rfc/rfc9113.html
- RFC 9114 (HTTP/3): https://www.rfc-editor.org/rfc/rfc9114.html
- RFC 9204 (QPACK): https://httpwg.org/specs/rfc9204.html
- RFC 7541 (HPACK): https://httpwg.org/specs/rfc7541.html

### OpenSSL
- 官方文档: https://docs.openssl.org/3.0/
- Rust OpenSSL: https://docs.rs/openssl
- GitHub: https://github.com/sfackler/rust-openssl

### CDN 技术原理
- Cloudflare CDN 架构: https://developers.cloudflare.com/reference-architecture/architectures/cdn/
- Varnish Cache: https://varnish-cache.org/intro/
- NGINX 缓存指南: https://docs.nginx.com/nginx/admin-guide/content-cache/content-caching/
- Fastly VCL: https://www.fastly.com/documentation/guides/vcl/
- KeyCDN 原理: https://www.keycdn.com/support/how-does-a-cdn-work

### Rust CDN/代理项目
- Pingora: https://github.com/cloudflare/pingora
- Proksi (基于 Pingora): https://github.com/luizfonseca/proksi
- rust-rpxy: https://github.com/junkurihara/rust-rpxy
- Sōzu: https://www.sozu.io/
- Bloom: https://github.com/valeriansaliou/bloom
- Oxy 博客: https://blog.cloudflare.com/introducing-oxy/

### Rust 网络库
- Tower: https://docs.rs/tower
- Tower-HTTP: https://docs.rs/tower-http
- Moka 缓存: https://docs.rs/moka
- bb8 连接池: https://docs.rs/bb8
- deadpool 连接池: https://docs.rs/deadpool
- async-compression: https://docs.rs/async-compression
- reqwest: https://docs.rs/reqwest
- tracing: https://docs.rs/tracing
- http-cache: https://docs.rs/http-cache
- hyper-util: https://docs.rs/hyper-util

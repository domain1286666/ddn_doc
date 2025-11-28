# Rust CDN/代理项目汇总

本文档汇总了使用 Rust 实现的 CDN、反向代理和缓存项目。

## 生产级框架

### 1. Pingora (Cloudflare)

Cloudflare 的核心代理框架，处理全球流量。

| 特性 | 描述 |
|------|------|
| 性能 | 每秒 4000 万+ 请求 |
| 资源 | 比 NGINX 减少 70% CPU, 67% 内存 |
| 协议 | HTTP/1, HTTP/2, WebSocket, gRPC |
| TLS | OpenSSL, BoringSSL, s2n-tls, rustls |

```toml
[dependencies]
pingora = "0.3"
pingora-proxy = "0.3"
pingora-load-balancing = "0.3"
```

**GitHub**: https://github.com/cloudflare/pingora

---

### 2. Oxy (Cloudflare)

Cloudflare 下一代代理框架，支持更多协议。

| 特性 | 描述 |
|------|------|
| 协议 | HTTP/1, HTTP/2, TCP, UDP, IP |
| DNS | 内置 DNS 解析和缓存 |
| 路由 | Happy Eyeballs, 高级超时逻辑 |
| 用途 | Zero Trust Gateway, iCloud Private Relay |

**博客**: https://blog.cloudflare.com/introducing-oxy/

---

### 3. Sōzu

高性能反向代理，专为动态云基础设施设计。

| 特性 | 描述 |
|------|------|
| 架构 | Share Nothing, 每个 worker 独立 |
| 配置 | 运行时动态更新，无需重载 |
| 升级 | 零停机二进制升级 |
| 负载均衡 | Round Robin, Random, Least Loaded, Power of Two |

```bash
# 安装
cargo install sozu

# 运行
sozu start -c config.toml
```

**网站**: https://www.sozu.io/
**GitHub**: https://github.com/sozu-proxy/sozu

---

## 轻量级解决方案

### 4. Proksi

基于 Pingora 的 CDN 和反向代理，带 Docker 支持。

| 特性 | 描述 |
|------|------|
| 基础 | Cloudflare Pingora |
| Docker | 自动服务发现 |
| SSL | Let's Encrypt 自动证书 |
| 中间件 | OAuth, 速率限制, CDN 缓存 |
| 配置 | HCL 语法 |

```toml
[dependencies]
proksi = "0.1"
```

```hcl
# proksi.hcl
routes {
  example {
    host = "example.com"
    upstreams = ["http://backend:8080"]

    ssl {
      letsencrypt = true
    }

    middlewares {
      rate_limit {
        requests_per_second = 100
      }
    }
  }
}
```

**GitHub**: https://github.com/luizfonseca/proksi

---

### 5. rust-rpxy

超快的 HTTP 反向代理，支持 HTTP/3。

| 特性 | 描述 |
|------|------|
| 性能 | 比 NGINX 快 30-60% |
| 协议 | HTTP/1.1, HTTP/2, HTTP/3 (QUIC) |
| TLS | 自动 ACME 证书, 后量子密钥交换 |
| 缓存 | 混合缓存（内存 + 文件） |

```toml
# 配置示例 config.toml
[server]
listen_port = 80
listen_port_tls = 443

[[apps]]
server_name = "example.com"
reverse_proxy = ["http://backend:8080"]

[apps.tls]
cert_path = "/path/to/cert.pem"
key_path = "/path/to/key.pem"
```

**GitHub**: https://github.com/junkurihara/rust-rpxy

---

### 6. Bloom

REST API 缓存中间件。

| 特性 | 描述 |
|------|------|
| 存储 | Redis 分布式缓存 |
| 压缩 | Brotli 压缩 (~40% 节省) |
| 授权 | 按 Authorization 头隔离缓存 |
| 分片 | 支持 16 个分片 |

```toml
[dependencies]
bloom-server = "1.0"
```

**架构**:
```
Load Balancer → Bloom → API Workers
                  ↓
               Redis
```

**控制命令**:
```bash
# 清除特定桶的缓存
echo "FLUSHB product-list" | nc localhost 8811

# 清除特定用户的缓存
echo "FLUSHA user-token-123" | nc localhost 8811
```

**GitHub**: https://github.com/valeriansaliou/bloom

---

## 学习项目

### 7. reverse-proxy-rust (Algodex)

带内存缓存的反向代理实现。

| 特性 | 描述 |
|------|------|
| 缓存 | 内存 HashMap |
| 并发 | Tokio 绿色线程 |
| 304 | 支持 If-None-Match |
| 失效 | 按需缓存清除 |

**核心逻辑**:
```rust
// 缓存未命中时，只有一个请求回源
let result = lookup(&cache, &key, || async {
    fetch_from_origin().await
}).await;
```

**GitHub**: https://github.com/algodex/reverse-proxy-rust

---

### 8. rust-reverse-proxy-server

简单的反向代理服务器实现。

| 特性 | 描述 |
|------|------|
| TTL | 30 秒默认缓存时间 |
| 存储 | 内存缓存 |
| 用途 | 学习目的 |

**GitHub**: https://github.com/Samuel3Shin/rust-reverse-proxy-server

---

### 9. Rustnish

用于学习 Rust 的反向代理实验项目。

| 特性 | 描述 |
|------|------|
| 缓存 | 仅缓存 GET 请求 |
| 条件 | Cache-Control: public |
| 用途 | 学习 Rust |

**GitHub**: https://github.com/klausi/rustnish

---

## 特定用途项目

### 10. rust-s3-cdn

AWS S3 缓存代理。

| 特性 | 描述 |
|------|------|
| 用途 | S3 内容缓存 |
| 存储 | 本地文件缓存 |

**GitHub**: https://github.com/portwatcher/rust-s3-cdn

---

### 11. rustyfiles

静态文件 CDN 服务器。

| 特性 | 描述 |
|------|------|
| 图片 | 动态调整大小, WebP 转换 |
| 缓存 | 智能缓存 |
| 多主机 | 支持多域名 |

**GitHub**: https://github.com/marshallku/marshallku-blog-cdn

---

## Rust 缓存库

### 通用缓存库

| 库 | 描述 | crates.io |
|----|------|-----------|
| moka | 高性能并发缓存 | `moka = "0.12"` |
| cached | 缓存宏和函数 | `cached = "0.46"` |
| quick_cache | 轻量级并发缓存 | `quick_cache = "0.4"` |
| lru | LRU 缓存实现 | `lru = "0.12"` |
| dashmap | 并发 HashMap | `dashmap = "5.5"` |

### HTTP 缓存库

| 库 | 描述 | crates.io |
|----|------|-----------|
| http-cache | HTTP 缓存中间件 | `http-cache = "0.18"` |
| http-cache-reqwest | reqwest 缓存扩展 | `http-cache-reqwest = "0.12"` |
| tower-http | Tower HTTP 中间件 | `tower-http = "0.5"` |

### 使用示例

```rust
use moka::sync::Cache;
use std::time::Duration;

// 创建缓存
let cache: Cache<String, Vec<u8>> = Cache::builder()
    .max_capacity(10_000)
    .time_to_live(Duration::from_secs(3600))
    .time_to_idle(Duration::from_secs(600))
    .build();

// 存储
cache.insert("key".to_string(), data);

// 获取
if let Some(value) = cache.get(&"key".to_string()) {
    // 使用缓存值
}

// 异步版本
use moka::future::Cache as AsyncCache;

let cache: AsyncCache<String, Vec<u8>> = AsyncCache::builder()
    .max_capacity(10_000)
    .build();
```

## 项目对比

| 项目 | 生产级 | 缓存 | HTTP/3 | 负载均衡 | 配置热更新 |
|------|--------|------|--------|----------|------------|
| Pingora | ✅ | ✅ | ❌ | ✅ | ✅ |
| Sōzu | ✅ | ❌ | ❌ | ✅ | ✅ |
| Proksi | ✅ | ✅ | ❌ | ✅ | ✅ |
| rust-rpxy | ✅ | ✅ | ✅ | ✅ | ✅ |
| Bloom | ✅ | ✅ | ❌ | ❌ | ❌ |

## 选型建议

| 场景 | 推荐项目 |
|------|----------|
| 大规模 CDN | Pingora |
| 云原生/Kubernetes | Proksi |
| HTTP/3 支持 | rust-rpxy |
| API 缓存 | Bloom |
| 动态配置 | Sōzu |
| 学习 Rust | reverse-proxy-rust, rustnish |

---

**参考资源**:
- https://lib.rs/caching
- https://github.com/topics/reverse-proxy?l=rust
- https://github.com/topics/caching-proxy

# Pingora 深入解析 - Cloudflare 的 Rust 代理框架

Pingora 是 Cloudflare 使用 Rust 构建的高性能代理框架，每秒处理超过 4000 万请求。

## 概述

### 为什么构建 Pingora

Cloudflare 最初使用 NGINX 作为代理服务器，但随着规模增长，遇到了以下限制：

| 问题 | 描述 |
|------|------|
| 架构限制 | NGINX 的 worker 进程模型导致连接池效率低下 |
| 性能瓶颈 | Lua 代码性能不足 |
| 内存安全 | C 语言缺乏内存安全保证 |
| 功能限制 | 难以实现复杂的自定义逻辑 |

### Pingora 的优势

| 指标 | 改进 |
|------|------|
| CPU 使用 | 减少 70% |
| 内存使用 | 减少 67% |
| 请求处理 | 每秒 4000 万+ |
| 连接复用 | 跨所有请求共享连接池 |

## 核心架构

### 整体架构

```
                    ┌─────────────────────────────────────┐
                    │           Pingora Server            │
                    │  ┌─────────────────────────────────┐│
                    │  │         Service Layer           ││
                    │  │  ┌─────────┐  ┌─────────┐      ││
                    │  │  │ HTTP    │  │  TCP    │      ││
                    │  │  │ Proxy   │  │ Proxy   │ ...  ││
                    │  │  └─────────┘  └─────────┘      ││
                    │  └─────────────────────────────────┘│
                    │  ┌─────────────────────────────────┐│
                    │  │        Core Components          ││
                    │  │  ┌─────────────────────────┐   ││
                    │  │  │    Connection Pool      │   ││
                    │  │  └─────────────────────────┘   ││
                    │  │  ┌─────────────────────────┐   ││
                    │  │  │    Memory Cache         │   ││
                    │  │  └─────────────────────────┘   ││
                    │  │  ┌─────────────────────────┐   ││
                    │  │  │    Load Balancer        │   ││
                    │  │  └─────────────────────────┘   ││
                    │  └─────────────────────────────────┘│
                    │  ┌─────────────────────────────────┐│
                    │  │      Async Runtime (Tokio)      ││
                    │  └─────────────────────────────────┘│
                    └─────────────────────────────────────┘
```

### Crate 结构

| Crate | 功能 |
|-------|------|
| pingora-core | 协议定义和核心 traits |
| pingora-proxy | HTTP 代理逻辑和 APIs |
| pingora-http | HTTP 头部处理 |
| pingora-cache | 缓存模块 |
| pingora-load-balancing | 负载均衡算法 |
| pingora-memory-cache | 内存缓存（防止缓存风暴） |
| pingora-timeout | 高效异步定时器 |
| tinyufo | 高级缓存淘汰算法 |

## 请求生命周期

### ProxyHttp Trait

```rust
#[async_trait]
pub trait ProxyHttp {
    type CTX;

    fn new_ctx(&self) -> Self::CTX;

    // 请求过滤阶段
    async fn request_filter(
        &self,
        session: &mut Session,
        ctx: &mut Self::CTX,
    ) -> Result<bool>;

    // 选择上游
    async fn upstream_peer(
        &self,
        session: &mut Session,
        ctx: &mut Self::CTX,
    ) -> Result<Box<HttpPeer>>;

    // 上游请求过滤
    async fn upstream_request_filter(
        &self,
        session: &mut Session,
        upstream_request: &mut RequestHeader,
        ctx: &mut Self::CTX,
    ) -> Result<()>;

    // 响应过滤
    fn response_filter(
        &self,
        session: &mut Session,
        upstream_response: &mut ResponseHeader,
        ctx: &mut Self::CTX,
    ) -> Result<()>;

    // 日志记录
    async fn logging(
        &self,
        session: &mut Session,
        error: Option<&Error>,
        ctx: &mut Self::CTX,
    );
}
```

### 请求流程

```
客户端请求
    │
    ▼
┌─────────────────────┐
│   request_filter    │ ← 请求预处理、访问控制
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│    缓存查找         │ ← 检查是否命中缓存
└──────────┬──────────┘
           │
    ┌──────┴──────┐
    │             │
    ▼             ▼
[缓存命中]    [缓存未命中]
    │             │
    │             ▼
    │    ┌─────────────────────┐
    │    │   upstream_peer     │ ← 选择后端服务器
    │    └──────────┬──────────┘
    │               │
    │               ▼
    │    ┌─────────────────────┐
    │    │upstream_request_filter│ ← 修改上游请求
    │    └──────────┬──────────┘
    │               │
    │               ▼
    │    ┌─────────────────────┐
    │    │    连接上游服务器    │
    │    └──────────┬──────────┘
    │               │
    │               ▼
    │    ┌─────────────────────┐
    │    │   response_filter   │ ← 处理上游响应
    │    └──────────┬──────────┘
    │               │
    └───────┬───────┘
            │
            ▼
┌─────────────────────┐
│      logging        │ ← 记录日志
└──────────┬──────────┘
           │
           ▼
      返回客户端
```

## 连接池

### 设计原理

NGINX 使用每个 worker 进程独立的连接池，导致：
- 连接无法跨 worker 共享
- 总连接数 = workers × 后端数 × 连接/后端

Pingora 使用全局共享连接池：
- 所有请求共享同一连接池
- 连接复用率更高
- 资源使用更少

### 连接池配置

```rust
use pingora_core::upstreams::peer::HttpPeer;

let mut peer = HttpPeer::new("1.1.1.1:443", true, "one.one.one.one".into());

// 连接池配置
peer.options.connection_timeout = Some(Duration::from_secs(5));
peer.options.total_connection_timeout = Some(Duration::from_secs(10));
peer.options.read_timeout = Some(Duration::from_secs(30));
peer.options.write_timeout = Some(Duration::from_secs(30));
peer.options.idle_timeout = Some(Duration::from_secs(60));

// 连接复用
peer.options.set_http_version(2, 1); // 优先 HTTP/2
```

## 缓存实现

### 内存缓存

```rust
use pingora_memory_cache::MemoryCache;

// 创建缓存实例
let cache: MemoryCache<String, Vec<u8>> = MemoryCache::new(
    1000,     // 最大条目数
    100,      // 每个条目最大大小 (KB)
);

// 存储
cache.put("key".to_string(), response_body, Duration::from_secs(3600));

// 获取
if let Some(cached) = cache.get(&"key".to_string()) {
    // 缓存命中
}
```

### TinyUFO 缓存算法

TinyUFO 是 Pingora 的高级缓存淘汰算法：

```rust
use tinyufo::TinyUfo;

// 创建 TinyUFO 缓存
let cache = TinyUfo::new(1000, 100); // 1000 条目, 100 权重

// 插入
cache.put(key, value, weight);

// 获取
if let Some(value) = cache.get(&key) {
    // 命中
}
```

**TinyUFO 特点**:
- 基于访问频率和时间的智能淘汰
- 低内存开销
- 高并发性能

### 防止缓存风暴

```rust
use pingora_memory_cache::lookup;

// 使用 lookup 防止并发回源
let result = lookup(&cache, &key, || async {
    // 只有一个请求会执行这个闭包
    fetch_from_origin().await
}).await;
```

## 负载均衡

### 支持的算法

```rust
use pingora_load_balancing::{
    LoadBalancer,
    selection::{RoundRobin, Random, Consistent, Weighted},
};

// 轮询
let lb = LoadBalancer::try_from_iter(backends)?;
lb.set_selection(RoundRobin);

// 一致性哈希
lb.set_selection(Consistent::new());

// 加权轮询
let backends_with_weight = vec![
    ("server1:80", 3),  // 权重 3
    ("server2:80", 1),  // 权重 1
];
lb.set_selection(Weighted::new());
```

### 健康检查

```rust
use pingora_load_balancing::health_check::{TcpHealthCheck, HttpHealthCheck};

// TCP 健康检查
let tcp_check = TcpHealthCheck::new();

// HTTP 健康检查
let http_check = HttpHealthCheck::new("example.com", true)
    .with_path("/health")
    .with_expected_status(200);

// 应用健康检查
lb.set_health_check(http_check);
lb.update().await?;
```

## TLS 支持

### 支持的 TLS 库

| 库 | 状态 |
|----|------|
| OpenSSL | 完全支持 |
| BoringSSL | 完全支持 |
| s2n-tls | 完全支持 |
| rustls | 实验性 |

### TLS 配置

```rust
use pingora_core::listeners::TlsSettings;

// 服务端 TLS
let mut tls_settings = TlsSettings::intermediate(
    "/path/to/cert.pem",
    "/path/to/key.pem",
)?;

// 启用 HTTP/2
tls_settings.enable_h2();

// 客户端 TLS (连接上游)
let mut peer = HttpPeer::new("upstream:443", true, "upstream.example.com".into());
peer.options.verify_cert = true;
peer.options.verify_hostname = true;
```

## 完整示例

### 简单反向代理

```rust
use async_trait::async_trait;
use pingora_core::server::Server;
use pingora_core::upstreams::peer::HttpPeer;
use pingora_core::Result;
use pingora_proxy::{ProxyHttp, Session};

pub struct MyProxy;

#[async_trait]
impl ProxyHttp for MyProxy {
    type CTX = ();

    fn new_ctx(&self) -> Self::CTX {
        ()
    }

    async fn upstream_peer(
        &self,
        session: &mut Session,
        _ctx: &mut Self::CTX,
    ) -> Result<Box<HttpPeer>> {
        let peer = HttpPeer::new(
            ("1.1.1.1", 443),
            true,
            "one.one.one.one".into(),
        );
        Ok(Box::new(peer))
    }
}

fn main() {
    let mut server = Server::new(None).unwrap();
    server.bootstrap();

    let mut proxy = pingora_proxy::http_proxy_service(
        &server.configuration,
        MyProxy,
    );
    proxy.add_tcp("0.0.0.0:8080");

    server.add_service(proxy);
    server.run_forever();
}
```

### 带缓存的代理

```rust
use pingora_cache::{CacheKey, CacheMeta, RespCacheable};
use std::time::Duration;

pub struct CachingProxy {
    cache: MemoryCache<CacheKey, Vec<u8>>,
}

#[async_trait]
impl ProxyHttp for CachingProxy {
    type CTX = CacheCtx;

    async fn request_filter(
        &self,
        session: &mut Session,
        ctx: &mut Self::CTX,
    ) -> Result<bool> {
        // 生成缓存键
        let key = CacheKey::new(
            session.req_header().uri.path().to_string(),
            session.req_header().uri.query().unwrap_or("").to_string(),
        );

        // 检查缓存
        if let Some(cached) = self.cache.get(&key) {
            ctx.cached_response = Some(cached);
            return Ok(true); // 跳过上游
        }

        ctx.cache_key = Some(key);
        Ok(false)
    }

    fn response_filter(
        &self,
        _session: &mut Session,
        response: &mut ResponseHeader,
        ctx: &mut Self::CTX,
    ) -> Result<()> {
        // 检查是否可缓存
        if response.status.is_success() {
            if let Some(key) = &ctx.cache_key {
                // 存储到缓存
                self.cache.put(
                    key.clone(),
                    ctx.response_body.clone(),
                    Duration::from_secs(3600),
                );
            }
        }
        Ok(())
    }
}
```

### 带负载均衡的代理

```rust
use pingora_load_balancing::LoadBalancer;
use std::sync::Arc;

pub struct LBProxy {
    lb: Arc<LoadBalancer<RoundRobin>>,
}

impl LBProxy {
    pub fn new() -> Self {
        let backends = vec![
            "server1:80",
            "server2:80",
            "server3:80",
        ];

        let lb = LoadBalancer::try_from_iter(backends).unwrap();

        Self {
            lb: Arc::new(lb),
        }
    }
}

#[async_trait]
impl ProxyHttp for LBProxy {
    type CTX = ();

    fn new_ctx(&self) -> Self::CTX {
        ()
    }

    async fn upstream_peer(
        &self,
        session: &mut Session,
        _ctx: &mut Self::CTX,
    ) -> Result<Box<HttpPeer>> {
        // 选择后端
        let backend = self.lb
            .select(b"", 256)
            .ok_or_else(|| Error::new(ErrorType::ConnectError))?;

        let peer = HttpPeer::new(
            backend.addr,
            false,
            "".into(),
        );

        Ok(Box::new(peer))
    }
}
```

## 优雅重启

### 工作原理

```
1. 新进程启动
2. 新进程从旧进程接收监听 socket
3. 新进程开始接受新连接
4. 旧进程停止接受新连接
5. 旧进程等待现有连接完成
6. 旧进程退出
```

### 配置

```rust
use pingora_core::server::configuration::Opt;

let opt = Opt {
    upgrade: true,           // 启用优雅升级
    daemon: true,            // 后台运行
    nocapture: false,
    test: false,
    conf: Some("pingora.yaml".into()),
};

let mut server = Server::new(Some(opt))?;
```

## 性能调优

### 运行时配置

```rust
use pingora_core::server::configuration::ServerConf;

let conf = ServerConf {
    threads: 4,                    // worker 线程数
    work_stealing: true,           // 启用工作窃取
    upstream_keepalive_pool_size: 128,  // 连接池大小
    ..Default::default()
};
```

### 连接优化

```rust
// 启用 TCP_NODELAY
peer.options.tcp_nodelay = true;

// 启用 TCP keepalive
peer.options.tcp_keepalive = Some(TcpKeepalive {
    idle: Duration::from_secs(60),
    interval: Duration::from_secs(10),
    count: 3,
});
```

## 系统要求

| 要求 | 说明 |
|------|------|
| 操作系统 | Linux (主要), macOS (尽力支持), Windows (社区支持) |
| 架构 | x86_64, aarch64 |
| Rust 版本 | 1.84+ (MSRV) |
| 依赖 | Clang (BoringSSL), Perl 5 (OpenSSL) |

---

**来源**:
- https://github.com/cloudflare/pingora
- https://blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cloudflare-to-the-internet/
- https://blog.cloudflare.com/pingora-open-source/

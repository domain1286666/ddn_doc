# Pingora 框架完整文档

## 官方资源链接
- GitHub: https://github.com/cloudflare/pingora
- 快速入门: https://github.com/cloudflare/pingora/blob/main/docs/quick_start.md
- 用户指南: https://github.com/cloudflare/pingora/tree/main/docs

---

## 1. 什么是 Pingora

Pingora 是一个基于 Rust 的框架，旨在"构建快速、可靠和可编程的网络系统"。该库已在生产环境中达到显著的成熟度，长期以来每秒处理超过 4000 万个互联网请求。

### 主要优势

**性能优势**:
- 在生产环境中，Pingora 与相同流量负载的旧服务相比，CPU 消耗减少约 70%，内存减少 67%
- Rust 代码比旧的 Lua 代码运行更高效

---

## 2. 核心特性

框架提供以下关键功能：

| 特性 | 描述 |
|------|------|
| 异步 Rust 实现 | 性能和可靠性 |
| HTTP/1.1 和 HTTP/2 代理支持 | 端到端功能 |
| 多种 TLS 选项 | OpenSSL, BoringSSL, s2n-tls, 实验性 rustls |
| 协议支持 | gRPC 和 WebSocket 代理 |
| 优雅重载 | 零停机更新功能 |
| 灵活的负载均衡 | 可定制的故障转移机制 |
| 可观测性集成 | 与各种监控工具集成 |

---

## 3. 主要用例

根据文档，Pingora 特别适用于：

1. **安全是首要任务**的项目 - 作为 C/C++ 服务的内存安全替代方案
2. **性能敏感**的应用程序 - 需要效率和速度
3. 需要**广泛定制**的系统 - 通过可编程 API

---

## 4. 架构

### Crate 结构

项目使用模块化的 crate 结构：

| Crate | 描述 |
|-------|------|
| **pingora-core** | 定义协议和基础 traits |
| **pingora-proxy** | HTTP 代理逻辑和 API |
| **pingora-http** | 头部定义和 HTTP 实用工具 |
| **pingora-load-balancing** | 负载均衡实现 |
| **pingora-cache** | 缓存功能 |
| **pingora-timeout** | 超时处理 |
| **pingora-openssl** | OpenSSL TLS 支持 |
| **pingora-boringssl** | BoringSSL TLS 支持 |

---

## 5. 系统要求

### 平台支持

| 级别 | 平台 | 备注 |
|------|------|------|
| 一级 | Linux | 主要支持和关注 |
| 二级 | Unix-like (macOS) | 可能缺少某些功能 |
| 社区 | Windows | 仅通过社区最佳努力的初步支持 |

### 架构支持
- x86_64
- aarch64

### 最低 Rust 版本
- **MSRV**: 1.84（滚动 6 个月 MSRV 政策）

### 构建依赖
- Clang（用于 BoringSSL）
- Perl 5（用于 OpenSSL）

---

## 6. 快速入门：构建负载均衡器

### 6.1 项目初始化

创建新的 Cargo 项目并添加依赖：

```toml
[package]
name = "load_balancer"
version = "0.1.0"
edition = "2021"

[dependencies]
async-trait = "0.1"
pingora = { version = "0.3", features = ["lb"] }
```

### 6.2 基本服务器结构

```rust
use async_trait::async_trait;
use pingora::prelude::*;
use std::sync::Arc;

fn main() {
    let mut my_server = Server::new(None).unwrap();
    my_server.bootstrap();
    my_server.run_forever();
}
```

### 6.3 负载均衡器实现

实现 `ProxyHttp` trait 来定义请求处理：

```rust
pub struct LB(Arc<LoadBalancer<RoundRobin>>);

#[async_trait]
impl ProxyHttp for LB {
    type CTX = ();

    fn new_ctx(&self) -> () {
        ()
    }

    async fn upstream_peer(
        &self,
        _session: &mut Session,
        _ctx: &mut ()
    ) -> Result<Box<HttpPeer>> {
        let upstream = self.0.select(b"", 256).unwrap();
        let peer = Box::new(HttpPeer::new(
            upstream,
            true,
            "one.one.one.one".to_string()
        ));
        Ok(peer)
    }
}
```

### 6.4 请求头部修改

通过过滤器回调添加 host 头部：

```rust
async fn upstream_request_filter(
    &self,
    _session: &mut Session,
    upstream_request: &mut RequestHeader,
    _ctx: &mut Self::CTX,
) -> Result<()> {
    upstream_request
        .insert_header("Host", "one.one.one.one")
        .unwrap();
    Ok(())
}
```

### 6.5 服务配置

将负载均衡器连接到服务器：

```rust
fn main() {
    let mut my_server = Server::new(None).unwrap();
    my_server.bootstrap();

    let upstreams = LoadBalancer::try_from_iter([
        "1.1.1.1:443",
        "1.0.0.1:443"
    ]).unwrap();

    let mut lb = http_proxy_service(
        &my_server.configuration,
        LB(Arc::new(upstreams))
    );
    lb.add_tcp("0.0.0.0:6188");

    my_server.add_service(lb);
    my_server.run_forever();
}
```

### 6.6 测试

启动应用：
```bash
cargo run
```

测试请求：
```bash
curl 127.0.0.1:6188 -svo /dev/null
```

---

## 7. 高级功能

### 7.1 健康检查

防止路由到不健康的后端：

```rust
use pingora::lb::health_check::TcpHealthCheck;
use pingora::services::background::background_service;
use std::time::Duration;

fn main() {
    let mut my_server = Server::new(None).unwrap();
    my_server.bootstrap();

    let mut upstreams = LoadBalancer::try_from_iter([
        "1.1.1.1:443",
        "1.0.0.1:443"
    ]).unwrap();

    // 配置健康检查
    let hc = TcpHealthCheck::new();
    upstreams.set_health_check(hc);
    upstreams.health_check_frequency = Some(Duration::from_secs(1));

    // 创建后台服务
    let background = background_service("health check", upstreams);
    let upstreams = background.task();

    // ... 其余配置
}
```

### 7.2 命令行支持

启用内置参数解析：

```rust
use pingora::server::configuration::Opt;
use structopt::StructOpt;

fn main() {
    let mut my_server = Server::new(Some(Opt::from_args())).unwrap();
    my_server.bootstrap();
    my_server.run_forever();
}
```

运行 `cargo run -- -h` 查看可用选项。

### 7.3 守护进程模式

后台执行：
```bash
cargo run -- -c conf.yaml -d
```

### 7.4 配置文件

创建 `conf.yaml`：

```yaml
---
version: 1
threads: 2
pid_file: /tmp/load_balancer.pid
error_log: /tmp/load_balancer_err.log
upgrade_sock: /tmp/load_balancer.sock
```

### 7.5 零停机升级

优雅地重启服务：

```bash
pkill -SIGQUIT load_balancer && \
RUST_LOG=INFO cargo run -- -c conf.yaml -d -u
```

旧进程将监听套接字交给新进程，同时完成现有连接。

---

## 8. 完整示例代码

```rust
use async_trait::async_trait;
use pingora::prelude::*;
use pingora::lb::health_check::TcpHealthCheck;
use pingora::services::background::background_service;
use std::sync::Arc;
use std::time::Duration;

pub struct LB(Arc<LoadBalancer<RoundRobin>>);

#[async_trait]
impl ProxyHttp for LB {
    type CTX = ();

    fn new_ctx(&self) -> Self::CTX {
        ()
    }

    async fn upstream_peer(
        &self,
        _session: &mut Session,
        _ctx: &mut Self::CTX,
    ) -> Result<Box<HttpPeer>> {
        let upstream = self.0.select(b"", 256).unwrap();
        let peer = Box::new(HttpPeer::new(
            upstream,
            true,
            "one.one.one.one".to_string()
        ));
        Ok(peer)
    }

    async fn upstream_request_filter(
        &self,
        _session: &mut Session,
        upstream_request: &mut RequestHeader,
        _ctx: &mut Self::CTX,
    ) -> Result<()> {
        upstream_request
            .insert_header("Host", "one.one.one.one")
            .unwrap();
        Ok(())
    }
}

fn main() {
    env_logger::init();

    let mut my_server = Server::new(None).unwrap();
    my_server.bootstrap();

    let mut upstreams = LoadBalancer::try_from_iter([
        "1.1.1.1:443",
        "1.0.0.1:443"
    ]).unwrap();

    let hc = TcpHealthCheck::new();
    upstreams.set_health_check(hc);
    upstreams.health_check_frequency = Some(Duration::from_secs(1));

    let background = background_service("health check", upstreams);
    let upstreams = background.task();

    let mut lb = http_proxy_service(
        &my_server.configuration,
        LB(upstreams)
    );
    lb.add_tcp("0.0.0.0:6188");

    my_server.add_service(background);
    my_server.add_service(lb);
    my_server.run_forever();
}
```

---

## 9. 许可证

此框架已在 Apache License 2.0 版下开源。

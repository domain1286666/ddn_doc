# Hyper HTTP 库完整指南

## 官方资源链接
- 官方网站: https://hyper.rs/
- 入门指南: https://hyper.rs/guides/1/
- API文档: https://docs.rs/hyper/latest/hyper/
- GitHub: https://github.com/hyperium/hyper

---

## 1. 概述

Hyper (版本 1.8.1) 是一个用 Rust 编写的**快速**且**正确**的 HTTP 实现，作为其他库和应用程序的底层构建块。

### 核心特性

文档强调六个主要功能：
- HTTP/1 和 HTTP/2 协议支持
- 异步架构
- 高性能指标
- 经过生产测试的可靠性
- 在真实系统中的广泛部署
- 双重 Client 和 Server API

### 重要说明

hyper 是一个较低级别的 HTTP 库，旨在成为库和应用程序的构建块。如果您只是在寻找一个便捷的 HTTP 客户端，请考虑使用 `reqwest` crate。

---

## 2. 模块结构

该库将功能组织在八个关键模块中：

| 模块 | 用途 |
|------|------|
| **body** | 流式请求/响应主体 |
| **client** | HTTP 客户端实现 |
| **server** | HTTP 服务器实现 |
| **service** | 异步服务处理 |
| **upgrade** | HTTP 升级协议支持 |
| **ext** | 消息扩展 |
| **rt** | 运行时组件 |
| **ffi** | C API 绑定（不稳定） |

---

## 3. 配置选项

### Feature Flags

四个核心 feature flags 启用选择性编译：
- `http1` - HTTP/1.x 协议支持
- `http2` - HTTP/2 协议支持
- `client` - 客户端 API 组件
- `server` - 服务器 API 组件

一个 `full` feature flag 同时激活所有公共 API，但这会增加依赖权重。

### Cargo.toml 配置示例

```toml
[dependencies]
hyper = { version = "1.8", features = ["full"] }
tokio = { version = "1", features = ["full"] }
```

或者选择特定功能：

```toml
[dependencies]
hyper = { version = "1.8", features = ["http1", "server"] }
tokio = { version = "1", features = ["rt-multi-thread", "net"] }
```

---

## 4. 指南结构

### 初始化资源
- 初始设置
- 运行时配置

### 服务器开发
- "Getting Started with a Server" 介绍基本服务器实现
- Echo 服务器示例演示请求-响应模式
- 服务器中间件指南用于添加处理层
- "Gracefully Shutdown a Server" 涵盖正确的终止程序

### 客户端开发
- 基本客户端使用用于发出 HTTP 请求
- "Connectors, Pools, and HTTPS" 处理连接管理和安全通信

---

## 5. 服务器示例

### 基础 Echo 服务器

```rust
use std::convert::Infallible;
use std::net::SocketAddr;

use http_body_util::Full;
use hyper::body::Bytes;
use hyper::server::conn::http1;
use hyper::service::service_fn;
use hyper::{Request, Response};
use hyper_util::rt::TokioIo;
use tokio::net::TcpListener;

async fn hello(_: Request<hyper::body::Incoming>) -> Result<Response<Full<Bytes>>, Infallible> {
    Ok(Response::new(Full::new(Bytes::from("Hello, World!"))))
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error + Send + Sync>> {
    let addr = SocketAddr::from(([127, 0, 0, 1], 3000));
    let listener = TcpListener::bind(addr).await?;

    loop {
        let (stream, _) = listener.accept().await?;
        let io = TokioIo::new(stream);

        tokio::task::spawn(async move {
            if let Err(err) = http1::Builder::new()
                .serve_connection(io, service_fn(hello))
                .await
            {
                eprintln!("Error serving connection: {:?}", err);
            }
        });
    }
}
```

---

## 6. 客户端示例

### 基础 HTTP 客户端

```rust
use http_body_util::Empty;
use hyper::body::Bytes;
use hyper::Request;
use hyper_util::rt::TokioIo;
use tokio::net::TcpStream;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error + Send + Sync>> {
    let url = "http://httpbin.org/ip".parse::<hyper::Uri>()?;

    let host = url.host().expect("uri has no host");
    let port = url.port_u16().unwrap_or(80);
    let addr = format!("{}:{}", host, port);

    let stream = TcpStream::connect(addr).await?;
    let io = TokioIo::new(stream);

    let (mut sender, conn) = hyper::client::conn::http1::handshake(io).await?;

    tokio::task::spawn(async move {
        if let Err(err) = conn.await {
            println!("Connection failed: {:?}", err);
        }
    });

    let authority = url.authority().unwrap().clone();

    let req = Request::builder()
        .uri(url)
        .header(hyper::header::HOST, authority.as_str())
        .body(Empty::<Bytes>::new())?;

    let res = sender.send_request(req).await?;

    println!("Response: {}", res.status());
    println!("Headers: {:#?}", res.headers());

    Ok(())
}
```

---

## 7. 稳定性框架

API 遵循语义版本控制，但有以下例外：
- 错误下转型
- 私有依赖项
- 为安全目的保留的默认行为修改

破坏性更改只会在主要版本中引入（如果有的话）。新增的 API（如新类型、方法或 traits）只会在次要版本中添加。

---

## 8. 与 Tokio 的集成

Hyper 建立在 Tokio 异步运行时之上，这使其能够高度并发和高性能。它：
- 开箱即用地支持 HTTP/1 和 HTTP/2
- 遵循零成本抽象原则
- 内存安全且是 HTTP 规范的健壮实现
- 在可行的情况下强制正确使用

---

## 9. 相关项目

如果您正在寻找更高级别的解决方案：
- **reqwest**: 便捷的 HTTP 客户端
- **axum**: 基于 hyper 的 Web 框架
- **warp**: 可组合的 Web 服务器框架

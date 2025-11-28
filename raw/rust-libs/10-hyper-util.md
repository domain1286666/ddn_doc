# hyper-util 工具库

hyper-util 提供了 hyper 的高级工具和抽象，简化常见的 HTTP 服务器和客户端使用场景。

## 概述

### 核心组件

| 组件 | 描述 |
|------|------|
| TokioIo | Tokio I/O 适配器 |
| TokioExecutor | Tokio 执行器适配器 |
| Server (auto) | 自动协议检测服务器 |
| Client (legacy) | 高级客户端 API |

## 服务器端

### 自动协议服务器

```rust
use hyper_util::rt::{TokioExecutor, TokioIo};
use hyper_util::server::conn::auto::Builder;
use hyper::service::service_fn;
use hyper::{Request, Response, body::Incoming};
use http_body_util::Full;
use bytes::Bytes;
use tokio::net::TcpListener;

async fn hello(
    _req: Request<Incoming>
) -> Result<Response<Full<Bytes>>, std::convert::Infallible> {
    Ok(Response::new(Full::new(Bytes::from("Hello, World!"))))
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let listener = TcpListener::bind("127.0.0.1:3000").await?;

    loop {
        let (stream, _) = listener.accept().await?;
        let io = TokioIo::new(stream);

        tokio::spawn(async move {
            let builder = Builder::new(TokioExecutor::new());

            if let Err(err) = builder
                .serve_connection(io, service_fn(hello))
                .await
            {
                eprintln!("Error serving connection: {:?}", err);
            }
        });
    }
}
```

### HTTP/1 服务器

```rust
use hyper_util::rt::TokioIo;
use hyper::server::conn::http1;
use hyper::service::service_fn;

async fn serve_http1(stream: TcpStream) {
    let io = TokioIo::new(stream);

    let conn = http1::Builder::new()
        .serve_connection(io, service_fn(handler))
        .with_upgrades();  // 支持 WebSocket 升级

    if let Err(err) = conn.await {
        eprintln!("Error: {:?}", err);
    }
}
```

### HTTP/2 服务器

```rust
use hyper_util::rt::{TokioExecutor, TokioIo};
use hyper::server::conn::http2;
use hyper::service::service_fn;

async fn serve_http2(stream: TcpStream) {
    let io = TokioIo::new(stream);

    let conn = http2::Builder::new(TokioExecutor::new())
        .serve_connection(io, service_fn(handler));

    if let Err(err) = conn.await {
        eprintln!("Error: {:?}", err);
    }
}
```

### TLS 服务器

```rust
use hyper_util::rt::{TokioExecutor, TokioIo};
use hyper_util::server::conn::auto::Builder;
use rustls::ServerConfig;
use tokio_rustls::TlsAcceptor;
use std::sync::Arc;

async fn run_tls_server(
    listener: TcpListener,
    tls_config: Arc<ServerConfig>,
) -> Result<(), Box<dyn std::error::Error>> {
    let acceptor = TlsAcceptor::from(tls_config);

    loop {
        let (stream, _) = listener.accept().await?;
        let acceptor = acceptor.clone();

        tokio::spawn(async move {
            let tls_stream = match acceptor.accept(stream).await {
                Ok(s) => s,
                Err(e) => {
                    eprintln!("TLS error: {:?}", e);
                    return;
                }
            };

            let io = TokioIo::new(tls_stream);
            let builder = Builder::new(TokioExecutor::new());

            if let Err(err) = builder
                .serve_connection(io, service_fn(handler))
                .await
            {
                eprintln!("Error: {:?}", err);
            }
        });
    }
}
```

## 客户端

### Legacy 客户端

```rust
use hyper_util::client::legacy::Client;
use hyper_util::rt::TokioExecutor;
use http_body_util::{BodyExt, Empty};
use bytes::Bytes;
use hyper::Request;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client: Client<_, Empty<Bytes>> = Client::builder(TokioExecutor::new())
        .build_http();

    let uri = "http://httpbin.org/ip".parse()?;
    let response = client.get(uri).await?;

    println!("Status: {}", response.status());

    let body = response.collect().await?.to_bytes();
    println!("Body: {}", String::from_utf8_lossy(&body));

    Ok(())
}
```

### 带连接池的客户端

```rust
use hyper_util::client::legacy::Client;
use hyper_util::client::legacy::connect::HttpConnector;
use hyper_util::rt::TokioExecutor;

let mut connector = HttpConnector::new();
connector.set_nodelay(true);
connector.set_keepalive(Some(Duration::from_secs(60)));

let client: Client<HttpConnector, _> = Client::builder(TokioExecutor::new())
    .pool_idle_timeout(Duration::from_secs(30))
    .pool_max_idle_per_host(10)
    .build(connector);
```

### HTTPS 客户端

```rust
use hyper_util::client::legacy::Client;
use hyper_util::rt::TokioExecutor;
use hyper_rustls::HttpsConnectorBuilder;

let https = HttpsConnectorBuilder::new()
    .with_native_roots()?
    .https_or_http()
    .enable_http1()
    .enable_http2()
    .build();

let client: Client<_, _> = Client::builder(TokioExecutor::new())
    .build(https);

let response = client.get("https://httpbin.org/ip".parse()?).await?;
```

## I/O 适配器

### TokioIo

```rust
use hyper_util::rt::TokioIo;
use tokio::net::TcpStream;
use tokio::io::{AsyncRead, AsyncWrite};

// 将 Tokio I/O 类型包装为 hyper 兼容类型
let stream = TcpStream::connect("127.0.0.1:80").await?;
let io = TokioIo::new(stream);

// TokioIo 实现了 hyper::rt::{Read, Write}
```

### 自定义 I/O

```rust
use std::pin::Pin;
use std::task::{Context, Poll};
use hyper::rt::{Read, Write};

struct MyIo {
    inner: TcpStream,
}

impl Read for MyIo {
    fn poll_read(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
        mut buf: hyper::rt::ReadBufCursor<'_>,
    ) -> Poll<Result<(), std::io::Error>> {
        let stream = Pin::new(&mut self.get_mut().inner);
        // 实现读取逻辑
    }
}

impl Write for MyIo {
    fn poll_write(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
        buf: &[u8],
    ) -> Poll<Result<usize, std::io::Error>> {
        let stream = Pin::new(&mut self.get_mut().inner);
        // 实现写入逻辑
    }

    fn poll_flush(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
    ) -> Poll<Result<(), std::io::Error>> {
        // 实现刷新逻辑
    }

    fn poll_shutdown(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
    ) -> Poll<Result<(), std::io::Error>> {
        // 实现关闭逻辑
    }
}
```

## 执行器适配器

### TokioExecutor

```rust
use hyper_util::rt::TokioExecutor;
use hyper::rt::Executor;

let executor = TokioExecutor::new();

// TokioExecutor 实现了 hyper::rt::Executor
// 用于 HTTP/2 需要的后台任务执行
```

## Body 处理

### 使用 http-body-util

```rust
use http_body_util::{Full, Empty, BodyExt, combinators::BoxBody};
use bytes::Bytes;

// 空 body
let empty: Empty<Bytes> = Empty::new();

// 完整 body
let full = Full::new(Bytes::from("Hello, World!"));

// 收集 body
async fn read_body<B: hyper::body::Body>(body: B) -> Result<Bytes, B::Error>
where
    B::Data: Send,
{
    let collected = body.collect().await?;
    Ok(collected.to_bytes())
}

// 流式读取
async fn stream_body<B: hyper::body::Body>(mut body: B)
where
    B::Data: Send,
{
    while let Some(frame) = body.frame().await {
        match frame {
            Ok(frame) => {
                if let Some(data) = frame.data_ref() {
                    println!("Received {} bytes", data.len());
                }
            }
            Err(e) => {
                eprintln!("Error: {:?}", e);
                break;
            }
        }
    }
}
```

### BoxBody

```rust
use http_body_util::{combinators::BoxBody, BodyExt, Empty, Full};
use bytes::Bytes;

type ResponseBody = BoxBody<Bytes, hyper::Error>;

fn empty_body() -> ResponseBody {
    Empty::new()
        .map_err(|never| match never {})
        .boxed()
}

fn full_body(data: impl Into<Bytes>) -> ResponseBody {
    Full::new(data.into())
        .map_err(|never| match never {})
        .boxed()
}
```

## 优雅关闭

### 服务器优雅关闭

```rust
use hyper_util::server::graceful::GracefulShutdown;
use tokio::signal;

async fn run_server_with_graceful_shutdown() {
    let listener = TcpListener::bind("127.0.0.1:3000").await.unwrap();

    let graceful = GracefulShutdown::new();

    // 等待关闭信号的任务
    let shutdown_signal = async {
        signal::ctrl_c().await.expect("failed to listen for ctrl+c");
    };

    tokio::select! {
        _ = async {
            loop {
                let (stream, _) = listener.accept().await.unwrap();
                let io = TokioIo::new(stream);

                let conn = Builder::new(TokioExecutor::new())
                    .serve_connection(io, service_fn(handler));

                // 监视连接以便优雅关闭
                let conn = graceful.watch(conn);

                tokio::spawn(async move {
                    if let Err(err) = conn.await {
                        eprintln!("Error: {:?}", err);
                    }
                });
            }
        } => {}
        _ = shutdown_signal => {
            println!("Shutting down gracefully...");
        }
    }

    // 等待所有连接完成
    graceful.shutdown().await;
    println!("All connections closed");
}
```

## 完整服务器示例

```rust
use hyper_util::rt::{TokioExecutor, TokioIo};
use hyper_util::server::conn::auto::Builder;
use hyper::service::service_fn;
use hyper::{Request, Response, body::Incoming, Method, StatusCode};
use http_body_util::{Full, BodyExt};
use bytes::Bytes;
use tokio::net::TcpListener;
use std::convert::Infallible;

async fn router(
    req: Request<Incoming>
) -> Result<Response<Full<Bytes>>, Infallible> {
    match (req.method(), req.uri().path()) {
        (&Method::GET, "/") => {
            Ok(Response::new(Full::new(Bytes::from("Hello, World!"))))
        }
        (&Method::GET, "/health") => {
            Ok(Response::new(Full::new(Bytes::from("OK"))))
        }
        (&Method::POST, "/echo") => {
            let body = req.collect().await.unwrap().to_bytes();
            Ok(Response::new(Full::new(body)))
        }
        _ => {
            let mut response = Response::new(Full::new(Bytes::from("Not Found")));
            *response.status_mut() = StatusCode::NOT_FOUND;
            Ok(response)
        }
    }
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error + Send + Sync>> {
    let listener = TcpListener::bind("127.0.0.1:3000").await?;
    println!("Listening on http://127.0.0.1:3000");

    loop {
        let (stream, addr) = listener.accept().await?;
        println!("Connection from: {}", addr);

        let io = TokioIo::new(stream);

        tokio::spawn(async move {
            let builder = Builder::new(TokioExecutor::new());

            if let Err(err) = builder
                .serve_connection(io, service_fn(router))
                .await
            {
                eprintln!("Error serving {}: {:?}", addr, err);
            }
        });
    }
}
```

## Cargo 配置

```toml
[dependencies]
hyper = { version = "1", features = ["full"] }
hyper-util = { version = "0.1", features = ["full"] }
http-body-util = "0.1"
bytes = "1"
tokio = { version = "1", features = ["full"] }

# HTTPS 支持
hyper-rustls = { version = "0.26", features = ["http1", "http2"] }
rustls = "0.22"
tokio-rustls = "0.25"
```

## 功能标志

| Feature | 描述 |
|---------|------|
| `full` | 启用所有功能 |
| `client` | 客户端支持 |
| `client-legacy` | Legacy 客户端 API |
| `server` | 服务器支持 |
| `server-auto` | 自动协议检测服务器 |
| `server-graceful` | 优雅关闭支持 |
| `http1` | HTTP/1 支持 |
| `http2` | HTTP/2 支持 |
| `tokio` | Tokio 运行时支持 |

---

**来源**:
- https://docs.rs/hyper-util
- https://docs.rs/http-body-util
- https://github.com/hyperium/hyper-util

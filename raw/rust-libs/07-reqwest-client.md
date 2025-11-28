# reqwest HTTP 客户端

reqwest 是一个符合人体工程学的 Rust HTTP 客户端，提供了简单易用的高级 API。

## 概述

### 核心特性

| 特性 | 描述 |
|------|------|
| 异步支持 | 基于 Tokio 的异步 API |
| 连接池 | 自动连接复用 |
| TLS 支持 | rustls 和 native-tls |
| 代理支持 | HTTP/HTTPS/SOCKS 代理 |
| Cookie 存储 | 自动 Cookie 管理 |
| 压缩 | 自动解压 gzip/brotli/deflate |

## 基础使用

### 简单请求

```rust
use reqwest;

#[tokio::main]
async fn main() -> Result<(), reqwest::Error> {
    // GET 请求
    let body = reqwest::get("https://httpbin.org/ip")
        .await?
        .text()
        .await?;
    println!("body = {}", body);

    Ok(())
}
```

### 创建客户端

```rust
use reqwest::Client;

#[tokio::main]
async fn main() -> Result<(), reqwest::Error> {
    // 创建可复用的客户端（推荐）
    let client = Client::new();

    let res = client.get("https://httpbin.org/get")
        .send()
        .await?;

    println!("Status: {}", res.status());

    Ok(())
}
```

## 客户端配置

### 完整配置

```rust
use reqwest::{Client, Proxy};
use std::time::Duration;

let client = Client::builder()
    // 超时设置
    .timeout(Duration::from_secs(30))
    .connect_timeout(Duration::from_secs(10))

    // 连接池配置
    .pool_idle_timeout(Duration::from_secs(90))
    .pool_max_idle_per_host(10)

    // 重定向
    .redirect(reqwest::redirect::Policy::limited(10))

    // TLS 配置
    .danger_accept_invalid_certs(false)
    .min_tls_version(reqwest::tls::Version::TLS_1_2)

    // User-Agent
    .user_agent("my-app/1.0")

    // 默认头部
    .default_headers({
        let mut headers = reqwest::header::HeaderMap::new();
        headers.insert("Accept", "application/json".parse().unwrap());
        headers
    })

    // 压缩
    .gzip(true)
    .brotli(true)
    .deflate(true)

    // Cookie 存储
    .cookie_store(true)

    .build()?;
```

### 代理配置

```rust
use reqwest::{Client, Proxy};

// HTTP 代理
let proxy = Proxy::http("http://proxy.example.com:8080")?;

// HTTPS 代理
let proxy = Proxy::https("http://proxy.example.com:8080")?;

// 所有流量代理
let proxy = Proxy::all("http://proxy.example.com:8080")?;

// 带认证的代理
let proxy = Proxy::all("http://proxy.example.com:8080")?
    .basic_auth("user", "password");

let client = Client::builder()
    .proxy(proxy)
    .build()?;
```

### TLS 配置

```rust
use reqwest::{Client, Certificate, Identity};
use std::fs;

// 加载自定义 CA 证书
let cert = fs::read("ca.pem")?;
let cert = Certificate::from_pem(&cert)?;

// 加载客户端证书
let identity = fs::read("client.p12")?;
let identity = Identity::from_pkcs12_der(&identity, "password")?;

let client = Client::builder()
    .add_root_certificate(cert)
    .identity(identity)
    .build()?;
```

## HTTP 方法

### GET 请求

```rust
let response = client.get("https://api.example.com/users")
    .header("Authorization", "Bearer token")
    .query(&[("page", "1"), ("limit", "10")])
    .send()
    .await?;
```

### POST 请求

```rust
use std::collections::HashMap;

// JSON body
let mut map = HashMap::new();
map.insert("name", "John");
map.insert("email", "john@example.com");

let response = client.post("https://api.example.com/users")
    .json(&map)
    .send()
    .await?;

// Form body
let params = [("username", "john"), ("password", "secret")];
let response = client.post("https://api.example.com/login")
    .form(&params)
    .send()
    .await?;
```

### PUT/PATCH/DELETE

```rust
// PUT
let response = client.put("https://api.example.com/users/1")
    .json(&user)
    .send()
    .await?;

// PATCH
let response = client.patch("https://api.example.com/users/1")
    .json(&partial_update)
    .send()
    .await?;

// DELETE
let response = client.delete("https://api.example.com/users/1")
    .send()
    .await?;
```

## 请求体

### JSON

```rust
use serde::{Deserialize, Serialize};

#[derive(Serialize)]
struct CreateUser {
    name: String,
    email: String,
}

let user = CreateUser {
    name: "John".to_string(),
    email: "john@example.com".to_string(),
};

let response = client.post("https://api.example.com/users")
    .json(&user)
    .send()
    .await?;
```

### 表单

```rust
let params = [("username", "john"), ("password", "secret")];
let response = client.post("https://api.example.com/login")
    .form(&params)
    .send()
    .await?;
```

### 多部分表单（文件上传）

```rust
use reqwest::multipart;

// 从文件创建
let form = multipart::Form::new()
    .text("name", "John")
    .file("avatar", "photo.jpg").await?;

// 从内存创建
let file_part = multipart::Part::bytes(file_contents)
    .file_name("document.pdf")
    .mime_str("application/pdf")?;

let form = multipart::Form::new()
    .part("file", file_part);

let response = client.post("https://api.example.com/upload")
    .multipart(form)
    .send()
    .await?;
```

### 流式 body

```rust
use tokio::fs::File;
use tokio_util::codec::{BytesCodec, FramedRead};
use reqwest::Body;

let file = File::open("large_file.dat").await?;
let stream = FramedRead::new(file, BytesCodec::new());
let body = Body::wrap_stream(stream);

let response = client.post("https://api.example.com/upload")
    .body(body)
    .send()
    .await?;
```

## 响应处理

### 基本响应信息

```rust
let response = client.get(url).send().await?;

// 状态码
let status = response.status();
println!("Status: {}", status);
println!("Is success: {}", status.is_success());

// 头部
let headers = response.headers();
if let Some(content_type) = headers.get("content-type") {
    println!("Content-Type: {:?}", content_type);
}

// URL（可能因重定向而改变）
println!("Final URL: {}", response.url());
```

### 读取响应体

```rust
// 文本
let text = response.text().await?;

// JSON
#[derive(Deserialize)]
struct User {
    id: u64,
    name: String,
}
let user: User = response.json().await?;

// 字节
let bytes = response.bytes().await?;

// 流式读取
let mut stream = response.bytes_stream();
while let Some(chunk) = stream.next().await {
    let chunk = chunk?;
    // 处理 chunk
}
```

### 错误处理

```rust
let response = client.get(url).send().await?;

// 检查状态码
if response.status().is_success() {
    let body = response.text().await?;
    // 处理成功响应
} else if response.status().is_client_error() {
    // 处理 4xx 错误
} else if response.status().is_server_error() {
    // 处理 5xx 错误
}

// 或使用 error_for_status
let response = client.get(url)
    .send()
    .await?
    .error_for_status()?;  // 非 2xx 状态码会返回 Err
```

## 连接池

### 默认行为

reqwest 自动维护连接池：
- 默认每个主机最多保持 10 个空闲连接
- 空闲连接默认 90 秒后关闭
- 自动复用 HTTP/1.1 Keep-Alive 和 HTTP/2 连接

### 配置连接池

```rust
let client = Client::builder()
    // 每个主机的最大空闲连接数
    .pool_max_idle_per_host(20)
    // 空闲连接超时
    .pool_idle_timeout(Duration::from_secs(60))
    // TCP keepalive
    .tcp_keepalive(Duration::from_secs(60))
    .build()?;
```

### HTTP/2 支持

```rust
let client = Client::builder()
    // 强制使用 HTTP/2
    .http2_prior_knowledge()
    // HTTP/2 自适应窗口
    .http2_adaptive_window(true)
    // 初始流窗口大小
    .http2_initial_stream_window_size(1024 * 1024)
    .build()?;
```

## Cookie 管理

### 启用 Cookie 存储

```rust
let client = Client::builder()
    .cookie_store(true)
    .build()?;

// Cookie 会自动保存和发送
client.get("https://example.com/login").send().await?;
client.get("https://example.com/dashboard").send().await?;  // 自动发送 Cookie
```

### 手动设置 Cookie

```rust
use reqwest::header::COOKIE;

let response = client.get("https://example.com")
    .header(COOKIE, "session=abc123; user=john")
    .send()
    .await?;
```

## 重试机制

### 手动重试

```rust
async fn request_with_retry(
    client: &Client,
    url: &str,
    max_retries: u32,
) -> Result<reqwest::Response, reqwest::Error> {
    let mut retries = 0;

    loop {
        match client.get(url).send().await {
            Ok(response) if response.status().is_success() => {
                return Ok(response);
            }
            Ok(response) if response.status().is_server_error() && retries < max_retries => {
                retries += 1;
                tokio::time::sleep(Duration::from_secs(1 << retries)).await;
                continue;
            }
            Ok(response) => return Ok(response),
            Err(e) if retries < max_retries => {
                retries += 1;
                tokio::time::sleep(Duration::from_secs(1 << retries)).await;
                continue;
            }
            Err(e) => return Err(e),
        }
    }
}
```

### 使用 tower 重试

```rust
use tower::ServiceBuilder;
use tower::retry::{Retry, Policy};

// 参见 Tower 文档配置重试策略
```

## 阻塞客户端

```rust
// 需要 feature = "blocking"
use reqwest::blocking::Client;

fn main() -> Result<(), reqwest::Error> {
    let client = Client::new();

    let response = client.get("https://httpbin.org/get")
        .send()?;

    println!("{}", response.text()?);

    Ok(())
}
```

## 中间件扩展

### 请求中间件

```rust
use reqwest_middleware::{ClientBuilder, ClientWithMiddleware};
use reqwest_retry::{RetryTransientMiddleware, policies::ExponentialBackoff};
use reqwest_tracing::TracingMiddleware;

let retry_policy = ExponentialBackoff::builder()
    .build_with_max_retries(3);

let client = ClientBuilder::new(reqwest::Client::new())
    .with(TracingMiddleware::default())
    .with(RetryTransientMiddleware::new_with_policy(retry_policy))
    .build();
```

## 最佳实践

### 1. 复用客户端

```rust
// 好：复用客户端
lazy_static::lazy_static! {
    static ref CLIENT: Client = Client::builder()
        .timeout(Duration::from_secs(30))
        .build()
        .unwrap();
}

// 差：每次请求创建新客户端
async fn bad_request() {
    let client = Client::new();  // 每次创建新连接池
    client.get(url).send().await;
}
```

### 2. 合理设置超时

```rust
let client = Client::builder()
    // 连接超时
    .connect_timeout(Duration::from_secs(5))
    // 请求超时（包括响应体读取）
    .timeout(Duration::from_secs(30))
    .build()?;
```

### 3. 处理大响应

```rust
// 使用流式处理而非一次性加载
let mut stream = response.bytes_stream();
let mut file = File::create("large_file.dat").await?;

while let Some(chunk) = stream.next().await {
    file.write_all(&chunk?).await?;
}
```

## Cargo 配置

```toml
[dependencies]
reqwest = { version = "0.12", features = ["json"] }
tokio = { version = "1", features = ["full"] }
serde = { version = "1", features = ["derive"] }

# 可选功能
reqwest = { version = "0.12", features = [
    "json",
    "multipart",
    "cookies",
    "gzip",
    "brotli",
    "deflate",
    "stream",
    # 使用 rustls 而非 native-tls
    "rustls-tls",
    # 阻塞客户端
    # "blocking",
] }
```

## 功能标志

| Feature | 描述 |
|---------|------|
| `default-tls` | 默认 TLS (native-tls) |
| `rustls-tls` | 使用 rustls |
| `native-tls` | 使用系统 TLS |
| `json` | JSON 序列化支持 |
| `multipart` | 多部分表单支持 |
| `cookies` | Cookie 存储 |
| `gzip` | Gzip 解压 |
| `brotli` | Brotli 解压 |
| `deflate` | Deflate 解压 |
| `stream` | 流式响应 |
| `blocking` | 阻塞 API |
| `socks` | SOCKS 代理 |
| `http2` | HTTP/2 支持 |

---

**来源**:
- https://docs.rs/reqwest
- https://github.com/seanmonstar/reqwest

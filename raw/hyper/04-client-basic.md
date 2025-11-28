# Hyper Client: Basic

Making HTTP requests using Hyper.

## Dependencies

```toml
[dependencies]
hyper = { version = "1", features = ["full"] }
tokio = { version = "1", features = ["full"] }
http-body-util = "0.1"
hyper-util = { version = "0.1", features = ["full"] }
```

## Complete Example

```rust
use bytes::Bytes;
use http_body_util::{BodyExt, Empty};
use hyper::Request;
use hyper_util::rt::TokioIo;
use tokio::net::TcpStream;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error + Send + Sync>> {
    let url = "http://httpbin.org/ip".parse::<hyper::Uri>()?;

    // Extract host and port
    let host = url.host().expect("uri has no host");
    let port = url.port_u16().unwrap_or(80);
    let addr = format!("{}:{}", host, port);

    // Open TCP connection
    let stream = TcpStream::connect(addr).await?;
    let io = TokioIo::new(stream);

    // Perform HTTP handshake
    let (mut sender, conn) = hyper::client::conn::http1::handshake(io).await?;

    // Spawn connection task
    tokio::task::spawn(async move {
        if let Err(err) = conn.await {
            println!("Connection error: {:?}", err);
        }
    });

    // Build request
    let authority = url.authority().unwrap().clone();

    let req = Request::builder()
        .uri(url.path())
        .header(hyper::header::HOST, authority.as_str())
        .body(Empty::<Bytes>::new())?;

    // Send request
    let res = sender.send_request(req).await?;

    println!("Response status: {}", res.status());
    println!("Headers: {:#?}", res.headers());

    // Stream response body
    let body = res.collect().await?.to_bytes();
    println!("Body: {}", String::from_utf8_lossy(&body));

    Ok(())
}
```

## Step-by-Step Breakdown

### 1. Parse URL

```rust
let url = "http://httpbin.org/ip".parse::<hyper::Uri>()?;
let host = url.host().expect("uri has no host");
let port = url.port_u16().unwrap_or(80);
```

### 2. Open TCP Connection

```rust
let stream = TcpStream::connect(format!("{}:{}", host, port)).await?;
let io = TokioIo::new(stream);
```

### 3. HTTP Handshake

```rust
let (mut sender, conn) = hyper::client::conn::http1::handshake(io).await?;
```

Returns:
- `sender`: Used to send requests
- `conn`: The connection handler (must be polled)

### 4. Spawn Connection Task

```rust
tokio::task::spawn(async move {
    if let Err(err) = conn.await {
        println!("Connection error: {:?}", err);
    }
});
```

The connection must be driven in the background.

### 5. Build Request

```rust
let req = Request::builder()
    .uri(url.path())
    .header(hyper::header::HOST, authority.as_str())
    .body(Empty::<Bytes>::new())?;
```

**Important**: The HOST header is required for HTTP/1.1.

### 6. Send Request

```rust
let res = sender.send_request(req).await?;
```

### 7. Handle Response

```rust
// Status and headers
println!("Status: {}", res.status());
println!("Headers: {:#?}", res.headers());

// Body (streaming)
let mut body = res.into_body();
while let Some(frame) = body.frame().await {
    if let Ok(chunk) = frame?.into_data() {
        println!("{}", String::from_utf8_lossy(&chunk));
    }
}

// Or collect all at once
let body = res.collect().await?.to_bytes();
```

## POST Request with Body

```rust
use http_body_util::Full;

let body = Full::new(Bytes::from(r#"{"key": "value"}"#));

let req = Request::builder()
    .method("POST")
    .uri("/post")
    .header(hyper::header::HOST, authority.as_str())
    .header(hyper::header::CONTENT_TYPE, "application/json")
    .body(body)?;

let res = sender.send_request(req).await?;
```

## Connection Reuse

The `sender` can be used for multiple requests on the same connection:

```rust
// First request
let res1 = sender.send_request(req1).await?;

// Second request (reuses connection)
let res2 = sender.send_request(req2).await?;
```

## HTTP/2 Client

```rust
use hyper::client::conn::http2;
use hyper_util::rt::TokioExecutor;

let (sender, conn) = http2::handshake(
    TokioExecutor::new(),
    io
).await?;
```

## Error Handling

```rust
match sender.send_request(req).await {
    Ok(res) => {
        println!("Success: {}", res.status());
    }
    Err(e) => {
        eprintln!("Request failed: {}", e);
    }
}
```

## Note on Higher-Level Clients

For simpler HTTP client usage, consider `reqwest` which builds on hyper with a more ergonomic API:

```rust
// With reqwest
let body = reqwest::get("http://httpbin.org/ip").await?.text().await?;
```

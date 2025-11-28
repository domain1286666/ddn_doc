# Hyper Server: Hello World

Building a basic HTTP server using Hyper.

## Dependencies

Add to `Cargo.toml`:

```toml
[dependencies]
hyper = { version = "1", features = ["full"] }
tokio = { version = "1", features = ["full"] }
http-body-util = "0.1"
hyper-util = { version = "0.1", features = ["full"] }
```

## Complete Example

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

    println!("Listening on http://{}", addr);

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

## Understanding the Code

### The Service Trait

Hyper uses the `Service` trait to define request handling. A `Service` lets us define how our server will respond to incoming requests.

The `service_fn` helper converts an async function into a `Service` without manual trait implementation.

### Handler Function

```rust
async fn hello(_: Request<hyper::body::Incoming>) -> Result<Response<Full<Bytes>>, Infallible> {
    Ok(Response::new(Full::new(Bytes::from("Hello, World!"))))
}
```

- Takes a `Request` as input
- Returns a `Response` with a body
- `Full<Bytes>` represents a complete body
- `Infallible` indicates the function cannot fail

### Server Loop

```rust
loop {
    let (stream, _) = listener.accept().await?;
    let io = TokioIo::new(stream);

    tokio::task::spawn(async move {
        http1::Builder::new()
            .serve_connection(io, service_fn(hello))
            .await
    });
}
```

- Accept incoming connections
- Wrap with `TokioIo` for hyper compatibility
- Spawn a task for each connection
- Use `http1::Builder` to serve HTTP/1.1

## HTTP/2 Support

For HTTP/2, substitute the `http2` module:

```rust
use hyper::server::conn::http2;

// Requires an executor
let executor = TokioExecutor::new();

http2::Builder::new(executor)
    .serve_connection(io, service_fn(hello))
    .await
```

You must provide an executor implementing `hyper::rt::Executor`.

## Running

```bash
cargo run
```

Test with:
```bash
curl http://127.0.0.1:3000
# Output: Hello, World!
```

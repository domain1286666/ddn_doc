# Hyper Server: Echo

Building an echo server that responds to HTTP requests in progressively sophisticated ways.

## Core Concepts

This guide covers:
- Routing based on method and path
- Basic echo (pass-through body)
- Streaming body transformation
- Buffering for complex operations

## Dependencies

```toml
[dependencies]
hyper = { version = "1", features = ["full"] }
tokio = { version = "1", features = ["full"] }
http-body-util = "0.1"
hyper-util = { version = "0.1", features = ["full"] }
bytes = "1"
```

## Complete Example

```rust
use std::net::SocketAddr;

use bytes::Bytes;
use http_body_util::{combinators::BoxBody, BodyExt, Empty, Full};
use hyper::server::conn::http1;
use hyper::service::service_fn;
use hyper::{body::Frame, Method, Request, Response, StatusCode};
use hyper_util::rt::TokioIo;
use tokio::net::TcpListener;

async fn echo(
    req: Request<hyper::body::Incoming>,
) -> Result<Response<BoxBody<Bytes, hyper::Error>>, hyper::Error> {
    match (req.method(), req.uri().path()) {
        // Basic echo: return request body as response
        (&Method::POST, "/echo") => {
            Ok(Response::new(req.into_body().boxed()))
        }

        // Echo with uppercase transformation
        (&Method::POST, "/echo/uppercase") => {
            let frame_stream = req.into_body().map_frame(|frame| {
                let frame = if let Ok(data) = frame.into_data() {
                    data.iter()
                        .map(|byte| byte.to_ascii_uppercase())
                        .collect::<Bytes>()
                } else {
                    Bytes::new()
                };
                Frame::data(frame)
            });

            Ok(Response::new(frame_stream.boxed()))
        }

        // Echo reversed (requires buffering)
        (&Method::POST, "/echo/reversed") => {
            // Limit body size to prevent memory exhaustion
            let upper = req.body().size_hint().upper().unwrap_or(u64::MAX);
            if upper > 1024 * 64 {
                let mut resp = Response::new(full("Body too big"));
                *resp.status_mut() = StatusCode::PAYLOAD_TOO_LARGE;
                return Ok(resp);
            }

            // Buffer entire body
            let whole_body = req.collect().await?.to_bytes();

            // Reverse it
            let reversed_body = whole_body.iter()
                .rev()
                .cloned()
                .collect::<Vec<u8>>();

            Ok(Response::new(full(reversed_body)))
        }

        // 404 for everything else
        _ => {
            let mut not_found = Response::new(empty());
            *not_found.status_mut() = StatusCode::NOT_FOUND;
            Ok(not_found)
        }
    }
}

fn empty() -> BoxBody<Bytes, hyper::Error> {
    Empty::<Bytes>::new()
        .map_err(|never| match never {})
        .boxed()
}

fn full<T: Into<Bytes>>(chunk: T) -> BoxBody<Bytes, hyper::Error> {
    Full::new(chunk.into())
        .map_err(|never| match never {})
        .boxed()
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
                .serve_connection(io, service_fn(echo))
                .await
            {
                eprintln!("Error: {:?}", err);
            }
        });
    }
}
```

## Routing

Simple routing by matching method and path:

```rust
match (req.method(), req.uri().path()) {
    (&Method::POST, "/echo") => { /* handle */ }
    (&Method::GET, "/") => { /* handle */ }
    _ => { /* 404 */ }
}
```

## Body Handling Patterns

### Pass-through (Streaming)

Most efficient - no buffering:

```rust
Ok(Response::new(req.into_body().boxed()))
```

### Stream Transformation

Process frames as they arrive:

```rust
let frame_stream = req.into_body().map_frame(|frame| {
    if let Ok(data) = frame.into_data() {
        Frame::data(transform(data))
    } else {
        Frame::data(Bytes::new())
    }
});
```

### Buffering

For operations requiring full body:

```rust
// ALWAYS check size first!
let upper = req.body().size_hint().upper().unwrap_or(u64::MAX);
if upper > 1024 * 64 {
    return Err("too big");
}

let whole_body = req.collect().await?.to_bytes();
```

**Important**: Always set a max bounds when buffering to prevent memory exhaustion.

## Testing

```bash
# Basic echo
curl -X POST -d "hello" http://127.0.0.1:3000/echo
# Output: hello

# Uppercase
curl -X POST -d "hello" http://127.0.0.1:3000/echo/uppercase
# Output: HELLO

# Reversed
curl -X POST -d "hello" http://127.0.0.1:3000/echo/reversed
# Output: olleh
```

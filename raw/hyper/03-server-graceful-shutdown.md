# Hyper Server: Graceful Shutdown

Implementing graceful shutdown in hyper servers.

## What is Graceful Shutdown?

"A graceful shutdown is when a connection stops allowing new requests, while allowing currently in-flight requests to complete."

## Three Essential Components

1. **Shutdown Signal** - Triggers the shutdown (CTRL+C, timer, etc.)
2. **Accept Loop** - Server's connection acceptance
3. **Shutdown Watcher** - Coordinates shutdown across connections

## Dependencies

```toml
[dependencies]
hyper = { version = "1", features = ["full"] }
tokio = { version = "1", features = ["full"] }
http-body-util = "0.1"
hyper-util = { version = "0.1", features = ["full", "server-graceful"] }
```

## Complete Example

```rust
use std::convert::Infallible;
use std::net::SocketAddr;
use std::time::Duration;

use http_body_util::Full;
use hyper::body::Bytes;
use hyper::server::conn::http1;
use hyper::service::service_fn;
use hyper::{Request, Response};
use hyper_util::rt::TokioIo;
use hyper_util::server::graceful::GracefulShutdown;
use tokio::net::TcpListener;

async fn hello(_: Request<hyper::body::Incoming>) -> Result<Response<Full<Bytes>>, Infallible> {
    // Simulate some work
    tokio::time::sleep(Duration::from_secs(2)).await;
    Ok(Response::new(Full::new(Bytes::from("Hello, World!"))))
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error + Send + Sync>> {
    let addr = SocketAddr::from(([127, 0, 0, 1], 3000));
    let listener = TcpListener::bind(addr).await?;

    println!("Listening on http://{}", addr);

    // Create graceful shutdown coordinator
    let graceful = GracefulShutdown::new();

    // Shutdown signal (CTRL+C)
    let ctrl_c = async {
        tokio::signal::ctrl_c()
            .await
            .expect("failed to install CTRL+C handler");
    };

    tokio::pin!(ctrl_c);

    loop {
        tokio::select! {
            // Accept new connections
            Ok((stream, _addr)) = listener.accept() => {
                let io = TokioIo::new(stream);

                let conn = http1::Builder::new()
                    .serve_connection(io, service_fn(hello));

                // Watch this connection for graceful shutdown
                let conn = graceful.watch(conn);

                tokio::spawn(async move {
                    if let Err(err) = conn.await {
                        eprintln!("Error: {:?}", err);
                    }
                });
            }

            // Shutdown signal received
            _ = &mut ctrl_c => {
                println!("Graceful shutdown initiated...");
                break;
            }
        }
    }

    // Stop accepting new connections and wait for existing ones
    tokio::select! {
        _ = graceful.shutdown() => {
            println!("All connections finished");
        }
        _ = tokio::time::sleep(Duration::from_secs(10)) => {
            println!("Timed out waiting for connections");
        }
    }

    println!("Shutdown complete");
    Ok(())
}
```

## How It Works

### 1. Create GracefulShutdown

```rust
let graceful = GracefulShutdown::new();
```

### 2. Watch Each Connection

```rust
let conn = graceful.watch(conn);
```

This registers the connection with the shutdown coordinator.

### 3. Use tokio::select! for Accept Loop

```rust
loop {
    tokio::select! {
        Ok((stream, _)) = listener.accept() => {
            // Handle new connection
        }
        _ = &mut shutdown_signal => {
            break;  // Stop accepting
        }
    }
}
```

### 4. Wait for Shutdown

```rust
graceful.shutdown().await;
```

Or with timeout:

```rust
tokio::select! {
    _ = graceful.shutdown() => {}
    _ = tokio::time::sleep(Duration::from_secs(10)) => {
        eprintln!("Timeout waiting for connections");
    }
}
```

## Alternative Shutdown Signals

### Timer-based

```rust
let shutdown = async {
    tokio::time::sleep(Duration::from_secs(60)).await;
};
```

### Channel-based

```rust
use tokio::sync::oneshot;

let (tx, rx) = oneshot::channel();

// In another task
tx.send(()).unwrap();

// In main loop
tokio::select! {
    _ = rx => {
        break;
    }
}
```

## Testing

1. Start the server
2. Make a request: `curl http://127.0.0.1:3000`
3. While request is processing, press CTRL+C
4. Observe: The request completes, then server exits

## Note

The `GracefulShutdown` code is in `hyper-util`, which may change more frequently than stable `hyper` releases.

# Hello Tokio

This is your first async Tokio application.

## Complete Example

```rust
use mini_redis::{client, Result};

#[tokio::main]
async fn main() -> Result<()> {
    // Connect to the mini-redis server
    let mut client = client::connect("127.0.0.1:6379").await?;

    // Set the key "hello" to value "world"
    client.set("hello", "world".into()).await?;

    // Get the value of key "hello"
    let result = client.get("hello").await?;

    println!("got value from the server; result={:?}", result);

    Ok(())
}
```

## Running the Application

First, start the Mini-Redis server:

```bash
mini-redis-server
```

Then run your application:

```bash
cargo run
```

Expected output:
```
got value from the server; result=Some(b"world")
```

## Understanding the Code

### The `#[tokio::main]` Macro

```rust
#[tokio::main]
async fn main() {
    // ...
}
```

This attribute macro transforms the async main function into a synchronous entry point that:
1. Initializes the Tokio runtime
2. Executes the async code

It expands to approximately:

```rust
fn main() {
    let mut rt = tokio::runtime::Runtime::new().unwrap();
    rt.block_on(async {
        // Your async code here
    })
}
```

### Async/Await

Rust's `async fn` definitions return a Future. The `.await` operator suspends execution until the operation completes.

```rust
// This is async - it returns immediately with a Future
let connection_future = client::connect("127.0.0.1:6379");

// This awaits the future - execution suspends until connected
let mut client = connection_future.await?;
```

### Key Insight: Lazy Futures

Unlike other languages, Rust futures are lazy:
- Calling an async function doesn't execute it immediately
- It returns a Future that represents the computation
- The computation only runs when you `.await` it

```rust
// This does NOT connect yet
let future = client::connect("127.0.0.1:6379");

// This actually connects
let client = future.await?;
```

## Cargo Features

The `"full"` feature enables all Tokio functionality:

```toml
tokio = { version = "1", features = ["full"] }
```

For smaller binaries, you can enable specific features:

```toml
tokio = { version = "1", features = ["rt-multi-thread", "net", "macros"] }
```

Common features:
- `rt-multi-thread` - Multi-threaded runtime
- `rt` - Single-threaded runtime
- `net` - TCP/UDP support
- `io-util` - I/O utilities
- `macros` - `#[tokio::main]` and `#[tokio::test]`
- `sync` - Synchronization primitives
- `time` - Time utilities

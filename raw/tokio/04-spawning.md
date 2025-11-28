# Spawning

This section covers building a Redis server that handles concurrent connections using Tokio's task spawning mechanism.

## Accepting Connections

```rust
use tokio::net::{TcpListener, TcpStream};

#[tokio::main]
async fn main() {
    let listener = TcpListener::bind("127.0.0.1:6379").await.unwrap();

    loop {
        let (socket, _) = listener.accept().await.unwrap();
        process(socket).await;
    }
}

async fn process(socket: TcpStream) {
    println!("processing connection");
}
```

**Problem**: This processes connections sequentially. Only one connection can be handled at a time.

## Concurrency vs Parallelism

> "Concurrency and parallelism are not the same thing."

- **Concurrency**: Multiple tasks making progress (possibly on one thread)
- **Parallelism**: Multiple tasks running simultaneously (on multiple threads)

Tokio enables concurrency through async code without requiring multiple threads.

## Spawning Tasks

Use `tokio::spawn()` to run tasks concurrently:

```rust
use tokio::net::{TcpListener, TcpStream};

#[tokio::main]
async fn main() {
    let listener = TcpListener::bind("127.0.0.1:6379").await.unwrap();

    loop {
        let (socket, _) = listener.accept().await.unwrap();

        // Spawn a new task for each connection
        tokio::spawn(async move {
            process(socket).await;
        });
    }
}
```

Now multiple connections are processed concurrently.

## Task Constraints

### `'static` Lifetime

Spawned tasks must be `'static`:

```rust
// This fails - v is borrowed
let v = vec![1, 2, 3];
tokio::spawn(async {
    println!("{:?}", v);  // Error!
});
```

Use `async move` to transfer ownership:

```rust
let v = vec![1, 2, 3];
tokio::spawn(async move {
    println!("{:?}", v);  // OK - v is owned
});
```

### `Send` Trait

Tasks must be `Send` because Tokio can move them between threads:

```rust
// This fails - Rc is not Send
use std::rc::Rc;

tokio::spawn(async {
    let rc = Rc::new("hello");
    some_async_function().await;  // rc held across await
    println!("{}", rc);  // Error!
});
```

Use `Arc` for shared ownership across await points:

```rust
use std::sync::Arc;

tokio::spawn(async {
    let arc = Arc::new("hello");
    some_async_function().await;
    println!("{}", arc);  // OK
});
```

## Complete Server Example

```rust
use mini_redis::{Connection, Frame};
use std::collections::HashMap;
use tokio::net::{TcpListener, TcpStream};

#[tokio::main]
async fn main() {
    let listener = TcpListener::bind("127.0.0.1:6379").await.unwrap();

    loop {
        let (socket, _) = listener.accept().await.unwrap();
        tokio::spawn(async move {
            process(socket).await;
        });
    }
}

async fn process(socket: TcpStream) {
    use mini_redis::Command::{self, Get, Set};

    let mut db = HashMap::new();
    let mut connection = Connection::new(socket);

    while let Some(frame) = connection.read_frame().await.unwrap() {
        let response = match Command::from_frame(frame).unwrap() {
            Set(cmd) => {
                db.insert(cmd.key().to_string(), cmd.value().to_vec());
                Frame::Simple("OK".to_string())
            }
            Get(cmd) => {
                if let Some(value) = db.get(cmd.key()) {
                    Frame::Bulk(value.clone().into())
                } else {
                    Frame::Null
                }
            }
            cmd => panic!("unimplemented {:?}", cmd),
        };

        connection.write_frame(&response).await.unwrap();
    }
}
```

**Limitation**: Each connection has its own `HashMap`. Data isn't shared between connections.

## JoinHandle

`tokio::spawn` returns a `JoinHandle`:

```rust
let handle = tokio::spawn(async {
    // do some work
    "return value"
});

// Wait for the task to complete
let result = handle.await.unwrap();
println!("task returned: {}", result);
```

If a task panics, the `JoinHandle` returns an `Err`.

# Shared State

This tutorial demonstrates how to share state across multiple connections in a Tokio-based key-value server.

## Two Strategies

1. **Mutex-based**: Guard shared state with a Mutex - best for simple data with sync operations
2. **Message passing**: Spawn a manager task and use channels - ideal for async I/O operations

This section covers the Mutex approach. The next section covers channels.

## Dependencies

Add the `bytes` crate:

```toml
[dependencies]
bytes = "1"
```

## Type Definition

```rust
use bytes::Bytes;
use std::collections::HashMap;
use std::sync::{Arc, Mutex};

type Db = Arc<Mutex<HashMap<String, Bytes>>>;
```

## Implementation

### Main Function

```rust
use tokio::net::TcpListener;

#[tokio::main]
async fn main() {
    let listener = TcpListener::bind("127.0.0.1:6379").await.unwrap();

    let db = Arc::new(Mutex::new(HashMap::new()));

    loop {
        let (socket, _) = listener.accept().await.unwrap();
        let db = db.clone();

        tokio::spawn(async move {
            process(socket, db).await;
        });
    }
}
```

### Process Function

```rust
use mini_redis::{Connection, Frame};
use tokio::net::TcpStream;

async fn process(socket: TcpStream, db: Db) {
    use mini_redis::Command::{self, Get, Set};

    let mut connection = Connection::new(socket);

    while let Some(frame) = connection.read_frame().await.unwrap() {
        let response = match Command::from_frame(frame).unwrap() {
            Set(cmd) => {
                let mut db = db.lock().unwrap();
                db.insert(cmd.key().to_string(), cmd.value().clone());
                Frame::Simple("OK".to_string())
            }
            Get(cmd) => {
                let db = db.lock().unwrap();
                if let Some(value) = db.get(cmd.key()) {
                    Frame::Bulk(value.clone())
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

## std::sync::Mutex vs tokio::sync::Mutex

**Use `std::sync::Mutex`** when:
- Lock is held for short durations
- No async operations while holding the lock
- Low contention

**Use `tokio::sync::Mutex`** when:
- Lock must be held across `.await` points
- Lock acquisition itself should be async

## Critical: MutexGuard Across .await

**This fails!**

```rust
use std::sync::Mutex;

async fn increment_and_do_stuff(mutex: &Mutex<i32>) {
    let mut lock = mutex.lock().unwrap();
    *lock += 1;

    do_something_async().await;  // Error: MutexGuard held across await
}
```

`std::sync::MutexGuard` is not `Send`, so it can't be held across await points.

**Solution 1: Explicit Scoping**

```rust
async fn increment_and_do_stuff(mutex: &Mutex<i32>) {
    {
        let mut lock = mutex.lock().unwrap();
        *lock += 1;
    } // Lock released here

    do_something_async().await;  // OK
}
```

**Solution 2: Wrapper Methods**

```rust
struct CanIncrement {
    mutex: Mutex<i32>,
}

impl CanIncrement {
    fn increment(&self) {
        let mut lock = self.mutex.lock().unwrap();
        *lock += 1;
    }
}

async fn increment_and_do_stuff(can_incr: &CanIncrement) {
    can_incr.increment();
    do_something_async().await;
}
```

**Solution 3: Tokio's Async Mutex**

```rust
use tokio::sync::Mutex;

async fn increment_and_do_stuff(mutex: &Mutex<i32>) {
    let mut lock = mutex.lock().await;
    *lock += 1;

    do_something_async().await;  // OK - can hold across await
}
```

## Mutex Sharding

For high-contention scenarios, shard the data:

```rust
type ShardedDb = Arc<Vec<Mutex<HashMap<String, Vec<u8>>>>>;

fn new_sharded_db(num_shards: usize) -> ShardedDb {
    let mut db = Vec::with_capacity(num_shards);
    for _ in 0..num_shards {
        db.push(Mutex::new(HashMap::new()));
    }
    Arc::new(db)
}

fn get_shard(key: &str, num_shards: usize) -> usize {
    let mut hasher = DefaultHasher::new();
    key.hash(&mut hasher);
    hasher.finish() as usize % num_shards
}
```

Usage:

```rust
let db = new_sharded_db(16);
let shard = get_shard("my_key", 16);
let mut lock = db[shard].lock().unwrap();
lock.insert("my_key".to_string(), value);
```

## Best Practices

1. Keep critical sections short
2. Don't hold locks across await points with `std::sync::Mutex`
3. Use sharding for high-contention workloads
4. Consider message passing for complex async operations

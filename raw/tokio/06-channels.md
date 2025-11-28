# Channels

This tutorial teaches message passing in Tokio using channels.

## The Problem

When multiple tasks need shared resource access:
- Direct sharing fails (no `Copy`, needs `&mut self`)
- `std::sync::Mutex` blocks with `.await` held
- `tokio::sync::Mutex` limits concurrent requests

## The Solution: Message Passing

Spawn a dedicated manager task that:
1. Owns the resource
2. Receives commands through a channel
3. Executes them and sends responses back

## Tokio's Channel Types

| Channel | Producers | Consumers | Description |
|---------|-----------|-----------|-------------|
| `mpsc` | Many | One | Multi-producer, single-consumer |
| `oneshot` | One | One | Single value, one-time use |
| `broadcast` | Many | Many | Each receiver sees every value |
| `watch` | One | Many | Receivers see most recent value |

## Implementation

### Step 1: Define Command Type

```rust
use bytes::Bytes;
use tokio::sync::oneshot;

type Responder<T> = oneshot::Sender<mini_redis::Result<T>>;

#[derive(Debug)]
enum Command {
    Get {
        key: String,
        resp: Responder<Option<Bytes>>,
    },
    Set {
        key: String,
        val: Bytes,
        resp: Responder<()>,
    },
}
```

### Step 2: Create Channel

```rust
use tokio::sync::mpsc;

#[tokio::main]
async fn main() {
    // Create channel with buffer of 32 messages
    let (tx, mut rx) = mpsc::channel(32);

    // ... spawn tasks
}
```

### Step 3: Spawn Manager Task

```rust
use mini_redis::client;

let manager = tokio::spawn(async move {
    let mut client = client::connect("127.0.0.1:6379").await.unwrap();

    while let Some(cmd) = rx.recv().await {
        match cmd {
            Command::Get { key, resp } => {
                let res = client.get(&key).await;
                let _ = resp.send(res);
            }
            Command::Set { key, val, resp } => {
                let res = client.set(&key, val).await;
                let _ = resp.send(res);
            }
        }
    }
});
```

### Step 4: Send Commands

```rust
// Clone sender for each task
let tx2 = tx.clone();

// Task 1: GET
let t1 = tokio::spawn(async move {
    let (resp_tx, resp_rx) = oneshot::channel();

    let cmd = Command::Get {
        key: "foo".to_string(),
        resp: resp_tx,
    };

    tx.send(cmd).await.unwrap();

    let res = resp_rx.await;
    println!("GOT = {:?}", res);
});

// Task 2: SET
let t2 = tokio::spawn(async move {
    let (resp_tx, resp_rx) = oneshot::channel();

    let cmd = Command::Set {
        key: "foo".to_string(),
        val: "bar".into(),
        resp: resp_tx,
    };

    tx2.send(cmd).await.unwrap();

    let res = resp_rx.await;
    println!("SET = {:?}", res);
});

// Wait for all tasks
t1.await.unwrap();
t2.await.unwrap();
manager.await.unwrap();
```

## Complete Example

```rust
use bytes::Bytes;
use mini_redis::client;
use tokio::sync::{mpsc, oneshot};

type Responder<T> = oneshot::Sender<mini_redis::Result<T>>;

#[derive(Debug)]
enum Command {
    Get {
        key: String,
        resp: Responder<Option<Bytes>>,
    },
    Set {
        key: String,
        val: Bytes,
        resp: Responder<()>,
    },
}

#[tokio::main]
async fn main() {
    let (tx, mut rx) = mpsc::channel(32);
    let tx2 = tx.clone();

    let manager = tokio::spawn(async move {
        let mut client = client::connect("127.0.0.1:6379").await.unwrap();

        while let Some(cmd) = rx.recv().await {
            match cmd {
                Command::Get { key, resp } => {
                    let res = client.get(&key).await;
                    let _ = resp.send(res);
                }
                Command::Set { key, val, resp } => {
                    let res = client.set(&key, val).await;
                    let _ = resp.send(res);
                }
            }
        }
    });

    let t1 = tokio::spawn(async move {
        let (resp_tx, resp_rx) = oneshot::channel();
        let cmd = Command::Get {
            key: "hello".to_string(),
            resp: resp_tx,
        };
        tx.send(cmd).await.unwrap();
        let res = resp_rx.await;
        println!("GOT = {:?}", res);
    });

    let t2 = tokio::spawn(async move {
        let (resp_tx, resp_rx) = oneshot::channel();
        let cmd = Command::Set {
            key: "hello".to_string(),
            val: "world".into(),
            resp: resp_tx,
        };
        tx2.send(cmd).await.unwrap();
        let res = resp_rx.await;
        println!("SET = {:?}", res);
    });

    t1.await.unwrap();
    t2.await.unwrap();
    manager.await.unwrap();
}
```

## Backpressure

Always use bounded channels to prevent memory exhaustion:

```rust
// Good: bounded channel
let (tx, rx) = mpsc::channel(32);

// When full, send().await blocks
tx.send(msg).await?;
```

The channel capacity limits how many messages can be buffered. When full, `send().await` waits until space is available.

## Dropping the Sender

When all senders are dropped, the receiver's `recv()` returns `None`, signaling shutdown:

```rust
// Manager exits when all senders are dropped
while let Some(cmd) = rx.recv().await {
    // process command
}
// All senders dropped, loop exits
```

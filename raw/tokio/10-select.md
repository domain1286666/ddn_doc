# Select

The `tokio::select!` macro waits on multiple async computations, returning when any single one completes.

## Basic Usage

```rust
use tokio::sync::oneshot;

#[tokio::main]
async fn main() {
    let (tx1, rx1) = oneshot::channel();
    let (tx2, rx2) = oneshot::channel();

    tokio::spawn(async {
        tx1.send("one").unwrap();
    });

    tokio::spawn(async {
        tx2.send("two").unwrap();
    });

    tokio::select! {
        val = rx1 => {
            println!("rx1 completed first with {:?}", val);
        }
        val = rx2 => {
            println!("rx2 completed first with {:?}", val);
        }
    }
}
```

## Syntax

```rust
<pattern> = <async expression> => <handler>,
```

All async expressions run concurrently. When one completes, remaining branches are dropped (cancelled).

## Cancellation

Dropping a future cancels it:

```rust
async fn some_operation() -> String {
    // When dropped, this is cancelled
    tokio::time::sleep(Duration::from_secs(10)).await;
    "done".to_string()
}

tokio::select! {
    result = some_operation() => {
        println!("completed: {}", result);
    }
    _ = tokio::time::sleep(Duration::from_secs(1)) => {
        println!("timeout - some_operation cancelled");
    }
}
```

## Return Values

All handlers must return the same type:

```rust
let result = tokio::select! {
    val = rx1 => val.unwrap(),
    val = rx2 => val.unwrap(),
};
```

## Pattern Matching

Use patterns to filter results:

```rust
tokio::select! {
    Ok(val) = rx1 => {
        println!("got value: {}", val);
    }
    else => {
        println!("no match");
    }
}
```

## Borrowing

Unlike spawning, `select!` allows borrowing:

```rust
let data = vec![1, 2, 3];

tokio::select! {
    _ = async_operation(&data) => {}  // Can borrow
    _ = another_operation(&data) => {}  // Can borrow same data
}
```

Mutable borrowing in handlers is allowed since only one executes:

```rust
let mut data = String::new();

tokio::select! {
    _ = rx1 => {
        data.push_str("rx1");  // Mutable borrow OK
    }
    _ = rx2 => {
        data.push_str("rx2");  // Only one runs
    }
}
```

## Loops with Select

```rust
loop {
    tokio::select! {
        Some(msg) = rx.recv() => {
            println!("got: {}", msg);
        }
        else => break,  // Channel closed
    }
}
```

## Resuming Operations

Use `tokio::pin!` to track operations across iterations:

```rust
let operation = some_async_fn();
tokio::pin!(operation);

loop {
    tokio::select! {
        _ = &mut operation => {
            println!("operation completed");
            break;
        }
        Some(msg) = rx.recv() => {
            // Handle message, operation continues
        }
    }
}
```

## Preconditions

Disable branches with conditions:

```rust
let mut done = false;

tokio::select! {
    result = operation(), if !done => {
        done = true;
        // Handle result
    }
    _ = other() => {
        // Always runs
    }
}
```

## spawn vs select!

| Feature | `tokio::spawn` | `tokio::select!` |
|---------|---------------|------------------|
| Execution | Independent tasks | Multiplexed on one task |
| Threading | May run on different threads | Same task, never simultaneous |
| Data | Requires `'static` + `Send` | Can borrow |
| Cancellation | Manual via `JoinHandle` | Automatic on completion |

## Fairness

By default, branches are checked in order. Use `biased;` for deterministic selection:

```rust
tokio::select! {
    biased;

    _ = high_priority() => {}
    _ = low_priority() => {}
}
```

Or rely on random selection (default) to prevent starvation.

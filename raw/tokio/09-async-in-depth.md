# Async in Depth

Understanding how async Rust works at a deeper level.

## Futures

The `Future` trait is the foundation of async Rust:

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Future {
    type Output;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

Key insight: "A Rust future does not represent a computation happening in the background, rather the Rust future **is** the computation itself."

## Poll States

```rust
enum Poll<T> {
    Ready(T),   // Value is available
    Pending,    // Value not yet ready
}
```

## How Async Functions Work

When you call an async function, it returns a future:

```rust
async fn my_async_fn() -> u32 {
    42
}

// Calling returns a Future, doesn't execute
let future = my_async_fn();

// Awaiting executes and gets the value
let value = future.await;
```

## State Machines

The compiler transforms async functions into state machines:

```rust
async fn example() {
    let a = step_one().await;
    let b = step_two(a).await;
}

// Becomes approximately:
enum ExampleFuture {
    StepOne { fut: StepOneFuture },
    StepTwo { fut: StepTwoFuture, a: ValueFromStepOne },
    Done,
}
```

## Executors and Polling

Futures don't run themselves. An **executor** drives them:

```rust
fn main() {
    // Create a runtime/executor
    let rt = tokio::runtime::Runtime::new().unwrap();

    // Submit future to executor
    rt.block_on(async {
        // Future runs here
    });
}
```

The executor calls `poll()` repeatedly until `Ready` is returned.

## Wakers

The challenge: How does the executor know when to poll again?

**Wakers** solve this:

```rust
fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
    if self.is_ready() {
        Poll::Ready(self.value())
    } else {
        // Store the waker
        self.waker = Some(cx.waker().clone());
        Poll::Pending
    }
}

// Later, when resource is ready:
if let Some(waker) = self.waker.take() {
    waker.wake();  // Notify executor to poll again
}
```

## Implementing a Future

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};
use std::time::{Duration, Instant};

struct Delay {
    when: Instant,
}

impl Future for Delay {
    type Output = ();

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        if Instant::now() >= self.when {
            Poll::Ready(())
        } else {
            // Schedule wake-up
            let waker = cx.waker().clone();
            let when = self.when;

            std::thread::spawn(move || {
                let now = Instant::now();
                if now < when {
                    std::thread::sleep(when - now);
                }
                waker.wake();
            });

            Poll::Pending
        }
    }
}
```

## The Critical Rule

> "When a future returns `Poll::Pending`, it **must** ensure that the waker is signaled at some point. Forgetting to do this results in the task hanging indefinitely."

## Waker Updates

A future may move between tasks. Always update stored wakers:

```rust
fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
    let this = self.get_mut();

    // Always update the waker
    this.waker = Some(cx.waker().clone());

    if this.is_ready() {
        Poll::Ready(this.take_value())
    } else {
        Poll::Pending
    }
}
```

## Pin

`Pin` prevents a future from moving in memory. Required because:
- Self-referential structures can be created
- Moving would invalidate internal pointers

```rust
use std::pin::Pin;

fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>
```

For most use cases, let Tokio handle pinning through `tokio::pin!` or `Box::pin`.

## Notify Pattern

A common pattern for implementing wakers:

```rust
use tokio::sync::Notify;
use std::sync::Arc;

struct MyFuture {
    notify: Arc<Notify>,
}

impl Future for MyFuture {
    type Output = ();

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        // Check if ready
        if self.is_ready() {
            return Poll::Ready(());
        }

        // Register waker
        let notify = self.notify.clone();
        let waker = cx.waker().clone();

        tokio::spawn(async move {
            notify.notified().await;
            waker.wake();
        });

        Poll::Pending
    }
}
```

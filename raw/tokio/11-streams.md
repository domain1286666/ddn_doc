# Streams

Streams are the async equivalent of iterators.

## The Stream Trait

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Stream {
    type Item;

    fn poll_next(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>
    ) -> Poll<Option<Self::Item>>;
}
```

## Dependencies

```toml
[dependencies]
tokio-stream = "0.1"
```

## Basic Usage

```rust
use tokio_stream::StreamExt;

#[tokio::main]
async fn main() {
    let mut stream = tokio_stream::iter(&[1, 2, 3]);

    while let Some(v) = stream.next().await {
        println!("GOT = {:?}", v);
    }
}
```

## Stream Adapters

### `map`

Transform each value:

```rust
let stream = stream.map(|x| x * 2);
```

### `filter`

Keep matching values:

```rust
let stream = stream.filter(|x| *x > 5);
```

### `filter_map`

Combined filter and map:

```rust
let stream = stream.filter_map(|x| {
    if x > 5 { Some(x * 2) } else { None }
});
```

### `take`

Limit number of items:

```rust
let stream = stream.take(3);
```

### `collect`

Gather into collection:

```rust
let items: Vec<_> = stream.collect().await;
```

## Chaining Adapters

```rust
use tokio_stream::StreamExt;

let messages = subscriber
    .into_stream()
    .filter(|msg| msg.is_ok())
    .map(|msg| msg.unwrap())
    .filter(|msg| msg.content.len() == 1)
    .take(3);
```

## Pinning Streams

Streams from `into_stream()` require pinning:

```rust
let messages = subscriber.into_stream();
tokio::pin!(messages);

while let Some(msg) = messages.next().await {
    println!("got = {:?}", msg);
}
```

Without pinning, you get `Unpin` trait errors.

## Creating Streams

### From Iterator

```rust
use tokio_stream::StreamExt;

let stream = tokio_stream::iter(vec![1, 2, 3]);
```

### From Channel

```rust
use tokio::sync::mpsc;
use tokio_stream::wrappers::ReceiverStream;

let (tx, rx) = mpsc::channel(10);
let stream = ReceiverStream::new(rx);
```

### Using async-stream

For complex streams, use the `async-stream` crate:

```rust
use async_stream::stream;

let s = stream! {
    for i in 0..3 {
        yield i;
    }
};
```

## Implementing Stream Manually

```rust
use std::pin::Pin;
use std::task::{Context, Poll};
use tokio_stream::Stream;

struct Counter {
    count: usize,
    max: usize,
}

impl Stream for Counter {
    type Item = usize;

    fn poll_next(
        mut self: Pin<&mut Self>,
        _cx: &mut Context<'_>
    ) -> Poll<Option<Self::Item>> {
        if self.count < self.max {
            self.count += 1;
            Poll::Ready(Some(self.count))
        } else {
            Poll::Ready(None)
        }
    }
}
```

## Stream Wrappers

The `tokio-stream` crate provides wrappers:

```rust
use tokio_stream::wrappers::{
    BroadcastStream,
    ReceiverStream,
    WatchStream,
    IntervalStream,
};
```

## Timeout on Streams

```rust
use tokio_stream::StreamExt;
use std::time::Duration;

let stream = stream.timeout(Duration::from_secs(10));

while let Some(result) = stream.next().await {
    match result {
        Ok(value) => println!("got: {:?}", value),
        Err(_) => println!("timeout"),
    }
}
```

## Merging Streams

```rust
use tokio_stream::StreamExt;

let merged = stream1.merge(stream2);

while let Some(item) = merged.next().await {
    // Items from either stream
}
```

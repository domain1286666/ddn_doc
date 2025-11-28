# Quinn: Data Transfer

How to send and receive data over QUIC connections.

## Stream Types

QUIC provides two types of streams:

### Bidirectional Streams

Both sides can send and receive:

```rust
// Open a bidirectional stream
let (mut send, mut recv) = connection.open_bi().await?;

// Send data
send.write_all(b"Hello from client").await?;
send.finish().await?;

// Receive response
let mut buf = vec![0u8; 1024];
let n = recv.read(&mut buf).await?.unwrap_or(0);
println!("Received: {}", String::from_utf8_lossy(&buf[..n]));
```

### Unidirectional Streams

One direction only:

```rust
// Open send-only stream
let mut send = connection.open_uni().await?;
send.write_all(b"One-way message").await?;
send.finish().await?;

// Accept receive-only stream
let mut recv = connection.accept_uni().await?;
let data = recv.read_to_end(1024).await?;
```

## Server: Accepting Streams

```rust
async fn handle_connection(connection: Connection) {
    loop {
        // Accept bidirectional streams
        match connection.accept_bi().await {
            Ok((mut send, mut recv)) => {
                tokio::spawn(async move {
                    // Read request
                    let mut buf = vec![0u8; 4096];
                    let n = recv.read(&mut buf).await
                        .unwrap()
                        .unwrap_or(0);

                    // Process and respond
                    let response = process_request(&buf[..n]);
                    send.write_all(&response).await.unwrap();
                    send.finish().await.unwrap();
                });
            }
            Err(quinn::ConnectionError::ApplicationClosed { .. }) => {
                println!("Connection closed");
                break;
            }
            Err(e) => {
                eprintln!("Error: {}", e);
                break;
            }
        }
    }
}
```

## Client: Opening Streams

```rust
async fn send_request(connection: &Connection, data: &[u8]) -> Result<Vec<u8>, Box<dyn std::error::Error>> {
    let (mut send, mut recv) = connection.open_bi().await?;

    // Send request
    send.write_all(data).await?;
    send.finish().await?;

    // Read response
    let response = recv.read_to_end(64 * 1024).await?;
    Ok(response)
}
```

## Datagrams (Unreliable Messages)

For small, unreliable messages:

```rust
// Send datagram
connection.send_datagram(bytes::Bytes::from("ping"))?;

// Receive datagram
let datagram = connection.read_datagram().await?;
println!("Got datagram: {:?}", datagram);
```

Datagrams are:
- Not guaranteed to arrive
- Not ordered
- Limited in size (usually <1200 bytes)
- Lower latency than streams

## Stream Limits

QUIC imposes limits on concurrent streams:

```rust
// Configure max concurrent streams
let transport_config = quinn::TransportConfig::default();
transport_config.max_concurrent_bidi_streams(100u32.into());
transport_config.max_concurrent_uni_streams(100u32.into());
```

## Reading Patterns

### Read to End

```rust
let data = recv.read_to_end(max_size).await?;
```

### Read Exact

```rust
let mut buf = [0u8; 1024];
recv.read_exact(&mut buf).await?;
```

### Incremental Read

```rust
let mut buf = vec![0u8; 4096];
loop {
    match recv.read(&mut buf).await? {
        Some(n) => {
            process(&buf[..n]);
        }
        None => break, // Stream finished
    }
}
```

## Writing Patterns

### Write All

```rust
send.write_all(b"complete message").await?;
```

### Chunked Writing

```rust
for chunk in data.chunks(1024) {
    send.write_chunk(bytes::Bytes::copy_from_slice(chunk)).await?;
}
```

### Finish Stream

```rust
// Signal no more data will be sent
send.finish().await?;
```

## Error Handling

```rust
use quinn::{ReadError, WriteError, ConnectionError};

// Read errors
match recv.read(&mut buf).await {
    Ok(Some(n)) => { /* got data */ }
    Ok(None) => { /* stream finished */ }
    Err(ReadError::Reset(code)) => {
        println!("Stream reset with code: {}", code);
    }
    Err(ReadError::ConnectionLost(e)) => {
        println!("Connection lost: {:?}", e);
    }
}

// Write errors
match send.write_all(data).await {
    Ok(()) => { /* success */ }
    Err(WriteError::Stopped(code)) => {
        println!("Write stopped with code: {}", code);
    }
    Err(WriteError::ConnectionLost(e)) => {
        println!("Connection lost: {:?}", e);
    }
}
```

## Complete Echo Example

### Server

```rust
async fn handle_connection(connection: Connection) {
    while let Ok((mut send, mut recv)) = connection.accept_bi().await {
        tokio::spawn(async move {
            let mut buf = vec![0u8; 4096];
            while let Ok(Some(n)) = recv.read(&mut buf).await {
                if send.write_all(&buf[..n]).await.is_err() {
                    break;
                }
            }
            let _ = send.finish().await;
        });
    }
}
```

### Client

```rust
async fn echo_client(connection: Connection) -> Result<(), Box<dyn std::error::Error>> {
    let (mut send, mut recv) = connection.open_bi().await?;

    send.write_all(b"Hello, QUIC!").await?;
    send.finish().await?;

    let response = recv.read_to_end(1024).await?;
    println!("Echo: {}", String::from_utf8_lossy(&response));

    Ok(())
}
```

# Quinn: Connection Setup

How to establish QUIC connections using Quinn.

## The Endpoint

The `Endpoint` is the entry point of the library, handling both outgoing and incoming connections.

## Constants

```rust
use std::net::SocketAddr;

const SERVER_ADDR: SocketAddr = SocketAddr::new(
    std::net::IpAddr::V4(std::net::Ipv4Addr::LOCALHOST),
    5001
);

const CLIENT_ADDR: SocketAddr = SocketAddr::new(
    std::net::IpAddr::V4(std::net::Ipv4Addr::LOCALHOST),
    5000
);

const SERVER_NAME: &str = "localhost";
```

## Server Setup

```rust
use quinn::{Endpoint, ServerConfig};
use std::sync::Arc;

async fn run_server() -> Result<(), Box<dyn std::error::Error>> {
    // Load certificates (see certificate chapter)
    let server_config = configure_server()?;

    // Bind to address
    let endpoint = Endpoint::server(server_config, SERVER_ADDR)?;

    println!("Server listening on {}", SERVER_ADDR);

    // Accept connections
    while let Some(incoming) = endpoint.accept().await {
        tokio::spawn(async move {
            match incoming.await {
                Ok(connection) => {
                    println!("Connection from {}", connection.remote_address());
                    handle_connection(connection).await;
                }
                Err(e) => {
                    eprintln!("Connection failed: {}", e);
                }
            }
        });
    }

    Ok(())
}
```

## Client Setup

```rust
use quinn::Endpoint;

async fn run_client() -> Result<(), Box<dyn std::error::Error>> {
    // Configure client (see certificate chapter)
    let client_config = configure_client()?;

    // Create endpoint
    let mut endpoint = Endpoint::client(CLIENT_ADDR)?;
    endpoint.set_default_client_config(client_config);

    // Connect to server
    let connection = endpoint
        .connect(SERVER_ADDR, SERVER_NAME)?
        .await?;

    println!("Connected to {}", connection.remote_address());

    // Use the connection
    handle_client(connection).await?;

    // Close endpoint
    endpoint.wait_idle().await;

    Ok(())
}
```

## Important: SERVER_NAME

The `SERVER_NAME` argument must match the DNS name in the server's certificate.

```rust
// If certificate is for "example.com"
let connection = endpoint.connect(server_addr, "example.com")?.await?;

// If certificate is for "localhost"
let connection = endpoint.connect(server_addr, "localhost")?.await?;
```

## Complete Example

### Server

```rust
use quinn::{Endpoint, ServerConfig, Connection};
use std::sync::Arc;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Generate self-signed certificate for demo
    let cert = rcgen::generate_simple_self_signed(vec!["localhost".into()])?;
    let cert_der = cert.cert.der().clone();
    let key_der = rustls::pki_types::PrivateKeyDer::try_from(
        cert.key_pair.serialize_der()
    )?;

    let server_config = ServerConfig::with_single_cert(
        vec![cert_der],
        key_der
    )?;

    let endpoint = Endpoint::server(server_config, "127.0.0.1:5001".parse()?)?;

    println!("Server listening...");

    while let Some(incoming) = endpoint.accept().await {
        tokio::spawn(async move {
            if let Ok(conn) = incoming.await {
                println!("New connection: {}", conn.remote_address());
            }
        });
    }

    Ok(())
}
```

### Client

```rust
use quinn::Endpoint;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let endpoint = Endpoint::client("0.0.0.0:0".parse()?)?;

    // For development: skip certificate verification
    // In production: use proper certificate validation
    let connection = endpoint
        .connect("127.0.0.1:5001".parse()?, "localhost")?
        .await?;

    println!("Connected!");

    // Use connection...

    connection.close(0u32.into(), b"done");
    endpoint.wait_idle().await;

    Ok(())
}
```

## Connection States

```rust
// Check if connection is still open
if connection.close_reason().is_none() {
    println!("Connection is active");
}

// Get connection statistics
let stats = connection.stats();
println!("RTT: {:?}", stats.path.rtt);

// Close connection
connection.close(0u32.into(), b"goodbye");
```

## Next Steps

After establishing a connection, you can:
1. Open streams for data transfer
2. Send datagrams for unreliable messages
3. Handle connection events

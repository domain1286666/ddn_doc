# Handling panics

When a panic happens in Pingora while processing a request, the panic is isolated to that request. The server is not affected; neither is any other ongoing request. Sockets acquired by the panicking requests are dropped (closed). The panics will be captured by the tokio runtime and then ignored.

## Monitoring panics

Pingora has built-in Sentry integration. Users can configure Sentry to monitor the panics and other errors.

```rust
use sentry;

fn main() {
    let mut my_server = Server::new(None).unwrap();

    // Configure Sentry
    my_server.sentry = Some(
        sentry::ClientOptions {
            dsn: "SENTRY_DSN".into_dsn().unwrap(),
            ..Default::default()
        }
    );

    my_server.bootstrap();
    my_server.run_forever();
}
```

## Best Practices

Although panics will not bring down the server, using panics as a general error handling strategy is strongly discouraged.

Panics should be reserved for unexpected logic errors. Expected failures, such as network timeouts, should be handled as proper errors.

### Do
```rust
// Use Result for expected failures
async fn connect_upstream(&self) -> Result<Connection, Error> {
    match TcpStream::connect(addr).await {
        Ok(stream) => Ok(stream),
        Err(e) => Err(Error::new(ErrorType::ConnectError).because(e))
    }
}
```

### Don't
```rust
// Don't panic on expected failures
async fn connect_upstream(&self) -> Connection {
    TcpStream::connect(addr).await.expect("connection failed") // Bad!
}
```

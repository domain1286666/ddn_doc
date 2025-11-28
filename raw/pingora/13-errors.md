# How to return errors

The `pingora-error` crate defines a custom `Result` and `Error` struct for Pingora.

## Creating and returning errors

### The Error struct

The `Error` struct is the building block of Pingora error handling. It has a type (ErrorType), a source (ErrorSource), a cause, and a context.

```rust
use pingora_error::{Error, ErrorType, ErrorSource, Result};

// Create a new error
let err = Error::new(ErrorType::ConnectTimedout);

// Create an error from another error
let err = Error::because(
    ErrorType::InternalError,
    "Failed to process request",
    original_error
);
```

### Returning errors

The `Error` struct provides several helpers for creating and propagating errors.

#### `Error::explain()`

This is for creating an error with a context string without a cause.

```rust
fn validate_request(req: &RequestHeader) -> Result<()> {
    if req.headers.get("Authorization").is_none() {
        return Err(Error::explain(
            ErrorType::HTTPStatus(401),
            "Missing authorization header"
        ));
    }
    Ok(())
}
```

#### `explain_err()`

This is for adding a context string to an existing `Result::Err`.

```rust
fn load_config() -> Result<Config> {
    std::fs::read_to_string("/etc/pingora/config.yaml")
        .explain_err(ErrorType::FileOpenError, |_| "Failed to read config file")
        .and_then(|s| parse_yaml(&s))
}
```

#### `Error::because()`

This is for creating a new error that wraps another error.

```rust
fn connect_upstream(addr: &str) -> Result<TcpStream> {
    TcpStream::connect(addr)
        .map_err(|e| Error::because(
            ErrorType::ConnectError,
            format!("Failed to connect to {}", addr),
            e
        ))
}
```

#### `or_err()`

This is for converting an `Option` or `Result` to a `pingora_error::Result`.

```rust
fn get_header_value(req: &RequestHeader, name: &str) -> Result<&str> {
    req.headers
        .get(name)
        .or_err(ErrorType::InvalidHTTPHeader, || format!("Missing header: {}", name))?
        .to_str()
        .or_err(ErrorType::InvalidHTTPHeader, || "Invalid header value")
}
```

## Error Types

Common error types include:

| ErrorType | Description |
|-----------|-------------|
| `ConnectTimedout` | Connection to upstream timed out |
| `ConnectError` | Failed to connect to upstream |
| `ReadError` | Error reading from socket |
| `WriteError` | Error writing to socket |
| `HTTPStatus(u16)` | HTTP error status code |
| `InvalidHTTPHeader` | Invalid HTTP header |
| `InternalError` | Internal server error |
| `ConnectProxyError` | Error with CONNECT proxy |

## Error Sources

Error sources indicate where the error originated:

| ErrorSource | Description |
|-------------|-------------|
| `Upstream` | Error from upstream server |
| `Downstream` | Error from downstream client |
| `Internal` | Internal processing error |
| `Unset` | Source not specified |

## Retry-able Errors

Errors can be marked as retry-able to allow pingora-proxy to retry the request:

```rust
fn fail_to_connect(
    &self,
    _session: &mut Session,
    _peer: &HttpPeer,
    _ctx: &mut Self::CTX,
    e: Box<Error>,
) -> Box<Error> {
    let mut e = e;
    // Mark as retry-able
    e.set_retry(true);
    e
}
```

When a new error wraps another using `because()`, it inherits the retry status of the original error by default.

## Error Display

The `Display` implementation of the `Error` struct will print the entire error chain:

```
ConnectError: Failed to connect to upstream
    caused by: ConnectTimedout: connection timed out
    caused by: std::io::Error: connection refused
```

# Error logging

When issues like network errors happen, Pingora libraries will log to STDERR and/or log file.

## Log Levels

Pingora uses the standard `log` crate. The log levels are:

| Level | Description | Example |
|-------|-------------|---------|
| **error** | Issues that prevent proper request handling | When the upstream server is offline |
| **warning** | Problems that occur but the system recovers | When primary DNS times out but secondary DNS succeeds |
| **info** | Important runtime events | Startup and shutdown events |
| **debug** | Internal implementation details | Not included in release builds |
| **trace** | Granular internal details | Not included in release builds |

## Automatic Error Logging

The `pingora-proxy` crate has a well-defined interface to log errors, so that users don't have to manually log common proxy errors.

### request_summary()

Every error that reaches `fail_to_proxy()` will be automatically logged in the error log. `request_summary()` will be called to dump the info regarding the request when logging the error.

```rust
#[async_trait]
impl ProxyHttp for MyGateway {
    fn request_summary(&self, session: &Session, _ctx: &mut Self::CTX) -> String {
        format!(
            "method={} uri={} client={}",
            session.req_header().method,
            session.req_header().uri,
            session.client_addr().map_or("unknown".to_string(), |a| a.to_string())
        )
    }
}
```

### suppress_error_log()

`fail_to_proxy()` errors are automatically logged, but users may not be interested in every error. This callback can inspect the error and return `true` or `false`. If `true`, the error will not be written to the log.

```rust
#[async_trait]
impl ProxyHttp for MyGateway {
    fn suppress_error_log(&self, session: &Session, _ctx: &Self::CTX, error: &Error) -> bool {
        // Don't log client disconnection errors
        error.etype == ErrorType::ReadError && error.esource == ErrorSource::Downstream
    }
}
```

## Configuration

### Using env_logger

```rust
use env_logger;

fn main() {
    env_logger::init();
    // ...
}
```

Set log level via environment variable:
```bash
RUST_LOG=info cargo run
```

### Log to File

Configure `error_log` in the configuration file:

```yaml
---
version: 1
error_log: /var/log/pingora/error.log
```

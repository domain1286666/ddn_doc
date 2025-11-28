# Handling failures and failover

When a failure happens before the response header is sent downstream, users have a few options:

1. Send an error page downstream and then give up.
2. Retry the same upstream again.
3. Try another upstream if applicable.

## Retry and failover

By default, when an error happens, pingora-proxy will just report the error to downstream and give up. In order for pingora-proxy to retry or failover, the users need to mark the error as "retry-able" in `fail_to_connect()` or `error_while_proxy()`.

### Basic Retry Example

```rust
pub struct MyCtx {
    tries: usize,
}

#[async_trait]
impl ProxyHttp for MyGateway {
    type CTX = MyCtx;

    fn new_ctx(&self) -> Self::CTX {
        MyCtx { tries: 0 }
    }

    async fn upstream_peer(
        &self,
        _session: &mut Session,
        ctx: &mut Self::CTX,
    ) -> Result<Box<HttpPeer>> {
        let addr = if ctx.tries == 0 {
            // Try primary first
            ("192.0.2.1", 443)
        } else {
            // Failover to secondary
            ("1.1.1.1", 443)
        };

        ctx.tries += 1;

        let peer = Box::new(HttpPeer::new(addr, true, "example.com".to_string()));
        Ok(peer)
    }

    fn fail_to_connect(
        &self,
        _session: &mut Session,
        _peer: &HttpPeer,
        ctx: &mut Self::CTX,
        mut e: Box<Error>,
    ) -> Box<Error> {
        if ctx.tries < 2 {
            // Allow retry
            e.set_retry(true);
        }
        e
    }
}
```

## Safe and Unsafe Retry

### Safe to Retry

When `fail_to_connect()` is called, pingora-proxy guarantees that nothing was sent upstream. Therefore, retrying is always safe regardless of the HTTP method.

### Unsafe to Retry

When `error_while_proxy()` is called, the request was already sent upstream. Retrying is only safe for idempotent methods (GET, HEAD, PUT, DELETE, OPTIONS, TRACE).

```rust
fn error_while_proxy(
    &self,
    session: &mut Session,
    _peer: &HttpPeer,
    ctx: &mut Self::CTX,
    mut e: Box<Error>,
    _client_reused: bool,
) -> Box<Error> {
    // Only retry idempotent methods
    let method = session.req_header().method.as_str();
    let is_idempotent = matches!(
        method,
        "GET" | "HEAD" | "PUT" | "DELETE" | "OPTIONS" | "TRACE"
    );

    if is_idempotent && ctx.tries < 2 {
        e.set_retry(true);
    }

    e
}
```

## Failover with Health Checks

For more robust failover, combine with health checks:

```rust
use pingora::lb::{LoadBalancer, health_check::TcpHealthCheck};
use pingora::services::background::background_service;

fn main() {
    let mut my_server = Server::new(None).unwrap();
    my_server.bootstrap();

    // Create load balancer with multiple upstreams
    let mut upstreams = LoadBalancer::try_from_iter([
        "primary.example.com:443",
        "secondary.example.com:443",
        "tertiary.example.com:443",
    ]).unwrap();

    // Add health checks
    let hc = TcpHealthCheck::new();
    upstreams.set_health_check(hc);
    upstreams.health_check_frequency = Some(Duration::from_secs(5));

    // Run health checks in background
    let background = background_service("health check", upstreams);
    let upstreams = background.task();

    // ... rest of setup
}
```

## Error Handling Best Practices

1. **Log all failures**: Use `fail_to_connect()` and `error_while_proxy()` to log errors
2. **Track retry attempts**: Use CTX to count retries and set limits
3. **Consider idempotency**: Only retry non-idempotent requests on connection errors
4. **Use health checks**: Avoid routing to known-unhealthy backends
5. **Set timeouts**: Configure appropriate connection and read timeouts

# RateLimiter quickstart

This quickstart shows how to build a simple rate limiter using the `pingora-limits` crate.

## Dependencies

Add the following to your `Cargo.toml`:

```toml
[dependencies]
async-trait = "0.1"
pingora = { version = "0.3", features = ["lb"] }
pingora-limits = "0.3"
once_cell = "1.19"
```

## Implementation

```rust
use async_trait::async_trait;
use once_cell::sync::Lazy;
use pingora::prelude::*;
use pingora_limits::rate::Rate;
use std::sync::Arc;
use std::time::Duration;

// Global rate limiter: 1 request per second window
static RATE_LIMITER: Lazy<Rate> = Lazy::new(|| Rate::new(Duration::from_secs(1)));

// Maximum requests per window
static MAX_REQ_PER_SEC: isize = 1;

pub struct RateLimitGateway;

pub struct RateLimitCtx {
    rate_limited: bool,
}

#[async_trait]
impl ProxyHttp for RateLimitGateway {
    type CTX = RateLimitCtx;

    fn new_ctx(&self) -> Self::CTX {
        RateLimitCtx {
            rate_limited: false,
        }
    }

    async fn request_filter(
        &self,
        session: &mut Session,
        ctx: &mut Self::CTX,
    ) -> Result<bool> {
        // Get the client identifier from request header
        let appid = match session.req_header().headers.get("appid") {
            Some(v) => v.to_str().unwrap_or("unknown"),
            None => "unknown",
        };

        // Check rate limit
        let curr_window_requests = RATE_LIMITER.observe(&appid, 1);

        if curr_window_requests > MAX_REQ_PER_SEC {
            ctx.rate_limited = true;

            // Build rate limit response
            let mut header = ResponseHeader::build(429, None)?;
            header.insert_header("X-Rate-Limit-Limit", MAX_REQ_PER_SEC.to_string())?;
            header.insert_header("X-Rate-Limit-Remaining", "0")?;
            header.insert_header("X-Rate-Limit-Reset", "1")?;

            session.set_keepalive(None);
            session.write_response_header(Box::new(header), true).await?;

            return Ok(true);
        }

        Ok(false)
    }

    async fn upstream_peer(
        &self,
        _session: &mut Session,
        _ctx: &mut Self::CTX,
    ) -> Result<Box<HttpPeer>> {
        let peer = Box::new(HttpPeer::new(
            ("1.1.1.1", 443),
            true,
            "one.one.one.one".to_string(),
        ));
        Ok(peer)
    }

    async fn logging(
        &self,
        session: &mut Session,
        _e: Option<&Error>,
        ctx: &mut Self::CTX,
    ) {
        let status = session
            .response_written()
            .map_or(0, |resp| resp.status.as_u16());

        let rate_limited = if ctx.rate_limited { " [RATE LIMITED]" } else { "" };

        info!(
            "{} {} - {}{rate_limited}",
            session.req_header().method,
            session.req_header().uri.path(),
            status
        );
    }
}

fn main() {
    env_logger::init();

    let mut my_server = Server::new(None).unwrap();
    my_server.bootstrap();

    let mut my_proxy = http_proxy_service(
        &my_server.configuration,
        RateLimitGateway,
    );
    my_proxy.add_tcp("0.0.0.0:6188");

    my_server.add_service(my_proxy);
    my_server.run_forever();
}
```

## Testing

Run the example:

```bash
cargo run --example rate_limiter
```

Test with curl:

```bash
# First request - should succeed
curl -H "appid: test-app" http://127.0.0.1:6188/

# Second request within 1 second - should be rate limited
curl -H "appid: test-app" http://127.0.0.1:6188/
# Returns 429 with rate limit headers

# Different app ID - should succeed
curl -H "appid: other-app" http://127.0.0.1:6188/
```

## Response Headers

When rate limited, the response includes:

| Header | Description |
|--------|-------------|
| `X-Rate-Limit-Limit` | Maximum requests allowed per window |
| `X-Rate-Limit-Remaining` | Remaining requests in current window |
| `X-Rate-Limit-Reset` | Seconds until the rate limit resets |

## Advanced: Distributed Rate Limiting

For distributed rate limiting across multiple Pingora instances, you can integrate with Redis or another shared store:

```rust
use redis::AsyncCommands;

async fn check_rate_limit(client_id: &str) -> Result<bool> {
    let client = redis::Client::open("redis://127.0.0.1/")?;
    let mut con = client.get_async_connection().await?;

    let key = format!("rate_limit:{}", client_id);
    let count: isize = con.incr(&key, 1).await?;

    if count == 1 {
        // First request in window, set expiry
        con.expire(&key, 1).await?;
    }

    Ok(count <= MAX_REQ_PER_SEC)
}
```

## Complete Example

See: [pingora-proxy/examples/rate_limiter.rs](https://github.com/cloudflare/pingora/blob/main/pingora-proxy/examples/rate_limiter.rs)

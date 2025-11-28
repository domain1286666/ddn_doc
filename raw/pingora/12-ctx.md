# Sharing state across phases with `CTX`

## Within the same request

Each request owns a single `CTX` object. All the filters are able to read and update members of the `CTX` object.

### Example

```rust
pub struct MyGateway;

// Define the context struct
pub struct MyCtx {
    user_id: Option<String>,
    start_time: Instant,
    is_authenticated: bool,
}

#[async_trait]
impl ProxyHttp for MyGateway {
    type CTX = MyCtx;

    fn new_ctx(&self) -> Self::CTX {
        MyCtx {
            user_id: None,
            start_time: Instant::now(),
            is_authenticated: false,
        }
    }

    async fn request_filter(&self, session: &mut Session, ctx: &mut Self::CTX) -> Result<bool> {
        // Extract user ID from header
        if let Some(user_id) = session.req_header().headers.get("X-User-ID") {
            ctx.user_id = Some(user_id.to_str()?.to_string());
            ctx.is_authenticated = true;
        }
        Ok(false)
    }

    async fn upstream_peer(
        &self,
        _session: &mut Session,
        ctx: &mut Self::CTX,
    ) -> Result<Box<HttpPeer>> {
        // Use context to make routing decisions
        let addr = if ctx.is_authenticated {
            ("auth-backend.example.com", 443)
        } else {
            ("public-backend.example.com", 443)
        };

        Ok(Box::new(HttpPeer::new(addr, true, addr.0.to_string())))
    }

    async fn logging(
        &self,
        session: &mut Session,
        _e: Option<&Error>,
        ctx: &mut Self::CTX,
    ) {
        let elapsed = ctx.start_time.elapsed();
        info!(
            "Request completed: user={:?} duration={:?}",
            ctx.user_id,
            elapsed
        );
    }
}
```

## Across requests

There is nothing special needed for sharing resources and data across requests in Pingora. `Arc`, `static` or any other mechanism can be used.

### Using Global State

```rust
use std::sync::atomic::{AtomicUsize, Ordering};
use once_cell::sync::Lazy;

static REQUEST_COUNT: Lazy<AtomicUsize> = Lazy::new(|| AtomicUsize::new(0));

#[async_trait]
impl ProxyHttp for MyGateway {
    type CTX = ();

    fn new_ctx(&self) -> Self::CTX {}

    async fn request_filter(&self, _session: &mut Session, _ctx: &mut Self::CTX) -> Result<bool> {
        let count = REQUEST_COUNT.fetch_add(1, Ordering::Relaxed);
        info!("Total requests: {}", count);
        Ok(false)
    }
}
```

### Using Struct Fields

```rust
use std::sync::Arc;
use tokio::sync::Mutex;

pub struct MyGateway {
    beta_user_count: Arc<AtomicUsize>,
    request_stats: Arc<Mutex<HashMap<String, usize>>>,
}

impl MyGateway {
    pub fn new() -> Self {
        MyGateway {
            beta_user_count: Arc::new(AtomicUsize::new(0)),
            request_stats: Arc::new(Mutex::new(HashMap::new())),
        }
    }
}

#[async_trait]
impl ProxyHttp for MyGateway {
    type CTX = ();

    fn new_ctx(&self) -> Self::CTX {}

    async fn logging(
        &self,
        session: &mut Session,
        _e: Option<&Error>,
        _ctx: &mut Self::CTX,
    ) {
        let path = session.req_header().uri.path().to_string();

        let mut stats = self.request_stats.lock().await;
        *stats.entry(path).or_insert(0) += 1;
    }
}
```

## Complete Example

See: [pingora-proxy/examples/ctx.rs](https://github.com/cloudflare/pingora/blob/main/pingora-proxy/examples/ctx.rs)

# Quick Start: Building a Load Balancer with Pingora

This guide demonstrates creating a basic HTTP load balancer using Pingora. The system routes incoming requests to two backends (`1.1.1.1:443` and `1.0.0.1:443`) using round-robin distribution.

## Setup Steps

### 1. Project Initialization
Create a new Cargo project and add dependencies:

```toml
async-trait = "0.1"
pingora = { version = "0.3", features = ["lb"] }
```

### 2. Basic Server Structure

The foundation requires initializing a Pingora `Server`:

```rust
use async_trait::async_trait;
use pingora::prelude::*;
use std::sync::Arc;

fn main() {
    let mut my_server = Server::new(None).unwrap();
    my_server.bootstrap();
    my_server.run_forever();
}
```

### 3. Load Balancer Implementation

Implement the `ProxyHttp` trait to define request handling:

```rust
pub struct LB(Arc<LoadBalancer<RoundRobin>>);

#[async_trait]
impl ProxyHttp for LB {
    type CTX = ();

    fn new_ctx(&self) -> () {
        ()
    }

    async fn upstream_peer(&self, _session: &mut Session, _ctx: &mut ()) -> Result<Box<HttpPeer>> {
        let upstream = self.0.select(b"", 256).unwrap();
        let peer = Box::new(HttpPeer::new(upstream, true, "one.one.one.one".to_string()));
        Ok(peer)
    }
}
```

### 4. Request Header Modification

Add host headers through the filter callback:

```rust
async fn upstream_request_filter(
    &self,
    _session: &mut Session,
    upstream_request: &mut RequestHeader,
    _ctx: &mut Self::CTX,
) -> Result<()> {
    upstream_request.insert_header("Host", "one.one.one.one").unwrap();
    Ok(())
}
```

### 5. Service Configuration

Wire the load balancer into the server:

```rust
fn main() {
    let mut my_server = Server::new(None).unwrap();
    my_server.bootstrap();

    let upstreams = LoadBalancer::try_from_iter([
        "1.1.1.1:443",
        "1.0.0.1:443"
    ]).unwrap();

    let mut lb = http_proxy_service(&my_server.configuration, LB(Arc::new(upstreams)));
    lb.add_tcp("0.0.0.0:6188");
    my_server.add_service(lb);
    my_server.run_forever();
}
```

## Testing

Launch with `cargo run`, then test requests:

```bash
curl 127.0.0.1:6188 -svo /dev/null
```

## Advanced Features

### Health Checks

Prevent routing to unhealthy backends:

```rust
let mut upstreams = LoadBalancer::try_from_iter([...]).unwrap();
let hc = TcpHealthCheck::new();
upstreams.set_health_check(hc);
upstreams.health_check_frequency = Some(Duration::from_secs(1));

let background = background_service("health check", upstreams);
let upstreams = background.task();
```

### Command-Line Support

Enable built-in argument parsing:

```rust
let mut my_server = Server::new(Some(Opt::parse_args())).unwrap();
```

Run with `cargo run -- -h` to see available options.

### Daemon Mode

Background execution:

```bash
cargo run -- -c conf.yaml -d
```

### Configuration File

Create `conf.yaml`:

```yaml
---
version: 1
threads: 2
pid_file: /tmp/load_balancer.pid
error_log: /tmp/load_balancer_err.log
upgrade_sock: /tmp/load_balancer.sock
```

### Zero-Downtime Upgrades

Gracefully restart the service:

```bash
pkill -SIGQUIT load_balancer && \
RUST_LOG=INFO cargo run -- -c conf.yaml -d -u
```

The old process hands listening sockets to the new one while completing existing connections.

## Complete Example

See: [pingora-proxy/examples/load_balancer.rs](https://github.com/cloudflare/pingora/blob/main/pingora-proxy/examples/load_balancer.rs)

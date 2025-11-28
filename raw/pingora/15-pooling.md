# Connection pooling and reuse

When the request to a `Peer` (upstream server) is finished, the connection to that peer is kept alive and added to a connection pool to be _reused_ by subsequent requests. This happens automatically without any special configuration.

Requests that reuse previously established connections avoid the latency and compute cost of setting up a new connection, improving the Pingora server's overall performance and scalability.

## Same `Peer`

Only the connections to the exact same `Peer` can be reused by a request. For correctness and security reasons, two `Peer`s are the same if and only if all the following attributes are the same:

| Attribute | Description |
|-----------|-------------|
| IP:port | The destination address |
| scheme | HTTP or HTTPS |
| SNI | Server Name Indication for TLS |
| client cert | Client certificate for mTLS |
| verify cert | Certificate verification setting |
| verify hostname | Hostname verification setting |
| alternative_cn | Alternative Common Name setting |
| proxy settings | CONNECT proxy configuration |

## Configuration

The connection pool size can be configured in the server configuration:

```yaml
---
version: 1
upstream_keepalive_pool_size: 128  # default
```

## Disable pooling

To disable connection pooling and reuse to a certain `Peer`, just set the `idle_timeout` to 0 seconds to all requests using that `Peer`.

```rust
async fn upstream_peer(
    &self,
    _session: &mut Session,
    _ctx: &mut Self::CTX,
) -> Result<Box<HttpPeer>> {
    let mut peer = HttpPeer::new(
        ("1.1.1.1", 443),
        true,
        "example.com".to_string()
    );

    // Disable connection reuse for this peer
    peer.options.idle_timeout = Some(Duration::from_secs(0));

    Ok(Box::new(peer))
}
```

## Failure

A connection is considered not reusable if errors happen during the request. The connection will be closed instead of returned to the pool.

## Connection Lifecycle

1. **New request arrives**: Check pool for existing connection to the peer
2. **Connection found**: Reuse the connection
3. **No connection found**: Establish new connection
4. **Request completes successfully**: Return connection to pool
5. **Request fails**: Close connection (don't return to pool)
6. **Connection idle timeout**: Remove from pool and close

## Monitoring

You can monitor connection pool statistics through Prometheus metrics:

- `pingora_upstream_connect_total`: Total upstream connections
- `pingora_upstream_reused_total`: Reused connections from pool

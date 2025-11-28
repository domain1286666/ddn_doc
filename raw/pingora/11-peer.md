# `Peer`: how to connect to upstream

In the `upstream_peer()` phase the user should return a `Peer` object which defines how to connect to a certain upstream.

## `HttpPeer`

A `HttpPeer` defines which upstream to connect to.

| Attribute | Meaning |
|-----------|---------|
| `address: SocketAddr` | The IP:Port to connect to |
| `scheme: Scheme` | Http or Https |
| `sni: String` | The SNI to use, Https only |
| `proxy: Option<Proxy>` | The setting to proxy the request through a CONNECT proxy |
| `client_cert_key: Option<Arc<CertKey>>` | The client certificate to use in mTLS connections to upstream |
| `options: PeerOptions` | See below |

## `PeerOptions`

A `PeerOptions` defines how to connect to the upstream.

| Attribute | Meaning |
|-----------|---------|
| `bind_to: Option<InetSocketAddr>` | Which local address to bind to as the client IP |
| `connection_timeout: Option<Duration>` | How long to wait before giving up *establishing* a TCP connection |
| `total_connection_timeout: Option<Duration>` | How long to wait before giving up *establishing* a connection including TLS handshake time |
| `read_timeout: Option<Duration>` | How long to wait before each individual `read()` from upstream. The timer is reset after each `read()` |
| `idle_timeout: Option<Duration>` | How long to wait before closing a idle connection waiting for connection reuse |
| `write_timeout: Option<Duration>` | How long to wait before a `write()` to upstream finishes |
| `verify_cert: bool` | Whether to check if upstream's server cert is valid and validated |
| `verify_hostname: bool` | Whether to check if upstream server cert's CN matches the SNI |
| `use_system_certs: bool` | Whether the system trust store should be loaded and used when verifying certificates. Impacts performance (s2n-tls only) |
| `alternative_cn: Option<String>` | Accept the cert if the CN matches this name |
| `alpn: ALPN` | Which HTTP protocol to advertise during ALPN, http1.1 and/or http2 |
| `ca: Option<Arc<Box<[X509]>>>` | Which Root CA to use to validate the server's cert |
| `psk: Option<Arc<PskConfig>>` | The PSK configuration to use in PSK-TLS handshakes (s2n-tls only) |
| `s2n_security_policy: Option<S2NPolicy>` | S2N Security Policy to use. Defaults to `default_tls13` if undefined. (s2n-tls only) |
| `max_blinding_delay: Option<u32>` | S2N-TLS blinding delay for timing side-channel mitigation (s2n-tls only) |
| `tcp_keepalive: Option<TcpKeepalive>` | TCP keepalive settings to upstream |

## Examples

### Basic HTTP Peer

```rust
async fn upstream_peer(
    &self,
    _session: &mut Session,
    _ctx: &mut Self::CTX,
) -> Result<Box<HttpPeer>> {
    let peer = Box::new(HttpPeer::new(
        ("1.1.1.1", 80),
        false,  // use_tls
        String::new()  // sni (not used for HTTP)
    ));
    Ok(peer)
}
```

### HTTPS Peer with Custom Options

```rust
async fn upstream_peer(
    &self,
    _session: &mut Session,
    _ctx: &mut Self::CTX,
) -> Result<Box<HttpPeer>> {
    let mut peer = HttpPeer::new(
        ("1.1.1.1", 443),
        true,
        "one.one.one.one".to_string()
    );

    peer.options.connection_timeout = Some(Duration::from_secs(5));
    peer.options.read_timeout = Some(Duration::from_secs(30));
    peer.options.verify_cert = true;
    peer.options.verify_hostname = true;

    Ok(Box::new(peer))
}
```

### Peer with mTLS

```rust
async fn upstream_peer(
    &self,
    _session: &mut Session,
    _ctx: &mut Self::CTX,
) -> Result<Box<HttpPeer>> {
    let mut peer = HttpPeer::new(
        ("internal.example.com", 443),
        true,
        "internal.example.com".to_string()
    );

    // Load client certificate and key
    let cert_key = Arc::new(CertKey::new(
        "client.crt",
        "client.key"
    )?);

    peer.client_cert_key = Some(cert_key);

    Ok(Box::new(peer))
}
```

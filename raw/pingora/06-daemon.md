# Daemonization

When configured as a daemon, the Pingora server will move itself to the background and optionally change to run under the configured user and group.

## Configuration

```yaml
---
version: 1
daemon: true
pid_file: /run/pingora.pid
user: nobody
group: nobody
```

## Process ID Tracking

The `pid_file` setting allows users to get the process ID of the daemon so that they can monitor or signal it.

## Security Workflow

A common pattern is for the server to:
1. Start as root
2. Load secrets and certificates
3. Bind to privileged ports
4. Daemonize and switch to unprivileged user
5. Begin accepting requests

This allows the server to perform privileged actions like loading secrets and then switch to an unprivileged user before accepting any requests.

## Implementation Note

Daemonization happens in the `run_forever()` call. The daemonization logic uses `fork()`. Any threads created before `run_forever()` would be lost to `fork()`.

## Example

```rust
use pingora::server::Server;
use pingora::server::configuration::{Opt, ServerConf};

fn main() {
    // Parse command line arguments
    let opt = Opt::parse_args();

    // Create server with configuration
    let mut server = Server::new(Some(opt)).unwrap();

    // Bootstrap (setup services before fork)
    server.bootstrap();

    // This will daemonize if configured
    server.run_forever();
}
```

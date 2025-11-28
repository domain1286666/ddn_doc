# Graceful restart and graceful shutdown

This section explains how Pingora servers upgrade to new versions without losing any request.

## Graceful upgrade
A graceful upgrade process has the following properties
1. A request is guaranteed to be handled either by the old server instance or the new one. No request will see connection refused when trying to connect to the server endpoints.
2. A request that can finish within the grace period is guaranteed not to be terminated.

## How it works

### Step 0
Both the old and new Pingora servers should be configured to use the same upgrade socket. The upgrade socket is the Unix domain socket the old server uses to send its listening sockets to the new server.

### Step 1
The new Pingora server is started with the `--upgrade/-u` CLI option. The option tells the server to not bind to any new service endpoint. Instead, it will try to acquire all the service listening sockets from the old server.

### Step 2
`SIGQUIT` is sent to the old server. When the old server receives this signal, it will try to send all the listening sockets to the new server via the upgrade socket. If the transfer is successful, the new server will start accepting new connections and the old server will enter the graceful shutdown mode where it waits for a period of time to let existing connections finish before terminating.

## Example

### Server Configuration
```yaml
---
version: 1
upgrade_sock: /tmp/pingora_upgrade.sock
```

### Starting New Server
```bash
./pingora-server -c /path/to/conf.yaml -u
```

### Signaling Old Server
```bash
pkill -SIGQUIT pingora-server
```

## Notes

- Both old and new servers must use the same upgrade socket path
- The grace period should be sufficient for existing requests to complete
- Monitor both processes during the transition to ensure clean handoff

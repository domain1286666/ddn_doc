# Configuration

The Pingora configuration file is a YAML file that controls the settings of a Pingora server.

## Example configuration file
```yaml
---
version: 1
threads: 2
pid_file: /run/pingora.pid
upgrade_sock: /tmp/pingora_upgrade.sock
user: nobody
group: nobody
```

## Configuration Options

| Attribute | Meaning |
|-----------|---------|
| `version` | The version of the configuration file. Currently only `1` is supported |
| `daemon` | Whether to run the server as a daemon. Default: `false` |
| `error_log` | The path to the error log file. If not set, errors are written to stderr |
| `pid_file` | The path to the PID file |
| `upgrade_sock` | The path to the Unix domain socket for graceful upgrades |
| `user` | The user to run the server as after daemonization |
| `group` | The group to run the server as after daemonization |
| `threads` | The number of threads per service. Default: 1 |
| `work_stealing` | Whether to enable work stealing in the tokio runtime. Default: `true` |
| `ca_file` | Path to CA file for upstream certificate validation |
| `s2n_config_cache_size` | s2n-tls config cache size. Default: 16 |
| `client_bind_to_ipv4` | The IPv4 address to bind to when connecting to upstream |
| `client_bind_to_ipv6` | The IPv6 address to bind to when connecting to upstream |
| `upstream_keepalive_pool_size` | The size of the connection pool per upstream. Default: 128 |

## Extended Configuration

Any unknown settings will be ignored. This allows extending the conf file to add and pass user defined settings.

```yaml
---
version: 1
threads: 4
# Custom settings
my_custom_setting: "value"
my_feature_flags:
  - flag1
  - flag2
```

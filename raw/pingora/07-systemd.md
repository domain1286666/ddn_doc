# Systemd Integration

Pingora does not require systemd but works with it easily. Here is an example systemd service file.

## Example Service File

```ini
[Unit]
Description=Pingora Proxy Server
After=network.target

[Service]
Type=forking
PIDFile=/run/pingora.pid
ExecStart=/usr/local/bin/pingora -c /etc/pingora/conf.yaml -d
ExecReload=/bin/kill -s SIGQUIT $MAINPID && /usr/local/bin/pingora -c /etc/pingora/conf.yaml -d -u
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

## Key Configuration Points

- `Type=forking`: Pingora daemonizes itself
- `PIDFile`: Must match the `pid_file` in Pingora's configuration
- `ExecReload`: Performs a graceful upgrade by signaling the old process and starting the new one with the upgrade flag

## Upgrading

To upgrade the pingora service, simply install a new version of the binary and then call:

```bash
systemctl reload pingora.service
```

This triggers the graceful upgrade mechanism where the old process transfers its listening sockets to the new process.

## Commands

```bash
# Start the service
sudo systemctl start pingora

# Stop the service
sudo systemctl stop pingora

# Restart (non-graceful)
sudo systemctl restart pingora

# Graceful upgrade
sudo systemctl reload pingora

# Check status
sudo systemctl status pingora

# Enable at boot
sudo systemctl enable pingora
```

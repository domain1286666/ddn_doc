# Start and stop

## Start
The Pingora server is just a regular unprivileged multi-threaded process that by default runs in the foreground. Like any other process, the Pingora process can be started directly from the command line.

The pingora server supports the following command line arguments:
* `-d, --daemon`: daemonize the server
* `-t, --test`: test the server conf and then exit (WIP)
* `-c, --conf <CONF>`: path to the configuration file
* `-u, --upgrade`: this server should gracefully upgrade a running server

## Stop
There are multiple ways to stop a Pingora server:

### SIGINT (Ctrl+C)
The server will exit immediately. This is not recommended for production since the requests in flight will be interrupted.

### SIGTERM
The server will notify all its services to shutdown, wait for some preconfigured time and then exit. This is a graceful shutdown in the sense that the existing requests in flight are allowed to finish. But the listening sockets are closed upon receiving SIGTERM so that any new requests will not be accepted.

### SIGQUIT
This is the graceful upgrade shutdown. The server will transfer all its listening sockets to a new Pingora server so that there is no downtime during the upgrade. See [graceful upgrade](graceful.md).

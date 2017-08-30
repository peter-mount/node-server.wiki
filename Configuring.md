# Configuration

Within the docker images the configuration is installed under the /etc/server directory:

| Directory | Contents |
| --------- | -------- |
| /etc/server/certs | Location of any https certificates
| /etc/server/handlers | Location of handler definitions
| /etc/server/server | Location of server definitions

## server definitions

In the /etc/server/server directory are one or more yaml files, each defining the underlying server, the port they listen on and what protocol they use.
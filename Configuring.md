# Configuration

Within the docker images the configuration is installed under the /etc/server directory:

| Directory | Contents |
| --------- | -------- |
| /etc/server/certs | Location of any https certificates
| /etc/server/handlers | Location of handler definitions
| /etc/server/server | Location of server definitions

## certificates

It's advised to place any certificates under the /etc/server/certs directory (although it's up to you).

## server definitions

In the /etc/server/server directory are one or more yaml files, each defining the underlying server, the port they listen on and what protocol they use. You can have as many of each type as you want. The only limitations are each one must run on it's own port.

| Server type | Supported protocol |
| :---------: | :----------------- |
| [[http|Http Server]] | http/1.0, http/1.1 |
| [[https|Https Server]] | http/1.0, http/1.1 with TLS |
| [[h2|H2 Server]] | h2 (http/2) with TLS |

## handlers

This directory contains yaml files defining the handlers that will process requests. This is fully described under [[Handlers|Handlers]]

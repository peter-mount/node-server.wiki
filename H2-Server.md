# h2 or http/2 server configuration

This is the latest http/2 standard server with tls encryption. It's very similar to https with some additional configuration specific to h2.

To setup a h2 port, simply create a new yaml file inside /etc/server/server. We'll use h2.yaml but you can call it anything you want as long as it ends with .yaml

| field | type | required | description |
| ----- | ---- | -------- | ----------- |
| type | string | yes | Must be set to http |
| port | numeric | yes | The port to listen to |
| logging | boolean | no | If true then requests will be logged to the console |
| debug | boolean | no | If true then additonal debugging will be written to the console |
| static | string | no | If present then the absolute path to the directory holding static content |
| key | string | yes | relative path to the private server key |
| cert | string | yes | relative path to the certificate | 
| protocols | array | no | Array defining the supported protocols |
| plain | boolean | no | If true the  server will ignore NPN and ALPN data and choose whether to use spdy or plain http by looking at first data packet. |
| ssl | boolean | no | ssl - if false and options.plain is true, http.Server will be used as a base class for created server |
| maxChunk | boolean | no | if set and non-falsy, limits number of bytes sent in one DATA chunk. Setting it to non-zero value is recommended if you care about interleaving of outgoing data from multiple different streams. (defaults to 8192) |
| x-forwarded-for | boolean | no | Parse first incoming X_FORWARDED_FOR frame and put it to the headers of every request. **NOTE:** Use with care! This should not be used without some proxy that will *always* send X_FORWARDED_FOR |
| windowSize | numeric | no | The window size in bytes |
| autoSpdy31 | boolean | no | if true - server will send 3.1 frames on 3.0 *plain* spdy |

## example h2.yaml

Here we will create a new h2 server that will listen to port 3000 and log requests to the console.

```yaml
    # type of server
    type: h2
    # The port to listen on
    port: 3000
    # Log requests
    logging: true
    # Enable debugging of the server
    debug: false
    options:
      # TLS private key
      key: certs/privkey.pem
      # TLS cert
      cert: certs/fullchain.pem
      spdy:
        # The protocols to support. The following list are the defaults
        protocols:
          - h2
          - spdy/4
          - spdy/3.1
          - spdy/3
          - spdy/2
          - http/1.1
          - http/1.0
        plain: false
        x-forwared-for: false
        connection:
          # server window size, here 1024*1024 bytes
          windowSize: 1048576
          autoSpdy31: false
```

You will also need to have the pem's in the /etc/server/certs directory.

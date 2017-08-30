# https server configuration

This is a standard http/1.0 or http/1.1 server with tls encryption. It's very similar to http with the addition of defining the required certificates

To setup a https port, simply create a new yaml file inside /etc/server/server. We'll use https.yaml but you can call it anything you want as long as it ends with .yaml

| field | type | required | description |
| ----- | ---- | -------- | ----------- |
| type | string | yes | Must be set to http |
| port | numeric | yes | The port to listen to |
| logging | boolean | no | If true then requests will be logged to the console |
| debug | boolean | no | If true then additonal debugging will be written to the console |
| static | string | no | If present then the absolute path to the directory holding static content |
|  key | string | yes | relative path to the private server key |
|  cert | string | yes | relative path to the certificate | 

## example https.yaml

Here we will create a new https server that will listen to port 3000 and log requests to the console.

```yaml
    # type of server
    type: https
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
```

You will also need to have the pem's in the /etc/server/certs directory.

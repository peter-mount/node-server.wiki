# http server configuration

This is the most basic server, supporting standard http with no encryption.

To setup a http port, simply create a new yaml file inside /etc/server/server. We'll use http.yaml but you can call it anything you want as long as it ends with .yaml

| field | type | required | description |
| ----- | ---- | -------- | ----------- |
| type | string | yes | Must be set to http |
| port | numeric | yes | The port to listen to |
| logging | boolean | no | If true then requests will be logged to the console |
| debug | boolean | no | If true then additonal debugging will be written to the console |
| static | string | no | If present then the absolute path to the directory holding static content |

## example http.yaml

Here we will create a new http server that will listen to port 3000 and log requests to the console.

```yaml
    # type of server
    type: http
    # The port to listen on
    port: 3000
    # Log requests
    logging: true
    # Enable debugging of the server
    debug: false
```

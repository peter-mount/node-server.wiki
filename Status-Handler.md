# Status handler

The status handler returns a json object containing some metrics about the running instance's status.

# Configuring

Create a new file called /etc/server/gandlers/status.yaml

```yaml
handlers:
  -
    # Status handler - custom type
    type: status
    # Restrict to a specific server. Absent means on all servers
    #restrict:
    #  - h2
    method: get
    pattern:
      - /status
```

# Using

When run you can use curl to access this:

```json
$ curl -s https://localhost:3000/status | jq '.'
{
  "process": {
    "arch": "x64",
    "platform": "linux",
    "uptime": 15.074,
    "memory": {
      "rss": 39305216,
      "heapTotal": 21831776,
      "heapUsed": 15327568
    }
  },
  "status": {}
}
```

The process object contains details about the environment. Here we have:
* arch - it's running on x64 (i.e. amd64 or intel)
* platform - linux
* uptime - the uptime in seconds. Here this instance has been running for 15.074 seconds
* memory - the memory state
   * rss - the amount of memory allocated in bytes
   * heapTotal - the total size of the heap
   * heapUsed - the amount of heap currently in use

The status can contain details about various components within the running instance. Use code can use an api (still under development) to write to this.
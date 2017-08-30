# Handlers

Handler's are just that, express handlers that will handle requests.

They are defined in a set of yaml files under the /etc/server/handlers directory. Each file consists of a handlers array with each entry consisting of a handler definition.

## Example
This example will define the builtin status handler in the file /etc/server/handlers/status.yaml
This handler will respond to requests to /status and returns json describing the status of the running instance (memory use, up time etc).

```yaml
    handlers:
      -
        # Status handler - custom type
        type: status
        method: get
        pattern:
          - /status
```

# Common attributes

All handlers have the following attributes. Any other attributes provided would be passed to the handler as necessary.

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| type | string | yes | The handler type |
| method | string | yes | The http method |
| pattern | string or array | yes | The pattern(s) to match
| restrict | string or array | no | If present the server names this handler is restricted to

## Handler types

The type field defines the type of handler being defined. The (incomplete) list of available handlers are:

| Type | Description
| ---- | -----------
| [[reject|Reject Handler]] | A simple handler that will reject a path with a 404 error code
| [[status|Status Handler]] | Returns a json object containing the instance's current status

## Handler method

This is the standard http method the handler listens to. It's one of get, post, put & delete. The special all method will match all methods but is rarely used.

## Patterns

Pattern is either a string or an array of strings defining the uri's the handler is to match.
This can be a plain string like /status or a wildcard like /api/*

```yaml
    pattern: /status
````

```yaml
    pattern:
      - /status
      - /api/*
````

# Restricting handlers

By default, handlers are available to all server's. If you want a handler to be available to a single server then you can simply put the server name in a restrict entry.

So if you have a server defined in /etc/server/server/h2.yaml then you can restrict the handler to be deployed to just that one by using it's name h2.

```yaml
    restrict: h2
```

To restrict it to more than one then write it as an array, so if you want it on two servers then use:

```yaml
    restrict:
      # restrict to /etc/server/server/h2.yaml
      - h2
      # restrict to /etc/server/server/someOther.yaml
      - someOther
```


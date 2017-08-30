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
| [[class|Class Handler]] | A handler that's defined in an external class
| [[reject|Reject Handler]] | A simple handler that will reject a path with a 404 error code
| [[status|Status Handler]] | Returns a json object containing the instance's current status

## Handler method

This is the standard http method the handler listens to. It supports the following routing methods that correspond to HTTP methods: get, post, put, head, delete, options, trace, copy, lock, mkcol, move, purge, unlock, report, mkactivity, checkout, merge, m-search, notify, subscribe, unsubscribe, patch and search.

There is a special routing method, all, which is not derived from any HTTP method. This method is used for loading middleware functions at a path for all request methods.

## Patterns

Patterns, in combination with a request method, define the endpoints at which requests can be made. Route paths can be strings, string patterns, or regular expressions.

The characters ?, +, *, and () are subsets of their regular expression counterparts. The hyphen (-) and the dot (.) are interpreted literally by string-based paths.

If you need to use the dollar character ($) in a path string, enclose it escaped within ([ and ]). For example, the path string for requests at “/data/$book”, would be “/data/([\$])book”.

```yaml
    pattern: /status
````

```yaml
    pattern:
      - /status
      - /api/*
````

Full details is listed in [[Express Routing|https://expressjs.com/en/guide/routing.html]]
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


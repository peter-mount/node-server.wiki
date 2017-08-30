# Reject Handler

The builtin reject handler allows for specific uri's to be returned with a 404 not found response.

## Configuration

In a handler's yaml file simply add the following:

```yaml
    type: reject
    method: get
    pattern:
      - /some/path
```

* method can be the method you want to reject, e.g. get, post, put, delete or all
* pattern is one or more paths to reject.

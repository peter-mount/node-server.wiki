# Class Handler

This handler type allows you to add an external class as a handler.

## Configuration

In a handler's yaml file simply add the following:

```yaml
type: class
require: npm-package-name
method: get
pattern:
  - /some/path
```

* require an npm-package-name or a relative path to the compiled class
* method can be the method you want to reject, e.g. get, post, put, delete or all
* pattern is one or more paths for the handler to respond to

Any other parameters here are passed to the class when it's initialised

## Implementation

First you need a class for the handler
```js
class MyHandler {
  // Optional constructor
  constructor( handlerConfig, globalConfig ) {
    // Initialise based on config
  }

  // Handle the request
  handle( req, resp, next ) {
    // here return some details about the running process
    resp.status(200)
    .json({
      arch: process.arch,
      platform: process.platform,
      uptime: process.uptime(),
      memory: process.memoryUsage()
    });
  }
}
export default MyHandler
```

Next you need to compile it with babel (out of scope here but documented pretty well elsewhere).

Finally point the require: parameter to point to the compiled js file.

Optionally you can create this class (or multiple ones which are related) into an npm module. I do this, deploying them to a private npm repo. 

## Exporting multiple handlers from a single module

This is possible & is usually done when two or more handlers are related, e.g. they work over the same dataset.

First the handlers:

```js
export class Handler1 {
  handle( req, resp, next ) {
    // do something
  }
}

export class Handler2 {
  handle( req, resp, next ) {
    // do something else
  }
}
```

Notice you now export the classes themselves? Next the yaml:

```yaml
-
  type: class
  require: npm-package-name
  name: Handler1
  method: get
  pattern:
    - /some/path
-
  type: class
  require: npm-package-name
  name: Handler2
  method: get
  pattern:
    - /some/otherpath
```

Now each path will use the correct handler.

## example

This is how to implement the status handler type as a class. This works as the actual class is deployed as an npm module (currently only in my private repo but the docker builds do include it)
```yaml
type: class
require: area51-status
method: get
pattern:
  - /test
```
Now any request to /test returns the same output as the status handler.


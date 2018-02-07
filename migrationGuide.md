# Migration Guide

## Migrating from version 1 to version 2

The Tree Gateway 2.0 breaks compatibility with 1.0 version in some few points. Before update to the new version, ensure you have verified this changes:


### Configuration for API Authentication:

In version 1.0, It was only possible to assign one authentication configuration per API. Version 2.0 accepts now an array of configurations

```yaml
---
name: TestAPI
version: 1.0.0
path: test/
proxy:
  target:
    host: http://httpbin.org
authentication:
  - use: my-auth # now you must provide an array here
```

### Middleware functions:

In version 2.0 if a middleware function needs to receive an option parameter to initialize the middleware, it needs to expose a ```factory=true``` property. So, you need to review any custom middleware you have created previously.

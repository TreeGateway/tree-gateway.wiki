# Migration Guide

## Migrating from version 1 to version 2

The Tree Gateway 2.0 breaks compatibility with 1.0 version in some few points. Before update to the new version, ensure you have verified this changes:


### Node Version:

We are recommending NodeJS 8 or newer. Starting from Tree Gateway version 2.0, we will be testing the gateway only in Node 8 and newer versions.


### Middleware functions:

In version 2.0 if a middleware function needs to receive an option parameter to initialize the middleware, it needs to expose a ```factory=true``` property. So, you need to review any custom middleware you have created previously.

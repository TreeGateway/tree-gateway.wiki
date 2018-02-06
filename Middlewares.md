This will allow you to create middlewares. They are functions that allow you to customize (by code) the behavior of the each API feature, such as Routing, Authentication, Throttling and so on. You can define middlewares for:

  - **Filter** - run before the request pipeline and decide if the request should or not be processed;
  - **Cors** - you can define white and black lists, specific rules and so on;
  - **Request and Response** interceptors - allow you to customize your requests and responses information, such as headers, content body and others;
  - **Throttling** - you to create a key to identify the source of the request;
  - **Authentication** - allows you to instantiate any passportjs strategy to satisfy a custom authentication method;
  - **Service Discovery** - Integrate a service discovery provider, like consul, to your request pipeline to define the target of your service requests;
  - **Circuit Breaker** - allows you to customize actions whenever some event occurs, such as 'open', 'close' or 'rejected'.
  - **Error Handler** - allow you to customize all error messages.

When defining a middleware, you must create a ```.js``` file that exports the middleware function, like:

```javascript
module.exports = function (request, response) {
  return req.query.denyParam !== '1';
};
```

Sometimes, your middlewares can need to receive parameters to be initialized. Those middlewares need to be exported as a function that receives the option parameter and return the initialized middleware, as:

```javascript
module.exports = function(options) {
  return function (request, response) {
    return options.allowedValues.indexOf(req.query.denyParam) < 0;
  };
};
```

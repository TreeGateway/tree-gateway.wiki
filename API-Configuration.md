To create a new API, you can: 
  - Call ```POST http:localhost:8001/apis``` to the Rest API
  - Call sdk.apis.addApi, when using Node SDK, or
  - Call CLI command ```sh$ treeGatewayConfig -u <userName> -p <password> -s <swaggerURI> apis --add ./myApi.json```

No matters which method you are using to configure the API. You will need provide an API configuration object that has the following properties:



   /**
     * The API ID.
     */
    id?: string;
    /**
     * The API name. Used to identify the API on admin console.
     */
    name: string;
    /**
     * The API version. More than one version can be published for the same API.
     */
    version: string;
    /**
     * An optional description for API.
     */
    description?: string;
    /**
     * The path where the gateway will listen for requests that should be proxied
     * for the current API.
     */
    path: string;
    /**
     * Configuration for the API proxy engine.
     */
    proxy: Proxy;
    /**
     * Configure groups of endpoints
     */
    group?: Array<Group>;
    /**
     * Configuration for the rate limit engine.
     */
    throttling?: Array<ThrottlingConfig>;
    /**
     * Configuration for API authentication.
     */
    authentication?: AuthenticationConfig;
    /**
     * Configuration for API cache.
     */
    cache?: Array<CacheConfig>;
    /**
     * Configuration for api circuit breaker, following the pattern
     * [Circuit Breaker](http://doc.akka.io/docs/akka/snapshot/common/circuitbreaker.html).
     */
    circuitBreaker?: Array<CircuitBreakerConfig>;
    /**
     * Configure cors support for API requests. It uses the [cors](https://www.npmjs.com/package/cors) module.
     */
    cors?: Array<ApiCorsConfig>;
    /**
     * Configuration for service discovery.
     */
    serviceDiscovery?: ServiceDiscoveryConfig;
Configure how requests must be proxied to the target API.


The Proxy configuration object supports the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| target | [Target](#target) | The target of the proxied API. | true |
| https | boolean | If set to true, will enforce the requests to the API target to use HTTPS protocol. If the [target](#target) property already define a protocol, this option is ignored. | false |
| supressViaHeader | boolean | Tree Gateway adds a ```Via``` header on response by default. Yhis option can be used to disable it. | false |
| filter | [Filter](#filter)[] | A List of request filters to be added, in order, to the request pipeline. | false |
| interceptor | [Interceptors](#interceptors)| Configure request and response interceptors to be added to the request pipeline. | false |
| preserveHostHdr | boolean | If true, the gateway will copy the host HTTP header to the proxied express server. | false |
| timeout | number | Configure a specific timeout for requests. Timed-out requests will respond with 504 status code and a X-Timeout-Reason header. | false |
| disableStats | boolean | If true, disable the statistical data recording for request accesses. | false |
| limit | string | This sets the body size limit (default: 1mb). If the body size is larger than the specified (or default) limit, a 413 Request Entity Too Large error will be returned. See [bytes.js](https://www.npmjs.com/package/bytes) for a list of supported formats. | false |
| memoizeHost | boolean | Defaults to true. When true, the host argument will be parsed on first request, and memoized for all subsequent requests. When false, host argument will be parsed on each request. | false |
| disableParseReqBody | boolean | Allows you to control parsing the request body. Disabling body parsing is useful for large uploads where it would be inefficient to hold the data in memory. | false |


/**
 * Add filters to the request pipeline. A Filter is a function that receives
 * the request and the response object and must return a boolean value to inform
 * it the given request should target the destination API or if it should be ignored.
 */
export interface Filter {
    /**
     * The filter name.
     */
    name: string;
    /**
     * A list of groups that should be filtered by this filter. If not provided, everything
     * will be filtered.
     * Defaults to *.
     */
    group?: Array<string>;
}

/**
 * Add interceptors to the request pipeline. An Interceptor is a function that receives
 * the request or the response object and can modify these objects.
 */
export interface Interceptors {
    /**
     * A list of request interceptors
     */
    request: Array<Interceptor>;
    /**
     * A list of response interceptors
     */
    response: Array<Interceptor>;
}

/**
 * An Interceptor is a function that receives
 * the request or the response object and can modify these objects.
 */
export interface Interceptor {
    /**
     * The interceptor name.
     */
    name: string;
    /**
     * A list of groups that should be filtered by this filter. If not provided, everything
     * will be filtered.
     * Defaults to *.
     */
    group?: Array<string>;
}

export interface Target {
    /**
     * The proxy target host.
     */
    host: string;
    /**
     * A list of allowed groups
     */
    allow?: Array<string>;
    /**
     * A list of denied groups
     */
    deny?: Array<string>;
}
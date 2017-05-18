It is used in the [GatewayConfig](./GatewayConfig) to configure the Admin Service for the Gateway.

It support the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| protocol | [ProtocolConfig](./ProtocolConfig) | The protocol configuration for the admin module.  | true |
| userService | [UsersConfig](#usersconfig) | Configurations for admin users service.  | true |
| accessLogger | [AccessLoggerConfig](./AccessLoggerConfig) | Configurations for admin access log.  | false |
| disableStats | boolean | If true, disabled the statistical data recording for admin tasks. | false |
| apiDocs | [ApiDocs](#apidocs) | If provided, the service will publish all api documentation under the informed path. | false |
| cors | [CorsConfig](./CorsConfig) | Configure cors support for Admin API requests. | false |

## UsersConfig


## ApiDocs

export interface ApiDocs {
    /**
     * The path where deploy the docs.
     */
    path: string;
    /**
     * The hostname where swagger will point the operations
     */
    host?: string;
}
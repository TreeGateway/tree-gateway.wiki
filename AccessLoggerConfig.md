Describes the configuration for the AccessLog system. This log system, logs only the accesses (each request to the gateway server)

It support the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| msg | string | customize the default logging message. E.g. "{{res.statusCode}} {{req.method}} {{res.responseTime}}ms {{req.url}}", "HTTP {{req.method}} {{req.url}}". You can access any express request property.| false |
| expressFormat | string | Use the default Express/morgan request formatting. Enabling this will override any msg if true. Will only output colors when colorize set to true. | false |
| console | [LogConsoleConfig](./LoggerConfig#logconsoleconfig) | Configure a Console reporter for the log system. | false |
| file | [LogFileConfig](./LoggerConfig#logfileconfig) | Configure a File reporter for the log system. | false |

Example:
```json
{
    "accessLogger": {
        "msg": "HTTP {{req.method}} - {{res.statusCode}} - {{req.url}} ({{res.responseTime}}ms) ",
        "console": {
            "timestamp": true,
            "colorize": true
        },
        "file": {
            "timestamp": true,
            "json": false,
            "prettyPrint": true,
            "outputDir": "./logs"
        }
    }
}
```
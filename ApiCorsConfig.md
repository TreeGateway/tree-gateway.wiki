Configurations for [cors](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS) on API requests.

This configuration object extends the [CorsConfig](./CorsConfig) and adds the following properties:


| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| group | string[] | A list of [group](./API-Configuration#group) names that should be handled by this configuration. If not provided, everything will be handled. | false |


Example:
```json
{
    "cors" : [{
        "origin": {
            "allow": { "value": "http://example1.com"}
        },
        "methods": ["GET", "PUT", "POST"],
        "allowedHeaders": ["Content-Type", "Authorization"],
        "group": ["Group1", "Group3"]
        
    },
    {
        "origin": {
            "allow": { "regexp": "/example\\.com$/"}
        },
        "methods": ["PUT", "POST"],
        "group": ["Group2"]
    }]
}
```

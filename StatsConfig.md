Describes the default configuration for the Stats collector. Each API can override this behavior for any kind of stats collector. 

It support the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| granularity | [GranularityConfig](#granularityconfig) | The time serie granularity configuration. | true |
| prefix | string | A prefix for the timeseries keys on database. | false |
| requestMapper | [MiddlewareConfig](MiddlewareConfig) | A [request mapper](Request-Mapper) middleware to map request to statistics log entries. | false |


## GranularityConfig
Configure the granularity of the stats collections.

It support the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| duration | string | The amout of time used to agregate the time series. | true |
| ttl | string | Time to live for each time serie. | true |

You can inform the amount of milisencods, or use a [human-interval](https://www.npmjs.com/package/human-interval) string to configure both of those properties.

Example:

```json
{
    "statsConfig": {
        "granularity": {
            "duration": "1 hour",
            "ttl": "2 days"
        }
    }
}
```

or

```yml
statsConfig:
  granularity:
    duration: 1 hour
    ttl: 2 days
```

Configure  [request filters](./Request-Filter) to the request pipeline. If you configure more than one filter, they are all applied following the same order as defined here into this list.

Each Filter Configuration has the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| middleware | [MiddlewareConfig](./MiddlewareConfig) | The Filter configuration. | true |
| group | string[] | A list of [group](./API-Configuration#group) names that should be filtered by this filter. If not provided, everything will be filtered. | false |

Example:
```json
{
    "filter": [
        {
            "middleware": {
                "name": "myCustomFilter"
            },
            "group": ["Group1"]
        },
        {
            "middleware": {
                "name": "mySecondFilter"
            },
            "group": ["Group2"]
        }
    ]
}
```

or 

```yml
filter:
  - middleware:
      name: myCustomFilter
    group:
      - Group1
  - middleware:
      name: mySecondFilter
    group:
      - Group2
```

### Pre Defined Filters

Tree Gateway provide some [filters](./Routing-Middlewares) to performa common tasks like ip filtering.
# Optional R3: queries

Index: `bytown-events`.

## Count the events with status 500 or more

```bash
curl -s -X POST "http://localhost:9200/bytown-events/_count" -H "Content-Type: application/json" -d '{"query":{"range":{"status":{"gte":500}}}}'
```

Golden signal: Errors keep track of the number of requests that result in server errors.

## Count the events for each status code

```bash
curl -s -X POST "http://localhost:9200/bytown-events/_search" -H "Content-Type: application/json" -d '{"size":0,"aggs":{"by_status":{"terms":{"field":"status","order":{"_key":"asc"}}}}}'
```
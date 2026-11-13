# Analytics API (Proposed)

## Status
Proposed read-only analysis contract; period definitions and algorithms require approval.

| Method and URL | Purpose | Proposed inputs |
|---|---|---|
| `GET /api/v1/meters/{meterId}/analytics` | Return supported consumption summaries | `from`, `to`, optional granularity |

### Illustrative response
```json
{
  "meterId": "opaque-id",
  "period": { "from": "2026-10-01", "to": "2026-10-31" },
  "status": "insufficient_data",
  "summary": null,
  "asOf": "2026-11-13T18:00:00Z"
}
```
This shape is illustrative. Include source period, units, and data sufficiency; never fabricate a summary for missing data. Errors: `400` invalid range, `401` unauthenticated, `404` inaccessible meter, `429` throttled, `503` temporary unavailability.

Agree timezone boundaries, aggregation semantics, minimum data, and cache invalidation. Related: [prediction architecture](../06-system-architecture/prediction-architecture.md).

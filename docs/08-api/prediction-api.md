# Prediction API (Proposed)

## Status
Proposed contract only; prediction method, thresholds, and numeric output are not approved.

| Method and URL | Purpose | Proposed inputs |
|---|---|---|
| `GET /api/v1/meters/{meterId}/prediction` | Obtain latest eligible exhaustion estimate | Optional refresh/version controls, if needed |

### Illustrative response
```json
{
  "meterId": "opaque-id",
  "status": "unavailable",
  "reason": "insufficient_data",
  "estimate": null,
  "asOf": "2026-11-13T18:00:00Z",
  "methodVersion": null
}
```
For an available result, include estimate, input period, method version, and uncertainty/qualification. Do not return false precision or imply certainty. Errors: `401` unauthenticated, `404` inaccessible meter, `429` throttled, `503` calculation unavailable.

Agree freshness, caching, response schemas, and recomputation after source edits. Related: [prediction flow](../04-user-flows/prediction-flow.md).

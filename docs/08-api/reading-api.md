# Reading API (Proposed)

## Status
Illustrative schema; balance unit, precision, chronology, and edit policy must be agreed.

| Method and URL | Purpose |
|---|---|
| `GET /api/v1/meters/{meterId}/readings` | List caller-owned meter readings |
| `POST /api/v1/meters/{meterId}/readings` | Record manual observation |
| `PATCH /api/v1/readings/{readingId}` | Correct an owned observation |
| `DELETE /api/v1/readings/{readingId}` | Remove per audit policy |

### Illustrative request
```json
{ "balance": 125.5, "unit": "meter-defined", "observedAt": "2026-11-13T18:00:00Z" }
```
Success returns the saved record and creation timestamp. Errors: `400` malformed/range error, `401` unauthenticated, `404` inaccessible meter/record, `409` chronology/version conflict, `429` throttled.

Use server-side ownership checks and explicit timestamps. `unit` is a placeholder, not an approved unit value. On source edits, invalidate or recompute derived insights. See [reading flow](../04-user-flows/meter-reading-flow.md).

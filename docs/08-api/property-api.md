# Property API (Proposed)

## Status
All routes are proposals. Every operation must be scoped to the authenticated owner; clients must not set ownership by arbitrary account ID.

| Method and URL | Purpose | Body/query |
|---|---|---|
| `GET /api/v1/properties` | List caller's properties | Proposed pagination |
| `POST /api/v1/properties` | Create property | `label`, approved optional fields |
| `GET /api/v1/properties/{propertyId}` | Read owned property | Path ID |
| `PATCH /api/v1/properties/{propertyId}` | Update owned property | Changed fields |
| `DELETE /api/v1/properties/{propertyId}` | Remove per approved policy | Confirmation semantics TBD |

### Illustrative payload
```json
{ "label": "Home" }
```
Success may return `id`, `label`, and timestamps. Errors: `400` validation, `401` unauthenticated, `403` or privacy-preserving `404` for inaccessible records, `409` conflict, `429` throttled. Exact policy and deletion behavior are open.

## Validation
Enforce field limits and ownership on the server. Do not accept address or sensitive fields until purpose and retention are approved. See [property flow](../04-user-flows/property-management-flow.md) and [API conventions](api-conventions.md).

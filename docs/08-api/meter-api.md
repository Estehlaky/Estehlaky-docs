# Meter API (Proposed)

## Status
Illustrative routes; meter fields and duplicate policy require domain agreement.

| Method and URL | Purpose | Authentication |
|---|---|---|
| `GET /api/v1/properties/{propertyId}/meters` | List meters on owned property | Bearer |
| `POST /api/v1/properties/{propertyId}/meters` | Add meter to owned property | Bearer |
| `GET /api/v1/meters/{meterId}` | Read owned meter | Bearer |
| `PATCH /api/v1/meters/{meterId}` | Update approved fields | Bearer |
| `DELETE /api/v1/meters/{meterId}` | Remove per retention policy | Bearer |

### Illustrative request
```json
{ "label": "Main electricity meter" }
```
Success returns `id`, `propertyId`, label, and approved configuration. Errors: `400` invalid fields, `401` no session, `404` unknown/inaccessible parent or meter, `409` policy conflict, `429` throttled.

Do not require serial numbers or imply connectivity unless approved. Confirm deletion impact on records. Related: [meter flow](../04-user-flows/meter-management-flow.md), [data dictionary](../07-database/data-dictionary.md).

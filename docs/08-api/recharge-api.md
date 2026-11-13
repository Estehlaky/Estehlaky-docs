# Recharge API (Proposed)

## Status
Proposed record-keeping interface only; not a payment or utility-provider transaction API.

| Method and URL | Purpose |
|---|---|
| `GET /api/v1/meters/{meterId}/recharges` | List owned meter's recharge records |
| `POST /api/v1/meters/{meterId}/recharges` | Record user-reported recharge |
| `PATCH /api/v1/recharges/{rechargeId}` | Correct an owned record |
| `DELETE /api/v1/recharges/{rechargeId}` | Remove under approved policy |

### Illustrative request
```json
{ "amount": 200, "currency": "EGP", "occurredAt": "2026-11-13T18:00:00Z" }
```
Success returns stored record and timestamps. Errors: `400` invalid amount/currency/date, `401` unauthenticated, `404` inaccessible resource, `409` duplicate/version conflict, `429` throttled. Agree precision, idempotency, duplicate policy, and whether correction history is retained. See [recharge flow](../04-user-flows/recharge-flow.md).

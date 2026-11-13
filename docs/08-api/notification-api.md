# Notification API (Proposed)

## Status
Proposed user preference interface, not a guarantee of push delivery.

| Method and URL | Purpose |
|---|---|
| `GET /api/v1/notifications/preferences` | Read caller's preferences |
| `PUT /api/v1/notifications/preferences` | Replace approved preference set |
| `GET /api/v1/notifications` | List caller-visible notification records, if supported |
| `PATCH /api/v1/notifications/{notificationId}` | Mark read/dismissed, if supported |

### Illustrative request
```json
{ "lowBalanceEnabled": false, "expectedExhaustionEnabled": true }
```
Success returns stored preferences. Errors: `400` invalid settings, `401` unauthenticated, `404` inaccessible item, `429` throttled, `503` temporary failure. Separate app preference from operating-system permission and provider delivery status.

Define quiet hours, per-meter settings, retention, privacy-safe payloads, and delivery semantics before implementation. See [notification flow](../04-user-flows/notification-flow.md).

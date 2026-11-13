# Notification Architecture

## Purpose and status
Describe a provider-neutral path for user-controlled low-balance and prediction alerts. Provider, scheduling, and threshold details are not finalized.

## Proposed lifecycle
1. Store per-account/meter preference and permission state where appropriate.
2. Evaluate only eligible, sufficiently fresh source data.
3. Apply approved threshold, quiet-hour, and deduplication rules.
4. Create an auditable delivery intent with an idempotency key.
5. Send through a provider adapter; record provider result without claiming receipt.
6. Respect preference changes and revoked permissions.

```mermaid
flowchart LR
  E[Eligible data event or scheduled check] --> R[Rules and freshness gate]
  R -->|Not eligible| X[No delivery]
  R --> D[Deduplicate]
  D --> Q[Preference and permission check]
  Q -->|Enabled| A[Provider adapter]
  Q -->|Disabled| X
  A --> L[Record delivery attempt/result]
```

## Privacy and reliability
Lock-screen copy should avoid sensitive balances unless user explicitly opts in. Handle retries, provider outages, duplicate attempts, time zones, and permission revocation. Keep notification dispatch independent from core record persistence.

## Open questions
Choose local vs push scheduling, supported providers, quiet hours, content, retry limits, and notification retention. Related: [notification flow](../04-user-flows/notification-flow.md) and [notification API](../08-api/notification-api.md).

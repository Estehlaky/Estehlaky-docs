# Recharge Flow

## Purpose
Record a recharge as a distinct user-reported event, not as a meter reading or guaranteed payment transaction.

## Proposed journey
Select meter; enter amount in EGP and recharge date/time; optionally add a reference/note only if approved; review and save. Confirmation should say “recorded,” not claim payment was processed or verified.

```mermaid
flowchart LR
  A[Meter detail] --> B[Enter amount and date]
  B --> C{Valid and authorized?}
  C -- No --> D[Show validation/access error]
  D --> B
  C -- Yes --> E[Save recharge record]
  E --> F{Persisted?}
  F -- No --> G[Offer safe retry]
  F -- Yes --> H[Show record in history]
```

## Edge cases
Reject negative amounts; define zero handling and monetary precision before release. Correct duplicate or mistyped entries through an explicit edit/delete path and refresh affected insights. Avoid implying utility-provider verification. Related: [recharge API](../08-api/recharge-api.md), [data validation](../07-database/data-validation.md).

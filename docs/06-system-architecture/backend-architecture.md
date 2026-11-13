# Backend Architecture

## Purpose and status
Provide a technology-neutral backend responsibility model. Framework, language, database, deployment, and hosting remain **Open Questions**.

## Proposed logical modules
- Identity/session management.
- Account-owned properties, meters, readings, and recharge records.
- Analytics and prediction service with versioned calculation behavior.
- Notification preference, eligibility, deduplication, and delivery adapter.
- API boundary for validation, authorization, versioning, and error mapping.

```mermaid
flowchart LR
  API[API boundary] --> IAM[Identity and authorization]
  API --> CORE[Property and meter domain]
  CORE --> STORE[(Persistence abstraction)]
  API --> INS[Analytics / prediction]
  INS --> STORE
  API --> PREF[Notification preferences]
  PREF --> JOB[Eligibility / delivery worker]
  JOB --> EXT[Provider adapter]
```

## Operational principles
Enforce ownership on every operation; use transactions for related writes; make retries idempotent where appropriate; avoid coupling request success to optional notification delivery. Version algorithms and API contracts. Instrument failures with redacted structured logs. Plan migrations, backup/restore, and deletion policy before production.

## Open decisions
Select service topology, data store, job queue, deployment model, secrets management, telemetry, and recovery objectives after workload and team constraints are known. Related: [database design](../07-database/database-design.md) and [API conventions](../08-api/api-conventions.md).

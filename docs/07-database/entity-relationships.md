# Entity Relationships

## Purpose and status
Show proposed conceptual ownership and derived-data relationships; cardinality and shared access need approval.

```mermaid
erDiagram
  USER ||--o{ PROPERTY : owns
  PROPERTY ||--o{ ELECTRICITY_METER : contains
  ELECTRICITY_METER ||--o{ METER_READING : has
  ELECTRICITY_METER ||--o{ RECHARGE_TRANSACTION : records
  ELECTRICITY_METER ||--o{ CONSUMPTION_INSIGHT : summarizes
  ELECTRICITY_METER ||--o{ PREDICTION : estimates
  USER ||--o{ NOTIFICATION : receives
  ELECTRICITY_METER ||--o{ NOTIFICATION : concerns
```

## Relationship notes
Every child record must be authorized through the owning account. Insights and predictions are derived, not substitutes for source records; their source period, freshness, and version should be traceable. Notifications may need to reference either a meter or account-level preference. The diagram does not imply shared family accounts or multi-tenant access.

## Open questions
Confirm whether one account may own multiple properties/meters at MVP, whether a meter can be moved between properties, and deletion/cascade behavior. See [database design](database-design.md).

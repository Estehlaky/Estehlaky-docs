# Database Design

## Purpose and status
Propose a logical data model without selecting a database technology. Storage engine, identifiers, tenancy strategy, and retention are open decisions.

## Logical entities
Account/User owns Property; Property contains ElectricityMeter; a meter has MeterReading and RechargeTransaction records; derived ConsumptionInsight and Prediction refer to source period and calculation version; Notification records preference/eligibility/delivery state.

## Design principles
- Every owned record has an enforceable owner path and stable identifier.
- Store effective observation/event time separately from creation/update time.
- Preserve source records as user-reported; distinguish derived data and record its calculation version.
- Use explicit currency/unit and precision semantics; never infer consumption from money without a documented rule.
- Index common account/property/meter/time queries and uniqueness constraints only where business policy supports them.
- Decide soft-delete, auditability, export, backup, and retention before launch.

No schema or database product is approved. See [entity relationships](entity-relationships.md), [dictionary](data-dictionary.md), and [validation](data-validation.md).

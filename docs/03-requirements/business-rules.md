# Business Rules

## Purpose
Capture proposed rules affecting records, calculations, and user expectations.

1. Each property and meter belongs to exactly one account in the MVP unless shared access is explicitly approved.
2. A reading is a user-entered observation, not an authoritative live meter value. Preserve its recorded timestamp and, if introduced, entry timestamp separately.
3. Recharge amount and reading balance are distinct facts; do not derive one from the other without a documented tariff/fee model.
4. Use EGP for displayed MVP amounts; precision, formatting, and whether recharge amount can include fees require approval.
5. Consumption and exhaustion calculations must state their input period, method, as-of time, and limitations. No estimate is a guarantee.
6. Missing, stale, contradictory, or too sparse records must result in an “insufficient data” state rather than a confident prediction.
7. Correcting a source record invalidates or recomputes dependent analytics/predictions.
8. Notifications require user preference and platform/service capability; do not imply delivery is guaranteed.
9. Deletion behavior for accounts, properties, and meters must address dependent records and legal retention before release.

Rules 1–9 are **Proposed** pending founder/product approval. Define numeric thresholds and chronology policy only after the meter data model and research are reviewed. Related: [data validation](../07-database/data-validation.md), [prediction architecture](../06-system-architecture/prediction-architecture.md).

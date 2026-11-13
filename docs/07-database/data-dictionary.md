# Data Dictionary

## Purpose and status
Conceptual fields for API/database alignment. Requiredness, identifiers, field types, precision, and retention are **Proposed** pending domain decisions.

| Entity | Conceptual fields | Notes |
|---|---|---|
| User | id, credential reference, locale, created_at | Avoid storing unnecessary profile details |
| Property | id, owner_id, label, created_at, updated_at | Address details are optional only if justified |
| ElectricityMeter | id, property_id, label, unit/display configuration | Do not assume meter serial is needed or unique |
| MeterReading | id, meter_id, balance value/unit, observed_at, created_at | User-reported observation; retain provenance |
| RechargeTransaction | id, meter_id, amount, currency, occurred_at, created_at | Recorded recharge, not provider-verified payment |
| ConsumptionInsight | id, meter_id, period, summary, source/version | Derived and recomputable |
| Prediction | id, meter_id, estimate, as_of, method_version, quality | May be unavailable; preserve limitations |
| Notification | id, user_id, meter_id?, type, status, created_at | Minimize lock-screen sensitive content |

Use UTC instants for stored timestamps as a **Proposed** convention, retaining relevant user-local date/time where needed. Define decimal precision, units, locale formats, and metadata retention before API freeze. See [validation](data-validation.md).

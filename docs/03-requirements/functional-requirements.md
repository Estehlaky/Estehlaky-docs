# Functional Requirements

## Purpose and prioritization
This is a proposed, testable baseline. MoSCoW: **Must** required for MVP; **Should** important but negotiable; **Could** optional; **Won't (this release)** excluded. Product owner approval is required before implementation scope is frozen.

| ID | Name / description | Priority | Acceptance criteria | Dependencies |
|---|---|---|---|---|
| FR-AUTH-001 | Register and authenticate an account using the approved credential method | Must | Valid registration/authentication succeeds; invalid or duplicate input returns actionable error; secrets are never echoed | Auth policy |
| FR-AUTH-002 | Recover access and manage sign-out | Must | Recovery does not disclose account existence; sign-out invalidates or removes session per policy | FR-AUTH-001 |
| FR-PROP-001 | Create, view, update, and remove an owned property | Must | Valid changes persist; another user's property is inaccessible; deletion consequences are explicit | Auth, ownership rules |
| FR-METER-001 | Add and manage an electricity meter under an owned property | Must | Required fields validate; meter appears only to its owner; duplicate policy is enforced | FR-PROP-001 |
| FR-READING-001 | Record a dated meter balance reading | Must | Valid non-negative value and timestamp are stored; history is ordered; invalid chronology is handled by business rule | FR-METER-001 |
| FR-READING-002 | Correct or remove an erroneous reading | Should | Authorized correction preserves required audit/history behavior; dependent estimates are refreshed | FR-READING-001 |
| FR-RECHARGE-001 | Record a recharge amount and date | Must | Valid EGP amount and timestamp persist and appear in meter history | FR-METER-001 |
| FR-ANALYTICS-001 | Summarize consumption from available records | Must | Result identifies period/data basis; insufficient data produces an explicit state rather than a fabricated trend | Readings/recharges |
| FR-PRED-001 | Estimate time to low/exhausted balance when evidence is sufficient | Must | Estimate exposes as-of time, assumptions, and uncertainty; insufficient or stale data is explained | FR-ANALYTICS-001 |
| FR-NOTIF-001 | Configure and deliver low-balance/expected-exhaustion reminders | Should | User preferences are honored; duplicate/noisy delivery is controlled; unavailable permission is explained | FR-PRED-001, platform permission |
| FR-ANOM-001 | Flag unusual consumption for user review | Should | Rule and comparison period are explainable; missing/low-quality data suppresses misleading alerts | FR-ANALYTICS-001 |
| FR-LOCALE-001 | Support Arabic RTL and English LTR presentation | Must | Direction, navigation, numbers, and mixed text are tested in both locales | UI system |

All endpoints and data contracts remain proposals; see [API overview](../08-api/api-overview.md). See [business rules](business-rules.md) for calculation constraints.

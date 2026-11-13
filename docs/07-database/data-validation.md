# Data Validation

## Purpose
Define validation responsibilities for user-entered and derived data.

## Proposed validation matrix
| Data | Validation |
|---|---|
| Labels | Required where specified, length/character limits, safe text handling |
| Balance | Numeric, non-negative, supported precision/unit; zero semantics explicit |
| Reading time | Valid timestamp, not silently shifted; chronology conflicts surfaced |
| Recharge amount | EGP currency, non-negative, defined precision and zero policy |
| Ownership | Server verifies account ownership on reads and writes |
| Derived estimate | Validate source freshness/sufficiency, plausibility, and method version |
| Locale/time | Parse using explicit locale/time zone; store and display consistently |

Client checks are for user experience; server-side validation is authoritative. Reject malformed data with field-level, localized errors. Do not coerce missing values to zero, silently discard precision, or accept client-supplied owner IDs without authorization.

## Open questions
Approve numeric limits, date range, duplicate policy, chronology behavior, and whether out-of-order readings are allowed. Related: [business rules](../03-requirements/business-rules.md).

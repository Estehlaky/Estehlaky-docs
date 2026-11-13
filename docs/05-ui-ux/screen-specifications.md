# Screen Specifications

## Purpose
Set MVP screen content and state requirements for design and acceptance review.

| Screen | Content and primary action | Required states |
|---|---|---|
| Sign-in / registration | Approved credentials, recovery, locale | Validation, generic auth failure, loading, offline |
| Onboarding | Product limitations, property and meter setup, first optional reading | Skippable optional fields, validation, save failure |
| Dashboard | Latest observed balance/time, history, insight, qualified prediction, add-record actions | Empty, partial, stale, offline, insufficient data |
| Property/meter detail | Owned entity summary, records, edit/manage actions | No meters, loading, access denied, delete confirmation |
| Reading/recharge entry | Localized value, unit/currency, effective date/time, review | Field errors, chronology conflict, duplicate/retry |
| Analytics/prediction | Period, explanation, data sufficiency, estimate uncertainty | No estimate, stale inputs, calculation unavailable |
| Notification settings | Per-category controls and OS permission status | Permission denied/revoked, save failure |

## Cross-screen requirements
Arabic RTL and English LTR, scalable type, accessible semantics, safe-area support, and non-color status cues apply to every screen. Confirm the final navigation structure and screen count through prototype testing. See [flows](../04-user-flows/dashboard-flow.md).

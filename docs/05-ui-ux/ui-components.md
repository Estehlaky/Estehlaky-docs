# UI Components

## Purpose
Document behavior contracts for reusable MVP components; implementation choices remain open.

| Component | Required behavior |
|---|---|
| Primary/secondary button | Clear action label, disabled/loading state, repeat-submit prevention, accessible focus |
| Text/numeric input | Persistent label, localized validation, appropriate keyboard, explicit units, error association |
| Balance card | Value + currency/unit + observation timestamp + source; stale state is visible |
| Reading/recharge row | Distinguish event type, amount/value, effective time, and edit action |
| Insight card | State period and data basis; separate observed facts from derived interpretation |
| Prediction card | Show estimate, as-of date, uncertainty/qualification, and explanation |
| Chart | Localized labels, accessible summary, non-color distinctions, empty/insufficient-data fallback |
| Notification setting | Clear category, enabled state, OS permission state, and delivery limitations |
| Navigation | Consistent selection, RTL-aware order, accessible names, safe state restoration |

## Shared states
Components need loading, empty, error, disabled, stale/offline, and success states as applicable. Never substitute sample-looking values for missing data. Refer to [design system](design-system.md) and [screen specifications](screen-specifications.md).

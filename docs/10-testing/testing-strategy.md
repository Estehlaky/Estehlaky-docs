# Testing Strategy

## Purpose and status
Define a risk-based quality plan for manual data entry, analytics, estimates, and user-owned records. Numeric targets and supported device/network matrix are open.

## Test layers
- Unit: validation, domain rules, localization formatting, calculations.
- Widget/state: loading, errors, empty states, RTL/LTR, accessibility semantics.
- API/backend: contracts, authorization, persistence, error mapping, migrations.
- Integration: app-to-API workflows, retry/idempotency, derived-data refresh.
- Acceptance/E2E: onboarding through reading/recharge and understandable insights.
- Non-functional: performance, resilience, security, accessibility, backup/restore.

## Risk priorities
Cross-account isolation, data loss/duplication, incorrect time/unit handling, misleading predictions, notification spam, and Arabic layout defects merit explicit regression tests. Predictions require evaluation against subsequent observations and a documented threshold for launch approval, not a claim of accuracy by intuition.

## Reporting
Record environment, app/backend version, locale, data fixture, steps, expected/actual result, severity, and artifacts without real personal data. Agree release gates and defect severity with both contributors. See [mobile](mobile-testing.md), [backend](backend-testing.md), [integration](integration-testing.md), and [acceptance](acceptance-testing.md).

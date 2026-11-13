# Prediction Architecture

## Purpose and status
Define safe responsibilities for a basic balance-exhaustion estimate. The prediction model and numeric thresholds are **Open Questions**; no accuracy claim is approved.

## Proposed input/output contract
Inputs may include dated balance readings, recharge events, meter/unit conventions, and calculation version. Output should contain estimate or an explicit unavailable reason, as-of time, source period, method/version, and uncertainty/quality indicator.

```mermaid
flowchart LR
  R[Readings and recharge history] --> V[Validate completeness, consistency, freshness]
  V -->|Insufficient| U[Unavailable with reason]
  V -->|Sufficient| C[Approved versioned estimator]
  C --> Q[Quality and plausibility checks]
  Q --> O[Qualified estimate and explanation]
  O --> N[Notification eligibility]
```

## Guardrails
Do not treat recharge amount as consumption without accounting for applicable fees/credits. Do not silently extrapolate from sparse or contradictory records. Show variation and limitations. Recompute after source edits; retain algorithm version for evaluation. An estimate is not a guaranteed exhaustion date.

## Validation and decisions
Compare forecasts with subsequently observed balances across representative usage patterns, measuring calibration/error and false-alert impact. Agree minimum data, freshness, confidence display, thresholds, and fallback rules with product before launch. See [prediction flow](../04-user-flows/prediction-flow.md) and [testing strategy](../10-testing/testing-strategy.md).

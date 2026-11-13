# Prediction Flow

## Purpose
Explain how a user encounters and interprets an estimated balance exhaustion date.

## Proposed journey
Request or refresh prediction; check record freshness and sufficiency; calculate from an approved method; return estimate, as-of time, input period, and uncertainty/limitations; display the explanation and actions to add a reading or adjust preferences.

```mermaid
flowchart TD
  A[Open prediction] --> B[Check data sufficiency and freshness]
  B --> C{Suitable data?}
  C -- No --> D[Show why unavailable and next useful action]
  C -- Yes --> E[Calculate using approved versioned method]
  E --> F{Result stable and interpretable?}
  F -- No --> D
  F -- Yes --> G[Show estimate, as-of time, and uncertainty]
  G --> H[User reviews or changes alert preference]
```

## Safety and edge cases
Display no forecast when balance/data is inconsistent or stale beyond policy. State that usage varies and estimates are not guarantees. Never claim an exact exhaustion event. Recompute after source-record correction and record algorithm version for validation. See [prediction architecture](../06-system-architecture/prediction-architecture.md) and [prediction API](../08-api/prediction-api.md).

# Dashboard Flow

## Purpose
Present an understandable current snapshot while distinguishing observations from derived estimates.

## Proposed content order
Selected property/meter; latest recorded balance and observation time; recent recharge/reading activity; consumption summary with period and data sufficiency; prediction with uncertainty and “as of” time; relevant user-controlled alerts; clear action to add a reading or recharge.

```mermaid
flowchart TD
  A[Open dashboard] --> B[Load authorized meter records]
  B --> C{Data available?}
  C -- No --> D[Explain setup and add first record]
  C -- Yes --> E[Show latest observed balance and time]
  E --> F{Enough fresh data?}
  F -- No --> G[Explain what data is needed]
  F -- Yes --> H[Show trends and qualified estimate]
  G --> I[Add reading or recharge]
  H --> I
```

## Error, empty, and stale states
Use distinct loading, offline, empty, partial, stale, and insufficient-data states. Do not show cached data as current. A failed insight request should not hide a successfully loaded reading; offer retry. A prediction must never visually resemble a guaranteed countdown. Related: [screen specs](../05-ui-ux/screen-specifications.md).

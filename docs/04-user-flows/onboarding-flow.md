# Onboarding Flow

## Purpose
Help a newly authenticated household add the minimum information needed for useful meter tracking.

## Primary journey
1. Explain the manual-recording model and that estimates are not live meter readings.
2. Create a property with a user-chosen label and only approved required fields.
3. Add an electricity meter and its display/unit configuration if supported.
4. Ask whether the user has a current balance reading and its observation date.
5. Offer optional recharge entry and explain notification preferences.
6. Show a setup summary; continue to dashboard even if optional data is skipped.

```mermaid
flowchart LR
  A[Authenticated] --> B[Explain product and data use]
  B --> C[Create property]
  C --> D{Add meter now?}
  D -- Yes --> E[Configure meter]
  D -- Later --> H[Dashboard with setup checklist]
  E --> F{Have a reading?}
  F -- Yes --> G[Enter dated balance]
  F -- No --> H
  G --> H
```

## Validation and alternatives
Allow save-and-resume if supported; otherwise clearly explain cancellation. Validate required fields inline and retain non-sensitive values on recoverable errors. Handle zero/unknown balance separately from skipped reading. Notification permission should be requested in context and must be optional. Offer Arabic RTL and English LTR from the beginning. Related: [property flow](property-management-flow.md), [meter flow](meter-management-flow.md).

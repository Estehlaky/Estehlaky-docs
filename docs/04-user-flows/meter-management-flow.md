# Meter Management Flow

## Purpose
Describe adding and maintaining the MVP electricity-meter record under a user's property.

## Proposed journey
Choose a property, add electricity meter, enter a label and only the fields approved by the data model, review and save. Show the meter on its property and make manual-entry status explicit. Edit and removal require authorization and clear confirmation of dependent reading/recharge consequences.

```mermaid
flowchart TD
  A[Property detail] --> B[Add electricity meter]
  B --> C[Enter approved meter details]
  C --> D{Valid?}
  D -- No --> E[Show localized field errors]
  E --> C
  D -- Yes --> F[Save meter]
  F --> G{Success?}
  G -- No --> H[Retry or recover; no false success]
  G -- Yes --> I[Meter detail and reading prompt]
```

## Alternatives and edge cases
If no property exists, direct user to create one. Do not require sensitive identifiers until a clear purpose and protection policy are approved. Handle duplicate meter policy explicitly; do not assume globally unique identifiers. Removing a meter with history must follow the approved retention policy. Connectivity integrations are **Out of Scope** for the current confirmed concept. Related: [data dictionary](../07-database/data-dictionary.md).

# Property Management Flow

## Purpose and status
Proposed single-account property lifecycle; shared accounts and multiple-property MVP support require product approval. See [property API](../08-api/property-api.md).

## Create and edit
User opens property management, enters a display name and approved optional details, reviews the summary, and saves. The system validates fields and confirms the result. Editing uses the same validation; failed network requests preserve input and do not show success.

## Remove
Before deletion, explain which meters and records are affected. Require confirmation and follow the approved retention/undo policy. **Open Question:** soft delete, cascading removal, and export behavior.

```mermaid
flowchart TD
  A[Properties] --> B[Add or select property]
  B --> C{Valid and authorized?}
  C -- No --> D[Explain field or access error]
  D --> B
  C -- Yes --> E[Save and show detail]
  E --> F{Edit or remove?}
  F -- Edit --> B
  F -- Remove --> G[Explain consequences and confirm]
  G --> H{Confirmed?}
  H -- No --> E
  H -- Yes --> I[Apply approved deletion policy]
```

## Edge cases
Reject cross-account access and stale updates explicitly. Prevent accidental removal through a clear confirmation; show server/network errors without implying data loss or success. Preserve meter ownership constraints. See [authorization](../09-security/authorization.md).

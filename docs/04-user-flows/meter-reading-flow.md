# Meter Reading Flow

## Purpose
Collect a manual balance observation with enough context to support history and cautious analysis.

## Proposed journey
1. Select meter and choose “Add reading.”
2. Enter displayed balance, observation date/time, and any approved optional note.
3. Review units and state that this is a manually reported reading.
4. Validate numeric range, precision, timestamp, and chronology.
5. Save, then refresh dependent analytics/predictions and show a dated confirmation.

```mermaid
flowchart TD
  A[Meter] --> B[Enter balance and observed time]
  B --> C{Valid value and time?}
  C -- No --> D[Explain and request correction]
  D --> B
  C -- Yes --> E{Chronology conflict?}
  E -- Yes --> F[Explain conflict; confirm or correct]
  F --> B
  E -- No --> G[Save reading]
  G --> H[Refresh derived insight]
  H --> I[Show saved record and data basis]
```

## Alternatives and edge cases
Zero is a valid balance if units and meter semantics allow it; blank is not zero. Allow correction without silently rewriting history. Offline entry is a **Proposed** capability and needs conflict/idempotency design. A stale or inconsistent observation must not silently produce a confident prediction. See [reading API](../08-api/reading-api.md) and [business rules](../03-requirements/business-rules.md).

# Notification Flow

## Purpose
Describe opt-in, user-controlled delivery of low-balance and expected-exhaustion reminders.

## Proposed journey
Explain notification categories and limitations; let the user enable/disable each category; request operating-system permission only when needed; evaluate eligible events using current approved data; deliver a concise message that avoids sensitive detail on a locked screen; allow opening the relevant meter or changing preferences.

```mermaid
flowchart TD
  A[User reviews alert settings] --> B[Choose alert types]
  B --> C{OS permission available?}
  C -- No --> D[Explain settings and keep alerts disabled]
  C -- Yes --> E[Save preferences]
  E --> F[Evaluate current eligible condition]
  F --> G{Data fresh and trigger valid?}
  G -- No --> H[Do not send; retain diagnostic state]
  G -- Yes --> I[Send deduplicated alert]
  I --> J[Open relevant app view]
```

## Edge cases
Respect disabled preferences, revoked permission, offline delivery, time-zone changes, repeated threshold crossings, and stale predictions. Define quiet hours, deduplication, and notification content before release. Delivery failure must not be presented as user receipt. See [notification architecture](../06-system-architecture/notification-architecture.md).

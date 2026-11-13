# Flutter Architecture

## Purpose and status
Proposed mobile architecture based on the project brief; these libraries and patterns are not approved implementation decisions.

## Proposed structure
Use feature-first slices (`auth`, `properties`, `meters`, `readings`, `recharges`, `analytics`, `notifications`) with presentation, domain, and data responsibilities. BLoC/Cubit coordinates screen state; repositories isolate API/local sources; use cases hold domain operations only where they clarify behavior. GoRouter handles guarded navigation. Dio handles HTTP behind an API client. GetIt/Injectable may provide dependency registration.

```mermaid
flowchart TD
  UI[Widgets / routes] --> S[BLoC or Cubit]
  S --> U[Use cases / domain]
  U --> R[Repository contracts]
  R --> API[Remote data source: Dio]
  R --> L[Optional local data source]
  API --> BE[Versioned backend API]
```

## Boundaries
Widgets render state and dispatch intent; they should not own business calculations or persistence. Client validation improves UX but never replaces server validation. Keep tokens out of logs and ordinary preferences. Offline persistence/synchronization is not confirmed; define conflict and duplicate-submission behavior before enabling it.

## Quality and open questions
Test locale/direction, state transitions, repository failures, routing/auth guards, and accessible screen behavior. Decide supported Flutter/Dart versions, state management, persistence, secure storage, and code generation in an approved technical decision record.

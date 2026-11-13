# System Overview

## Purpose and status
Describe logical responsibilities for the MVP. Flutter/Dart, Clean Architecture, feature-first structure, BLoC/Cubit, Dio, GoRouter, and GetIt/Injectable are **Proposed** directions from the brief. Backend technology and hosting are not finalized.

## Proposed context
```mermaid
flowchart LR
  U[Household user] --> M[Flutter mobile app]
  M -->|Proposed versioned API| B[Backend services]
  B --> D[(Persistent data store)]
  B --> P[Prediction and analytics logic]
  B --> N[Notification delivery adapter]
  N --> X[Platform notification provider]
  B -. no confirmed direct utility integration .-> Q[Utility / meter provider]
```

## Responsibilities
**Mobile developer:** Arabic/English UI, local form validation, session-safe client, API integration, optional local resilience, accessibility, mobile tests. **Backend developer:** authentication, authorization, authoritative validation, persistence, analytics/prediction rules, notification eligibility, operational security, API tests. Both own contracts, data semantics, acceptance criteria, and integration tests.

## Trust boundaries and open decisions
The backend is authoritative for account ownership and shared records. Treat mobile data as untrusted. Do not assume offline sync, external utility integrations, provider access, or a specific database. Decide API authentication, hosting, storage, privacy/retention, and prediction ownership before implementation. Related: [backend](backend-architecture.md), [API overview](../08-api/api-overview.md), [security overview](../09-security/security-overview.md).

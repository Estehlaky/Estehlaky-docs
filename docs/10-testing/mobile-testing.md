# Mobile Testing

## Purpose
Specify Flutter client quality coverage; exact tooling and platform support are not finalized.

## Proposed coverage
- Unit tests for form validation, formatting, locale/direction, and repository mapping.
- BLoC/Cubit tests for success, loading, empty, offline, timeout, auth expiry, and retry transitions.
- Widget tests for sign-in, onboarding, reading/recharge entry, dashboard stale/insufficient states, and notification settings.
- Navigation tests for session guards, deep-link policy if adopted, and safe state restoration.
- Manual device checks for Arabic RTL, English LTR, text scaling, screen readers, contrast, keyboard behavior, and small screens.
- Secure-storage/session tests that verify logout and token expiry do not leak protected data.

Use synthetic fixtures; do not include actual credentials or household data. Agree device/OS matrix and accessibility gates before beta. Related: [Flutter architecture](../06-system-architecture/flutter-architecture.md).

# Authentication Flow

## Purpose and status
Proposed account access flow; credential method and verification requirements are **Open Questions**. See [authentication security](../09-security/authentication-security.md) and [authentication API](../08-api/authentication-api.md).

## Primary flow
1. User chooses Arabic or English and opens sign-up/sign-in.
2. User submits the approved identifier and credential.
3. Client validates required fields; server validates account state and credential.
4. On success, establish a protected session and route new users to onboarding, returning users to their dashboard.
5. On failure, show a localized, non-sensitive message and preserve safe form input.

```mermaid
flowchart TD
  A[Open app] --> B{Has valid session?}
  B -- Yes --> C[Dashboard]
  B -- No --> D[Sign in or create account]
  D --> E{Input valid?}
  E -- No --> F[Inline validation]
  F --> D
  E -- Yes --> G{Server accepts?}
  G -- No --> H[Generic recoverable error]
  H --> D
  G -- Yes --> I{New account?}
  I -- Yes --> J[Onboarding]
  I -- No --> C
```

## Alternatives and edge cases
Expired session returns to sign-in without losing unsaved records where safe. Duplicate registration and recovery responses must not reveal account existence. Network outage offers retry; repeated submission must not create duplicate accounts. Logout clears local session credentials. Avoid storing secrets in analytics/logs.

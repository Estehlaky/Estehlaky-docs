# Authentication Security

## Purpose
Define questions and baseline controls for the yet-to-be-selected authentication design.

## Requirements
- Use a vetted password/credential handling approach if passwords are selected; never store or log plaintext secrets.
- Protect session material in platform-appropriate secure storage; do not place secrets in ordinary preferences, URLs, crash reports, or analytics.
- Apply rate limits and abuse monitoring to login, registration, and recovery.
- Use generic responses where account enumeration is possible.
- Define session expiry, refresh rotation, revocation, sign-out, recovery, and device-loss behavior.
- Avoid sending credentials to third-party services without approval and privacy review.

## Open decisions
Choose identifier, verification, password/passkey/other method, MFA applicability, token design, session lifetimes, and account recovery with product/security review. The [authentication flow](../04-user-flows/authentication-flow.md) and [authentication API](../08-api/authentication-api.md) remain proposals.

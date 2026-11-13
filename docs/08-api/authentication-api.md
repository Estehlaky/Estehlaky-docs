# Authentication API (Proposed)

## Status
These are illustrative proposed endpoints, not an approved auth method. Choose identifier, verification, token/session lifecycle, and recovery policy before implementation. See [authentication security](../09-security/authentication-security.md).

| Method and URL | Purpose | Authentication |
|---|---|---|
| `POST /api/v1/auth/register` | Create account using approved credentials | None |
| `POST /api/v1/auth/login` | Establish session | None |
| `POST /api/v1/auth/refresh` | Renew session if selected | Refresh credential |
| `POST /api/v1/auth/logout` | Revoke session | Bearer token |
| `POST /api/v1/auth/recovery` | Begin account recovery | None |

### Example request/response (illustrative only)
```json
{
  "identifier": "user-provided-identifier",
  "credential": "user-provided-secret"
}
```
Success should return only the approved session material, expiry metadata, and minimal account state; never echo credentials. Errors: `400` invalid input, `401` generic authentication failure, `409` registration conflict without unsafe disclosure, `429` throttled. Recovery response should not reveal account existence.

## Open questions
Identifier type, verification, token format, secure rotation/revocation, device/session management, and response schema. Apply [API conventions](api-conventions.md).

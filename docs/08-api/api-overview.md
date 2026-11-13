# API Overview

## Purpose and status
Proposed backend contract outline. All endpoints in this directory are proposals until agreed by the backend developer and product owner. Prefix: `/api/v1`.

## Design
Use HTTPS, authenticated account-scoped operations, JSON request/response bodies, explicit timestamps and units, and consistent validation/error envelopes. Server is authoritative for ownership, persistence, calculations, and notification eligibility. Do not expose another account's records through identifier guessing.

## Proposed resources
`/auth`, `/properties`, `/meters`, `/readings`, `/recharges`, `/analytics`, `/predictions`, `/notifications`. Exact methods and schemas are illustrative and subject to review. See individual endpoint documents and [API conventions](api-conventions.md).

## Contract lifecycle
Agree authentication, pagination, idempotency, rate limits, field precision, timestamp semantics, deletion, and error codes before implementation. Publish examples and test fixtures alongside contract changes. No backend technology or endpoint is confirmed.

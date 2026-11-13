# API Conventions

## Purpose and status
Proposed conventions for review before the backend contract is frozen.

## Proposed defaults
- Base prefix `/api/v1`; HTTPS only; JSON content types.
- ISO 8601 timestamps with explicit timezone; agree UTC storage and date-boundary semantics.
- Stable opaque identifiers; authenticated account ownership determined from session, not request-supplied owner fields.
- Consistent success envelope policy to be chosen; avoid mixing incompatible response shapes.
- Consistent error object with machine-readable code, safe message, optional field errors, and correlation ID; never expose stack traces or secrets.
- Validate on server; bound page size and date ranges; define pagination before large histories.
- Use idempotency keys for retry-prone create operations where duplication would be harmful.
- Rate limit sensitive endpoints; communicate retry behavior with `429` and safe retry metadata.
- Define deletion, concurrency/version conflict, sorting, and API deprecation behavior.

## Open questions
Approve envelope, authentication scheme, pagination, retry/idempotency header, error code catalog, timestamp/date formats, and rate limits with both contributors. Endpoint documents remain proposals pending review.

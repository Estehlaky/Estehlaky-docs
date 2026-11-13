# Authorization

## Purpose
Protect household records from cross-account access and define ownership boundaries.

## Proposed MVP model
Every property is owned by an authenticated account; meters inherit ownership through property; readings, recharge events, insights, predictions, and notifications are scoped through their meter/account relationship. Do not accept client-supplied owner IDs as proof of access. Check authorization at the server boundary on every read, write, update, and delete.

## Required tests
- Account A cannot list, read, modify, or delete account B's property or nested resources.
- Swapping parent/child identifiers cannot bypass ownership checks.
- Deleted, moved, or stale ownership references fail safely.
- Unauthorized responses do not leak record existence where policy requires privacy-preserving behavior.

Shared family, landlord, and property-manager roles are **Out of Scope** until a permission model, consent, and audit requirements are approved. Related: [entity relationships](../07-database/entity-relationships.md).

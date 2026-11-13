# Integration Architecture

## Purpose
Set principles for external connections without assuming any provider integration exists.

## Current boundary
Manual entry is the confirmed initial interaction model. No utility, meter, payment, messaging, analytics, or identity provider has been selected or confirmed. Future integrations must be researched and approved; never imply live meter data or verified recharge transactions in product copy.

## Proposed adapter pattern
External services, if approved, should be accessed through isolated adapters with explicit data mapping, authentication/secret handling, timeouts, retries, rate limits, auditability, and graceful failure. Keep the core property/meter domain independent of vendor-specific payloads.

```mermaid
flowchart LR
  CORE[Core application] --> PORT[Integration contract]
  PORT --> AD[Provider adapter]
  AD --> EXT[External service, if approved]
  AD --> MAP[Validated mapping and provenance]
  MAP --> CORE
```

## Approval checklist
Document business purpose, user consent, provider terms, security/privacy review, data provenance, operational owner, failure behavior, test environment, and rollback plan before integration work. Potential OCR and smart meter connections remain future possibilities. Related: [data privacy](../09-security/data-privacy.md).

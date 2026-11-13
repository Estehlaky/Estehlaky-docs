# Security Overview

## Purpose and status
Set baseline security expectations, not a certification or compliance claim. Threats, controls, and local legal obligations must be reviewed before launch.

## Security objectives
- Protect account access and household records.
- Enforce account ownership on every server operation.
- Minimize collection and retention of personal data.
- Prevent credential/token disclosure in UI, logs, analytics, and support channels.
- Detect, investigate, and recover from security incidents.

## Proposed control areas
Use secure transport, vetted credential/session controls, server-side input validation, rate limiting, least privilege, secret management, dependency updates, redacted logs, controlled backups, and tested recovery. Mobile client checks are not a security boundary.

## Launch gates and open questions
Complete data inventory, threat review, authorization tests, incident contact/process, backup restore test, and qualified Egypt-specific privacy/regulatory review. No compliance with a named law or standard is asserted. See [authentication security](authentication-security.md), [authorization](authorization.md), [privacy](data-privacy.md), [API security](api-security.md), and [threat model](threat-model.md).

# Threat Model

## Purpose and scope
Initial qualitative model for a mobile client, proposed API/backend, and household records. This is not a completed security assessment; revisit as architecture and integrations are chosen.

| Asset / boundary | Threat scenario | Proposed mitigation / verification |
|---|---|---|
| Account session | Device loss or token theft exposes records | Secure storage, revocation, expiry; test sign-out and recovery |
| Account-owned records | Identifier manipulation reads another user's data | Server ownership checks; cross-account negative tests |
| User input | Malformed values corrupt calculations or trigger unsafe behavior | Server validation, bounded parsing, domain tests |
| Prediction/notification | Sparse or stale data creates misleading alert | Freshness/sufficiency gates, explanation, deduplication tests |
| Logs/backups | Sensitive data becomes accessible to unintended staff | Minimize/redact, access control, retention, restore/security review |
| External provider (future) | Compromised secret or untrusted response | Adapter isolation, secret management, schema validation, no integration before review |

## Prioritization and follow-up
Likelihood and impact are not quantified without architecture and operational evidence. Assign owners and severity during a facilitated threat review; confirm abuse cases, trust boundaries, mitigations, and residual risks before beta. Related: [authorization](authorization.md) and [privacy](data-privacy.md).

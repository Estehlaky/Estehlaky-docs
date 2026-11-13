# Non-Functional Requirements

## Purpose
Define quality attributes to be made measurable before release. Targets below are not yet approved unless identified as a testable behavior.

| ID | Attribute / requirement | Priority | Acceptance criteria to agree | Dependency |
|---|---|---|---|---|
| NFR-SEC-001 | Protect account credentials, sessions, and data in transit/at rest | Must | Security design reviewed; transport encryption and platform/backend storage controls verified | Security architecture |
| NFR-SEC-002 | Enforce user data isolation on every operation | Must | Automated negative tests prove cross-account access is denied | Authorization model |
| NFR-PRIV-001 | Minimize and explain collection and retention of personal data | Must | Data inventory, purpose, retention, and deletion policy approved before launch | Privacy review |
| NFR-REL-001 | Preserve user-entered records across ordinary app restarts and recoverable network failures | Must | Persistence and retry behavior pass tests without duplicate writes | Storage/sync design |
| NFR-ACC-001 | Provide accessible labels, contrast, scalable text, and non-color status cues | Should | Manual and automated accessibility checks on core flows | UI system |
| NFR-LOC-001 | Correct Arabic RTL and English LTR behavior | Must | Core journeys pass language/direction checks on supported screen sizes | FR-LOCALE-001 |
| NFR-PERF-001 | Keep core screens and actions responsive under agreed test conditions | Should | Approve device/network profiles and measurable latency budgets; test and report percentiles | Test plan |
| NFR-OBS-001 | Diagnose service failures without logging secrets or unnecessary personal data | Must | Logs are structured, access controlled, redacted, and alertable | Operations/security |
| NFR-SCALE-001 | Scale services and storage to an evidence-based launch load | Should | Capacity assumptions and load-test thresholds approved before beta | Usage estimate |

Quantitative availability, latency, recovery, and retention objectives are **Open Questions**, not invented here. See [security overview](../09-security/security-overview.md) and [testing strategy](../10-testing/testing-strategy.md).

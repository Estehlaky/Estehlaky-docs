# MVP Requirements

## Purpose
Consolidate the initial release boundary and its approval gates.

## Capability baseline
Must plan for account management, one or more property records, electricity meters, manual readings, recharge history, basic consumption analytics and a basic balance-exhaustion estimate. Low-balance, expected-exhaustion, and unusual-consumption notifications are in the stated MVP scope; whether each is launch-blocking remains an **Open Question** requiring prioritization.

## Proposed MoSCoW baseline
- **Must:** secure account access; owned property/meter setup; record and inspect readings/recharges; Arabic RTL and English LTR; show data quality and calculation basis.
- **Should:** useful consumption summaries; explainable prediction; opt-in low-balance and expected-exhaustion alerts.
- **Could:** unusual-consumption alert if a defensible rule and enough data are available.
- **Won't (initial release):** water/gas, OCR, smart meter integration, AI assistant, B2B, family sharing, automatic payment/recharge.

This prioritization is **Proposed**, not a replacement for the capability scope in [product scope](../01-product-overview/product-scope.md).

## Release acceptance gates
Approve requirements and user journeys; verify ownership isolation; validate data entry and correction; test Arabic/English UI; demonstrate prediction limitations; review privacy/security and support procedures; run beta acceptance against agreed criteria. Do not release a prediction or alert that cannot be explained and safely disabled.

## Traceability
Requirement IDs and criteria are in [functional requirements](functional-requirements.md) and [non-functional requirements](non-functional-requirements.md). Milestone dependencies are in [MVP milestones](../11-roadmap/mvp-milestones.md).

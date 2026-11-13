# Development Phases

## Purpose
Explain dependency-led sequencing for the roadmap without speculative dates.

1. **Product definition and validation:** investigate user problem, workflows, market evidence, assumptions, and product decision owners.
2. **MVP design and architecture:** approve requirements, Arabic/English prototypes, data ownership, API contracts, security baseline, and prediction limitations.
3. **Authentication and onboarding:** implement the agreed identity path and minimum property/meter setup.
4. **Properties and electricity meters:** complete account-scoped create/read/update/remove flows and authorization tests.
5. **Readings and recharge history:** implement manual records, chronology, correction, idempotency, and history.
6. **Analytics and prediction:** only after data semantics and sufficiency rules are approved; evaluate against observations.
7. **Notifications and testing:** add opt-in alerts after calculation and permission behavior are stable; exercise failure paths.
8. **Beta launch and feedback:** define cohort, support, consent, incident response, monitoring, and exit criteria.

No phase has a committed deadline. Gate each dependent phase on reviewed evidence, not merely code completion. See [roadmap](product-roadmap.md).

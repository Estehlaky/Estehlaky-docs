# Estehlaky | استهلاكي

> Understand your consumption. Predict what's next. Plan smarter.

This repository is the documentation source of truth for Estehlaky, a proposed household utility consumption management product initially focused on prepaid electricity meters in Egypt. It contains no application source code.

## Status and terminology

- **Confirmed** — Explicitly established in the project brief.
- **Proposed** — Recommended direction that still needs approval.
- **Assumption** — Temporary belief requiring validation.
- **Open Question** — Unresolved decision.
- **Out of Scope** — Not part of the current MVP.

The product concept and Egypt/prepaid-electricity focus are confirmed by the brief. The technical stack described below is proposed; business, market, regulatory, and user-research claims are not treated as verified facts.

## Documentation index

| Area | Documents |
|---|---|
| [01 Product overview](docs/01-product-overview/) | [Vision](docs/01-product-overview/product-vision.md), [problem](docs/01-product-overview/problem-statement.md), [users](docs/01-product-overview/target-users.md), [value](docs/01-product-overview/value-proposition.md), [scope](docs/01-product-overview/product-scope.md) |
| [02 Business](docs/02-business/) | [Model](docs/02-business/business-model.md), [market](docs/02-business/market-analysis.md), [competitors](docs/02-business/competitor-analysis.md), [revenue](docs/02-business/revenue-strategy.md), [assumptions](docs/02-business/business-assumptions.md) |
| [03 Requirements](docs/03-requirements/) | [Functional](docs/03-requirements/functional-requirements.md), [non-functional](docs/03-requirements/non-functional-requirements.md), [business rules](docs/03-requirements/business-rules.md), [MVP](docs/03-requirements/mvp-requirements.md) |
| [04 User flows](docs/04-user-flows/) | [Authentication](docs/04-user-flows/authentication-flow.md), [onboarding](docs/04-user-flows/onboarding-flow.md), [properties](docs/04-user-flows/property-management-flow.md), [meters](docs/04-user-flows/meter-management-flow.md), [readings](docs/04-user-flows/meter-reading-flow.md), [recharge](docs/04-user-flows/recharge-flow.md), [dashboard](docs/04-user-flows/dashboard-flow.md), [prediction](docs/04-user-flows/prediction-flow.md), [notifications](docs/04-user-flows/notification-flow.md) |
| [05 UI/UX](docs/05-ui-ux/) | [Design system](docs/05-ui-ux/design-system.md), [palette](docs/05-ui-ux/color-palette.md), [typography](docs/05-ui-ux/typography.md), [RTL](docs/05-ui-ux/rtl-guidelines.md), [components](docs/05-ui-ux/ui-components.md), [screens](docs/05-ui-ux/screen-specifications.md) |
| [06 Architecture](docs/06-system-architecture/) | [System overview](docs/06-system-architecture/system-overview.md), [Flutter](docs/06-system-architecture/flutter-architecture.md), [backend](docs/06-system-architecture/backend-architecture.md), [prediction](docs/06-system-architecture/prediction-architecture.md), [notifications](docs/06-system-architecture/notification-architecture.md), [integrations](docs/06-system-architecture/integration-architecture.md) |
| [07 Database](docs/07-database/) | [Design](docs/07-database/database-design.md), [relationships](docs/07-database/entity-relationships.md), [dictionary](docs/07-database/data-dictionary.md), [validation](docs/07-database/data-validation.md) |
| [08 API](docs/08-api/) | [Overview](docs/08-api/api-overview.md), [authentication](docs/08-api/authentication-api.md), [properties](docs/08-api/property-api.md), [meters](docs/08-api/meter-api.md), [readings](docs/08-api/reading-api.md), [recharges](docs/08-api/recharge-api.md), [analytics](docs/08-api/analytics-api.md), [predictions](docs/08-api/prediction-api.md), [notifications](docs/08-api/notification-api.md), [conventions](docs/08-api/api-conventions.md) |
| [09 Security](docs/09-security/) | [Overview](docs/09-security/security-overview.md), [authentication](docs/09-security/authentication-security.md), [authorization](docs/09-security/authorization.md), [privacy](docs/09-security/data-privacy.md), [API security](docs/09-security/api-security.md), [threat model](docs/09-security/threat-model.md) |
| [10 Testing](docs/10-testing/) | [Strategy](docs/10-testing/testing-strategy.md), [mobile](docs/10-testing/mobile-testing.md), [backend](docs/10-testing/backend-testing.md), [integration](docs/10-testing/integration-testing.md), [acceptance](docs/10-testing/acceptance-testing.md) |
| [11 Roadmap](docs/11-roadmap/) | [Product roadmap](docs/11-roadmap/product-roadmap.md), [phases](docs/11-roadmap/development-phases.md), [MVP milestones](docs/11-roadmap/mvp-milestones.md), [future](docs/11-roadmap/future-enhancements.md) |

## Product and collaboration

MVP boundaries and success measures are documented in [product scope](docs/01-product-overview/product-scope.md) and [MVP requirements](docs/03-requirements/mvp-requirements.md). Proposed mobile/backend ownership and shared decisions are described in [system overview](docs/06-system-architecture/system-overview.md).

## Contribution principles

Keep documents practical, internally consistent, and linked to related decisions. Mark uncertainty explicitly; do not invent customer research, market statistics, competitor features, financial projections, technical approvals, or regulatory compliance. Update the [changelog](CHANGELOG.md) for significant documentation changes.

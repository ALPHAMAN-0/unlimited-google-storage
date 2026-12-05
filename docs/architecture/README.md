# Architecture (arc42)

This folder follows the arc42 template (https://arc42.org), one file per section.
The docs describe the Unlimited Google Storage web app in this repository. The app lets one
signed-in user link several Google accounts and spread uploads across them. Each upload goes
to the linked account with the most free space. Files are stored in Google Drive. The app keeps
an index of them in PostgreSQL.

Last reconstructed from the code: 2026-12-05.

## Sections

| No. | File | Content |
|-----|------|---------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Purpose, features, quality goals, stakeholders |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Technical, organisational and convention constraints |
| 3 | [Context and scope](03-context-and-scope.md) | Business and technical context, context diagram |
| 4 | [Solution strategy](04-solution-strategy.md) | Key technology and structure choices, linked to ADRs |
| 5 | [Building block view](05-building-block-view.md) | Level 1 and level 2 decomposition |
| 6 | [Runtime view](06-runtime-view.md) | Sign-in, account linking and upload scenarios |
| 7 | [Deployment view](07-deployment-view.md) | Docker, Vercel, environment variables, CI pipeline |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Auth, CSRF, CSP, validation, errors, persistence |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Table of all ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and quality scenarios |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Risks seen in the code, with mitigations |
| 12 | [Glossary](12-glossary.md) | Domain and technical terms |

Related: [decision records](../adr/README.md) and the
[requirements traceability matrix](../requirements/traceability-matrix.md).

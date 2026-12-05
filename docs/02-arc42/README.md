# 2. arc42: the architecture in 12 sections

This folder follows the arc42 template (https://arc42.org), one file per section. It describes the
Unlimited Google Storage web app in this repository. The app lets one signed-in user link several
Google accounts and spread uploads across them. Each upload goes to the linked account with the most
free space. The files are stored in Google Drive, and the app keeps an index of them in PostgreSQL.

The diagrams are on the [C4 model pages](../03-c4-model/README.md). The decisions are in the
[ADR index](../04-adr/README.md). The requirements are in the [RTM](../05-rtm/README.md).

Last checked against the code: 2026-12-06 (commit `0c3bc26`).

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | What the app does, its key features, its quality goals and its stakeholders. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Next.js 15.5, Node.js 22, PostgreSQL only, the `drive.file` scope, and the code conventions. |
| 3 | [Context and scope](03-context-and-scope.md) | The partners (end user, Google, scheduler, monitor, operator) and their interfaces. |
| 4 | [Solution strategy](04-solution-strategy.md) | The main choices (one Next.js project, PostgreSQL, two OAuth flows, encryption, the picker, Drive storage), each linked to its ADR. |
| 5 | [Building block view](05-building-block-view.md) | The blocks of the web app: middleware, pages, route handlers, auth, the storage engine and the helpers. |
| 6 | [Runtime view](06-runtime-view.md) | Sequences for sign-in, linking a Google account and uploading a file. |
| 7 | [Deployment view](07-deployment-view.md) | Docker Compose and Vercel, the environment variables and the CI pipeline. |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Sessions, CSRF, CSP, validation, errors, persistence, encryption and rate limits. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The table of all ADRs. |
| 10 | [Quality requirements](10-quality-requirements.md) | The quality tree and the quality scenarios, each with its test or its gap. |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | The risks found by reading the code, with suggested mitigations. |
| 12 | [Glossary](12-glossary.md) | Domain and technical terms. |

## Quick tour

For a ten-minute overview, read in this order:

1. [§1 Introduction and goals](01-introduction-and-goals.md): what the app does.
2. [§3 Context and scope](03-context-and-scope.md): who talks to it.
3. [§4 Solution strategy](04-solution-strategy.md): the main choices.
4. [§5 Building block view](05-building-block-view.md): the parts of the web app.

**Evidence:** `README.md`, `CHANGELOG.md`, `package.json`, `docs/DEPLOY.md`

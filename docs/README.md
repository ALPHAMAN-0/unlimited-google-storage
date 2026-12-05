# Unlimited Google Storage: documentation

Unlimited Google Storage is a Next.js and PostgreSQL web app. One signed-in user links several Google
accounts and uploads files, which go to the linked account with the most free Google Drive space. The
app keeps an index of the files in PostgreSQL.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code, test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are | Read |
|---------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files were written by the project, not by the documentation process. They are not changed by it.

- [DEPLOY.md](DEPLOY.md): deployment guide for Vercel and Docker (existing file).
- [SECURITY.md](SECURITY.md): security review report dated 2026-10-30, including the supply-chain incident and the residual risks (existing file).
- [releases/v1.0.0/security-hardening.tdd.md](releases/v1.0.0/security-hardening.tdd.md): TDD evidence report for the security hardening work (existing file).

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `0c3bc26` | Whole repository. The earlier 2026-12-05 layout was migrated into the five pillars. |

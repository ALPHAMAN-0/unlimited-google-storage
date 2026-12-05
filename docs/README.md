# Documentation index

This folder holds the project documentation. Docs live in the repository next to the code.

## What is here

| Path | What it holds |
|------|---------------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections). Start at the index. |
| [adr/](adr/README.md) | Architecture decision records (ADRs). Index, template and one file per decision. |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix: each requirement linked to its design, code, tests and status. |
| [DEPLOY.md](DEPLOY.md) | Deployment guide for Vercel and Docker (existing file). |
| [SECURITY.md](SECURITY.md) | Security review report dated 2026-10-30, including the supply-chain incident and residual risks (existing file). |
| [releases/v1.0.0/security-hardening.tdd.md](releases/v1.0.0/security-hardening.tdd.md) | TDD evidence report for the security hardening work (existing file). |

The arc42 and ADR files were reconstructed from the code on 2026-12-05. Where a
decision or date is not in the repository, the file says so.

## Docs as code

These rules apply to every change in this repository.

- **Location.** Docs live in the repository under `docs/`, next to the code they describe.
- **Format.** Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
- **Same pull request.** A change to the code that changes behaviour, structure, configuration or
  deployment also changes the matching doc in the same pull request.
- **Decisions.** A new architectural decision gets a new ADR in the adr folder. Never rewrite an
  accepted ADR. To change a decision, write a new ADR that supersedes the old one, and mark the
  old one as superseded.
- **Requirements.** Every new requirement gets a row in the traceability matrix, with its status
  and, where it exists, its test.
- **Links.** Use relative links between docs files. Keep backticked paths real: they must exist
  in the repository.
- **Secrets.** Docs name environment variables but never contain their values.

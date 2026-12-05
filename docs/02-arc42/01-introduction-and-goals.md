# 1. Introduction and goals

This section says what the system does, which goals shape it, and who relies on it.

## What the system does

Every Google account comes with 15 GB of free Google Drive storage. The app lets a user sign in
once, link several Google accounts they own, and upload files. Each upload goes to the linked
account with the most free space. The app keeps an index of which file lives in which account, so
the user can list, download and delete all files from one dashboard. (Source: `README.md`.)

## Key features

- Sign in with one Google account. That account creates the user record. (`src/lib/auth.ts`)
- Link more Google accounts, each with the `drive.file` permission. (`src/app/api/auth/link/route.ts`)
- Show each linked account with its used and total storage. (`src/app/api/links/route.ts`)
- Upload files through a drag-and-drop dropzone. The storage picker chooses the account.
  (`src/server/storage/picker.ts`)
- List files newest first with cursor paging, then download or delete them. (`src/app/api/files/route.ts`)
- Refresh storage quota on demand, and on a schedule through a secret-protected endpoint.
  (`src/app/api/links/sync/route.ts`, `src/app/api/cron/sync/route.ts`)
- Unlink an account. Its index rows are removed; its Drive files are not. (`src/app/api/links/[id]/route.ts`)
- Sign out from the dashboard. (`src/app/(app)/dashboard/page.tsx`)
- Health check endpoint for uptime monitors. (`src/app/api/health/route.ts`)

Resumable uploads are described in `README.md`, but the code does not implement them. See
requirement FR-08 and risk R-02 (in [section 11](11-risks-and-technical-debt.md)).

## Requirements overview

The full list of requirements, with IDs, design links, code paths, tests and status, is in the
[requirements traceability matrix](../05-rtm/README.md). It has 18 functional requirements (FR)
and 11 non-functional requirements (NFR).

## Quality goals

The goals and their order are inferred from `README.md`, `docs/SECURITY.md` and the code.

| Priority | Goal | What it means in this repo |
|----------|------|----------------------------|
| 1 | Security | Tokens are encrypted at rest (NFR-01). The app asks only for `openid email profile` at sign-in and `drive.file` when linking (NFR-10). |
| 2 | Security | Every query and route is scoped to the signed-in user. Other users' resources return 404 (FR-17). |
| 3 | Performance efficiency | Each upload goes to the account with the most free bytes that fits the file (FR-06). |
| 4 | Security | CSRF checks (NFR-02), a nonce-based CSP with security headers (NFR-03), an upload size cap (FR-07) and per-user rate limits (FR-15). |
| 5 | Reliability and maintainability | CI runs tests, typecheck, lint, the dependency audit, a database migration check and production E2E tests (NFR-05, NFR-07, NFR-09). |

## Stakeholders

| Role | Concern |
|------|---------|
| End user (a person with several Google accounts) | Upload, find, download and delete files. Trust that tokens are protected. |
| Operator (the person who deploys the app) | Environment variables, database, cron schedule, health checks (inferred from `docs/DEPLOY.md`). |
| Maintainer | Code quality, CI gates and decision records. The ADR template names maintainers as deciders. |
| Google (external platform) | OAuth consent and Drive API use within the `drive.file` scope. |

**Evidence:** `README.md`, `docs/SECURITY.md`, `src/lib/auth.ts`, `src/server/auth/link-flow.ts`,
`src/app/api/`, `.github/workflows/ci.yml`, `docs/DEPLOY.md`

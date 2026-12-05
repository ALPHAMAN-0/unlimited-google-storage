# 1. Introduction and goals

## Purpose

Every Google account comes with 15 GB of free Google Drive storage. The app lets a user sign in
once, link several Google accounts they own, and upload files. Each upload goes to the linked
account with the most free space. The app keeps an index of which file lives in which account, so
the user can list, download and delete all files from one dashboard. (Source: `README.md`.)

## Key features

- Sign in with one Google account. That account creates the user record. (`README.md`, `src/lib/auth.ts`)
- Link more Google accounts, each with the Drive file-scope permission. (`src/app/api/auth/link/route.ts`)
- Show each linked account with its used and total storage. (`src/app/api/links/route.ts`)
- Upload files through a drag-and-drop dropzone. Uploads are routed by the storage picker. (`src/server/storage/picker.ts`)
- List, download and delete files that the user owns. (`src/app/api/files/route.ts`)
- Refresh storage quota on demand, and on a schedule through a cron endpoint. (`src/app/api/links/sync/route.ts`, `src/app/api/cron/sync/route.ts`)
- Health check endpoint for uptime monitors. (`src/app/api/health/route.ts`)

Resumable uploads are described in `README.md`, but the code does not implement them. See
[risk R-02](11-risks-and-technical-debt.md) and requirement FR-08 in the
[traceability matrix](../requirements/traceability-matrix.md).

## Quality goals

The goals below are inferred from `README.md`, `docs/SECURITY.md` and the code. The order is
inferred too.

| Priority | Goal | What it means in this repo |
|----------|------|----------------------------|
| 1 | Protect Google credentials | Tokens are encrypted at rest. The app asks only for the `drive.file` scope. |
| 2 | Isolate users | Every query and route is scoped to the signed-in user. Other users' resources return 404. |
| 3 | Use the free space well | Each upload goes to the account with the most free bytes that fits the file. |
| 4 | Resist abuse | CSRF checks, a strict nonce-based CSP, upload size cap and per-user rate limits. |
| 5 | Keep delivery checked | CI runs tests, typecheck, lint, audit, a database migration check and production E2E tests. |

## Stakeholders

| Role | Concern |
|------|---------|
| End user (person with several Google accounts) | Upload, find, download and delete files. Trust that tokens are protected. |
| Operator (person who deploys the app) | Environment variables, database, cron schedule, health checks. (inferred from `docs/DEPLOY.md`) |
| Repository maintainers | Code quality, CI gates, decision records. The ADR template names them as deciders. |
| Google (external platform) | OAuth consent and Drive API use within the `drive.file` scope. |

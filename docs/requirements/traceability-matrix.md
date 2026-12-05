# Requirements traceability matrix

Last reconstructed from the code: 2026-12-05.

## Sources and legend

**Where the requirements came from.** The `README.md` feature list, the `CHANGELOG.md` 1.0.0
entry, the security claims in `docs/SECURITY.md`, the `.env.example` comments and the `docs/DEPLOY.md`
guide. Where a requirement is only visible in the code, the Source column says `Inferred from code`.
No issue tracker or requirements file exists in the repository.

**Status legend.**

| Status | Meaning |
|--------|---------|
| Implemented | The code does what the requirement says. Static reading. |
| Partial | Some of the requirement is in the code. Part is missing or known to be wrong. |
| Not implemented | Described in the docs but missing in the code. |
| Unverified | Cannot be decided from static reading. |

**Verification column.** A path under `tests/` is an automated test. A CI job named in this column
is an automated check but not a test file, so it does not count in the coverage summary.

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Sign in with a Google account. The first sign-in creates the user. | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-split-sign-in-and-drive-link-flows.md) | `src/lib/auth.ts`, `src/app/api/auth/[...nextauth]/route.ts`, `src/app/(auth)/login/page.tsx` | `tests/e2e/landing.spec.ts` (checks the sign-in button only; the OAuth round trip is not tested) | Implemented |
| FR-02 | Link more Google accounts, each with the Drive file scope. | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-split-sign-in-and-drive-link-flows.md) | `src/app/api/auth/link/route.ts`, `src/app/api/auth/callback/link/route.ts`, `src/server/auth/link-flow.ts` | `tests/unit/link-state.test.ts` (state cookie only; the callback is not tested) | Implemented |
| FR-03 | Show each linked account with its used and total storage. | `README.md` | [§5](../architecture/05-building-block-view.md) | `src/app/api/links/route.ts`, `src/app/(app)/dashboard/page.tsx`, `src/components/account-card.tsx` | None (no automated test) | Implemented |
| FR-04 | Refresh the storage quota of linked accounts on demand. | `CHANGELOG.md` | [§5](../architecture/05-building-block-view.md) | `src/app/api/links/sync/route.ts`, `src/server/storage/sync.ts`, `src/server/storage/drive-client.ts`, `src/components/sync-button.tsx` | `tests/integration/api-guards.test.ts` (sign-in, CSRF and the success status) | Implemented |
| FR-05 | Refresh the quota of all active links on a schedule, through a secret-protected endpoint. | `README.md` | [§7](../architecture/07-deployment-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `src/app/api/cron/sync/route.ts`, `src/server/storage/sync.ts` | `tests/integration/cron-security.test.ts` | Implemented |
| FR-06 | Upload a file to the linked account with the most free space. | `README.md` | [§6](../architecture/06-runtime-view.md), [ADR-0006](../adr/0006-storage-picker-most-free-space.md) | `src/app/api/uploads/route.ts`, `src/server/storage/uploader.ts`, `src/server/storage/picker.ts`, `src/components/upload-dropzone.tsx` | `tests/unit/storage-picker.test.ts`, `tests/integration/uploads.test.ts` (the uploader is mocked in the route test) | Implemented |
| FR-07 | Reject empty files, files over MAX_UPLOAD_BYTES, and invalid file names or MIME types. | `.env.example` | [§8](../architecture/08-crosscutting-concepts.md) | `src/app/api/uploads/route.ts`, `src/lib/validate.ts`, `src/server/storage/uploader.ts` | `tests/unit/validate.test.ts`, `tests/unit/sanitize.test.ts`, `tests/integration/uploads.test.ts` | Implemented |
| FR-08 | Resumable uploads that continue after a network drop. | `README.md` | [§11](../architecture/11-risks-and-technical-debt.md) (R-02). No ADR. | `prisma/schema.prisma` (the `UploadJob` model only; no code path found that writes it) | None (no automated test) | Not implemented |
| FR-09 | List my files, newest first, with cursor paging (25 by default, 50 at most). | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `src/app/api/files/route.ts` | `tests/integration/api-guards.test.ts` (user scope, limit clamp, cursor errors) | Implemented |
| FR-10 | Download a file I uploaded, as an attachment. | `README.md` | [§5](../architecture/05-building-block-view.md), [§11](../architecture/11-risks-and-technical-debt.md) (R-01) | `src/app/api/files/[id]/download/route.ts`, `src/server/storage/downloader.ts` | `tests/integration/api-guards.test.ts` (404 cases only; the success path is not tested) | Partial |
| FR-11 | Delete a file: hide it at once in the index, then delete it in Drive. | `README.md` | [§5](../architecture/05-building-block-view.md), [§11](../architecture/11-risks-and-technical-debt.md) (R-07) | `src/app/api/files/[id]/route.ts`, `src/server/storage/drive-client.ts` | `tests/integration/api-guards.test.ts` (CSRF and 404 cases) | Implemented |
| FR-12 | Delete several files at once from the list. | Inferred from code | [§11](../architecture/11-risks-and-technical-debt.md) (R-07) | `src/app/api/files/route.ts` | `tests/integration/api-guards.test.ts` (user scope and input checks) | Partial |
| FR-13 | Unlink a Google account and remove its files from the index. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `src/app/api/links/[id]/route.ts` | `tests/integration/api-guards.test.ts` (CSRF and 404 cases) | Implemented |
| FR-14 | Keep each account's tokens refreshed. Mark an account ERROR when Google rejects its credentials. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `src/server/storage/drive-client.ts`, `src/server/storage/picker.ts` | None (no automated test) | Implemented |
| FR-15 | Per-user rate limits: uploads 60 per 10 minutes, link starts 5 per 10 minutes, quota syncs 6 per minute. | `CHANGELOG.md` | [§8](../architecture/08-crosscutting-concepts.md) (R-03) | `src/lib/rate-limit.ts`, `src/app/api/uploads/route.ts`, `src/app/api/auth/link/route.ts`, `src/app/api/links/sync/route.ts` | `tests/unit/rate-limit.test.ts` (the limiter only; the per-route limits are not tested) | Partial |
| FR-16 | Health endpoint that reports whether the database answers. | `CHANGELOG.md` | [§7](../architecture/07-deployment-view.md) | `src/app/api/health/route.ts`, `Dockerfile` (health check) | None (no automated test) | Implemented |
| FR-17 | Every route scopes data to the signed-in user. Another user's item returns 404. | `docs/SECURITY.md` | [§8](../architecture/08-crosscutting-concepts.md) | `src/app/api/files/route.ts`, `src/app/api/files/[id]/route.ts`, `src/app/api/files/[id]/download/route.ts`, `src/app/api/links/[id]/route.ts` | `tests/integration/api-guards.test.ts` | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | OAuth tokens are encrypted at rest with AES-256-GCM. | `README.md` | [ADR-0005](../adr/0005-aes-gcm-token-encryption.md), [§8](../architecture/08-crosscutting-concepts.md) | `src/lib/crypto.ts`, `prisma/schema.prisma` | `tests/unit/crypto.test.ts` | Implemented |
| NFR-02 | State-changing routes check the request origin and a double-submit token. | `docs/SECURITY.md` | [§8](../architecture/08-crosscutting-concepts.md) | `src/lib/csrf.ts`, `src/server/auth/require-user.ts` | `tests/unit/csrf.test.ts`, `tests/integration/csrf-cookie.test.ts`, `tests/integration/api-guards.test.ts` | Implemented |
| NFR-03 | The production CSP is nonce-based, with no unsafe inline or eval scripts. Security headers are set on every response. | `docs/SECURITY.md` | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) | `src/middleware.ts`, `src/app/layout.tsx` | `tests/e2e/csp-production.spec.ts`, `tests/e2e/csp-render.spec.ts`, `tests/e2e/security.spec.ts` | Implemented |
| NFR-04 | Environment variables are validated, with a clear error for a missing or malformed value. | `.env.example` | [§5](../architecture/05-building-block-view.md) | `src/lib/env.ts` | `tests/unit/env.test.ts` (tests the zod behaviour that env.ts relies on, not env.ts itself) | Implemented |
| NFR-05 | Runtime dependencies are audited in CI, and the build fails on a moderate or higher finding. | `docs/SECURITY.md`, `.github/workflows/ci.yml` | [§7](../architecture/07-deployment-view.md) | `package.json`, `.github/workflows/ci.yml` | `.github/workflows/ci.yml` (audit job; not a test file) | Implemented |
| NFR-06 | A change that brings back the known crypto-mining payload fails CI. | `docs/SECURITY.md` | [§11](../architecture/11-risks-and-technical-debt.md) (R-12) | `tests/unit/malware.test.ts`, `.github/workflows/ci.yml` | `tests/unit/malware.test.ts` | Implemented |
| NFR-07 | Database migrations match the Prisma schema, checked in CI. | `.github/workflows/ci.yml` | [§7](../architecture/07-deployment-view.md) | `prisma/schema.prisma`, `prisma/migrations/20261030170801_init/migration.sql` | `.github/workflows/ci.yml` (database job; not a test file) | Implemented |
| NFR-08 | File bodies are streamed, not held in memory. | `docs/SECURITY.md` | [§11](../architecture/11-risks-and-technical-debt.md) (R-10) | `src/server/storage/uploader.ts`, `src/server/storage/downloader.ts` | None (no automated test) | Unverified |
| NFR-09 | Typecheck, lint, unit and integration tests run in CI on each push and pull request to main. | `.github/workflows/ci.yml` | [§7](../architecture/07-deployment-view.md) | `.github/workflows/ci.yml`, `vitest.config.ts` | `.github/workflows/ci.yml` (test job; not a test file) | Implemented |
| NFR-10 | Ask Google only for the narrowest scopes: openid email profile at sign-in, and drive.file when linking. | `README.md`, `docs/SECURITY.md` | [ADR-0004](../adr/0004-split-sign-in-and-drive-link-flows.md) | `src/lib/auth.ts`, `src/server/auth/link-flow.ts` | None (no automated test) | Implemented |

## Coverage summary

- Requirements: 27 in total. 17 functional (FR) and 10 non-functional (NFR).
- With automated tests (a path under `tests/` in Verification): 18. That is 13 FR and 5 NFR.
- Without an automated test under `tests/`: 9. That is 4 FR (FR-03, FR-08, FR-14, FR-16) and 5 NFR (NFR-05, NFR-07, NFR-08, NFR-09, NFR-10). Three of these NFRs have a CI job as their check.
- Status: 22 implemented, 3 partial (FR-10, FR-12, FR-15), 1 not implemented (FR-08), 1 unverified (NFR-08).
- Partial or missing: 4 FR (FR-08, FR-10, FR-12, FR-15). Plus NFR-08, which is unverified.
- Several tests cover a requirement only in part. The table says where. The coverage numbers above count a path as a test, not the depth of the test.

## Gaps

**Requirements without a test under `tests/`**
- FR-03 (account list), FR-08 (resumable uploads), FR-14 (token refresh and ERROR marking), FR-16 (health).
- NFR-08 (streaming), NFR-10 (scope minimisation). NFR-05, NFR-07 and NFR-09 have CI checks only.

**Requirements tested only in part**
- FR-01: the sign-in button is tested, not the OAuth round trip.
- FR-02: the state cookie is tested, not the callback.
- FR-06: the uploader is mocked in the route test, and the uploader itself has no test.
- FR-10: only the 404 cases are tested. The download success path is not.
- FR-15: the limiter is tested, not the three per-route limits.

**Documented features missing in the code**
- FR-08 resumable uploads, described in `README.md`. The `UploadJob` table exists, but no code path writes it (see [R-02](../architecture/11-risks-and-technical-debt.md)).

**Documented feature that probably fails**
- FR-10 download. The success path looks broken on static reading (see [R-01](../architecture/11-risks-and-technical-debt.md)).

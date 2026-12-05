# Requirements traceability matrix

The requirements below come from the README, the CHANGELOG, the security report in `docs/SECURITY.md`,
the `.env.example` comments, the deployment guide and the code itself. They were traced against commit
`0c3bc26` on 2026-12-06. The IDs are never renumbered or reused. The 2026-12-05 matrix had IDs FR-01 to
FR-17 and NFR-01 to NFR-10, and they keep their meaning. FR-18 and NFR-11 are new. No issue tracker or
requirements file exists in the repository.

**Status legend:** `Implemented` (the code exists and does what the requirement says) ·
`Partial` (some of it exists, or part of it is wrong) · `Not implemented` (stated but missing in the
code) · `Unverified` (reading the code cannot decide whether it works) · `Removed` (dropped, kept for
history).

**Verification column:** a path under `tests/` is an automated test. A CI job named in this column is
an automated check, but not a test file, so it does not count in the coverage summary. The tests are
not run in this matrix. The status describes the code, not the tests.

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Sign in with a Google account. The first sign-in creates the user. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-split-sign-in-and-drive-link-flows.md) | `src/lib/auth.ts`, `src/app/api/auth/[...nextauth]/route.ts`, `src/app/(auth)/login/page.tsx` | `tests/e2e/landing.spec.ts` (checks the sign-in button only; the OAuth round trip is not tested) | Implemented |
| FR-02 | Link more Google accounts, each with the Drive file scope. | `README.md` | [§6 Scenario 2](../02-arc42/06-runtime-view.md#scenario-2-link-an-additional-google-account), [ADR-0004](../04-adr/0004-split-sign-in-and-drive-link-flows.md) | `src/app/api/auth/link/route.ts`, `src/app/api/auth/callback/link/route.ts`, `src/server/auth/link-flow.ts` | `tests/unit/link-state.test.ts` (state cookie only; the callback is not tested) | Implemented |
| FR-03 | Show each linked account with its used and total storage. | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `src/app/api/links/route.ts`, `src/app/(app)/dashboard/page.tsx`, `src/components/account-card.tsx` | None (no automated test) | Implemented |
| FR-04 | Refresh the storage quota of the linked accounts on demand. | `CHANGELOG.md` | [§5](../02-arc42/05-building-block-view.md), [§8 Rate limiting](../02-arc42/08-crosscutting-concepts.md#rate-limiting) | `src/app/api/links/sync/route.ts`, `src/server/storage/sync.ts`, `src/server/storage/drive-client.ts`, `src/components/sync-button.tsx` | `tests/integration/api-guards.test.ts` (sign-in, CSRF and the success status) | Implemented |
| FR-05 | Refresh the quota of all active links on a schedule, through a secret-protected endpoint. | `README.md` | [§7](../02-arc42/07-deployment-view.md#continuous-integration), [§8 Secrets and encryption](../02-arc42/08-crosscutting-concepts.md#secrets-and-encryption) | `src/app/api/cron/sync/route.ts`, `src/server/storage/sync.ts` | `tests/integration/cron-security.test.ts` | Implemented |
| FR-06 | Upload a file to the linked account with the most free space. | `README.md` | [§6 Scenario 3](../02-arc42/06-runtime-view.md#scenario-3-upload-a-file), [ADR-0006](../04-adr/0006-storage-picker-most-free-space.md), [ADR-0007](../04-adr/0007-store-uploads-as-drive-files-in-linked-accounts.md) | `src/app/api/uploads/route.ts`, `src/server/storage/uploader.ts`, `src/server/storage/picker.ts`, `src/components/upload-dropzone.tsx` | `tests/unit/storage-picker.test.ts`, `tests/integration/uploads.test.ts` (the uploader is mocked in the route test, and the uploader has no test) | Implemented |
| FR-07 | Reject empty files, files over `MAX_UPLOAD_BYTES`, and invalid file names or MIME types. | `.env.example` | [§8 Input validation](../02-arc42/08-crosscutting-concepts.md#input-validation) | `src/app/api/uploads/route.ts`, `src/lib/validate.ts`, `src/server/storage/uploader.ts` | `tests/unit/validate.test.ts`, `tests/unit/sanitize.test.ts`, `tests/integration/uploads.test.ts` | Partial |
| FR-08 | Resumable uploads that continue after a network drop. | `README.md` | [§11](../02-arc42/11-risks-and-technical-debt.md) (R-02). No ADR. | `prisma/schema.prisma` (the `UploadJob` model only; no code path writes it) | None (no automated test) | Not implemented |
| FR-09 | List my files, newest first, with cursor paging (25 by default, 50 at most). | Inferred from code | [§8 Input validation](../02-arc42/08-crosscutting-concepts.md#input-validation) | `src/app/api/files/route.ts` | `tests/integration/api-guards.test.ts` (user scope, limit clamp, cursor errors) | Implemented |
| FR-10 | Download a file I uploaded, as an attachment. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) (R-01) | `src/app/api/files/[id]/download/route.ts`, `src/server/storage/downloader.ts` | `tests/integration/api-guards.test.ts` (404 cases only; the success path is not tested) | Partial |
| FR-11 | Delete a file: hide it in the index at once, then delete it in Drive. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) (R-07) | `src/app/api/files/[id]/route.ts`, `src/server/storage/drive-client.ts` | `tests/integration/api-guards.test.ts` (CSRF and 404 cases) | Implemented |
| FR-12 | Delete several files at once from the list. | Inferred from code | [§11](../02-arc42/11-risks-and-technical-debt.md) (R-07) | `src/app/api/files/route.ts` | `tests/integration/api-guards.test.ts` (user scope and input checks) | Partial |
| FR-13 | Unlink a Google account and remove its files from the index. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§8 Persistence](../02-arc42/08-crosscutting-concepts.md#persistence) | `src/app/api/links/[id]/route.ts` | `tests/integration/api-guards.test.ts` (CSRF and 404 cases) | Implemented |
| FR-14 | Keep each account's tokens refreshed. Mark an account ERROR when Google rejects its credentials. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§8 Error handling and logging](../02-arc42/08-crosscutting-concepts.md#error-handling-and-logging) | `src/server/storage/drive-client.ts`, `src/server/storage/picker.ts` | None (no automated test) | Partial |
| FR-15 | Per-user rate limits: uploads 60 per 10 minutes, link starts 5 per 10 minutes, quota syncs 6 per minute. | `CHANGELOG.md` | [§8 Rate limiting](../02-arc42/08-crosscutting-concepts.md#rate-limiting) (R-03) | `src/lib/rate-limit.ts`, `src/app/api/uploads/route.ts`, `src/app/api/auth/link/route.ts`, `src/app/api/links/sync/route.ts` | `tests/unit/rate-limit.test.ts` (the limiter only; the per-route limits are not tested) | Partial |
| FR-16 | Health endpoint that reports whether the database answers. | `CHANGELOG.md` | [§7](../02-arc42/07-deployment-view.md) | `src/app/api/health/route.ts`, `Dockerfile` (health check) | None (no automated test) | Implemented |
| FR-17 | Every route scopes data to the signed-in user. Another user's item returns 404. | `docs/SECURITY.md` | [§8 Authorisation and ownership](../02-arc42/08-crosscutting-concepts.md#authorisation-and-ownership) | `src/app/api/files/route.ts`, `src/app/api/files/[id]/route.ts`, `src/app/api/files/[id]/download/route.ts`, `src/app/api/links/[id]/route.ts` | `tests/integration/api-guards.test.ts` | Implemented |
| FR-18 | Sign out from the dashboard. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§8 Authentication and sessions](../02-arc42/08-crosscutting-concepts.md#authentication-and-sessions) | `src/app/(app)/dashboard/page.tsx`, `src/lib/auth.ts` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | OAuth tokens are encrypted at rest with AES-256-GCM. | `README.md` | [ADR-0005](../04-adr/0005-aes-gcm-token-encryption.md), [§8 Secrets and encryption](../02-arc42/08-crosscutting-concepts.md#secrets-and-encryption) | `src/lib/crypto.ts`, `prisma/schema.prisma` | `tests/unit/crypto.test.ts` | Implemented |
| NFR-02 | State-changing routes check the request origin and a double-submit token. | `docs/SECURITY.md` | [§8 CSRF protection](../02-arc42/08-crosscutting-concepts.md#csrf-protection) | `src/lib/csrf.ts`, `src/server/auth/require-user.ts` | `tests/unit/csrf.test.ts`, `tests/integration/csrf-cookie.test.ts`, `tests/integration/api-guards.test.ts` | Implemented |
| NFR-03 | The production CSP is nonce-based, with no unsafe inline or eval scripts. Security headers are set on every response. | `docs/SECURITY.md` | [§8 Security headers and CSP](../02-arc42/08-crosscutting-concepts.md#security-headers-and-csp), [§10](../02-arc42/10-quality-requirements.md) | `src/middleware.ts`, `src/app/layout.tsx` | `tests/e2e/csp-production.spec.ts`, `tests/e2e/csp-render.spec.ts`, `tests/e2e/security.spec.ts` | Implemented |
| NFR-04 | Environment variables are validated, with a clear error for a missing or malformed value. | `.env.example` | [§5 Env Config](../02-arc42/05-building-block-view.md#auth-and-security-helpers) | `src/lib/env.ts` | `tests/unit/env.test.ts` (tests the Zod behaviour that `src/lib/env.ts` relies on, not `src/lib/env.ts` itself) | Partial |
| NFR-05 | Runtime dependencies are audited in CI, and the build fails on a moderate or higher finding. | `docs/SECURITY.md`, `.github/workflows/ci.yml` | [§7](../02-arc42/07-deployment-view.md#continuous-integration) | `package.json`, `.github/workflows/ci.yml` | `.github/workflows/ci.yml` (audit job; not a test file) | Implemented |
| NFR-06 | A change that brings back the known crypto-mining payload fails CI. | `docs/SECURITY.md` | [§11](../02-arc42/11-risks-and-technical-debt.md) (R-12) | `tests/unit/malware.test.ts`, `.github/workflows/ci.yml` | `tests/unit/malware.test.ts` | Implemented |
| NFR-07 | Database migrations match the Prisma schema, checked in CI. | `.github/workflows/ci.yml` | [§7](../02-arc42/07-deployment-view.md#continuous-integration) | `prisma/schema.prisma`, `prisma/migrations/20261030170801_init/migration.sql` | `.github/workflows/ci.yml` (database job; not a test file) | Implemented |
| NFR-08 | File bodies are streamed, not held in memory. | `docs/SECURITY.md` | [§11](../02-arc42/11-risks-and-technical-debt.md) (R-01, R-10) | `src/server/storage/uploader.ts`, `src/server/storage/downloader.ts` | None (no automated test) | Partial |
| NFR-09 | Typecheck, lint, unit and integration tests run in CI on each push and pull request to main. | `.github/workflows/ci.yml` | [§7](../02-arc42/07-deployment-view.md#continuous-integration) | `.github/workflows/ci.yml`, `vitest.config.ts` | `.github/workflows/ci.yml` (test job; not a test file) | Implemented |
| NFR-10 | Ask Google only for the narrowest scopes: `openid email profile` at sign-in, and `drive.file` when linking. | `README.md`, `docs/SECURITY.md` | [ADR-0004](../04-adr/0004-split-sign-in-and-drive-link-flows.md) | `src/lib/auth.ts`, `src/server/auth/link-flow.ts` | None (no automated test) | Implemented |
| NFR-11 | The Docker image runs as a non-root user and has a health check. | `Dockerfile` | [§7 Option A](../02-arc42/07-deployment-view.md#option-a-docker-compose-local-or-self-host), [C4 deployment](../03-c4-model/05-deployment.md) | `Dockerfile` | None (no automated test; CI does not build the image) | Partial |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 29 (18 FR, 11 NFR) |
| With an automated test under `tests/` | 18 (13 FR, 5 NFR) |
| Without an automated test under `tests/` | 11 (5 FR, 6 NFR). Three NFRs have a CI job as their only check. |
| Implemented / Partial / Not implemented / Unverified / Removed | 20 / 8 / 1 / 0 / 0 |

Several tests cover a requirement only in part. The table says where. The counts above count a path
under `tests/` as a test, not the depth of the test.

## Gaps

**Requirements without a test under `tests/`**
- FR-03 (account list), FR-08 (resumable uploads), FR-14 (token refresh and ERROR marking), FR-16 (health), FR-18 (sign out).
- NFR-08 (streaming), NFR-10 (scope minimisation), NFR-11 (Docker image).
- NFR-05, NFR-07 and NFR-09 have CI checks only.

**Requirements tested only in part**
- FR-01: the sign-in button is tested, not the OAuth round trip.
- FR-02: the state cookie is tested, not the callback.
- FR-06: the uploader is mocked in the route test, and the uploader itself has no test.
- FR-07: the test named "returns 400 for a malformed MIME type" asserts a 200 and the type `application/octet-stream`. A malformed MIME type is replaced, not rejected, so the requirement is only partly met.
- FR-10: only the 404 cases are tested. The download success path is not.
- FR-15: the limiter is tested, not the three per-route limits.

**Partly implemented**
- FR-07: invalid MIME types are replaced with `application/octet-stream`. They are not rejected.
- FR-12: bulk delete only hides index rows. The files stay in Drive (R-07).
- FR-14: `ERROR` is set on quota reads and on deletes. An upload that fails with an auth error does not set it.
- NFR-04: `src/lib/env.ts` validates the schema. `src/lib/crypto.ts`, `src/lib/csrf.ts` and `src/server/storage/drive-client.ts` read `process.env` directly.
- NFR-08: the download stream is opened as a stream, but the success path throws (R-01). The upload reads the whole form before it streams (R-10, inferred).
- NFR-11: the image sets a non-root user and a health check. The runtime stage likely fails the build because of the `public` copy (R-04).

**Documented features missing in the code**
- FR-08 resumable uploads, described in `README.md`. The `UploadJob` table exists, but no code path writes it (see [R-02](../02-arc42/11-risks-and-technical-debt.md)).

**Documented feature that probably fails**
- FR-10 download. The success path looks broken on static reading (see [R-01](../02-arc42/11-risks-and-technical-debt.md)).

**Stated but unclear in the code**
- FR-05: the schedule and its header are set outside the repository, so the scheduled call is not verified (see [R-14](../02-arc42/11-risks-and-technical-debt.md)).
- FR-06: a link whose access-token expiry has passed is left out of the pick until a sync refreshes it (see [R-16](../02-arc42/11-risks-and-technical-debt.md)).

**Evidence:** `README.md`, `CHANGELOG.md`, `docs/SECURITY.md`, `docs/DEPLOY.md`, `.env.example`, `src/`, `tests/`, `prisma/`, `Dockerfile`, `.github/workflows/ci.yml`, `vitest.config.ts`

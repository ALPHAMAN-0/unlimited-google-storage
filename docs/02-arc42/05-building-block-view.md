# 5. Building block view

This section decomposes the system into its building blocks. The diagrams are on the
[C4 Level 2 page](../03-c4-model/02-container.md) (the containers) and the
[C4 Level 3 page](../03-c4-model/03-component.md) (the components of the web app). The names below
are the same names as in those diagrams.

## Level 1: whitebox of the whole system

The system has three containers: the Browser UI, the Web App and the Database. The Web App holds all
the server-side blocks listed here. Google's services are outside the system.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Middleware | Sets a per-request CSP nonce and the security headers on every response. | `src/middleware.ts` |
| Pages | Root layout, landing page, sign-in page and dashboard. The dashboard reads links, files and totals on the server. | `src/app/layout.tsx`, `src/app/page.tsx`, `src/app/(auth)/login/page.tsx`, `src/app/(app)/dashboard/page.tsx` |
| Browser UI components | Upload dropzone, file table, account cards, sync button and UI primitives. | `src/components/` |
| Route Handlers | The HTTP API: uploads, files, links, sync, cron, auth and health. | `src/app/api/` |
| Auth Config | NextAuth configuration for Google sign-in and the 30-day JWT session. | `src/lib/auth.ts`, `src/app/api/auth/[...nextauth]/route.ts` |
| Link Flow | The OAuth helpers for linking a Google account: consent URL, signed state cookie, token exchange, userinfo and revoke. | `src/server/auth/link-flow.ts` |
| Session and CSRF Guard | `requireUser` returns 401 when signed out. `requireUserForMutation` adds the origin and token checks (403). | `src/server/auth/require-user.ts`, `src/lib/csrf.ts` |
| Rate Limiter | Per-key sliding window in process memory. | `src/lib/rate-limit.ts` |
| Storage engine | Uploader, Storage Picker, Drive Client, Downloader and Quota Sync. See Level 2 below. | `src/server/storage/` |
| Token Crypto | AES-256-GCM encryption and decryption of stored tokens. | `src/lib/crypto.ts` |
| Env Config | Zod schema for the environment variables, checked on first read. | `src/lib/env.ts` |
| Prisma Client | The cached Prisma client. One per process outside production. | `src/lib/prisma.ts` |
| Data model | Prisma schema and the initial migration. | `prisma/schema.prisma`, `prisma/migrations/` |
| Tests | Unit, integration and end-to-end tests. | `tests/unit/`, `tests/integration/`, `tests/e2e/` |

## Level 2: Web App

The blocks below are the components of the Web App container. See the
[C4 Level 3 page](../03-c4-model/03-component.md#web-app) for the diagram.

### Storage engine

The storage engine is the largest server block. It holds the core product logic (see ADR-0006 and
ADR-0007).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Uploader | Validates name, MIME type and size. Gets the Drive client, creates the Drive file, then writes the `File` row and increments `storageUsed` in one transaction. | `src/server/storage/uploader.ts` |
| Storage Picker | Filters to ACTIVE links with a token expiry in the future and enough free bytes. Sorts by free bytes, then least recently used. | `src/server/storage/picker.ts` |
| Drive Client | Builds an OAuth client from the stored tokens. Persists refreshed tokens encrypted. Reads quota. Marks a link ERROR on auth failure. Deletes Drive files. | `src/server/storage/drive-client.ts` |
| Downloader | Opens a Drive media stream for one file. | `src/server/storage/downloader.ts` |
| Quota Sync | Loops over links and reads quota for each. Tolerates per-link failures. | `src/server/storage/sync.ts` |

### Auth and security helpers

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Auth Config | Google provider with `openid email profile`. JWT session of 30 days. Upserts the user on sign-in. | `src/lib/auth.ts` |
| Link Flow | Builds the Google consent URL with `drive.file`. Signs and verifies the state cookie. Exchanges codes and reads userinfo. Revokes tokens. | `src/server/auth/link-flow.ts` |
| Session and CSRF Guard | Session guard and CSRF checks (origin allow-list and double-submit token). | `src/server/auth/require-user.ts`, `src/lib/csrf.ts` |
| Token Crypto | AES-256-GCM encrypt and decrypt for stored tokens. | `src/lib/crypto.ts` |
| Env Config | Zod schema for all environment variables. Validates on first read. Some modules read `process.env` directly (see NFR-04 in the [RTM](../05-rtm/README.md#non-functional-requirements)). | `src/lib/env.ts` |
| Rate Limiter | Per-key sliding window in process memory. | `src/lib/rate-limit.ts` |

## Important interfaces

- `uploadFile(input)` in `src/server/storage/uploader.ts` is the only write path for file content. The
  route handler passes the user id, the file name, the normalised MIME type, the size and the body.
- `pickTargetLink(input)` in `src/server/storage/picker.ts` takes the link list as input and does no
  I/O. This keeps the choice rule testable.
- `readQuota(link)` and `trashFile(link, driveFileId)` in `src/server/storage/drive-client.ts` are the
  only Drive calls for quota and deletes.

**Evidence:** `src/middleware.ts`, `src/app/layout.tsx`, `src/app/api/`, `src/components/`,
`src/lib/auth.ts`, `src/server/auth/`, `src/server/storage/`, `src/lib/crypto.ts`, `src/lib/env.ts`,
`src/lib/prisma.ts`, `src/lib/rate-limit.ts`, `prisma/schema.prisma`, `tests/`

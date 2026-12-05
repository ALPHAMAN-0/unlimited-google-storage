# 5. Building block view

## Level 1: white box of the whole system

```mermaid
flowchart TB
  mw["Middleware for CSP and headers"]
  subgraph ui["UI layer"]
    pages["Pages and components"]
  end
  subgraph api["API layer"]
    routes["Route handlers under src app api"]
  end
  subgraph core["Server logic"]
    authb["Auth and link flow"]
    storage["Storage engine"]
  end
  shared["Shared libraries in src lib"]
  data[("PostgreSQL via Prisma")]
  google["Google OAuth and Drive"]
  mw --> pages
  mw --> routes
  pages --> routes
  routes --> authb
  routes --> storage
  routes --> shared
  authb --> data
  storage --> data
  authb --> google
  storage --> google
```

## Level 1 table

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Middleware | Sets a per-request CSP nonce and security headers on every response. | `src/middleware.ts` |
| Root layout and landing | Root HTML shell, fonts, force-dynamic rendering, landing page. | `src/app/layout.tsx`, `src/app/page.tsx` |
| Pages | Sign-in page and dashboard. The dashboard reads links, files and totals on the server. | `src/app/(auth)/login/page.tsx`, `src/app/(app)/dashboard/page.tsx` |
| Components | Upload dropzone, file table, account cards, sync button, UI primitives. | `src/components/` |
| Route handlers | HTTP API: uploads, files, links, sync, cron, auth, health. | `src/app/api/` |
| Auth glue | NextAuth configuration, session guard, CSRF-checked guard, link OAuth helpers. | `src/lib/auth.ts`, `src/server/auth/require-user.ts`, `src/server/auth/link-flow.ts` |
| Storage engine | Picker, uploader, downloader, Drive client, quota sync. | `src/server/storage/` |
| Shared libraries | Crypto, CSRF helpers, env validation, rate limiter, validators, formatting, Prisma client, types. | `src/lib/` |
| Data model | Prisma schema and the initial migration. | `prisma/schema.prisma`, `prisma/migrations/` |
| Tests | Unit, integration and end-to-end tests. | `tests/unit/`, `tests/integration/`, `tests/e2e/` |

## Level 2: storage engine

The storage engine is the largest server block. It holds the core product logic.

```mermaid
flowchart LR
  uploader["uploader ts validates and stores a file"]
  picker["picker ts chooses the target link"]
  drive["drive-client ts OAuth client, refresh, quota, delete"]
  downloader["downloader ts opens a Drive read stream"]
  sync["sync ts refreshes quota for many links"]
  uploader --> picker
  uploader --> drive
  downloader --> drive
  sync --> drive
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Uploader | Validates name, MIME type and size. Picks a link, creates the Drive file, then writes the `File` row and increments `storageUsed` in one transaction. | `src/server/storage/uploader.ts` |
| Picker | Filters to ACTIVE, unexpired links with enough free bytes. Sorts by free bytes, then least recently used. | `src/server/storage/picker.ts` |
| Drive client | Builds an OAuth client from the stored tokens. Persists refreshed tokens encrypted. Reads quota. Marks a link ERROR on auth failure. Deletes Drive files. | `src/server/storage/drive-client.ts` |
| Downloader | Opens a Drive media stream for one file. | `src/server/storage/downloader.ts` |
| Sync | Loops over links and calls quota read for each. Tolerates per-link failures. | `src/server/storage/sync.ts` |

## Level 2: auth and security helpers

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| NextAuth config | Google provider with `openid email profile`. JWT session of 30 days. Upserts the user on first sign-in. | `src/lib/auth.ts` |
| Session guard | `requireUser` returns 401 when signed out. `requireUserForMutation` adds the CSRF check. | `src/server/auth/require-user.ts` |
| Link flow | Builds the Google consent URL with `drive.file`. Signs and verifies the state cookie. Exchanges codes and reads userinfo. Revokes tokens. | `src/server/auth/link-flow.ts` |
| CSRF | Origin allow-list and double-submit token in the `ugs_csrf` cookie. | `src/lib/csrf.ts` |
| Crypto | AES-256-GCM encrypt and decrypt for stored tokens. | `src/lib/crypto.ts` |
| Env | Zod schema for all environment variables. Validates on first read. | `src/lib/env.ts` |
| Rate limit | Per-key sliding window in process memory. | `src/lib/rate-limit.ts` |

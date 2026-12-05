# 8. Crosscutting concepts

## Authentication and sessions

- Sign-in uses NextAuth v5 with the Google provider. The scopes are `openid email profile`. (`src/lib/auth.ts`)
- Sessions use a JWT strategy with a 30-day maximum age. The token carries the user id. (`src/lib/auth.ts`)
- The code does not support forced sign-out. A stolen token stays valid until it expires. (`src/lib/auth.ts` comment; see [R-08](11-risks-and-technical-debt.md))
- Drive access is a separate OAuth grant with `drive.file`. It is stored as encrypted tokens on a `GoogleLink` row. (`src/server/auth/link-flow.ts`)

## Authorization and ownership

- Every API route first calls `requireUser` (401 when signed out). Mutating routes call `requireUserForMutation`. (`src/server/auth/require-user.ts`)
- Each query filters by the signed-in user id. Examples: the file list, the download route, the file and link delete routes. (`src/app/api/files/route.ts`, `src/app/api/files/[id]/download/route.ts`, `src/app/api/links/[id]/route.ts`)
- A resource that belongs to another user returns 404, not 403. This hides whether the id exists. (`docs/SECURITY.md`)
- There are no roles. All users have the same permissions over their own data.

## CSRF protection

Two checks run on every mutating route, in this order:

1. Origin or Referer must match the configured `NEXTAUTH_URL`, the request's own origin, or localhost in non-production. The request's `Origin` header is not trusted as an allow-list source. In production a request with neither header is rejected.
2. The `x-csrf-token` header must match the `ugs_csrf` cookie. The comparison is constant time.

The cookie is httpOnly with `SameSite=Strict`, and `Secure` in production. The client gets the token as a prop from the server-rendered dashboard. (`src/lib/csrf.ts`, `src/lib/use-csrf.ts`)

The state cookie for the link flow is separate. It is HMAC-signed, expires after 10 minutes, and is cleared on use. (`src/server/auth/link-flow.ts`)

## Security headers and CSP

`src/middleware.ts` sets these headers on every response:

- Content-Security-Policy with a random nonce per request in production. There is no `'unsafe-inline'` or `'unsafe-eval'` in `script-src` in production. Development keeps both for React Fast Refresh.
- `X-Frame-Options: DENY` and `frame-ancestors 'none'`.
- `X-Content-Type-Options: nosniff`.
- `Referrer-Policy: strict-origin-when-cross-origin`.
- `Permissions-Policy` that turns off camera, microphone, geolocation and other features.
- `Strict-Transport-Security` in production only.

`src/app/layout.tsx` sets `dynamic = "force-dynamic"` so every page renders per request. A statically built page would have no nonce. (`docs/SECURITY.md`)

## Input validation

- Environment variables: Zod schema, checked on first read. (`src/lib/env.ts`)
- File names: no control characters, no slashes, at most 255 characters, not blank. (`src/lib/validate.ts`)
- MIME types: checked against an RFC-style pattern. Invalid values fall back to `application/octet-stream`. (`src/lib/validate.ts`)
- Upload size: checked against `MAX_UPLOAD_BYTES` before any Drive call. (`src/app/api/uploads/route.ts`, `src/server/storage/uploader.ts`)
- Link error codes: reduced to a whitelist before they reach the dashboard. (`src/lib/validate.ts`)
- Pagination: limit clamped between 1 and 50, cursor errors return 400. (`src/app/api/files/route.ts`)
- Prisma is used for all queries. No raw SQL string building is in the code read. (`docs/SECURITY.md`)

## Error handling and logging

- Clients get generic messages such as "Upload failed. Please try again." The real cause is logged on the server. (`src/app/api/uploads/route.ts`)
- Logging uses `console.error` and `console.warn`. The code comments say a structured logger may be added later. No logger library is in `package.json`.
- Drive errors on delete are logged and swallowed. The row is already hidden. See [R-07](11-risks-and-technical-debt.md).
- Auth failures on Drive mark the `GoogleLink` row as ERROR. (`src/server/storage/drive-client.ts`)

## Persistence

- One Prisma client, cached on `globalThis` outside production, so hot reload does not open many connections. (`src/lib/prisma.ts`)
- Bytes and quotas are `BigInt` in the schema and serialised as strings in JSON. (`prisma/schema.prisma`, `src/app/api/files/route.ts`)
- Files are soft-deleted with `deletedAt`. Listings filter on `deletedAt: null`. (`prisma/schema.prisma`)
- Deleting a user or a link cascades to its files, links and upload jobs. (`prisma/migrations/20261030170801_init/migration.sql`)
- Upload creation and the quota increment run in one transaction. (`src/server/storage/uploader.ts`)

## Secrets and encryption

- OAuth refresh and access tokens are encrypted with AES-256-GCM. The stored form is base64 of IV, tag and ciphertext. A new 12-byte IV is used for each encryption. (`src/lib/crypto.ts`)
- The key comes from `TOKEN_ENCRYPTION_KEY`. It is never stored in the database. (`docs/SECURITY.md`)
- The cron secret is compared in constant time. (`src/app/api/cron/sync/route.ts`)
- Refreshed access tokens are re-encrypted and saved after each refresh. (`src/server/storage/drive-client.ts`)

## Rate limiting

Per user, in process memory:

| Route | Limit |
|-------|-------|
| Uploads | 60 requests per 10 minutes |
| Link start | 5 requests per 10 minutes |
| Quota sync | 6 requests per minute |

The limiter is a sliding window of timestamps per key. Idle keys are removed after one hour. (`src/lib/rate-limit.ts`). The limit is per process, so it is not shared across instances. See [R-03](11-risks-and-technical-debt.md).

## Caching and rendering

- Dashboard and root layout render per request. (`src/app/layout.tsx`, `src/app/(app)/dashboard/page.tsx`)
- The health and download routes are force-dynamic. Downloads send `Cache-Control: no-store`. (`src/app/api/health/route.ts`, `src/app/api/files/[id]/download/route.ts`)
- There is no application cache. The token cache in `src/server/storage/drive-client.ts` is written but not read for decisions.

## Internationalisation

Not applicable: the UI text is English in the files read. File names may contain non-ASCII
characters. The name validator accepts them, and the unit tests include a Korean file name
(`tests/unit/validate.test.ts`).

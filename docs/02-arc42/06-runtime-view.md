# 6. Runtime view

This section shows the three scenarios that matter most: sign-in, linking a Google account and
uploading a file. Each diagram follows the code named under it. The participant names are the
names of the [C4 Level 3 components](../03-c4-model/03-component.md).

## Scenario 1: sign in with Google

Source: `src/lib/auth.ts`, `src/app/api/auth/[...nextauth]/route.ts`, `src/app/(auth)/login/page.tsx`,
`src/app/(app)/dashboard/page.tsx`.

```mermaid
sequenceDiagram
  participant B as "Browser UI"
  participant P as "Pages"
  participant A as "Auth Config"
  participant G as "Google OAuth"
  participant D as "Database"
  B->>P: open the sign-in page
  P->>A: sign in with Google, redirect to dashboard
  A->>G: authorize with openid email profile
  G-->>A: callback with authorization code
  A->>D: upsert User by email on first sign-in
  A-->>B: JWT session carrying userId
  B->>P: request the dashboard
  P->>A: read the session, redirect to sign-in if there is none
```

Notes:
- The sign-in flow does not store Google tokens, and it does not ask for Drive access. (`src/lib/auth.ts`)
- The JWT callback runs the user upsert when a sign-in happens. Later requests use the token. (`src/lib/auth.ts`)
- The dashboard redirects to the sign-in page when there is no session. (`src/app/(app)/dashboard/page.tsx`)

## Scenario 2: link an additional Google account

Source: `src/app/api/auth/link/route.ts`, `src/app/api/auth/callback/link/route.ts`,
`src/server/auth/link-flow.ts`.

```mermaid
sequenceDiagram
  participant B as "Browser UI"
  participant R as "Route Handlers"
  participant L as "Link Flow"
  participant G as "Google OAuth"
  participant D as "Database"
  B->>R: GET the link start route
  R->>R: rate limit, five starts per ten minutes per user
  R->>L: set the signed state cookie
  R-->>B: redirect to consent for openid email and drive.file
  B->>G: consent
  G-->>B: redirect with code and state
  B->>R: GET the link callback route
  R->>L: verify state cookie (HMAC, ten-minute TTL, single use)
  R->>G: exchange code for tokens
  R->>G: read userinfo and require a verified email
  R->>D: upsert GoogleLink with encrypted tokens
  R-->>B: redirect to dashboard with the linked flag
```

Notes:
- A failed step sends the user back to the dashboard with a short error code. The code is limited to
  a whitelist by `sanitizeLinkError` in `src/lib/validate.ts`. A callback that has no `code` or no
  `state` returns a JSON 400 instead.
- The state cookie holds the state and the user id, signed with `NEXTAUTH_SECRET`. It is cleared on
  every callback (`src/server/auth/link-flow.ts`).
- The upsert matches on the user id and the Google user id. If the same Google account is already linked
  by another user, the database rejects the row because `googleEmail` is unique. The callback has no
  handler for that error (see R-18).

## Scenario 3: upload a file

Source: `src/app/api/uploads/route.ts`, `src/server/storage/uploader.ts`, `src/server/storage/picker.ts`,
`src/server/storage/drive-client.ts`.

```mermaid
sequenceDiagram
  participant B as "Browser UI"
  participant R as "Route Handlers"
  participant G as "Session and CSRF Guard"
  participant L as "Rate Limiter"
  participant U as "Uploader"
  participant P as "Storage Picker"
  participant V as "Drive Client"
  participant F as "Google Drive API"
  participant D as "Database"
  B->>R: POST multipart with one file field
  R->>G: check session and CSRF token
  R->>L: rate limit, sixty uploads per ten minutes per user
  R->>R: read the form, normalise MIME type, check size cap
  R->>U: upload file
  U->>U: validate file name, MIME type and size
  U->>D: load ACTIVE GoogleLink rows for the user
  U->>P: pick the link with the most free bytes
  P-->>U: chosen link, or NoSpaceError
  U->>V: get the Drive client for the link
  V->>F: create the file with the media stream
  F-->>V: Drive file id
  U->>D: transaction: create File row and increment storageUsed
  U-->>R: file id, Drive file id, account email
  R-->>B: JSON result
```

Error mapping in the uploads route:

| Condition | Response |
|-----------|----------|
| Session missing, or CSRF check failed | 401 or 403 |
| Rate limit exceeded | 429 with a `Retry-After` header |
| Form cannot be parsed, no `file` field, or empty file | 400 |
| File larger than `MAX_UPLOAD_BYTES` | 413 |
| Validation error from the uploader | 400 |
| No linked account has enough free space, or the user has no linked account | 507 |
| Any other error | 500 with a generic message. The cause is logged. |

Notes:
- The route reads the whole form with `req.formData()` before the uploader runs, so the file is
  received in memory before it is streamed to Drive (see R-10).
- The quota used for the choice is the stored `storageUsed` value. Quota sync refreshes it from Drive
  (`src/server/storage/sync.ts`).
- The picker throws when links exist but none fits the file. With no links it returns nothing, and the
  uploader then raises the same no-space error (`src/server/storage/picker.ts`, `src/server/storage/uploader.ts`).

**Evidence:** `src/app/api/auth/link/route.ts`, `src/app/api/auth/callback/link/route.ts`,
`src/app/api/uploads/route.ts`, `src/lib/auth.ts`, `src/server/auth/link-flow.ts`,
`src/server/storage/uploader.ts`, `src/server/storage/picker.ts`, `src/server/storage/drive-client.ts`,
`src/server/storage/sync.ts`, `src/lib/validate.ts`

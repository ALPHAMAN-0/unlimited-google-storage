# 6. Runtime view

Three scenarios cover the main paths: sign-in, linking a Google account and uploading a file.
Each diagram follows the code in the files named under it.

## Scenario 1: sign in with Google

Source: `src/lib/auth.ts`, `src/app/api/auth/[...nextauth]/route.ts`, `src/app/(auth)/login/page.tsx`.

```mermaid
sequenceDiagram
  participant U as "User browser"
  participant L as "Login page"
  participant N as "NextAuth handlers"
  participant G as "Google OAuth"
  participant P as "PostgreSQL"
  U->>L: open login page
  L->>N: sign in with google, redirect to dashboard
  N->>G: authorize with openid email profile
  G-->>N: callback with authorization code
  N->>P: upsert User by email
  N-->>U: JWT session carrying userId
  U->>U: request dashboard
```

Notes:
- The sign-in flow does not store Google tokens. It does not ask for Drive access. (`src/lib/auth.ts`)
- The JWT callback runs the user upsert on first sign-in only. Later calls use the token. (`src/lib/auth.ts`)
- The dashboard redirects to the login page when there is no session. (`src/app/(app)/dashboard/page.tsx`)

## Scenario 2: link an additional Google account

Source: `src/app/api/auth/link/route.ts`, `src/app/api/auth/callback/link/route.ts`, `src/server/auth/link-flow.ts`.

```mermaid
sequenceDiagram
  participant U as "User browser"
  participant A as "Link start route"
  participant G as "Google"
  participant C as "Link callback route"
  participant P as "PostgreSQL"
  U->>A: start link flow
  A->>A: rate limit five per ten minutes per user
  A-->>U: set signed state cookie and redirect to consent
  U->>G: consent for openid email and drive file
  G-->>U: redirect with code and state
  U->>C: callback with code and state
  C->>C: verify state cookie HMAC, TTL and single use
  C->>G: exchange code for tokens
  C->>G: read userinfo
  C->>C: require verified email
  C->>P: upsert GoogleLink with encrypted tokens
  C-->>U: redirect to dashboard with linked flag
```

Notes:
- A failed step sends the user back to the dashboard with a short error code. The code is
  whitelisted by `sanitizeLinkError` in `src/lib/validate.ts`.
- The state cookie holds the state and user id, signed with `NEXTAUTH_SECRET`. It is cleared on every callback. (`src/server/auth/link-flow.ts`)

## Scenario 3: upload a file

Source: `src/app/api/uploads/route.ts`, `src/server/storage/uploader.ts`, `src/server/storage/picker.ts`, `src/server/storage/drive-client.ts`.

```mermaid
sequenceDiagram
  participant U as "User browser"
  participant R as "Uploads route"
  participant S as "Uploader"
  participant K as "Picker"
  participant G as "Google Drive"
  participant P as "PostgreSQL"
  U->>R: POST multipart with one file field
  R->>R: check session and CSRF token
  R->>R: rate limit sixty per ten minutes per user
  R->>R: read form, normalise MIME type, check size cap
  R->>S: upload file
  S->>S: validate file name, MIME type and size
  S->>P: load GoogleLink rows for user
  S->>K: pick link with most free bytes
  K-->>S: chosen link
  S->>G: create file with media stream
  G-->>S: Drive file id
  S->>P: transaction create File and increment storageUsed
  S-->>R: file id, Drive file id, account email
  R-->>U: JSON result
```

Error mapping in the uploads route:

| Condition | Response |
|-----------|----------|
| Session missing or CSRF wrong | 401 or 403 |
| Rate limit exceeded | 429 with a retry-after header |
| Form cannot be parsed, no file field, empty file | 400 |
| File larger than `MAX_UPLOAD_BYTES` | 413 |
| Validation error from the uploader | 400 |
| No linked account has enough free space | 507 |
| Any other error | 500 with a generic message. The cause is logged. |

Notes:
- Quota is read from the stored `storageUsed` value. A sync refreshes it from Drive. (`src/server/storage/sync.ts`)
- The picker throws when links exist but none fits the file. It returns nothing when the user has no links. (`src/server/storage/picker.ts`)

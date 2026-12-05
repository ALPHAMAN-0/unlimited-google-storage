# 3. Context and scope

This section shows who and what the system talks to outside its own boundary. The diagram is on the
[C4 Level 1 page](../03-c4-model/01-system-context.md).

## Business context

| Partner | Exchange with the app |
|---------|-----------------------|
| End user | Signs in, links Google accounts, uploads, lists, downloads and deletes files in the browser. |
| Google account holders | Give consent on Google's screens for sign-in and for the `drive.file` scope. |
| Google OAuth and Drive | Issue tokens, return profile data, and store the uploaded files. |
| Scheduler | Calls the cron endpoint every ten minutes with a shared secret. `docs/DEPLOY.md` says Vercel Cron is used. The schedule itself is not in the repository. |
| Uptime monitor | Calls the health endpoint. |
| Operator | Sets environment variables and runs database migrations. |

## Technical context

| Channel | Protocol | Peer | Purpose |
|---------|----------|------|---------|
| Browser to app | HTTPS, HTML and JSON | Next.js pages and route handlers | UI and API |
| Browser to Google | HTTPS redirects | `accounts.google.com` | Consent screens |
| App to Google OAuth | HTTPS form POST | `oauth2.googleapis.com` | Code exchange, token refresh, revoke |
| App to Google userinfo | HTTPS GET | `www.googleapis.com` | Profile of the linked account |
| App to Google Drive | HTTPS, Drive v3 through `googleapis` | `www.googleapis.com` | Quota, create, get, delete files |
| App to database | PostgreSQL wire protocol through Prisma | the `DATABASE_URL` target | Persistence |
| Scheduler to app | HTTPS POST with a secret header | `POST /api/cron/sync` | Quota refresh for all active links |
| Monitor to app | HTTPS GET | `GET /api/health` | Liveness and database check |

Endpoints are named by environment variable (`DATABASE_URL`, `NEXTAUTH_URL`). Their values are not
recorded in these docs.

## Scope

The scope is this repository only. The app's code, its database schema and its deployment files are
in scope. Google's services, Vercel, the managed database and the scheduler are outside the system.
The app talks to them but does not control them.

**Evidence:** `README.md`, `docs/DEPLOY.md`, `docs/SECURITY.md`, `src/app/api/cron/sync/route.ts`,
`src/app/api/health/route.ts`, `src/server/auth/link-flow.ts`, `src/server/storage/drive-client.ts`,
`.env.example`

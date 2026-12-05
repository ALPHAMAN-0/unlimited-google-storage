# 3. Context and scope

## Business context

| Partner | Exchange with the app |
|---------|----------------------|
| End user | Signs in, links Google accounts, uploads, lists, downloads and deletes files in the browser. |
| Google account holders | Give consent on Google's screens for sign-in and for the `drive.file` scope. |
| Google OAuth and Drive | Issue tokens, return profile data, and store the uploaded files. |
| Scheduler | Calls the cron endpoint every 10 minutes with a shared secret. `docs/DEPLOY.md` says Vercel Cron is used. |
| Uptime monitor | Calls the health endpoint. |
| Operator | Sets environment variables and runs database migrations. |

Scope: this repository only. The app's own code, its database schema and its deployment files
are in scope. Google's services, Vercel and the managed database are outside the system. The
app talks to them but does not control them.

## Technical context

| Channel | Protocol | Peer | Purpose |
|---------|----------|------|---------|
| Browser to app | HTTPS, HTML and JSON | Next.js pages and route handlers | UI and API |
| Browser to Google | HTTPS redirects | accounts.google.com | Consent screens |
| App to Google OAuth | HTTPS form POST | oauth2.googleapis.com | Code exchange, token refresh, revoke |
| App to Google userinfo | HTTPS GET | www.googleapis.com | Profile of the linked account |
| App to Google Drive | HTTPS, Drive v3 via googleapis | www.googleapis.com | Quota, create, get, delete files |
| App to database | PostgreSQL wire protocol via Prisma | `DATABASE_URL` target | Persistence |
| Scheduler to app | HTTPS POST with a secret header | Route /api/cron/sync | Quota refresh for all links |
| Monitor to app | HTTPS GET | Route /api/health | Liveness and database check |

```mermaid
flowchart LR
  user["End user browser"]
  app["Unlimited Google Storage app"]
  db[("PostgreSQL database")]
  google["Google OAuth and Drive API"]
  cron["Scheduler calling cron sync"]
  monitor["Uptime monitor"]
  user -->|"pages and API calls"| app
  user -->|"consent screens"| google
  app -->|"OAuth and Drive v3 calls"| google
  app -->|"Prisma queries"| db
  cron -->|"POST with secret header"| app
  monitor -->|"GET health"| app
```

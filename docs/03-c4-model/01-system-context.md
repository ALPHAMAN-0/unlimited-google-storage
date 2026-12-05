# C4 Level 1: System context, Unlimited Google Storage

This diagram shows the system as one box, the people who use it and the external systems it
talks to. It is for everyone, including people who have not read the code.

```mermaid
flowchart TB
    user(["<b>End user</b><br/>[Person]<br/>Signs in, links Google accounts, uploads, lists and downloads files"])
    ops(["<b>Operator</b><br/>[Person]<br/>Deploys the app, sets environment variables, runs migrations"])
    system["<b>Unlimited Google Storage</b><br/>[Software System]<br/>Pools the free Drive space of several Google accounts behind one dashboard"]
    goog["<b>Google OAuth</b><br/>[External System]<br/>Signs users in and issues the tokens for linked accounts"]
    drive["<b>Google Drive API</b><br/>[External System]<br/>Stores the uploaded files and reports storage quota"]
    sched["<b>Scheduler</b><br/>[External System]<br/>Calls the quota sync endpoint every ten minutes (inferred from docs/DEPLOY.md)"]
    mon["<b>Uptime monitor</b><br/>[External System]<br/>Calls the health endpoint"]

    user -->|"Signs in, uploads and downloads using<br/>[HTTPS]"| system
    ops -->|"Sets configuration using<br/>[Environment variables, Prisma CLI]"| system
    system -->|"Signs users in and links accounts using<br/>[OAuth 2.0 over HTTPS]"| goog
    system -->|"Uploads, lists and deletes files using<br/>[Drive v3 over HTTPS]"| drive
    sched -->|"Triggers quota sync using<br/>[HTTPS POST with x-cron-secret header]"| system
    mon -->|"Checks liveness using<br/>[HTTPS GET]"| system

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class user,ops c4person
    class system c4system
    class goog,drive,sched,mon c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| End user | Person | Web browser | Signs in with a Google account, links more accounts, uploads, lists, downloads and deletes files. |
| Operator | Person | Shell, hosting dashboard | Sets the environment variables, creates the database and runs the migrations. |
| Unlimited Google Storage | Software system | Next.js web app and PostgreSQL | The system described in these docs. |
| Google OAuth | External system | Google accounts and OAuth 2.0 | Shows the consent screens, issues tokens and returns the profile of the signed-in account. |
| Google Drive API | External system | Google Drive v3 | Stores the files, reports quota and deletes files. |
| Scheduler | External system | Vercel Cron (inferred from `docs/DEPLOY.md`) | Calls `POST /api/cron/sync` every ten minutes with the shared secret header. The schedule is not in the repository. |
| Uptime monitor | External system | Any HTTP monitor (inferred) | Calls `GET /api/health`. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| End user | Unlimited Google Storage | Signs in, uploads and downloads files in the browser | HTTPS |
| Operator | Unlimited Google Storage | Sets configuration and runs migrations | Environment variables, Prisma CLI |
| Unlimited Google Storage | Google OAuth | Sign-in and link consent, token exchange, userinfo | OAuth 2.0 over HTTPS |
| Unlimited Google Storage | Google Drive API | Create, get, delete files and read quota | Drive v3 over HTTPS |
| Scheduler | Unlimited Google Storage | Quota sync for all active links | HTTPS POST, `x-cron-secret` header |
| Uptime monitor | Unlimited Google Storage | Liveness and database check | HTTPS GET |

**Evidence:** `src/middleware.ts`, `src/lib/auth.ts`, `src/server/auth/link-flow.ts`,
`src/server/storage/drive-client.ts`, `src/app/api/cron/sync/route.ts`, `src/app/api/health/route.ts`,
`.env.example`, `docs/DEPLOY.md`

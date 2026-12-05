# C4 Level 2: Container, Unlimited Google Storage

This diagram opens the system box into its three containers: the browser UI, the web app and the
database. It is for technical readers. Google's services and the scheduler are outside the system.

```mermaid
flowchart TB
    user(["<b>End user</b><br/>[Person]"])
    subgraph boundary ["Unlimited Google Storage [Software System]"]
        ui["<b>Browser UI</b><br/>[Container: React 18 client components]<br/>Upload dropzone, file table, account cards, sync button"]
        web["<b>Web App</b><br/>[Container: Next.js 15.5 App Router on Node.js 22]<br/>Pages, route handlers, sign-in, link flow, storage engine"]
        db[("<b>Database</b><br/>[Container: PostgreSQL 16 through Prisma]<br/>Users, Google links, file index, upload jobs")]
    end
    goog["<b>Google OAuth</b><br/>[External System]"]
    drive["<b>Google Drive API</b><br/>[External System]"]
    sched["<b>Scheduler</b><br/>[External System]"]

    user -->|"Uses in the browser<br/>[HTTPS]"| ui
    ui -->|"Requests pages and calls the JSON API<br/>[HTTPS, JSON]"| web
    user -->|"Gives consent on Google screens<br/>[HTTPS redirects]"| goog
    web -->|"Exchanges codes, reads profile and revokes tokens<br/>[HTTPS, OAuth 2.0]"| goog
    web -->|"Creates, reads and deletes Drive files, reads quota<br/>[HTTPS, Drive v3]"| drive
    web -->|"Reads and writes rows<br/>[SQL through Prisma]"| db
    sched -->|"Triggers quota sync<br/>[HTTPS POST with x-cron-secret]"| web

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class user c4person
    class ui,web c4container
    class db c4container
    class goog,drive,sched c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| End user | Person | Web browser | Uses the dashboard. |
| Browser UI | Container | React 18 client components, Tailwind CSS, react-dropzone | Drag-and-drop upload, file table, account cards, sync button. Sends the CSRF token header on writes. |
| Web App | Container | Next.js 15.5 App Router on Node.js 22 (`.nvmrc`) | Serves the sign-in page and dashboard, the JSON API, the Google link flow, the storage engine and the security middleware. |
| Database | Container | PostgreSQL 16 through Prisma (`prisma/schema.prisma`) | Stores users, Google links with encrypted tokens, the file index and upload-job rows. |
| Google OAuth | External system | accounts.google.com, oauth2.googleapis.com | Sign-in and link consent, token exchange, token revoke, userinfo. |
| Google Drive API | External system | Drive v3 through `googleapis` | Creates, reads and deletes files, and reports storage quota. |
| Scheduler | External system | Vercel Cron (inferred from `docs/DEPLOY.md`) | Calls the quota sync endpoint every ten minutes. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| End user | Browser UI | Uses the dashboard | Browser |
| Browser UI | Web App | Requests pages and calls the JSON API | HTTPS, JSON |
| End user | Google OAuth | Gives consent on Google's screens | HTTPS redirects |
| Web App | Google OAuth | Exchanges codes, reads userinfo, revokes tokens | HTTPS, OAuth 2.0 |
| Web App | Google Drive API | Creates, reads and deletes files, reads quota | HTTPS, Drive v3 |
| Web App | Database | Reads and writes rows | SQL through Prisma |
| Scheduler | Web App | Triggers quota sync for all active links | HTTPS POST, `x-cron-secret` header |

**Evidence:** `src/app/(app)/dashboard/page.tsx`, `src/components/`, `src/app/api/`,
`src/server/`, `src/lib/prisma.ts`, `prisma/schema.prisma`, `package.json`, `.nvmrc`,
`Dockerfile`, `docker-compose.yml`, `docs/DEPLOY.md`

# C4 Level 3: Component, inside the Web App

This diagram opens the Web App container. It is for developers. The Browser UI and the Database are
shown only as neighbours. The Browser UI is a set of client components under `src/components/`
(upload dropzone, file table, account card, sync button), and the Database has no internal
structure to draw. The scheduler and the uptime monitor are on the [container page](02-container.md).

```mermaid
flowchart TB
    browser["<b>Browser UI</b><br/>[Container: React 18]"]
    goog["<b>Google OAuth</b><br/>[External System]"]
    drive["<b>Google Drive API</b><br/>[External System]"]
    db[("<b>Database</b><br/>[Container: PostgreSQL]")]
    subgraph webBoundary ["Web App [Container: Next.js 15.5 on Node.js 22]"]
        mw["<b>Middleware</b><br/>[Component: Next.js Edge middleware]<br/>Per-request CSP nonce and security headers"]
        pages["<b>Pages</b><br/>[Component: React Server Components]<br/>Sign-in page and dashboard"]
        routes["<b>Route Handlers</b><br/>[Component: Next.js route handlers]<br/>JSON API under src/app/api"]
        authcfg["<b>Auth Config</b><br/>[Component: NextAuth v5]<br/>Google sign-in and 30-day JWT session"]
        linkflow["<b>Link Flow</b><br/>[Component: OAuth helpers]<br/>Consent URL, signed state cookie, token exchange"]
        guard["<b>Session and CSRF Guard</b><br/>[Component: TypeScript]<br/>Session check, origin check, double-submit token"]
        limiter["<b>Rate Limiter</b><br/>[Component: in-memory sliding window]<br/>Per-user limits on uploads, link starts and syncs"]
        uploader["<b>Uploader</b><br/>[Component: TypeScript]<br/>Validates a file, creates the Drive file, writes the index row"]
        picker["<b>Storage Picker</b><br/>[Component: TypeScript]<br/>Chooses the linked account with the most free space"]
        drivec["<b>Drive Client</b><br/>[Component: googleapis]<br/>Token refresh, quota read, file delete"]
        downloader["<b>Downloader</b><br/>[Component: googleapis]<br/>Opens a Drive media stream for one file"]
        sync["<b>Quota Sync</b><br/>[Component: TypeScript]<br/>Reads quota for one or all links"]
        crypto["<b>Token Crypto</b><br/>[Component: node:crypto]<br/>AES-256-GCM for stored tokens"]
        env["<b>Env Config</b><br/>[Component: Zod]<br/>Validates environment variables"]
        prismac["<b>Prisma Client</b><br/>[Component: @prisma/client]<br/>Typed database access"]
    end

    browser -->|"Requests pages<br/>[HTTPS]"| mw
    mw -->|"Adds CSP and security headers to"| pages
    browser -->|"Calls the JSON API<br/>[HTTPS, JSON]"| routes
    pages -->|"Reads the session through"| authcfg
    routes -->|"Checks session and CSRF with"| guard
    routes -->|"Limits requests with"| limiter
    routes -->|"Starts and finishes linking with"| linkflow
    routes -->|"Uploads through"| uploader
    routes -->|"Downloads through"| downloader
    routes -->|"Refreshes quota through"| sync
    routes -->|"Encrypts tokens with"| crypto
    authcfg -->|"Signs users in with<br/>[OAuth 2.0]"| goog
    authcfg -->|"Upserts the User row with"| prismac
    linkflow -->|"Exchanges codes and reads profile<br/>[HTTPS]"| goog
    uploader -->|"Chooses the target link with"| picker
    uploader -->|"Creates the Drive file with"| drivec
    uploader -->|"Writes the File row and quota in one transaction"| prismac
    downloader -->|"Reads the media stream with"| drivec
    sync -->|"Reads quota with"| drivec
    drivec -->|"Creates, reads and deletes files<br/>[HTTPS, Drive v3]"| drive
    drivec -->|"Encrypts and decrypts tokens with"| crypto
    drivec -->|"Reads and writes GoogleLink rows with"| prismac
    env -->|"Provides validated settings to"| authcfg
    env -->|"Provides validated settings to"| uploader
    prismac -->|"Reads and writes<br/>[SQL]"| db

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class browser,db c4container
    class goog,drive c4external
    class mw,pages,routes,authcfg,linkflow,guard,limiter,uploader,picker,drivec,downloader,sync,crypto,env,prismac c4component
    style webBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Web App

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Middleware | Component | Next.js middleware (Edge runtime, Web Crypto) | Generates a nonce per request and sets the CSP and other headers on every response. | `src/middleware.ts` |
| Pages | Component | React Server Components | Sign-in page and dashboard. The dashboard reads links, files and totals on the server. | `src/app/(auth)/login/page.tsx`, `src/app/(app)/dashboard/page.tsx` |
| Route Handlers | Component | Next.js route handlers | The JSON API: uploads, files, links, sync, cron, auth, health. | `src/app/api/` |
| Auth Config | Component | NextAuth v5 with the Google provider | Sign-in with `openid email profile`, JWT session of 30 days, user upsert on sign-in. | `src/lib/auth.ts`, `src/app/api/auth/[...nextauth]/route.ts` |
| Link Flow | Component | OAuth helpers | Builds the consent URL with `drive.file`, signs and checks the state cookie, exchanges codes, reads userinfo, revokes tokens. | `src/server/auth/link-flow.ts` |
| Session and CSRF Guard | Component | TypeScript | `requireUser` (401 when signed out), `requireUserForMutation` (adds origin and token checks, 403). | `src/server/auth/require-user.ts`, `src/lib/csrf.ts` |
| Rate Limiter | Component | In-memory sliding window | Per-key limits: uploads, link starts and quota syncs. | `src/lib/rate-limit.ts` |
| Uploader | Component | TypeScript | Validates name, MIME type and size, picks the link, creates the Drive file, writes the File row and the quota increment in one transaction. | `src/server/storage/uploader.ts` |
| Storage Picker | Component | TypeScript | Filters links to ACTIVE, unexpired ones with enough free bytes, and sorts them. | `src/server/storage/picker.ts` |
| Drive Client | Component | googleapis OAuth2 client | Builds an OAuth client from the stored tokens, persists refreshed tokens encrypted, reads quota, marks a link ERROR on auth failure, deletes Drive files. | `src/server/storage/drive-client.ts` |
| Downloader | Component | googleapis | Opens a Drive media stream for one file. | `src/server/storage/downloader.ts` |
| Quota Sync | Component | TypeScript | Loops over links and reads quota for each, tolerating per-link failures. | `src/server/storage/sync.ts` |
| Token Crypto | Component | `node:crypto` | AES-256-GCM encryption and decryption of stored tokens. | `src/lib/crypto.ts` |
| Env Config | Component | Zod | Validates all environment variables on first read. | `src/lib/env.ts` |
| Prisma Client | Component | `@prisma/client` | Typed database access, one client per process. | `src/lib/prisma.ts` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Browser UI | Middleware | Requests pages | HTTPS |
| Middleware | Pages | Adds CSP and security headers | Next.js request pipeline |
| Browser UI | Route Handlers | Calls the JSON API | HTTPS, JSON |
| Pages | Auth Config | Reads the session | NextAuth `auth()` |
| Route Handlers | Session and CSRF Guard | Checks the session and the CSRF pair | Function call |
| Route Handlers | Rate Limiter | Limits uploads, link starts and syncs per user | Function call |
| Route Handlers | Link Flow | Starts and finishes the link flow | Function call |
| Route Handlers | Uploader | Uploads a file | Function call |
| Route Handlers | Downloader | Streams a file to the browser | Function call |
| Route Handlers | Quota Sync | Refreshes quota | Function call |
| Route Handlers | Token Crypto | Encrypts the tokens of a new link | Function call |
| Auth Config | Google OAuth | Signs users in | OAuth 2.0 |
| Auth Config | Prisma Client | Upserts the User row on sign-in | SQL through Prisma |
| Link Flow | Google OAuth | Exchanges codes, reads userinfo, revokes tokens | HTTPS |
| Uploader | Storage Picker | Chooses the target link | Function call |
| Uploader | Drive Client | Creates the Drive file | Function call |
| Uploader | Prisma Client | Writes the File row and increments storage in one transaction | SQL through Prisma |
| Downloader | Drive Client | Reads the media stream | Function call |
| Quota Sync | Drive Client | Reads quota | Function call |
| Drive Client | Google Drive API | Creates, reads and deletes files | HTTPS, Drive v3 |
| Drive Client | Token Crypto | Decrypts and saves refreshed tokens | Function call |
| Drive Client | Prisma Client | Reads and writes GoogleLink rows | SQL through Prisma |
| Env Config | Auth Config | Provides the Google client settings and the secret | Function call |
| Env Config | Uploader | Provides the upload size cap | Function call |
| Prisma Client | Database | Reads and writes rows | SQL |

Not every module reads its settings through Env Config. `src/lib/crypto.ts`, `src/lib/csrf.ts` and
`src/server/storage/drive-client.ts` read `process.env` directly (see NFR-04 in the
[RTM](../05-rtm/README.md#non-functional-requirements)).

**Evidence:** `src/middleware.ts`, `src/lib/auth.ts`, `src/server/auth/link-flow.ts`,
`src/server/auth/require-user.ts`, `src/lib/csrf.ts`, `src/lib/rate-limit.ts`,
`src/server/storage/uploader.ts`, `src/server/storage/picker.ts`, `src/server/storage/drive-client.ts`,
`src/server/storage/downloader.ts`, `src/server/storage/sync.ts`, `src/lib/crypto.ts`,
`src/lib/env.ts`, `src/lib/prisma.ts`, `src/app/api/`

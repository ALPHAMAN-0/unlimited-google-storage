# 7. Deployment view

Two ways to run the app are documented: Docker Compose (self-host) and Vercel with a managed
PostgreSQL database.

## Option A: Docker Compose (local or self-host)

`docker-compose.yml` starts two services. `Dockerfile` builds the app image.

```mermaid
flowchart LR
  host["Host machine with Docker"]
  subgraph stack ["Docker Compose stack"]
    app["app container on port 3000"]
    db[("db container PostgreSQL 16 on port 5432")]
  end
  host --> app
  host --> db
  app -->|"DATABASE_URL over compose network"| db
```

Image build (`Dockerfile`, three stages on `node:22-alpine`):

| Stage | What it does |
|-------|--------------|
| deps | `npm ci` from the lock file. |
| build | Copies the source. Runs `prisma generate` and `npm run build`. |
| runtime | Non-root user `app`. Copies the build output, the dependencies, `package.json` and the Prisma folder. Starts `npx next start` on port 3000. Health check calls the route /api/health every 30 seconds. |

Compose details:
- The `db` service uses `postgres:16-alpine` with a named volume and a `pg_isready` health check.
- The `app` service waits for the database to be healthy. It reads `.env` through `env_file`.
  The compose file sets `DATABASE_URL` to point at the `db` service and `NODE_ENV` to production.
- The compose file says `NEXTAUTH_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`,
  `TOKEN_ENCRYPTION_KEY` and `CRON_SECRET` come from the shell or `.env`.

Start: `docker compose up -d`, then open port 3000. (`docs/DEPLOY.md`)

Migrations: `docs/DEPLOY.md` says the app container runs `prisma migrate deploy` on startup. The
`Dockerfile` start command is `npx next start` and does not run migrations. See
[R-05](11-risks-and-technical-debt.md).

Image build risk: the runtime stage copies a public folder that is not in the repository. See
[R-04](11-risks-and-technical-debt.md).

## Option B: Vercel with managed PostgreSQL

From `docs/DEPLOY.md` and `README.md`:
- Host the app on Vercel. The build command is `prisma generate && next build`.
- Use a managed PostgreSQL service (Neon, Supabase or RDS).
- Set the environment variables listed below in the Vercel project.
- Add the two Google redirect URIs for the production origin in Google Cloud Console.
- Create a Vercel Cron job that calls the route POST /api/cron/sync every 10 minutes, and send the
  secret in the `x-cron-secret` header.
- Run `npx prisma migrate deploy` against the production database. `docs/DEPLOY.md` says the
  Vercel build does not run migrations.

```mermaid
flowchart LR
  browser["User browser"]
  vercel["Vercel app running Next.js"]
  neon[("Managed PostgreSQL")]
  cron["Vercel Cron every ten minutes"]
  google["Google OAuth and Drive"]
  browser --> vercel
  vercel --> neon
  vercel --> google
  cron -->|"POST cron sync with secret header"| vercel
```

## Environment variables

Names only. Values are never stored in the repository. The schema lives in `src/lib/env.ts`.
`.env.example` lists the same names with placeholder values.

| Name | Required | Used by | Notes |
|------|----------|---------|-------|
| `DATABASE_URL` | yes | Prisma client | PostgreSQL connection string. |
| `NEXTAUTH_SECRET` | yes | NextAuth, link state signing | At least 16 characters in code. |
| `NEXTAUTH_URL` | no (code default `http://localhost:3000`) | NextAuth, CSRF origin allow-list, link redirects | Must be the public origin in production. |
| `GOOGLE_CLIENT_ID` | yes | OAuth in NextAuth and link flow | |
| `GOOGLE_CLIENT_SECRET` | yes | OAuth in NextAuth and link flow | |
| `TOKEN_ENCRYPTION_KEY` | yes | AES-256-GCM token encryption | Must decode from base64 to 32 bytes. |
| `MAX_UPLOAD_BYTES` | no | Upload size cap | Code default 5368709120 bytes. See [R-09](11-risks-and-technical-debt.md). |
| `CRON_SECRET` | no in schema | Cron route | The cron route returns 503 when it is not set. |
| `NODE_ENV` | no | Cookie flags, CSP mode, HSTS | Set to production in deployment. |

## Continuous integration

`.github/workflows/ci.yml` runs on pushes and pull requests to `main`.

| Job | What it checks |
|-----|----------------|
| Tests (unit and integration) | Malware guard test, typecheck, lint, Vitest with coverage thresholds. Uploads the coverage report. |
| Database migrations | Applies migrations to a PostgreSQL 16 service. Checks the schema matches migrations. Checks the four expected tables exist. |
| Build | `npm run build`. |
| E2E (Playwright) | Runs Playwright against the dev server. |
| E2E (production build) | Runs Playwright against `npm run start`, with the production CSP. |
| Dependency audit | `npm audit --omit=dev` at moderate level. This job blocks the pipeline. |

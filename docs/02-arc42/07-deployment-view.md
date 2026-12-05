# 7. Deployment view

This section describes how the app runs and is configured. The diagram is on the
[C4 deployment page](../03-c4-model/05-deployment.md). Two ways to run the app are documented: Docker
Compose (self-host or local) and Vercel with a managed PostgreSQL database.

## Option A: Docker Compose (local or self-host)

`docker-compose.yml` starts two services. `Dockerfile` builds the app image.

| Stage or service | What it does |
|------------------|--------------|
| `Dockerfile`, stage deps | `npm ci` from the lock file, on `node:22-alpine`. |
| `Dockerfile`, stage build | Copies the source. Runs `prisma generate` and `npm run build`. |
| `Dockerfile`, stage runtime | Runs as the non-root user `app`. Copies the build output, the dependencies, `package.json` and the Prisma folder. Starts `npx next start` on port 3000. A health check calls `/api/health` every 30 seconds. |
| `db` service | `postgres:16-alpine` with a named volume and a `pg_isready` health check. |
| `app` service | Waits for the database to be healthy. Reads `.env` through `env_file`. Sets `DATABASE_URL` to the `db` service and `NODE_ENV` to production. |

The compose file expects `NEXTAUTH_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`,
`TOKEN_ENCRYPTION_KEY` and `CRON_SECRET` to come from the shell or from `.env`.

Start: `docker compose up -d`, then open port 3000 (`docs/DEPLOY.md`).

Migrations: `docs/DEPLOY.md` says the app container runs `prisma migrate deploy` on startup. The
`Dockerfile` start command is `npx next start` and runs no migrations. See R-05 in
[section 11](11-risks-and-technical-debt.md).

Image build: the runtime stage copies a `public` folder that is not in the repository. Docker's `COPY`
does not accept the shell redirect and `|| true` written on that line. The image build will probably
fail. See R-04.

## Option B: Vercel with managed PostgreSQL

From `docs/DEPLOY.md` and `README.md`:

- Host the app on Vercel. The build command is `prisma generate && next build`.
- Use a managed PostgreSQL service (Neon, Supabase or RDS).
- Set the environment variables listed below in the Vercel project.
- Add the Google redirect URIs for the production origin in Google Cloud Console.
- Create a Vercel Cron job that calls `POST /api/cron/sync` every ten minutes, and send the secret in
  the `x-cron-secret` header. The repository has no `vercel.json`, so the schedule is not in the
  repository (see R-14).
- Run `npx prisma migrate deploy` against the production database. `docs/DEPLOY.md` says the Vercel
  build does not run migrations.

## Environment variables

Names only. Values are never stored in the repository, and the examples hold placeholders only. The
schema lives in `src/lib/env.ts`, and `.env.example` lists the same names.

| Name | Required | Used by | Notes |
|------|----------|---------|-------|
| `DATABASE_URL` | yes | Prisma client | PostgreSQL connection string. |
| `NEXTAUTH_SECRET` | yes | NextAuth, link state signing | At least 16 characters in code. |
| `NEXTAUTH_URL` | no (code default is `http://localhost:3000`) | NextAuth, CSRF origin allow-list, link redirects | Must be the public origin in production. |
| `GOOGLE_CLIENT_ID` | yes | OAuth in NextAuth and the link flow | |
| `GOOGLE_CLIENT_SECRET` | yes | OAuth in NextAuth and the link flow | |
| `TOKEN_ENCRYPTION_KEY` | yes | AES-256-GCM token encryption | Must decode from base64 to 32 bytes. |
| `MAX_UPLOAD_BYTES` | no | Upload size cap | Code default 5368709120 bytes (5 GiB). See R-09. |
| `CRON_SECRET` | no in the schema | Cron route | The cron route returns 503 when it is not set. |
| `NODE_ENV` | no | Cookie flags, CSP mode, HSTS | Set to `production` in deployment. |

## Continuous integration

`.github/workflows/ci.yml` runs on pushes and pull requests to `main`.

| Job | What it checks |
|-----|----------------|
| Tests (unit and integration) | Malware guard test, typecheck, lint, and Vitest with coverage thresholds (80 percent lines, functions and statements; 70 percent branches, on the files listed in `vitest.config.ts`). Uploads the coverage report. |
| Database migrations | Applies the migrations to a PostgreSQL 16 service. Checks the migrations match the schema. Checks the four expected tables exist. |
| Build | `npm run build`. |
| E2E (Playwright) | Runs Playwright against the development server. |
| E2E (production build) | Runs Playwright against `npm run start`, with the production CSP. |
| Dependency audit | `npm audit --omit=dev --audit-level=moderate`. This job blocks the pipeline. |

**Evidence:** `Dockerfile`, `docker-compose.yml`, `README.md`, `docs/DEPLOY.md`, `.env.example`,
`src/lib/env.ts`, `.github/workflows/ci.yml`, `vitest.config.ts`, `package.json`

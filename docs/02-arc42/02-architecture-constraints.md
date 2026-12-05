# 2. Architecture constraints

This section lists the technical, organisational and convention limits that the architecture must
respect.

## Technical constraints

| Constraint | Detail | Source |
|------------|--------|--------|
| Next.js App Router | One Next.js project. `package.json` pins `next` to 15.5.28. The README says Next.js 14 (see R-06). | `package.json`, `README.md` |
| Node.js 22 | The version file, the Docker base image and CI all use Node 22. | `.nvmrc`, `Dockerfile`, `.github/workflows/ci.yml` |
| Node runtime for crypto | Route handlers that use `node:crypto` or the Drive client declare `runtime = "nodejs"`. The middleware runs on the Edge runtime, which has no `node:crypto`. | `src/middleware.ts`, `src/app/api/uploads/route.ts` |
| PostgreSQL only | The Prisma schema fixes the provider to `postgresql`. | `prisma/schema.prisma` |
| Google Drive API v3 | Files are stored through `googleapis`. The OAuth scope is `drive.file`, which limits access to files the app created. | `src/server/storage/drive-client.ts`, `src/server/auth/link-flow.ts` |
| Byte counts as BigInt | Sizes and quotas are `BigInt`, so a 5 TB file does not lose precision. | `prisma/schema.prisma`, `src/lib/env.ts` |
| Maximum upload size | `MAX_UPLOAD_BYTES` defaults in code to 5368709120 bytes (5 GiB). `README.md` and `.env.example` say 5 TB. The code value applies (see R-09). | `src/lib/env.ts`, `.env.example` |
| Single process state | Rate limits and the token cache live in process memory. Several instances do not share them. | `src/lib/rate-limit.ts`, `src/server/storage/drive-client.ts`, `docs/SECURITY.md` |
| Hosting | Vercel is the recommended host, with Vercel Cron. Docker Compose is the self-host option. | `docs/DEPLOY.md`, `docker-compose.yml` |
| Managed database in production | The guide suggests Neon, Supabase or RDS. | `docs/DEPLOY.md` |

## Organisational constraints

Not applicable: the repository does not document a team structure, a release process or regulatory
requirements. The only organisational artefacts are the MIT licence in `LICENSE` and the CI pipeline
in `.github/workflows/ci.yml`.

## Conventions

| Convention | Detail | Source |
|------------|--------|--------|
| Path alias | `@/` points to `src/`. | `vitest.config.ts`, `src/lib/auth.ts` |
| Folder layout | Pages and API routes in `src/app`. Storage and auth logic in `src/server`. Shared helpers in `src/lib`. UI parts in `src/components`. | `README.md` |
| Changelog format | Keep a Changelog 1.1.0. | `CHANGELOG.md` |
| Test layout | `tests/unit` and `tests/integration` (Vitest, with mocked Drive and database). `tests/e2e` (Playwright). | `vitest.config.ts`, `playwright.config.ts` |
| Lint | ESLint with the `eslint-plugin-security` plugin. | `package.json`, `.eslintrc.json` |
| Errors to clients | Generic messages. The real cause goes to the server log. | `src/app/api/uploads/route.ts`, `docs/SECURITY.md` |

**Evidence:** `package.json`, `.nvmrc`, `Dockerfile`, `prisma/schema.prisma`, `src/lib/env.ts`,
`src/lib/rate-limit.ts`, `src/server/storage/drive-client.ts`, `docs/DEPLOY.md`,
`docker-compose.yml`, `.github/workflows/ci.yml`, `vitest.config.ts`, `playwright.config.ts`,
`.eslintrc.json`, `CHANGELOG.md`, `LICENSE`

# 2. Architecture constraints

## Technical constraints

| Constraint | Detail | Source |
|------------|--------|--------|
| Next.js App Router | The app is one Next.js project. `package.json` pins `next` to 15.5.28. | `package.json` |
| Node.js 22 | Local version file, Docker base image and CI all use Node 22. | `.nvmrc`, `Dockerfile`, `.github/workflows/ci.yml` |
| Node runtime for crypto | Route handlers that need `node:crypto` or the Drive client declare `runtime = "nodejs"`. The middleware runs on the Edge runtime, which has no `node:crypto`. | `src/middleware.ts`, `src/app/api/uploads/route.ts` |
| PostgreSQL only | The Prisma schema fixes the provider to `postgresql`. | `prisma/schema.prisma` |
| Google Drive API v3 | Files are stored through `googleapis`. The OAuth scope is `drive.file`, which limits access to files the app created. | `src/server/storage/drive-client.ts`, `src/server/auth/link-flow.ts` |
| Byte counts as BigInt | Sizes and quotas are `BigInt`, so a 5 TB file does not lose precision. | `prisma/schema.prisma`, `src/lib/env.ts` |
| Maximum upload size | `MAX_UPLOAD_BYTES` defaults in code to 5368709120 bytes (5 GiB). The docs say 5 TB. See the note below. | `src/lib/env.ts`, `.env.example` |
| Single process state | Rate limits and the token cache live in process memory. Several instances do not share them. | `src/lib/rate-limit.ts`, `src/server/storage/drive-client.ts`, `docs/SECURITY.md` |
| Hosting | Vercel is the recommended host, with Vercel Cron. Docker Compose is the self-host option. | `docs/DEPLOY.md`, `docker-compose.yml` |
| Managed database in production | The guide suggests Neon, Supabase or RDS. | `docs/DEPLOY.md` |

Note on `MAX_UPLOAD_BYTES`: the schema default in `src/lib/env.ts` is the string
`5368709120`. That is 5 GiB, but `README.md` and `docs/DEPLOY.md` both describe the default as
5 TB. The code value is the one that applies. See [risk R-09](11-risks-and-technical-debt.md).

## Organisational constraints

Not applicable: the repository does not document team structure, release process or regulatory
requirements. The only organisational artifacts are the MIT licence in `LICENSE` and the CI
pipeline in `.github/workflows/ci.yml`.

## Conventions

| Convention | Detail | Source |
|------------|--------|--------|
| Path alias | `@/` points to `src/`. | `vitest.config.ts`, `src/lib/auth.ts` |
| Folder layout | Pages and API routes in `src/app`. Storage and auth logic in `src/server`. Shared helpers in `src/lib`. UI parts in `src/components`. | `README.md` |
| Changelog format | Keep a Changelog 1.1.0. | `CHANGELOG.md` |
| Test layout | `tests/unit`, `tests/integration` (Vitest, mocked Drive and database) and `tests/e2e` (Playwright). | `vitest.config.ts`, `playwright.config.ts` |
| Lint | ESLint with the security plugin. | `package.json`, `.eslintrc.json` |
| Errors to clients | Generic messages. Real causes go to server logs. | `src/app/api/uploads/route.ts`, `docs/SECURITY.md` |

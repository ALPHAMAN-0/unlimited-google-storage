# ADR-0002: Build the app as one Next.js App Router project

**Date**: 2026-10-17
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the earliest dated evidence (the v1.0.0 entry in `CHANGELOG.md`).

## Context
The app has a browser UI, a JSON API, server-side Google OAuth calls and a Drive client. Pages
must render per request, with a nonce-based CSP. The API must run Node code for crypto and the
Google client. The project is a single package with one Dockerfile and one deploy target.

## Decision
We build the app as one TypeScript project on Next.js App Router. Pages live in `src/app`,
API route handlers in `src/app/api`, and server logic in `src/server`. Next.js is pinned to 15.5.28 in `package.json`.

## Alternatives Considered
### Alternative 1: A single-page app with a separate Node API
- **Pros**: Clear split between UI and API. Each side can be deployed alone.
- **Cons**: Two projects to deploy. Cookie and CORS setup for the session and CSRF checks.
- **Why not**: (inferred) The repo has one package and one Dockerfile. No separate API exists.

### Alternative 2: Another full-stack framework such as Remix or SvelteKit
- **Pros**: Similar full-stack model.
- **Cons**: Different ecosystem. NextAuth integration would differ.
- **Why not**: (inferred) The repo does not record an evaluation. NextAuth v5 is used with Next.js.

## Consequences
### Positive
- One deploy unit. Pages, API and server code share types and the `@/` alias.
- Route handlers can declare the Node runtime, which the crypto and Drive code need.
- The NextAuth v5 Google provider integrates directly.

### Negative
- Middleware runs on the Edge runtime, so it cannot use `node:crypto`. It uses Web Crypto instead (`src/middleware.ts`).
- Framework upgrades are needed for security fixes. `docs/SECURITY.md` records upgrades from 15.0.3.

### Risks
- `README.md` still says Next.js 14. The manifest says 15.5.28. See [R-06](../architecture/11-risks-and-technical-debt.md).

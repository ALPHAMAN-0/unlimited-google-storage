---
status: accepted
date: 2026-10-17
decision-makers: project maintainers
---

# Build the app as one Next.js App Router project

## Context and Problem Statement

The app has a browser UI, a JSON API, server-side Google OAuth calls and a Google Drive client.
Pages must render per request so that each response gets its own Content-Security-Policy nonce.
The API must run Node.js code for AES-GCM encryption and the Google client library. The project
is a single package with one Dockerfile and one deployment target. Which application structure
should it use?

## Decision Drivers

* One deployable unit for pages, API and server code.
* Node.js runtime for the crypto and Drive code.
* Per-request rendering for the nonce-based CSP.

## Considered Options

* One TypeScript project on Next.js App Router (chosen)
* A single-page app with a separate Node.js API
* Another full-stack framework such as Remix or SvelteKit

## Decision Outcome

Chosen option: "one TypeScript project on Next.js App Router", because the app is a single
package with one deploy target, and Next.js route handlers can run Node.js code per route while
pages render on the server. Next.js is pinned to 15.5.28 in `package.json`. Pages live in
`src/app`, route handlers in `src/app/api`, server logic in `src/server` and shared helpers in
`src/lib`.

### Consequences

* Good, because pages, API and server code share types and the `@/` path alias (`tsconfig.json`).
* Good, because route handlers declare the Node.js runtime where they need it, for example
  `src/app/api/uploads/route.ts`.
* Good, because the NextAuth v5 Google provider integrates directly (`src/lib/auth.ts`).
* Bad, because the middleware runs on the Edge runtime, which has no `node:crypto`. It uses Web
  Crypto instead (`src/middleware.ts`).
* Bad, because the framework must be upgraded for security fixes. `CHANGELOG.md` records the
  upgrade from 15.0.3 in version 1.0.0.

### Confirmation

`package.json` pins `next` to 15.5.28, and `eslint-config-next` to the same version. The
routes that use `node:crypto` or the Drive client declare `export const runtime = "nodejs"`.

## Pros and Cons of the Options

### A single-page app with a separate Node.js API

* Good, because the UI and the API can be deployed separately.
* Bad, because two projects must be deployed (inferred).
* Bad, because session cookies and CORS must be set up between the two (inferred).
* Neutral, because the repository has one package and one Dockerfile, so this option was not
  used (inferred).

### Another full-stack framework such as Remix or SvelteKit

* Good, because it offers a similar full-stack model.
* Bad, because the NextAuth v5 integration would have to be replaced (inferred).
* Neutral, because the repository does not record an evaluation of these frameworks.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`package.json` (first added in commit `45edc11`, 2026-10-17), `src/app/`, `src/app/api/`,
`src/middleware.ts`, `CHANGELOG.md`. The original reasoning was not recorded; points marked
(inferred) are reconstructed.

`README.md` still says Next.js 14. The manifest says 15.5.28. See the risk list in
[arc42 section 11](../02-arc42/11-risks-and-technical-debt.md) (R-06).

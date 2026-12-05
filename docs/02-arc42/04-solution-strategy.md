# 4. Solution strategy

This section gives the main technology and structure choices and how they meet the quality goals.
Each choice links to its decision record.

The strategy is one TypeScript codebase with a Next.js front end, server route handlers and a
storage engine. PostgreSQL holds the index and the encrypted credentials. Google Drive holds the
file content.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| One deployable unit | Full-stack Next.js App Router in TypeScript. Pages in `src/app`, route handlers in `src/app/api`, server logic in `src/server`. Route handlers run Node.js code where needed. | [ADR-0002](../04-adr/0002-nextjs-app-router-full-stack.md) |
| Relational data with exact byte counts | PostgreSQL with Prisma. Four models. Soft delete on files. Cascading deletes from users and links. Sizes as `BigInt`. | [ADR-0003](../04-adr/0003-postgresql-with-prisma.md) |
| Narrow Google permissions (security) | Two OAuth flows. Sign-in asks for `openid email profile` and uses a JWT session. A separate link flow asks for `drive.file`. | [ADR-0004](../04-adr/0004-split-sign-in-and-drive-link-flows.md) |
| Protect credentials at rest (security) | AES-256-GCM with a 32-byte key from `TOKEN_ENCRYPTION_KEY`. | [ADR-0005](../04-adr/0005-aes-gcm-token-encryption.md) |
| Use the free space well (efficiency) | `pickTargetLink` sorts the candidate links by free bytes, then least recently used. | [ADR-0006](../04-adr/0006-storage-picker-most-free-space.md) |
| Keep file content out of the app's own storage | Each upload is one Drive file in the chosen linked account. The app keeps only the index. | [ADR-0007](../04-adr/0007-store-uploads-as-drive-files-in-linked-accounts.md) |
| Defence in depth on writes (security) | Origin check and double-submit token on every mutating route. Nonce-based CSP in production. | Not applicable: no separate ADR. See [section 8](08-crosscutting-concepts.md). |
| Small codebase | One `package.json`. Folders split by layer, not a monorepo. | Not applicable: no separate ADR. See [section 5](05-building-block-view.md). |
| Rate limits per user | A per-process map of timestamps. The code comment says to replace it with a shared store for several instances. | Not applicable: no ADR yet. Tracked as R-03 in [section 11](11-risks-and-technical-debt.md). |
| Quality checks in every change | CI runs the tests, the typecheck, the lint, a migration check, the builds and the audit. | Not applicable: no ADR. See [section 7](07-deployment-view.md). |

**Evidence:** `README.md`, `src/server/storage/picker.ts`, `src/lib/crypto.ts`,
`src/lib/auth.ts`, `src/server/auth/link-flow.ts`, `src/lib/csrf.ts`, `src/middleware.ts`,
`src/lib/rate-limit.ts`, `.github/workflows/ci.yml`, `package.json`

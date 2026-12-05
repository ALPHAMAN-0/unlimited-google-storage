# 4. Solution strategy

The strategy is one TypeScript codebase. It has a Next.js front end, server routes and a storage
engine. The database is PostgreSQL. Google does the file storage. Each strategic choice below is
linked to its decision record.

| Choice | What the code does | Why (source) | Decision record |
|--------|--------------------|--------------|-----------------|
| Full-stack Next.js App Router in TypeScript | Pages in `src/app`, API handlers in `src/app/api`. | One deployable unit. Route handlers can run Node code. (inferred) | [ADR-0002](../adr/0002-nextjs-app-router-full-stack.md) |
| PostgreSQL with Prisma, bytes as BigInt | Four models. Soft delete on files. Cascading deletes from users and links. | Relational data with unique keys. Sizes above 2^53 need BigInt. (`prisma/schema.prisma`) | [ADR-0003](../adr/0003-postgresql-with-prisma.md) |
| Two OAuth flows | NextAuth signs users in with `openid email profile` and a JWT session. A separate link flow asks for `drive.file`. | Drive access is granted only when the user links an account. (`docs/SECURITY.md`) | [ADR-0004](../adr/0004-split-sign-in-and-drive-link-flows.md) |
| Encrypt tokens at rest | AES-256-GCM with a 32-byte key from `TOKEN_ENCRYPTION_KEY`. | A database leak must not give Drive access. (`src/lib/crypto.ts`) | [ADR-0005](../adr/0005-aes-gcm-token-encryption.md) |
| Upload to the account with most free space | `pickTargetLink` sorts candidates by free bytes, then least recently used. | Pools the free space of all accounts. (`src/server/storage/picker.ts`) | [ADR-0006](../adr/0006-storage-picker-most-free-space.md) |
| Defence in depth on writes | Origin check and double-submit token on every mutating route. Nonce-based CSP. | OWASP-style layering. (`src/lib/csrf.ts`, `src/middleware.ts`) | Not applicable: no separate ADR. See [section 8](08-crosscutting-concepts.md). |
| Single app package, no monorepo | One `package.json`. Folders split by layer. | Small codebase. (`README.md`) | Not applicable: no separate ADR. See [section 5](05-building-block-view.md). |
| In-memory rate limits | A per-process map of timestamps. | Simple. The code comment says to swap it for Redis in multi-instance use. (`src/lib/rate-limit.ts`) | Not applicable: no ADR yet. Tracked as [R-03](11-risks-and-technical-debt.md). |

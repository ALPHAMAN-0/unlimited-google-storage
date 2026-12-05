# Architecture Decision Records

Format: Nygard style, from https://adr.github.io. See [template.md](template.md) to add one.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](0002-nextjs-app-router-full-stack.md) | Build the app as one Next.js App Router project | accepted | 2026-10-17 |
| [0003](0003-postgresql-with-prisma.md) | Store data in PostgreSQL through Prisma, with byte counts as BigInt | accepted | 2026-10-17 |
| [0004](0004-split-sign-in-and-drive-link-flows.md) | Split sign-in and Drive account linking into two OAuth flows | accepted | 2026-10-17 |
| [0005](0005-aes-gcm-token-encryption.md) | Encrypt Google tokens at rest with AES-256-GCM | accepted | 2026-10-17 |
| [0006](0006-storage-picker-most-free-space.md) | Send each upload to the linked account with the most free space | accepted | 2026-10-17 |

Rules:
- Never rewrite an accepted ADR. To change a decision, write a new ADR and mark the old one `superseded by ADR-NNNN`.
- The dates of ADRs 0002 to 0006 are the date of the v1.0.0 changelog entry, the earliest dated evidence in the repository. The original decision dates are unknown.

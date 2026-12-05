# 9. Architecture decisions

All decision records live in the [ADR folder](../adr/README.md). The format is Nygard style (see
[ADR-0001](../adr/0001-record-architecture-decisions.md)). The records were reconstructed from the
code on 2026-12-05. Their dates are the earliest dated evidence in the repository.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](../adr/0002-nextjs-app-router-full-stack.md) | Build the app as one Next.js App Router project | accepted | 2026-10-17 |
| [0003](../adr/0003-postgresql-with-prisma.md) | Store data in PostgreSQL through Prisma, with byte counts as BigInt | accepted | 2026-10-17 |
| [0004](../adr/0004-split-sign-in-and-drive-link-flows.md) | Split sign-in and Drive account linking into two OAuth flows | accepted | 2026-10-17 |
| [0005](../adr/0005-aes-gcm-token-encryption.md) | Encrypt Google tokens at rest with AES-256-GCM | accepted | 2026-10-17 |
| [0006](../adr/0006-storage-picker-most-free-space.md) | Send each upload to the linked account with the most free space | accepted | 2026-10-17 |

To add a decision, copy the [template](../adr/template.md), take the next number, and add a row
here and in the [ADR index](../adr/README.md).

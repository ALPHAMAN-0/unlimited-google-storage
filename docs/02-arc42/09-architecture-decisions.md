# 9. Architecture decisions

This section lists every architecture decision record. The records live in the
[ADR folder](../04-adr/README.md), in the MADR format. The first record
([ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md)) explains the format. The
records of ADR-0002 to ADR-0006 were reconstructed from the code on 2026-12-05 and converted to MADR
on 2026-12-06. ADR-0007 was added on 2026-12-06. Each record gives its earliest git evidence as its date.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-nextjs-app-router-full-stack.md) | Build the app as one Next.js App Router project | accepted | 2026-10-17 |
| [0003](../04-adr/0003-postgresql-with-prisma.md) | Store data in PostgreSQL through Prisma, with byte counts as BigInt | accepted | 2026-10-17 |
| [0004](../04-adr/0004-split-sign-in-and-drive-link-flows.md) | Split sign-in and Drive account linking into two OAuth flows | accepted | 2026-10-17 |
| [0005](../04-adr/0005-aes-gcm-token-encryption.md) | Encrypt Google tokens at rest with AES-256-GCM | accepted | 2026-10-17 |
| [0006](../04-adr/0006-storage-picker-most-free-space.md) | Send each upload to the linked account with the most free space | accepted | 2026-10-17 |
| [0007](../04-adr/0007-store-uploads-as-drive-files-in-linked-accounts.md) | Store uploaded files as Drive files in the linked Google accounts | accepted | 2026-10-17 |

To add a decision, copy the [template](../04-adr/template.md), take the next number, and add a row
here and in the [ADR index](../04-adr/README.md).

**Evidence:** `docs/04-adr/`

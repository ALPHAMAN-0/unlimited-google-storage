# Architecture Decision Records

This folder records the significant technical decisions of Unlimited Google Storage in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.
Start with the decision that describes the storage model, [ADR-0007](0007-store-uploads-as-drive-files-in-linked-accounts.md).

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-nextjs-app-router-full-stack.md) | Build the app as one Next.js App Router project | accepted | 2026-10-17 |
| [0003](0003-postgresql-with-prisma.md) | Store data in PostgreSQL through Prisma, with byte counts as BigInt | accepted | 2026-10-17 |
| [0004](0004-split-sign-in-and-drive-link-flows.md) | Split sign-in and Drive account linking into two OAuth flows | accepted | 2026-10-17 |
| [0005](0005-aes-gcm-token-encryption.md) | Encrypt Google tokens at rest with AES-256-GCM | accepted | 2026-10-17 |
| [0006](0006-storage-picker-most-free-space.md) | Send each upload to the linked account with the most free space | accepted | 2026-10-17 |
| [0007](0007-store-uploads-as-drive-files-in-linked-accounts.md) | Store uploaded files as Drive files in the linked Google accounts | accepted | 2026-10-17 |

The dates are the earliest git evidence for each decision, except ADR-0001, whose only evidence
is its own commit on 2026-12-05. The first records were written on 2026-12-05, and their earlier
dates were not known.

## Rules

* Never rewrite an accepted ADR. To change a decision, write a new ADR and set the old one's
  status to `superseded by ADR-NNNN`. The only other edit allowed is the status line.
* Never renumber or delete an ADR.
* The reasons for a decision are recorded with the decision. Reasons that the repository does
  not state are marked (inferred).

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`. Put it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is in `main`, and add a row to this table and to
   [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.

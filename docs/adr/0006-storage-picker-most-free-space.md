# ADR-0006: Send each upload to the linked account with the most free space

**Date**: 2026-10-17
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the earliest dated evidence (the v1.0.0 entry in `CHANGELOG.md`).

## Context
Each Google account has its own storage quota. The product promise is that the user gets the
sum of the free space in all linked accounts. Each file must sit whole inside one Drive account,
because the app creates one Drive file per upload. The app must also avoid filling one account first.

## Decision
`pickTargetLink` keeps only ACTIVE links that have not expired and have enough free bytes for the file. It
sorts them by free bytes, largest first. For a tie, it picks the least recently used link. If no link fits,
it throws `NoSpaceError`.

## Alternatives Considered
### Alternative 1: Round robin across accounts
- **Pros**: Simple. Spreads load evenly.
- **Cons**: Can pick a full account and fail, even when another has room.
- **Why not**: (inferred) The picker code sorts by free space and checks fit first.

### Alternative 2: Fill the first account, then the next
- **Pros**: Few accounts touched at a time.
- **Cons**: One account takes all the load and quota pressure.
- **Why not**: (inferred) Not described in the repo.

### Alternative 3: Split one file across several accounts
- **Pros**: Files larger than one account's free space could be stored.
- **Cons**: The app would need chunk maps, reassembly and more failure cases.
- **Why not**: (inferred) The uploader creates one Drive file per upload, and `File` has one `driveFileId`.

## Consequences
### Positive
- Free space is used evenly, as the README promises.
- The picker does no I/O: it takes the link list as input. `tests/unit/storage-picker.test.ts` covers it directly.

### Negative
- A file cannot be larger than the free space of the best single account.
- A new account with little free space rarely receives uploads until others fill.

### Risks
- The picker trusts the stored `storageUsed` value. A stale value can pick a full account. The value is refreshed by upload increments and by sync, not by every request (inferred from `src/server/storage/uploader.ts` and `src/server/storage/sync.ts`).
- Tie-breaking uses `lastUsedAt`, which is written only on upload.

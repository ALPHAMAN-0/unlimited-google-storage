---
status: accepted
date: 2026-10-17
decision-makers: project maintainers
---

# Send each upload to the linked account with the most free space

## Context and Problem Statement

Each Google account has its own storage quota. The product promise is that the user gets the sum
of the free space in all linked accounts. Each file must sit whole inside one Drive account,
because the app creates one Drive file per upload (see ADR-0007). The app must also avoid filling
one account before the others. Which linked account should receive each upload?

## Decision Drivers

* Use the free space of all linked accounts.
* Never choose an account that cannot hold the file.
* Spread the load and the quota pressure across accounts.

## Considered Options

* Pick the account with the most free bytes that fits the file, with least-recently-used tie-break (chosen)
* Round robin across accounts
* Fill the first account, then the next
* Split one file across several accounts

## Decision Outcome

Chosen option: "pick the account with the most free bytes that fits the file", because it uses the
free space of every account and never picks an account that is too small. `pickTargetLink` in
`src/server/storage/picker.ts` keeps only links that are `ACTIVE`, whose stored token expiry
(`expiresAt`) is in the future, and whose free bytes (`storageLimit` minus `storageUsed`) are at
least the file size. It sorts them by free bytes, largest first. For a tie, it picks the least
recently used link, and a link that was never used comes first. If links exist but none fits, it
throws `NoSpaceError`, which the upload route returns as 507. If the user has no active link, the
uploader raises the same error.

### Consequences

* Good, because free space is used evenly, as the README promises.
* Good, because the picker does no I/O: it takes the link list as input, and
  `tests/unit/storage-picker.test.ts` covers it directly.
* Bad, because a file cannot be larger than the free space of the best single account.
* Bad, because a new account with little free space receives few uploads until the others fill.
* Bad, because the picker trusts the stored `storageUsed` value, which is refreshed by upload
  increments and by quota sync, not on every request. A stale value can pick a full account.
  The `lastUsedAt` value is written only on upload (inferred from `src/server/storage/uploader.ts`
  and `src/server/storage/sync.ts`).
* Bad, because the picker reads the stored token expiry as a link expiry. A link whose access
  token expired since the last refresh is skipped. See R-16 in
  [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md).

### Confirmation

`tests/unit/storage-picker.test.ts` checks the most-free choice, the NoSpace error, the exclusion
of `REVOKED`, `ERROR` and expired links, and the tie-break.

## Pros and Cons of the Options

### Round robin across accounts

* Good, because it is simple and spreads the load evenly.
* Bad, because it can pick a full account and fail when another account has room (inferred).
* Neutral, because the picker code sorts by free space and checks fit first, so this option was not used.

### Fill the first account, then the next

* Good, because few accounts are touched at a time.
* Bad, because one account takes all the load and the quota pressure (inferred).
* Neutral, because the repository does not describe this option.

### Split one file across several accounts

* Good, because files larger than one account's free space could be stored.
* Bad, because the app would need chunk maps, reassembly and more failure cases (inferred).
* Neutral, because the uploader creates one Drive file per upload and `File` has one `driveFileId`.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/server/storage/picker.ts` (first added in commit `45edc11`, 2026-10-17),
`src/server/storage/uploader.ts`, `src/server/storage/sync.ts`, `tests/unit/storage-picker.test.ts`.
The original reasoning was not recorded; points marked (inferred) are reconstructed.

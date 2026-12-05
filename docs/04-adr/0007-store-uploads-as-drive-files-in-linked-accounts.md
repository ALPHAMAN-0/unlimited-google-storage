---
status: accepted
date: 2026-10-17
decision-makers: project maintainers
---

# Store uploaded files as Drive files in the linked Google accounts

## Context and Problem Statement

The product gives a user the free storage of several Google accounts that the user owns. The app
must store the uploaded bytes somewhere. The storage must be the users' own Drive space, and the
app must keep only an index of where each file lives. Where should the file bytes be stored?

## Decision Drivers

* Use the free space that each user already owns.
* Keep the app's own storage small, so that it stores no copy of the files.
* Keep Drive access as narrow as possible (`drive.file`, see ADR-0004).

## Considered Options

* Create one Drive file per upload in the chosen linked account, and keep an index in PostgreSQL (chosen)
* Store the bytes on the app's own server or in its database
* Upgrade one Google account to a larger plan

## Decision Outcome

Chosen option: "one Drive file per upload in the chosen linked account", because it pools the free
space the user already has and needs no byte storage of the app's own. The uploader in
`src/server/storage/uploader.ts` picks a linked account (ADR-0006), creates the Drive file with the
upload stream, and then writes a `File` row that holds the `driveFileId`, the name, the MIME type,
the size and the owner in one transaction. Downloads and deletes use the same `driveFileId`.

### Consequences

* Good, because the app keeps no copy of the file content after the upload.
* Good, because each file is visible only to the app, since the scope is `drive.file`.
* Bad, because one file cannot be larger than the free space of the best single account.
* Bad, because files stay in Drive after the user unlinks the account. The unlink route removes
  only the index rows (`src/app/api/links/[id]/route.ts`).
* Bad, because the upload passes through the app server, which handles every byte once. The
  upload route reads the form before it streams to Drive (see R-10 in
  [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).
* Bad, because the app depends on each account's Google quota and on the Drive API.

### Confirmation

`src/server/storage/uploader.ts` calls `drive.files.create` with the upload stream. The Drive client
comes from `getDriveClient` in `src/server/storage/drive-client.ts`, which also holds the delete
call (`trashFile`). `tests/integration/uploads.test.ts` tests the route with the uploader mocked. The uploader
itself has no automated test (see R-13).

## Pros and Cons of the Options

### Store the bytes on the app's own server or in its database

* Good, because the app controls the storage and its backups (inferred).
* Bad, because the operator pays for the storage and its growth (inferred).
* Bad, because it would hold user content that Drive already holds (inferred).
* Neutral, because the repository does not describe this option.

### Upgrade one Google account to a larger plan

* Good, because there is one account and one quota (inferred).
* Bad, because it does not use the free space of several accounts, which is the product promise
  (`README.md`).
* Neutral, because the repository does not describe this option.

## More Information

Backfilled on 2026-12-06 from the code. Evidence: `src/server/storage/uploader.ts` (first added in
commit `45edc11`, 2026-10-17), `src/server/storage/drive-client.ts`, `src/server/storage/downloader.ts`,
`README.md`, `prisma/schema.prisma` (the `File` model with `driveFileId`). The original reasoning was
not recorded; points marked (inferred) are reconstructed.

Related: [ADR-0004](0004-split-sign-in-and-drive-link-flows.md) for the scope,
[ADR-0006](0006-storage-picker-most-free-space.md) for the choice of account.

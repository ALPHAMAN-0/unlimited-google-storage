# C4 Level 4: Code, the core data model

This page shows the core data model: the four Prisma models and their relations. It is for
developers. The model is the source of truth for the database, and each field name matches
`prisma/schema.prisma`. Field types are shown in the simplified form used by the diagram.

```mermaid
classDiagram
    class User {
        +string id
        +string email
        +string name
        +DateTime createdAt
    }
    class GoogleLink {
        +string id
        +string googleUserId
        +string googleEmail
        +string accessToken encrypted
        +string refreshToken encrypted optional
        +DateTime expiresAt
        +BigInt storageUsed
        +BigInt storageLimit
        +LinkStatus status
    }
    class File {
        +string id
        +string driveFileId
        +string name
        +string mimeType
        +BigInt size
        +DateTime uploadedAt
        +DateTime deletedAt optional
    }
    class UploadJob {
        +string id
        +string fileName
        +BigInt fileSize
        +BigInt uploadedBytes
        +string sessionUri optional
        +UploadStatus status
    }
    User "1" --> "*" GoogleLink : links
    User "1" --> "*" File : owns
    GoogleLink "1" --> "*" File : stores
    User "1" --> "*" UploadJob : starts
    GoogleLink "1" --> "*" UploadJob : targets
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| User | Entity | Prisma model `User` | A signed-in person. Holds the sign-in profile. Unique on `email`. |
| GoogleLink | Entity | Prisma model `GoogleLink` | One linked Google account with its encrypted tokens and storage meter. Unique per user and Google account (`userId`, `googleUserId`). `googleEmail` is unique across all rows. |
| File | Entity | Prisma model `File` | An index row for one Drive file. Soft-deleted with `deletedAt`. `driveFileId` is unique. |
| UploadJob | Entity | Prisma model `UploadJob` | Resumable-upload state. The model exists, but no code path writes it (see FR-08). |
| LinkStatus | Enumeration | `ACTIVE`, `REVOKED`, `ERROR` | The state of a linked account. |
| UploadStatus | Enumeration | `PENDING`, `IN_PROGRESS`, `COMPLETED`, `FAILED` | The state of an upload job. |

## Relationships

| From | To | Description | Multiplicity | Delete rule |
|------|----|-------------|--------------|-------------|
| User | GoogleLink | Has linked accounts | 1 to many | Cascade |
| User | File | Owns files | 1 to many | Cascade |
| GoogleLink | File | Holds the Drive file | 1 to many | Cascade |
| User | UploadJob | Starts uploads | 1 to many | Cascade |
| GoogleLink | UploadJob | Targets an account | 1 to many | Cascade |

Bytes and quotas are `BigInt`, so they keep their precision above 2^53 (see ADR-0003).

**Evidence:** `prisma/schema.prisma`, `prisma/migrations/20261030170801_init/migration.sql`,
`src/server/storage/picker.ts`

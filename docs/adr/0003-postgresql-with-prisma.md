# ADR-0003: Store data in PostgreSQL through Prisma, with byte counts as BigInt

**Date**: 2026-10-17
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the earliest dated evidence (the v1.0.0 entry in `CHANGELOG.md`).

## Context
The app stores users, linked accounts, file index rows and upload jobs. It needs unique keys (one
Google account per user, one Drive file id per row), cascading deletes and indexes on user id.
File sizes can reach the 5 GiB to 5 TB range. A JavaScript `number` cannot hold every integer
above 2^53, so byte counts need a wider type.

## Decision
We store data in PostgreSQL and access it through the Prisma client. Sizes and quotas use
`BigInt` columns, which Prisma maps to Postgres `BIGINT`. The JSON API sends them as strings.

## Alternatives Considered
### Alternative 1: SQLite for local development
- **Pros**: No server to run. Simple setup.
- **Cons**: A different database from production. The schema says `postgresql`.
- **Why not**: The `.env.example` file mentions a SQLite override for local use, but `prisma/schema.prisma` fixes the provider to PostgreSQL. Local use therefore needs Postgres too (`docker-compose.yml` starts one).

### Alternative 2: Plain SQL driver without an ORM
- **Pros**: No generated client. Full control of queries.
- **Cons**: More code for typed access. More chance of injection mistakes.
- **Why not**: (inferred) The repo uses Prisma everywhere and `docs/SECURITY.md` credits it for avoiding SQL injection.

## Consequences
### Positive
- Relational constraints and cascades are in the schema, in `prisma/migrations`.
- Typed queries. Ownership filters are written in one place per route.
- CI checks that migrations match the schema (`.github/workflows/ci.yml`).

### Negative
- Clients must convert `BigInt` to strings before JSON serialisation.
- Prisma client generation runs during install and build.

### Risks
- The app runs with one Prisma client per process. Connection use grows with instances (inferred).
- The Docker runtime does not run migrations. See [R-05](../architecture/11-risks-and-technical-debt.md).

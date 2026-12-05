---
status: accepted
date: 2026-10-17
decision-makers: project maintainers
---

# Store data in PostgreSQL through Prisma, with byte counts as BigInt

## Context and Problem Statement

The app stores users, linked Google accounts, the index of uploaded files and upload-job rows.
It needs unique keys (one row per Google account per user, one row per Drive file id), cascading
deletes and an index on the user id. File sizes can reach the 5 GiB to 5 TB range. A JavaScript
`number` cannot hold every integer above 2^53, so byte counts need a wider type. Which data store
and access layer should the app use?

## Decision Drivers

* Relational data with unique keys and cascading deletes.
* Exact byte counts for files up to the multi-terabyte range.
* Typed queries and migrations tracked in the repository.

## Considered Options

* PostgreSQL with Prisma (chosen)
* SQLite for local development
* A plain SQL driver without an ORM

## Decision Outcome

Chosen option: "PostgreSQL with Prisma", because it fits the relational model, gives typed
queries and tracked migrations, and the schema fixes the provider to `postgresql`. Sizes and
quotas are `BigInt` columns, which Prisma maps to PostgreSQL `BIGINT`. The JSON API sends them as
strings.

### Consequences

* Good, because relational constraints and cascades are in the schema and in the migration
  `prisma/migrations/20261030170801_init/migration.sql`.
* Good, because queries are type-checked against `prisma/schema.prisma`.
* Good, because the CI database job checks that the migrations match the schema
  (`.github/workflows/ci.yml`).
* Bad, because clients must convert `BigInt` to strings before JSON serialisation
  (`src/app/api/files/route.ts`).
* Bad, because the Prisma client is generated during install and build
  (`postinstall` in `package.json`).

### Confirmation

`prisma/schema.prisma` sets `provider = "postgresql"`. All database access goes through
`@prisma/client` via `src/lib/prisma.ts`. The CI job "Database migrations" applies the migrations
to a PostgreSQL 16 service and runs `prisma migrate diff` against the schema.

## Pros and Cons of the Options

### SQLite for local development

* Good, because it needs no server to run.
* Bad, because it is a different database from production, and the schema says `postgresql`.
* Neutral, because `.env.example` mentions a SQLite override, but changing the provider is not
  supported by the schema as it is. Local use needs PostgreSQL too, and `docker-compose.yml`
  starts one.

### A plain SQL driver without an ORM

* Good, because there is no generated client and the queries are fully explicit.
* Bad, because typed access and migrations must be built by hand (inferred).
* Bad, because more code is needed to avoid SQL injection mistakes (inferred). `docs/SECURITY.md`
  credits Prisma with avoiding SQL injection.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`prisma/schema.prisma` (first added in commit `45edc11`, 2026-10-17),
`prisma/migrations/20261030170801_init/migration.sql`, `src/lib/prisma.ts`, `.env.example`,
`docker-compose.yml`. The original reasoning was not recorded; points marked (inferred) are
reconstructed.

Risks: the app creates one Prisma client per process, so connections grow with the number of
instances (inferred). The Docker runtime does not run migrations, although `docs/DEPLOY.md` says
it does (see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-05).

# C4 Deployment view, Unlimited Google Storage

This supplementary diagram shows where the containers run in the two documented setups: Vercel with
a managed PostgreSQL, and Docker Compose on one host. It is for developers and operators. It draws
only what the repository shows (`Dockerfile`, `docker-compose.yml`, `docs/DEPLOY.md`). The
Vercel Cron schedule is not in the repository.

```mermaid
flowchart TB
    subgraph build ["Image build [Deployment node: docker build of the Dockerfile]"]
        img["<b>App image</b><br/>[Artifact: Docker image, three stages on node:22-alpine]"]
    end
    subgraph vercel ["Vercel [Deployment node: serverless platform, recommended in docs/DEPLOY.md]"]
        webV["<b>Web App</b><br/>[Container: Next.js 15.5 on Node.js 22]"]
    end
    subgraph managed ["Managed PostgreSQL [Deployment node: Neon, Supabase or RDS, named in docs/DEPLOY.md]"]
        dbM[("<b>Database</b><br/>[Container: PostgreSQL 16]")]
    end
    subgraph dockerHost ["Docker host [Deployment node: Docker Compose, port 3000 and 5432]"]
        webD["<b>Web App</b><br/>[Container: image started with npx next start]"]
        dbD[("<b>Database</b><br/>[Container: postgres:16-alpine, named volume]")]
    end
    img -.->|"Is run as the app container<br/>[Docker]"| webD
    webV -->|"Connects with DATABASE_URL<br/>[PostgreSQL protocol]"| dbM
    webD -->|"Connects with DATABASE_URL<br/>[PostgreSQL protocol over the compose network]"| dbD

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4artifact fill:#ffffff,stroke:#438dd5,color:#000000,stroke-dasharray:3 3
    class webV,dbM,webD,dbD c4container
    class img c4artifact
    style vercel fill:none,stroke:#444444
    style managed fill:none,stroke:#444444
    style build fill:none,stroke:#444444
    style dockerHost fill:none,stroke:#444444
```

Legend for this diagram: the dashed box is the build artifact (the Docker image). The other boxes use
the same colours as the [legend](README.md#legend).

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| App image | Artifact | Docker image from `Dockerfile` | Built in three stages (deps, build, runtime). The runtime stage runs as the non-root user `app`, with a health check on `/api/health`. |
| Web App (Vercel) | Container instance | Next.js on Vercel | Recommended host. Needs the environment variables from the table below and a Vercel Cron job. |
| Database (managed) | Container instance | PostgreSQL 16 on Neon, Supabase or RDS (inferred from `docs/DEPLOY.md`) | Stores the data. Backed up by the provider. |
| Web App (Docker) | Container instance | The app image, started with `npx next start` | Serves on port 3000. Does not run migrations (see R-05). |
| Database (Docker) | Container instance | `postgres:16-alpine` with a named volume | Local or self-host database with a `pg_isready` health check. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| App image | Web App (Docker) | Runs as the app container | Docker |
| Web App (Vercel) | Database (managed) | Reads and writes rows | PostgreSQL protocol, `DATABASE_URL` |
| Web App (Docker) | Database (Docker) | Reads and writes rows, after the database is healthy | PostgreSQL protocol, `DATABASE_URL` |

The build stage of the Dockerfile copies the source, runs `prisma generate` and `npm run build`.
The runtime stage copies `.next`, `node_modules`, `package.json` and `prisma`. It also tries to copy
a `public` folder that is not in the repository (see R-04).

**Evidence:** `Dockerfile`, `docker-compose.yml`, `docs/DEPLOY.md`, `README.md`, `.github/workflows/ci.yml`

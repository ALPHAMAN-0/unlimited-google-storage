# C4 model

The C4 model (https://c4model.com, by Simon Brown) shows the architecture as a set of maps at
different zoom levels, from the whole system down to the code. These pages are the single source
for the diagrams. The [arc42 pages](../02-arc42/README.md) link here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The system as one box, its users and the external systems it talks to | Everyone |
| 2 | [Container](02-container.md) | The browser UI, the web app and the database, and how they talk | Technical people |
| 3 | [Component](03-component.md) | The main parts inside the web app: middleware, auth, storage engine, helpers | Developers |
| 4 | [Code](04-code.md) | The core data model (entities and relations), only where it helps | Developers |
| supplementary | [Deployment](05-deployment.md) | Where the containers run: Vercel, a managed PostgreSQL, Docker Compose | Developers, operators |

A container in C4 is anything that runs or stores data separately: a browser app, a server-side
web app, a database. It is not the same as a Docker container.

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and
   components) and a one-line responsibility.
2. Every arrow points one way and has a label: what it does, and the protocol or technology.
3. Every diagram has a heading that says its level and scope, and a page table of its elements
   and relationships.
4. At most about 15 to 20 elements per diagram. Larger areas are split.
5. The same names are used in every level, in arc42, in the ADRs and in the RTM. The names are
   listed in the element tables of levels 1 to 3.
6. Only what exists. Every element and arrow is backed by code, configuration or a deployment file.
   Platform behaviour that the code relies on is marked (inferred).

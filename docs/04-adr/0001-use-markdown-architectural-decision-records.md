---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the
current design were hard to recover. The decisions were visible only in code and in a few
documents such as `docs/SECURITY.md`. A new contributor had to read the code to learn why the
framework, the database, the OAuth flows and the token encryption were chosen. How should
decisions be recorded so that they stay next to the code and are easy to review?

## Decision Drivers

* A decision should be reviewed together with the change that makes it.
* A new contributor should find the reasons for the main choices in one folder.
* The format should be plain text that renders on GitHub and diffs cleanly.

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style records (the format of the first record, which this one replaces)
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the
repository, is reviewed with the code, and has a known structure that records the options and
the trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

`docs/04-adr/template.md` holds the blank MADR template and `docs/04-adr/README.md` lists every
record. The checker of the documentation skill verifies the MADR sections and the index. The
owner commits straight to `main`, so a new ADR goes in the same commit as the code change it
describes.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`docs/SECURITY.md`, the commit `0c3bc26` (2026-12-05), which added the first records. The
original reasoning was not recorded; points marked (inferred) are reconstructed.

This record replaces `0001-record-architecture-decisions.md`, the Nygard-format record of
2026-12-05, which had the same number. Its date was the day it was written, not the date of the
decision. The other records are listed in the [ADR index](README.md).

MADR format reference: https://adr.github.io/madr/

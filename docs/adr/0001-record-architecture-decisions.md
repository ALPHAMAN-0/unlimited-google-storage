# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the date this record was written.

## Context
The repository has several decisions that shape the system: the framework, the database, the
two OAuth flows, token encryption and the upload routing rule. Before this record, they were
visible only in code and in a few docs such as `docs/SECURITY.md`. A new contributor has to
read the code to learn why they were chosen.

## Decision
We record architecture decisions as ADRs in `docs/adr/`. Each file uses the Nygard format from
https://adr.github.io, with the sections Context, Decision, Alternatives Considered and
Consequences. Accepted ADRs are never rewritten. A change of decision gets a new ADR that
supersedes the old one.

## Alternatives Considered
### Alternative 1: Keep decisions only in code comments and docs
- **Pros**: No extra files. Decisions sit next to the code.
- **Cons**: No single list. Reasons are scattered and easy to lose when code changes.
- **Why not**: The existing comments do not cover the alternatives that were rejected. (inferred)

### Alternative 2: A wiki outside the repository
- **Pros**: Easy to edit in a browser.
- **Cons**: Drifts from the code. Not reviewed in pull requests.
- **Why not**: The project keeps docs in the repository, as `docs/README.md` states. (inferred)

## Consequences
### Positive
- Decisions are reviewed in the same pull request as the code.
- New contributors can find the reasons for the main choices in one folder.

### Negative
- Each significant change needs a short extra document.

### Risks
- Backfilled records may miss the real reasons. Each one marks what is inferred.

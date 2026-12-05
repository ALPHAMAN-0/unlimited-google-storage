# ADR-0004: Split sign-in and Drive account linking into two OAuth flows

**Date**: 2026-10-17
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the earliest dated evidence (the v1.0.0 entry in `CHANGELOG.md`).

## Context
A user signs in with one Google account and may link several more. Each linked account needs
Drive access, which is a sensitive permission. `docs/SECURITY.md` says the app must request only
what it needs. A sign-in should not ask for Drive access, and linking should happen only when the
user asks for it.

## Decision
Sign-in uses NextAuth with the Google provider and the scopes `openid email profile`. The session is a JWT
that carries the user id. Linking is a separate flow at the route /api/auth/link and its callback. It
requests `openid email` plus `drive.file`, and it stores the encrypted tokens on a `GoogleLink`
row. Both flows use the same Google client id and secret from the environment.

## Alternatives Considered
### Alternative 1: One OAuth flow that asks for Drive access at sign-in
- **Pros**: One consent screen. Simpler code.
- **Cons**: Every user grants Drive access before they link anything. The sign-in account would also become a storage account.
- **Why not**: (inferred) `src/lib/auth.ts` says the sign-in account is "intentionally minimal" and does not store tokens.

### Alternative 2: Database-backed NextAuth sessions
- **Pros**: Sessions can be revoked on the server.
- **Cons**: A database read on every request.
- **Why not**: `src/lib/auth.ts` chooses JWT to avoid that read. The trade-off is that forced sign-out is not supported.

## Consequences
### Positive
- Sign-in asks only for basic profile and email.
- Drive access is a separate, explicit step per account.
- The link state cookie is signed and single-use, so the callback cannot be replayed.

### Negative
- Two flows to maintain, with separate error handling.
- A JWT session stays valid for 30 days with no server-side revocation. See [R-08](../architecture/11-risks-and-technical-debt.md).

### Risks
- `src/server/auth/link-flow.ts` describes the link flow as "a separate OAuth client". The code uses the same client id and secret as sign-in. The comment is out of date. See [R-06](../architecture/11-risks-and-technical-debt.md).

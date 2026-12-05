---
status: accepted
date: 2026-10-17
decision-makers: project maintainers
---

# Split sign-in and Drive account linking into two OAuth flows

## Context and Problem Statement

A user signs in with one Google account and may link several more. Each linked account needs
Google Drive access, which is a sensitive permission. `docs/SECURITY.md` says the app must request
only what it needs. Signing in should not ask for Drive access, and linking should happen only
when the user asks for it. How should the sign-in and the Drive access be requested?

## Decision Drivers

* Request the narrowest Google scopes at each step.
* Drive access is granted only by an explicit user action.
* The sign-in account should not become a storage account.

## Considered Options

* Two OAuth flows: sign-in with `openid email profile`, and a separate link flow with `drive.file` (chosen)
* One OAuth flow that asks for Drive access at sign-in
* Database-backed NextAuth sessions, with the same two flows

## Decision Outcome

Chosen option: "two OAuth flows", because it asks for Drive access only when the user links an
account. Sign-in uses NextAuth with the Google provider and the scopes `openid email profile`,
and the session is a JWT that carries the user id. Linking is a separate flow at the route
`/api/auth/link` and its callback `/api/auth/callback/link`. It requests `openid email` and
`https://www.googleapis.com/auth/drive.file`, asks for offline access with `prompt=consent`, and
stores the encrypted tokens on a `GoogleLink` row. Both flows read the same Google client id and
secret from the environment (`GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`).

### Consequences

* Good, because sign-in asks only for the basic profile and email (`src/lib/auth.ts`).
* Good, because Drive access is a separate, explicit step for each account.
* Good, because the link state cookie is signed, expires after ten minutes and is cleared on
  every callback, so the callback cannot be replayed (`src/server/auth/link-flow.ts`).
* Bad, because two flows must be maintained, each with its own error handling.
* Bad, because a JWT session stays valid for 30 days with no server-side revocation. See
  [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-08.
* Bad, because the callback overwrites a stored refresh token with none when Google sends none.
  See R-11.

### Confirmation

`src/lib/auth.ts` sets `authorization.params.scope` to `openid email profile`, and
`buildAuthorizationUrl` in `src/server/auth/link-flow.ts` sets the link scope. The tests
`tests/unit/link-state.test.ts` cover the state cookie. The callback itself has no automated test.

## Pros and Cons of the Options

### One OAuth flow that asks for Drive access at sign-in

* Good, because there is one consent screen and less code.
* Bad, because every user grants Drive access before linking anything (inferred).
* Bad, because the sign-in account would also become a storage account (inferred).
* Neutral, because `src/lib/auth.ts` says the sign-in account is "intentionally minimal" and
  stores no tokens. This is the reason the option was not used.

### Database-backed NextAuth sessions

* Good, because sessions can be revoked on the server.
* Bad, because every request needs a database read.
* Neutral, because `src/lib/auth.ts` chooses JWT sessions to avoid that read. The trade-off is
  that forced sign-out is not supported.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/lib/auth.ts`, `src/server/auth/link-flow.ts` (first added in commit `45edc11`, 2026-10-17),
`src/app/api/auth/link/route.ts`, `src/app/api/auth/callback/link/route.ts`, `docs/SECURITY.md`.
The original reasoning was not recorded; points marked (inferred) are reconstructed.

Risks: `src/server/auth/link-flow.ts` describes the link flow as "a separate OAuth client". The
code reads the same client id and secret as sign-in, so the comment is out of date. See
[arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-06.

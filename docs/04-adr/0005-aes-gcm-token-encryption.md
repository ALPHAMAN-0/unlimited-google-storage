---
status: accepted
date: 2026-10-17
decision-makers: project maintainers
---

# Encrypt Google tokens at rest with AES-256-GCM

## Context and Problem Statement

OAuth access and refresh tokens are long-lived credentials. A refresh token gives ongoing Drive
access to one account. If the database leaks in plain text, an attacker keeps that access. The
key that protects the tokens must come from outside the database. How should the stored tokens be
protected?

## Decision Drivers

* A database dump alone must not give Drive access.
* The key must not be stored in the database.
* The scheme must detect tampering.

## Considered Options

* AES-256-GCM with a key from the environment (chosen)
* Plain-text tokens in the database
* A cloud key-management service or secret manager with envelope encryption
* Database-side encryption such as `pgcrypto`

## Decision Outcome

Chosen option: "AES-256-GCM with a key from the environment", because it protects a database dump
with a key that the database does not hold, and GCM authenticates the data. The access and refresh
tokens are encrypted before they are saved. The key is a 32-byte value in the environment variable
`TOKEN_ENCRYPTION_KEY`, encoded in base64. Each encryption uses a new random 12-byte IV. The stored
value is the base64 of IV, auth tag and ciphertext.

### Consequences

* Good, because a database dump alone does not expose the tokens.
* Good, because a tampered value fails to decrypt. `tests/unit/crypto.test.ts` checks this.
* Good, because the key is never written to the database.
* Bad, because losing or changing the key makes every stored token unreadable, and users must
  link their accounts again (`docs/DEPLOY.md` says to back the key up).
* Bad, because the code has one key and no rotation path. See
  [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-15.

### Confirmation

`src/lib/crypto.ts` implements `encrypt` and `decrypt` with `aes-256-gcm`, and the
`TOKEN_ENCRYPTION_KEY` check in `src/lib/env.ts` requires 32 decoded bytes. Unit tests in
`tests/unit/crypto.test.ts` cover round trips, random IVs, tampering and a missing key.

## Pros and Cons of the Options

### Plain-text tokens in the database

* Good, because there is no key to manage.
* Bad, because a database dump gives full Drive access.
* Rejected in the module header of `src/lib/crypto.ts`.

### A cloud key-management service or secret manager with envelope encryption

* Good, because keys can be rotated and audited by the platform.
* Bad, because it is one more service to set up and pay for (inferred).
* Neutral, because `docs/DEPLOY.md` suggests a secret manager only for storing the key. The code
  reads one key from the environment.

### Database-side encryption such as `pgcrypto`

* Good, because the encryption happens in the database.
* Bad, because the key would reach the database (inferred). The repository does not discuss this
  option.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/lib/crypto.ts` (first added in commit `45edc11`, 2026-10-17), `src/lib/env.ts`,
`tests/unit/crypto.test.ts`, `docs/DEPLOY.md`. The original reasoning was not recorded; points
marked (inferred) are reconstructed.

Risk: the key lives in the same environment as the app, so a server compromise exposes both
(see R-15 in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).

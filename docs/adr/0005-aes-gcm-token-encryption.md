# ADR-0005: Encrypt Google tokens at rest with AES-256-GCM

**Date**: 2026-10-17
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the earliest dated evidence (the v1.0.0 entry in `CHANGELOG.md`).

## Context
OAuth access and refresh tokens are long-lived credentials. A refresh token gives ongoing Drive
access to one account. If the database leaks in plain text, an attacker keeps that access.
`src/lib/crypto.ts` states this as its reason. The key must come from outside the database.

## Decision
We encrypt the access and refresh tokens with AES-256-GCM before they are saved. The key is a
32-byte value in the environment variable `TOKEN_ENCRYPTION_KEY`, base64-encoded. Each encryption uses a new
12-byte IV. The stored value is base64 of IV, auth tag and ciphertext.

## Alternatives Considered
### Alternative 1: Store tokens in plain text
- **Pros**: No key to manage.
- **Cons**: A database dump gives full Drive access.
- **Why not**: Rejected in the module header of `src/lib/crypto.ts`.

### Alternative 2: Cloud key management or a secret manager with envelope encryption
- **Pros**: Keys can be rotated and audited by the platform.
- **Cons**: One more service to set up and pay for.
- **Why not**: (inferred) `docs/DEPLOY.md` suggests a secret manager only for storing the key. The code reads one environment key.

### Alternative 3: Database-side encryption such as pgcrypto
- **Pros**: Encryption in the database.
- **Cons**: The key would reach the database.
- **Why not**: (inferred) Not discussed in the repo.

## Consequences
### Positive
- A database dump alone does not expose tokens.
- AES-GCM authenticates the data. A tampered value fails to decrypt (`tests/unit/crypto.test.ts`).
- The key is never written to the database.

### Negative
- Losing or changing the key makes every stored token unreadable. Users must link again.
- The code has one key and no rotation path. See [R-15](../architecture/11-risks-and-technical-debt.md).

### Risks
- The key lives in the same environment as the app. A server compromise exposes both.

# 10. Quality requirements

## Quality tree

```mermaid
flowchart TB
  root["Quality of Unlimited Google Storage"]
  root --> sec["Security"]
  root --> rel["Reliability"]
  root --> perf["Performance and capacity"]
  root --> maint["Maintainability"]
  sec --> s1["Token confidentiality"]
  sec --> s2["Request integrity CSRF and CSP"]
  sec --> s3["User isolation"]
  rel --> r1["Upload success"]
  rel --> r2["Recovery after network drop"]
  rel --> r3["Quota accuracy"]
  perf --> p1["Large file handling"]
  perf --> p2["Rate limits"]
  maint --> m1["Automated checks in CI"]
  maint --> m2["Docs match code"]
```

## Quality scenarios

Measures are taken from the code. Status shows whether the scenario holds in the code read.

| ID | Attribute | Scenario | Measure | Status |
|----|-----------|----------|---------|--------|
| QS-01 | Security | An attacker with a stolen database dump tries to use stored Google tokens. | Tokens are AES-256-GCM encrypted. The key is not in the database. | Met in code. Covered by `tests/unit/crypto.test.ts`. |
| QS-02 | Security | A cross-site form posts to a mutating route. | Origin check and token check both run. The request is refused with 403 before any database access. | Met in code. Covered by `tests/integration/api-guards.test.ts`. |
| QS-03 | Security | A user asks for another user's file id. | The route returns 404. The query filters by the signed-in user. | Met in code. Covered by `tests/integration/api-guards.test.ts`. |
| QS-04 | Security | Injected script runs on a production page. | The per-request nonce CSP blocks it. Headers are checked on the production build. | Met in code. Covered by `tests/e2e/csp-production.spec.ts`. |
| QS-05 | Security | A client sends a file larger than the cap. | Refused with 413 before any Drive call. | Met in code. Covered by `tests/integration/uploads.test.ts`. |
| QS-06 | Reliability | A Drive call fails during file delete. | The row is hidden at once. The Drive error is logged and ignored. No retry runs. | Partly met. No reconciliation exists. See [R-07](11-risks-and-technical-debt.md). |
| QS-07 | Reliability | The network drops during a large upload. | The upload resumes from the last byte. | Not met. The code uses a single request. See [R-02](11-risks-and-technical-debt.md). |
| QS-08 | Reliability | The database is down. | The health route returns 503 with status degraded. | Met in code. Not covered by a test. |
| QS-09 | Performance | A user sends many upload requests in ten minutes. | The 61st request in the window gets 429. | Met for one process. Not shared across instances. See [R-03](11-risks-and-technical-debt.md). |
| QS-10 | Performance | A user refreshes quota many times in a minute. | The seventh request in the window gets 429. | Met for one process. |
| QS-11 | Maintainability | A change re-adds the known malware payload. | The malware guard test fails the CI test job. | Met in code. Covered by `tests/unit/malware.test.ts`. |
| QS-12 | Maintainability | A migration is missing from the repository. | The database job fails when the schema and migrations differ. | Met in code. Covered by the database job in `.github/workflows/ci.yml`. |

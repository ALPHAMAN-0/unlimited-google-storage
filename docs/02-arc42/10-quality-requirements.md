# 10. Quality requirements

This section gives the quality tree and the quality scenarios. Each scenario is written as source,
stimulus and response. The measure comes from the code, and the status says whether the code meets it.
The requirement IDs point to the [RTM](../05-rtm/README.md).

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

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Security | An attacker with a stolen database dump tries to use the stored Google tokens. | Tokens are AES-256-GCM encrypted, and the key is not in the database. Met in code. Covered by `tests/unit/crypto.test.ts`. | [NFR-01](../05-rtm/README.md#non-functional-requirements) |
| QS-02 | Security | A cross-site form posts to a mutating route. | The origin check and the token check both run, and the request is refused with 403 before any database access. Met in code. Covered by `tests/integration/api-guards.test.ts`. | [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| QS-03 | Security | A user asks for another user's file id. | The route returns 404, because the query filters by the signed-in user. Met in code. Covered by `tests/integration/api-guards.test.ts`. | [FR-17](../05-rtm/README.md#functional-requirements) |
| QS-04 | Security | An injected script runs on a production page. | The per-request nonce CSP blocks it. Headers are checked on the production build. Met in code. Covered by `tests/e2e/csp-production.spec.ts`, which runs in the CI production job. | [NFR-03](../05-rtm/README.md#non-functional-requirements) |
| QS-05 | Security | A client sends a file larger than the cap. | Refused with 413 before any Drive call. Met in code. Covered by `tests/integration/uploads.test.ts`. | [FR-07](../05-rtm/README.md#functional-requirements) |
| QS-06 | Reliability | A Drive call fails during a file delete. | The row is hidden at once. The Drive error is logged and ignored, and no retry runs. Partly met. No reconciliation exists (R-07). | [FR-11](../05-rtm/README.md#functional-requirements) |
| QS-07 | Reliability | The network drops during a large upload. | The upload resumes from the last byte. Not met. The code sends the file in one request (R-02). | [FR-08](../05-rtm/README.md#functional-requirements) |
| QS-08 | Reliability | The database is down. | The health route returns 503 with status `degraded`. Met in code. No automated test covers it. | [FR-16](../05-rtm/README.md#functional-requirements) |
| QS-09 | Performance | A user sends many upload requests within ten minutes. | The 61st request in the window gets 429. Met for one process. Not shared across instances (R-03). Covered only by the limiter test `tests/unit/rate-limit.test.ts`. | [FR-15](../05-rtm/README.md#functional-requirements) |
| QS-10 | Performance | A user refreshes the quota many times in one minute. | The seventh request in the window gets 429. Met for one process. The route has no automated test. | [FR-15](../05-rtm/README.md#functional-requirements) |
| QS-11 | Maintainability | A change brings back the known malware payload. | The malware guard test fails the CI test job. Met in code. Covered by `tests/unit/malware.test.ts`. | [NFR-06](../05-rtm/README.md#non-functional-requirements) |
| QS-12 | Maintainability | A migration is missing from the repository. | The database job fails when the schema and the migrations differ. Met in code. Covered by the database job in `.github/workflows/ci.yml`. | [NFR-07](../05-rtm/README.md#non-functional-requirements) |
| QS-13 | Performance | A user downloads a multi-gigabyte file, and the app streams it without holding it in memory. | Not met. The download success path throws before the response is returned (R-01). The upload reads the whole form before it streams (R-10). | [NFR-08](../05-rtm/README.md#non-functional-requirements) |

**Evidence:** `tests/unit/`, `tests/integration/`, `tests/e2e/`, `.github/workflows/ci.yml`,
`src/middleware.ts`, `src/lib/rate-limit.ts`, `src/app/api/health/route.ts`,
`src/app/api/files/[id]/download/route.ts`, `src/app/api/uploads/route.ts`

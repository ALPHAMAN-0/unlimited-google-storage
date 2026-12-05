# 12. Glossary

This section defines the domain and technical terms used in the code and in these docs, in
alphabetical order.

| Term | Definition |
|------|------------|
| Access token | The short-lived Google token that the app sends with each API call. Stored encrypted in `GoogleLink.accessToken`. |
| ADR | Architecture decision record. One file per decision in [the ADR folder](../04-adr/README.md). |
| arc42 | The architecture documentation template used in this folder. |
| C4 model | The four-level diagram set (context, container, component, code) plus a deployment view. See [the C4 pages](../03-c4-model/README.md). |
| Cascade delete | A database rule. Deleting a user or a Google link also deletes its files and upload jobs. |
| CSP | Content-Security-Policy. The HTTP header that limits where scripts and styles may load from. |
| CSRF | Cross-site request forgery. The attack that the origin and token checks defend against. |
| Double-submit token | A CSRF pattern. The same random value is sent in an httpOnly cookie and in a request header, and the server checks that they match. |
| drive.file | The Google Drive OAuth scope that the app requests. It limits access to files the app created. |
| FR | Functional requirement. The IDs are in the [RTM](../05-rtm/README.md#functional-requirements). |
| GoogleLink | The database model for one linked Google account. Holds the encrypted tokens, the storage numbers and the status. |
| Health endpoint | The route `GET /api/health`. It reports whether the app can reach the database. |
| IDOR | Insecure direct object reference. A user reads another user's resource by changing an id. The app returns 404 for these. |
| JWT session | A session kept in a signed token in the browser. The app keeps no session table. |
| Link (linked account) | A Google account that the user has added to the pool. Not a URL link. |
| Link state cookie | The signed, ten-minute cookie that holds the state of one link attempt. It is cleared on use. |
| MADR | Markdown Architectural Decision Records. The format of the ADRs in this repository. |
| MAX_UPLOAD_BYTES | The environment variable for the largest file the app accepts. |
| NFR | Non-functional requirement. The IDs are in the [RTM](../05-rtm/README.md#non-functional-requirements). |
| Nonce | A random value made for one request. The CSP allows only the scripts that carry it. |
| Picker | The Storage Picker. It chooses the linked account for an upload. See `src/server/storage/picker.ts`. |
| Quota | The storage limit and the used bytes that Google reports for one account. Stored as `storageLimit` and `storageUsed`. |
| Quota sync | Reading the quota from Google for each linked account. Run by the sync endpoint or the scheduled cron endpoint. |
| Refresh token | The long-lived Google token that gets new access tokens. Stored encrypted in `GoogleLink.refreshToken`. |
| Resumable upload | An upload that can continue from the last confirmed byte after a dropped connection. Not implemented here (R-02). |
| RTM | Requirements traceability matrix. See [the matrix](../05-rtm/README.md). |
| Scheduler | The external caller that triggers the quota sync every ten minutes. Vercel Cron is the documented one. |
| Soft delete | Marking a row with `deletedAt` instead of removing it. Used for files. |
| TOKEN_ENCRYPTION_KEY | The environment variable with the 32-byte key for token encryption. |
| Upload job | A database model for resumable uploads. No code writes it (R-02). |

**Evidence:** `prisma/schema.prisma`, `src/lib/csrf.ts`, `src/lib/crypto.ts`, `src/lib/auth.ts`,
`src/server/auth/link-flow.ts`, `src/server/storage/picker.ts`, `src/server/storage/sync.ts`,
`src/app/api/cron/sync/route.ts`, `src/app/api/health/route.ts`

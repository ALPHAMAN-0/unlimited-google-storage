# 12. Glossary

| Term | Meaning in this repository |
|------|----------------------------|
| ADR | Architecture decision record. See [the ADR index](../adr/README.md). |
| arc42 | The architecture documentation template used in this folder. |
| Cascade delete | A database rule. Deleting a user or a Google link also deletes its files and upload jobs. |
| CSP | Content-Security-Policy. The HTTP header that limits where scripts and styles can load from. |
| CSRF | Cross-site request forgery. The attack these checks defend against. |
| Double-submit token | A CSRF pattern. The same random value is sent in an httpOnly cookie and in a request header. The server checks that they match. |
| drive.file | The Google Drive OAuth scope the app requests. It limits access to files the app created. |
| FR | Functional requirement. Used in the traceability matrix. |
| GoogleLink | The database model for one linked Google account. Holds encrypted tokens, storage numbers and status. |
| Health endpoint | The route that reports whether the app can reach the database. |
| IDOR | Insecure direct object reference. A user reads another user's resource by changing an id. The code returns 404 for these. |
| JWT session | A session stored in a signed token in the browser. The app keeps no session table. |
| Link (linked account) | A Google account the user has added to the pool. Not the same as a URL link. |
| Level 1 and level 2 | The two levels of the building block view in [section 5](05-building-block-view.md). |
| MAX_UPLOAD_BYTES | The environment variable for the largest file the app accepts. |
| NFR | Non-functional requirement. Used in the traceability matrix. |
| Nonce | A random value made for one request. The CSP allows only scripts that carry it. |
| Picker | The storage function that chooses the account for an upload. See `src/server/storage/picker.ts`. |
| Quota | The storage limit and used bytes Google reports for one account. Stored as `storageLimit` and `storageUsed`. |
| Resumable upload | An upload that can continue from the last confirmed byte after a dropped connection. Not implemented here. See [R-02](11-risks-and-technical-debt.md). |
| RTM | Requirements traceability matrix. See [the matrix](../requirements/traceability-matrix.md). |
| Soft delete | Marking a row with `deletedAt` instead of removing it. Used for files. |
| Sync | Reading quota from Google for each linked account. Run by the sync endpoint or the cron endpoint. |
| TOKEN_ENCRYPTION_KEY | The environment variable with the 32-byte key for token encryption. |
| Upload job | A database model meant for resumable uploads. Not written by the code read. See [R-02](11-risks-and-technical-debt.md). |

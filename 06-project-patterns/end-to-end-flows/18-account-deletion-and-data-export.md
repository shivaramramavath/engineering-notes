# End-to-End Flow 18: Account Deletion and Data Export

1. User triggers **Export Data** → `POST /me/export` returns `202 Accepted` + `jobId`; client polls with backoff until download link (presigned URL) is ready.
2. User triggers **Delete Account** → requires **step-up re-auth** → API immediately revokes all sessions/tokens/API keys, marks user `pending_deletion`, and enqueues async PII purge across tables/object storage via **Outbox**.

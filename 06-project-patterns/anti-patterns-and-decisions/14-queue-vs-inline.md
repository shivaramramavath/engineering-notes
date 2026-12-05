# Decision Guide: Queue vs Inline

- **Inline (Synchronous):** User needs the result immediately to proceed (login, payment authorization, stock reservation).
- **Queue / Redis Write-Behind (Asynchronous):** External emails/SMS, webhooks, search indexing, media processing, analytics, `last_seen`, view counts.

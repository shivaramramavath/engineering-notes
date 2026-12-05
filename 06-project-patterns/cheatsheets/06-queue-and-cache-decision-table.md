# Queue & Cache Decision Table

| Workload | Mechanism | Acceptable Loss? |
| :--- | :--- | :--- |
| **Order / Payment / Auth** | Synchronous ACID SQL + Outbox | **None** |
| **Emails / Webhooks / Media** | Outbox → Queue Worker + DLQ | **None** (at-least-once) |
| **View counts / `last_seen` / Analytics** | Redis Write-Behind (`HINCRBY` / `HSET`) + batch flush | **Seconds of delta** |
| **Presence / Typing / Rate Limits** | Redis TTL / Atomic Script | **Ephemeral** |
| **Hot Read Projections** | Cache-Aside (`DEL` on write + TTL jitter + single-flight) | **Bounded TTL staleness** |

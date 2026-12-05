# Outbox in the Same Transaction

> **Intent:** Persist domain state and the outbound event in **one local ACID transaction**, guaranteeing events are never lost on crash or emitted for rolled-back writes.

```sql
BEGIN;
INSERT INTO orders (id, user_id, total_cents) VALUES (:oid, :uid, :total);
INSERT INTO outbox (id, topic, payload, created_at) VALUES (:eid, 'order.placed', :json, CURRENT_TIMESTAMP);
COMMIT;
```
- Relay via **Polling Publisher** (`SKIP LOCKED`) or **CDC (Debezium)** to an **idempotent consumer**.
- See [Outbox & Inbox](../../consistency-and-concurrency/04-workflows/01-outbox-and-inbox.md).

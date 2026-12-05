# Inbox Table for Exactly-Once Effects

> **Intent:** Guarantee at-least-once webhooks or queue messages produce **at-most-once** database side effects by recording `message_id` in an `inbox` table inside the same ACID transaction.

```sql
CREATE TABLE inbox_messages (
    message_id TEXT PRIMARY KEY,
    received_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```
```pseudo
TRANSACTION
    inserted = CALL db.exec("INSERT INTO inbox_messages (message_id) VALUES (:id) ON CONFLICT DO NOTHING RETURNING message_id")
    IF inserted IS NULL
        COMMIT; RETURN ack("duplicate_ignored")
    END IF
    CALL applyBusinessEffect(payload)
COMMIT
```
- **Round trips:** 1 `INSERT` check + business write in 1 ACID transaction.

# Outbox and Inbox

- **Producer (Outbox):** `INSERT` business entity + `INSERT INTO outbox` in **1 ACID transaction**; relay asynchronously to broker.
- **Consumer (Inbox):** `INSERT INTO inbox (message_id) ON CONFLICT DO NOTHING RETURNING` + apply effect in **1 ACID transaction**.
- Together they deliver **at-least-once transport + effectively-once business state**.

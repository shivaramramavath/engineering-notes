# Anti-Pattern: Dual Writes

- **Symptom:** Writing to Primary DB and Kafka/Search/Email in two separate calls.
- **Failure:** Crash or timeout between writes causes lost events or ghost notifications.
- **Fix:** Write `outbox` row inside the same ACID DB transaction.

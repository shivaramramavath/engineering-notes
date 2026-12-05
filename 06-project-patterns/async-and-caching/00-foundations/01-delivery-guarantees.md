# Delivery Guarantees

- **At-Most-Once:** Fire-and-forget; may lose messages on crash (fine for non-critical telemetry).
- **At-Least-Once:** Broker/Outbox retries until ACKed; duplicates possible → pair with **Idempotent Consumer** (`inbox` table).
- **Effectively-Once:** At-least-once delivery + idempotent processing inside an ACID transaction.

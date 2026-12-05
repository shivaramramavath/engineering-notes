# At-Least-Once Delivery and Duplicates

> **Intent:** Design every webhook, queue consumer, and retryable endpoint assuming duplicates **will** arrive.

- Networks drop `200 OK` responses; brokers re-deliver unacknowledged messages after restarts.
- **Exactly-once end-to-end** is achieved by combining **At-Least-Once Delivery** + **Idempotent Consumer** (`inbox` table or `Idempotency-Key`).

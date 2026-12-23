# `src/infrastructure/messaging/` — Queues (BullMQ) & Event Bus

> Separates **background job queues** (command/task execution via BullMQ) from **domain/integration events** (pub/sub notifications).

```text
messaging/
├── messaging.module.ts
├── bullmq/                     # Or queues/ + processors/ + workers/
│   ├── queue.factory.ts        # Standardized BullMQ queue setup (defaultJobOptions, backoff, DLQ)
│   ├── queue.registry.ts       # Typed queue names & BullBoard/monitoring registration
│   ├── publishers/             # Enqueue typed jobs with idempotency jobId
│   ├── processors/             # Worker job handlers delegating to Application Use Cases
│   └── workers/                # Concurrency, rate limiting, and graceful worker shutdown
└── events/                     # Domain/integration event dispatcher (EventEmitter2 / Kafka / RabbitMQ)
```

## Queue vs. Event Distinction
- **Queue (`bullmq/`):** Point-to-point work ("send receipt email", "process webhook") with retries, exponential backoff, and dead-letter handling.
- **Event (`events/`):** Broadcast fact ("`UserCreatedEvent`") consumed independently by `notifications/`, `analytics/`, or `audit/` without coupling `users/` to those modules.

---

**Navigation:** [cache/](../cache/README.md) | [websocket/](../websocket/README.md)

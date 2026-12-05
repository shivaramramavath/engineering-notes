# Async & Caching Patterns (`async-and-caching/`)

> Queues, Outbox workers, Dead-Letter Queues, **Redis Write-Behind for non-urgent DB updates**, Stampede-safe Caching, and Realtime (Polling, SSE, WebSockets).

| Module | Topic | Link |
| :---: | :--- | :--- |
| `00` | Foundations (When to Defer Work, Delivery Guarantees, Store Choice) | [00-foundations/README.md](./00-foundations/README.md) |
| `01` | Queues & Workers (Outbox, Worker Loop, Backoff/DLQ, Idempotency, Graceful Shutdown) | [01-queues-and-workers/README.md](./01-queues-and-workers/README.md) |
| `02` | Write-Behind (Non-Urgent DB Updates via Redis, Batching, Reconciliation) | [02-write-behind/README.md](./02-write-behind/README.md) |
| `03` | Caching (Cache-Aside, Stampede/Single-Flight, Negative Cache, Keys, Layers) | [03-caching/README.md](./03-caching/README.md) |
| `04` | Realtime (Polling vs SSE vs WS, Fan-Out, Presence, Ack/Resume) | [04-realtime/README.md](./04-realtime/README.md) |

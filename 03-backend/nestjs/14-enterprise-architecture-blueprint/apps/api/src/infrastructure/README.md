# `src/infrastructure/` — Shared Technical Infrastructure

> Centralizes technical capabilities (MongoDB, Redis caching, BullMQ messaging, Socket.IO WebSockets, email, object storage, and observability) separated strictly by responsibility.

## Architectural Distinction (Never Mix These)
- **Database (`database/`):** Persistence connections, migrations, and transaction/Unit-of-Work coordination.
- **Cache (`cache/`):** Caching policies (`CacheAside`, `ReadThrough`, `WriteThrough`, `WriteBehind`), invalidation, and Redis client management.
- **Messaging (`messaging/`):** **Queues** (BullMQ job execution) and **Events** (domain/integration event pub/sub) — kept separate from caching and WebSockets.
- **WebSocket (`websocket/`):** Real-time bidirectional Socket.IO gateways, Redis scaling adapter, connection auth, and room/connection tracking.
- **Email / Storage / Observability:** Outbound provider adapters and telemetry (Pino, metrics, OpenTelemetry).

| Subfolder | Guide |
| :--- | :--- |
| `database/` | [database/README.md](./database/README.md) |
| `cache/` | [cache/README.md](./cache/README.md) |
| `messaging/` | [messaging/README.md](./messaging/README.md) |
| `websocket/` | [websocket/README.md](./websocket/README.md) |
| `email/` | [email/README.md](./email/README.md) |
| `storage/` | [storage/README.md](./storage/README.md) |
| `observability/` | [observability/README.md](./observability/README.md) |

---

**Navigation:** [Blueprint Home](../../../../README.md) | [modules/](../modules/README.md)

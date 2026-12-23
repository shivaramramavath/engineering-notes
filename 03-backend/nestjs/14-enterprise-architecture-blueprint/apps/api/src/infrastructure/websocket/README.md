# `src/infrastructure/websocket/` — Real-Time Socket.IO Infrastructure

> Provides scalable WebSocket transport, horizontal multi-instance fan-out, socket authentication, and connection state tracking.

```text
websocket/
├── websocket.module.ts
├── adapters/                   # Socket.IO Redis Pub/Sub / Streams adapter for multi-pod scaling
├── authentication/             # JWT handshake verification before joining user/org rooms
└── connection-manager.ts       # Maps userId <-> socketIds, tracks presence & room memberships
```

**Rule:** Feature gateways (e.g., `modules/users/presentation/websocket/users.gateway.ts`) handle feature events and delegate to Application Use Cases, while `infrastructure/websocket/` handles shared connection plumbing.

---

**Navigation:** [messaging/](../messaging/README.md) | [email/](../email/README.md)

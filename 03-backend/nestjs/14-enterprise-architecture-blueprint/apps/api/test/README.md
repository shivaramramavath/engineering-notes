# `test/` — Testing Strategy Across Layers

> Mirrors the Clean Architecture boundaries so fast unit tests dominate and slower integration/E2E tests validate real wiring.

```text
test/
├── unit/          # Pure Domain entities/VOs & Application use cases using in-memory Port fakes (ms)
├── integration/   # Infrastructure adapters tested against real MongoDB / Redis / BullMQ (Testcontainers)
├── e2e/           # Full HTTP/WS API flows via configure-app.ts + Supertest
└── fixtures/      # Deterministic factories & builders for entities, DTOs, and test payloads
```

| Layer Tested | Test Type | Dependencies |
| :--- | :--- | :--- |
| `domain/` & `application/` | Unit | Zero DB/Redis/NestJS; mock/fake `*Port` interfaces |
| `infrastructure/` | Integration | Real MongoDB, Redis, BullMQ containers |
| `presentation/` + `AppModule` | E2E | Full Nest app configured via `bootstrap/configure-app.ts` |

---

**Navigation:** [apps/api/](../README.md) | [Blueprint Home](../../../README.md)

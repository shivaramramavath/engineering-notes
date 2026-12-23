# NestJS Enterprise Architecture Blueprint (Modular Monolith + Clean / Hexagonal)

> Reference folder structure and layer-by-layer guide for a large NestJS application using **Feature-Based Modular Architecture**, **Clean / Hexagonal Architecture (Ports & Adapters)**, and **Dependency Inversion (SOLID)**. **100% Markdown-only** — every directory below contains a `README.md` explaining its exact responsibilities, boundaries, and TypeScript/NestJS patterns.

---

## 1. Architectural Goals

- **Scalable as features grow:** New domains (`auth/`, `users/`, `organizations/`, `notifications/`, `payments/`) live in isolated feature modules.
- **Maintainable:** Clear separation between business rules (`domain/`), workflows (`application/`), external tech (`infrastructure/`), and transport (`presentation/`).
- **Testable without databases or external services:** Domain entities and Application use cases depend only on TypeScript interfaces (Ports), so unit tests run in milliseconds with in-memory fakes.
- **Extensible via DI & interfaces:** Swap MongoDB for PostgreSQL or Redis for another cache without touching a single line of business logic.
- **Microservice-ready Modular Monolith:** Start as a single deployable with strict module boundaries; extract any module later by replacing in-process calls with network adapters.
- **Team-friendly:** Multiple developers work independently inside separate feature modules without merge conflicts in giant god services.

---

## 2. Dependency Flow Rule (The Core Invariant)

```mermaid
flowchart TD
    P["Presentation Layer (HTTP / WS / Consumers)"] --> A["Application Layer (Use Cases & Ports)"]
    A --> D["Domain Layer (Entities / VOs / Rules)"]
    I["Infrastructure Layer (Mongo / Redis / BullMQ)"] --> A
    I --> D
    EXT["MongoDB / Redis / External APIs"] --> I
```

- **Domain** has **zero** imports from NestJS, Mongoose, `ioredis`, or BullMQ.
- **Application** depends on Domain abstractions and defines **Ports** (interfaces + `Symbol` DI tokens).
- **Infrastructure** implements Application/Domain Ports (Adapters). Dependency arrows point **inward**, never outward from Domain/Application to concrete infrastructure.
- **Presentation** parses/validates transport input and invokes Application Use Cases — never business rules or direct DB queries.

---

## 3. Navigable Blueprint Directory Map

Browse each folder's `README.md` for detailed responsibilities, rules, and TypeScript interface/DI sketches:

| Path | Responsibility | Guide |
| :--- | :--- | :--- |
| `apps/api/` | Application root (`src/` + `test/` layout) | [apps/api/README.md](./apps/api/README.md) |
| `apps/api/src/bootstrap/` | App factory, global pipes/filters/Swagger, graceful shutdown | [bootstrap/README.md](./apps/api/src/bootstrap/README.md) |
| `apps/api/src/config/` | Typed config namespaces & startup env validation | [config/README.md](./apps/api/src/config/README.md) |
| `apps/api/src/health/` | Readiness/liveness health checks (MongoDB, Redis, queues) | [health/README.md](./apps/api/src/health/README.md) |
| `apps/api/src/modules/` | Isolated business feature modules (`auth`, `users`, `payments`, …) | [modules/README.md](./apps/api/src/modules/README.md) |
| `.../modules/users/` | Full Clean/Hexagonal feature template + DI wiring | [users/README.md](./apps/api/src/modules/users/README.md) |
| `.../users/domain/` | Entities, Value Objects, Domain Services, Events, Exceptions | [users/domain/README.md](./apps/api/src/modules/users/domain/README.md) |
| `.../users/application/` | Use Cases (1 per operation), Ports (`*Port`), DI tokens, DTOs | [users/application/README.md](./apps/api/src/modules/users/application/README.md) |
| `.../users/infrastructure/` | MongoDB repository, Redis cache adapter, event publisher | [users/infrastructure/README.md](./apps/api/src/modules/users/infrastructure/README.md) |
| `.../users/presentation/` | HTTP controllers, request/response DTOs, WS gateways, consumers | [users/presentation/README.md](./apps/api/src/modules/users/presentation/README.md) |
| `apps/api/src/infrastructure/` | Shared technical adapters (DB, Cache, Messaging, WS, Email, Storage, Obs) | [infrastructure/README.md](./apps/api/src/infrastructure/README.md) |
| `.../infrastructure/database/` | MongoDB connection factory, transactions/UoW, migrations | [database/README.md](./apps/api/src/infrastructure/database/README.md) |
| `.../infrastructure/cache/` | Redis client & caching strategies (Cache-Aside, Read/Write-Through, Write-Behind) | [cache/README.md](./apps/api/src/infrastructure/cache/README.md) |
| `.../infrastructure/messaging/` | BullMQ queues/workers/processors + domain/integration event bus | [messaging/README.md](./apps/api/src/infrastructure/messaging/README.md) |
| `.../infrastructure/websocket/` | Socket.IO module, Redis adapter, WS auth, connection manager | [websocket/README.md](./apps/api/src/infrastructure/websocket/README.md) |
| `.../infrastructure/email/` | Transactional email adapter & port | [email/README.md](./apps/api/src/infrastructure/email/README.md) |
| `.../infrastructure/storage/` | Object/blob storage adapter (S3/MinIO) | [storage/README.md](./apps/api/src/infrastructure/storage/README.md) |
| `.../infrastructure/observability/` | Pino structured logging, metrics, OpenTelemetry tracing | [observability/README.md](./apps/api/src/infrastructure/observability/README.md) |
| `apps/api/src/shared/` | Strictly minimal cross-cutting primitives (`domain`, `application`, `common`, `kernel`) | [shared/README.md](./apps/api/src/shared/README.md) |
| `apps/api/test/` | Unit, integration, E2E suites, and fixtures | [test/README.md](./apps/api/test/README.md) |

---

## 4. Design Patterns Used (Only When Needed)

| Pattern | Where to Use |
| :--- | :--- |
| **Repository** | Database abstraction (`UserRepositoryPort` -> `MongoUserRepository`) |
| **Factory** | Complex entity/aggregate or connection creation |
| **Strategy** | Interchangeable caching (`CacheAside`, `WriteThrough`) or auth strategies |
| **Adapter** | Wrapping external APIs, email, storage, or payment gateways |
| **Observer** | Domain events (`UserCreatedEvent`) decoupled via event publisher ports |
| **Builder** | Complex query or configuration objects |
| **Decorator** | Logging, caching, or instrumentation around use cases/ports |
| **Dependency Injection** | Binding `Symbol` ports to concrete adapters in `*.module.ts` |
| **CQRS** | Separating complex read projections from write commands |
| **Specification** | Reusable, composable business validation rules |
| **Unit of Work** | Coordinating multi-repository transactions where supported |

---

## 5. Recommended Tech Stack & Implementation Order

| Component | Technology |
| :--- | :--- |
| **Backend Framework** | NestJS 11+ (Modular Monolith, Hexagonal + Clean Architecture) |
| **Database / Cache** | MongoDB + Mongoose / Redis + `ioredis` |
| **Background Jobs / Real-Time** | BullMQ / Socket.IO |
| **Validation / Logging / Auth** | Zod or `class-validator` / Pino / JWT + Refresh Token |
| **Docs / Testing / Monitoring** | Swagger (OpenAPI) / Jest (or Vitest) / OpenTelemetry |

**Incremental Build Order:**
1. Bootstrap & centralized config validation -> 2. Modular structure & DI -> 3. Domain entities & value objects -> 4. Application use cases & ports -> 5. Repository & DB adapters -> 6. AuthN/AuthZ -> 7. Global exception filters & Pino logging -> 8. Redis caching & invalidation -> 9. BullMQ publishers/processors/workers -> 10. WebSocket gateways -> 11. Integration & E2E tests -> 12. Docker, CI/CD & deployment.

**Predictable Feature Workflow:**  
`New Feature → Domain → Application → Interfaces (Ports) → Infrastructure Adapters → Presentation → Module Registration`

---

**Navigation:** [NestJS Track Home](../README.md) | [NestJS Architecture Module](../08-architecture-and-patterns/01-architecture/README.md)

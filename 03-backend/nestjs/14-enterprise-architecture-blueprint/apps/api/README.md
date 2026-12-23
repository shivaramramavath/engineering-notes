# `apps/api/` — Application Root

> Top-level layout of a deployable NestJS backend service inside a monorepo (`apps/api/`).

```text
apps/api/
├── src/
│   ├── main.ts            # Thin process entrypoint calling bootstrap/app.factory.ts
│   ├── app.module.ts      # Root module composing Config, Health, Infrastructure, and Feature Modules
│   ├── bootstrap/         # App creation, global pipes/filters/Swagger, graceful shutdown
│   ├── config/            # Typed configuration namespaces & startup env validation
│   ├── modules/           # Business feature modules (auth, users, organizations, payments, ...)
│   ├── infrastructure/    # Shared technical capabilities (MongoDB, Redis, BullMQ, Socket.IO, ...)
│   ├── shared/            # Minimal cross-cutting domain/application/common/kernel primitives
│   └── health/            # Readiness & liveness probes
└── test/                  # Unit, integration, E2E test suites, and shared fixtures
```

## Entrypoint Responsibilities
- **`main.ts`:** Must stay minimal (~15–25 lines). Delegates app instantiation to `bootstrap/app.factory.ts`, global middleware/pipes/CORS/Swagger to `bootstrap/configure-app.ts`, and signal hooks to `bootstrap/shutdown.ts`.
- **`app.module.ts`:** Wires `ConfigModule`, shared `Infrastructure` modules, `HealthModule`, and all business `modules/*`. Contains **zero** business logic.

---

**Navigation:** [Blueprint Home](../../README.md) | [bootstrap/](./src/bootstrap/README.md) | [test/](./test/README.md)

# `src/bootstrap/` — Application Bootstrap & Shutdown

> Keeps `main.ts` clean by separating NestJS instance creation, HTTP/global configuration, and graceful shutdown lifecycle hooks.

## Files & Responsibilities

| File | Responsibility |
| :--- | :--- |
| `app.factory.ts` | Creates the `INestApplication` instance (`NestFactory.create(AppModule, { bufferLogs: true })`), attaches the Pino logger, and returns the app ready for configuration or testing. |
| `configure-app.ts` | Registers global `ValidationPipe` (`whitelist: true`, `transform: true`), global exception filters, response/logging interceptors, CORS, Helmet, API versioning, and Swagger/OpenAPI setup. Also reused by E2E tests so test apps match production behavior. |
| `shutdown.ts` | Enables `app.enableShutdownHooks()` and coordinates graceful drain on `SIGTERM`/`SIGINT` (closing HTTP listeners, flushing OpenTelemetry/logs, disconnecting Redis/BullMQ/MongoDB). |

---

**Navigation:** [apps/api/](../../README.md) | [config/](../config/README.md)

# `src/config/` — Centralized & Validated Configuration

> Validates all environment variables at startup (fail-fast) and exposes strongly typed configuration objects instead of scattering `process.env.*` across the codebase.

## Files & Responsibilities

| File | Responsibility |
| :--- | :--- |
| `env.validation.ts` | Zod or Joi schema validating required env vars (`NODE_ENV`, `PORT`, `MONGO_URI`, `REDIS_URL`, `JWT_SECRET`, etc.) before any module initializes. |
| `configuration.ts` | Root config loader mapping raw env vars into structured objects. |
| `database.config.ts` | `registerAs('database', ...)` namespace for MongoDB URI, pool size, and timeouts. |
| `redis.config.ts` | `registerAs('redis', ...)` namespace for Redis host/port/TLS/key prefix. |
| `auth.config.ts` | `registerAs('auth', ...)` namespace for JWT secrets, access/refresh TTLs, and issuer. |
| `config.module.ts` | Global NestJS module importing `@nestjs/config` with `validate` and all config namespaces. |

## Rule
Never read `process.env` inside domain, application, or presentation classes. Always inject typed config via `ConfigService` or `@Inject(databaseConfig.KEY)`.

---

**Navigation:** [bootstrap/](../bootstrap/README.md) | [health/](../health/README.md)

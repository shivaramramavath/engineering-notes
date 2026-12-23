# `src/health/` — Liveness & Readiness Probes

> Exposes `/health` endpoints for Kubernetes, load balancers, and uptime monitors.

## Files & Responsibilities

| File | Responsibility |
| :--- | :--- |
| `health.module.ts` | Imports `@nestjs/terminus` and injects infrastructure health indicators (`database.health.ts`, `redis.health.ts`, queue/disk indicators). |
| `health.controller.ts` | Exposes `/health/live` (process alive, no external deps) and `/health/ready` (verifies MongoDB, Redis, and critical dependencies before receiving traffic). |

---

**Navigation:** [config/](../config/README.md) | [modules/](../modules/README.md)

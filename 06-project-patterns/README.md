# Project Patterns (`06-project-patterns/`)

> **A language-neutral, concept + pseudocode pattern library for real-world backend and frontend engineering** — built around **One-Database-Hit** atomicity, **Idempotency**, **Interfaces (Ports & Adapters)**, and **End-to-End Flows**.

---

## Signature Philosophy

1. **Concept + Pseudocode Only**: Every pattern is expressed in language-neutral `pseudo`, portable `sql`, `redis`, and `mermaid` — zero framework lock-in, zero runnable boilerplate.
2. **One Database Hit**: Replace multi-step *check-then-act* (`SELECT` then `INSERT`) with single-statement atomic SQL/store operations (`INSERT ... ON CONFLICT DO NOTHING RETURNING`, `UPDATE ... WHERE version = :v RETURNING`, `DELETE ... RETURNING`) backed by real constraints.
3. **Non-Urgent Writes via Redis / Queue**: View counters, last-seen timestamps, analytics, feeds, and notifications write to Redis or a Redis-backed queue first and flush to the primary DB asynchronously.
4. **Frontend ↔ Backend Contract Symmetry**: Every frontend mutation, optimistic update, or single-flight token refresh pairs explicitly with the backend status codes (`409`, `412`, `428`, `429`), `Idempotency-Key`, and `version` fields it relies on.

---

## Pattern Families

| Family | Focus | Link |
| :--- | :--- | :--- |
| **Auth** | Passwords, tokens, sessions, MFA/passkeys, OAuth 2.1, RBAC, hardening, lifecycle | [auth/README.md](./auth/README.md) |
| **Data Access** | One-database-hit creates, expression updates, `SKIP LOCKED`, keyset pagination, dialect notes | [data-access/README.md](./data-access/README.md) |
| **Consistency & Concurrency** | Race catalogue, idempotency keys, locking, rate limits, quotas, Sagas & Outbox | [consistency-and-concurrency/README.md](./consistency-and-concurrency/README.md) |
| **API Patterns** | Ports/layers, RFC 9457 errors, conflict semantics (`409`/`412`/`428`), webhooks, cross-cutting | [api-patterns/README.md](./api-patterns/README.md) |
| **Async & Caching** | Outbox queues, DLQs, Redis write-behind, stampede protection, SSE/WebSockets | [async-and-caching/README.md](./async-and-caching/README.md) |
| **Frontend** | Server vs client state, UI state machines, SWR/cancellation, optimistic updates, SPA auth | [frontend/README.md](./frontend/README.md) |
| **End-to-End Flows** | 19 full-stack flows (Browser → API → DB → Redis → Queue) | [end-to-end-flows/README.md](./end-to-end-flows/README.md) |
| **Anti-Patterns & Decisions** | Common production bugs + 5 architectural decision guides | [anti-patterns-and-decisions/README.md](./anti-patterns-and-decisions/README.md) |
| **Interview** | Q&As and system/LLD design cases | [interview/README.md](./interview/README.md) |
| **Cheatsheets** | One-page SQL, idempotency, race, HTTP conflict, and frontend checklists | [cheatsheets/README.md](./cheatsheets/README.md) |

---

## Quick Navigation
- [Full Note Index](./INDEX.md)
- [Learning Roadmaps](./ROADMAP.md)
- [Glossary](./GLOSSARY.md)
- [Conventions](./PP_CONVENTIONS.md)
- [Contributing](./CONTRIBUTING.md)

---

## Cross-Track Links
- Abstract GoF & Distributed Patterns: [08-solid-design-patterns](../08-solid-design-patterns/README.md)
- SQL Fundamentals: [01-languages/sql](../01-languages/sql/README.md)
- Backend Implementations: [FastAPI](../03-backend/fastapi/README.md) | [NestJS](../03-backend/nestjs/README.md) | [Spring Boot](../03-backend/spring-boot/README.md) | [Node.js](../03-backend/nodejs/README.md)
- Frontend Implementations: [React](../02-frontend/reactjs/README.md) | [Next.js](../02-frontend/nextjs/README.md)

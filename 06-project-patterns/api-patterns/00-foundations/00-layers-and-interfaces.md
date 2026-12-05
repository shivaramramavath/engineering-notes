# Layers and Interfaces (Controller, Service, Repository Ports)

> **Intent:** Isolate HTTP transport, domain orchestration, and database queries behind explicit port interfaces so business rules remain testable and storage-agnostic without sacrificing single-hit SQL performance.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Backend |
| **Prerequisites** | [API Patterns Index](../README.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite), Redis, In-Memory Test Doubles |
| **Estimated Time** | 25–30 min |
| **Status** | Complete |

---

## Table of Contents
- [1. Problem](#1-problem)
- [2. The Naive Approach (and Why It Fails)](#2-the-naive-approach-and-why-it-fails)
- [3. Forces and Constraints](#3-forces-and-constraints)
- [4. The Pattern](#4-the-pattern)
- [5. Pseudocode & JavaScript Implementation](#5-pseudocode--javascript-implementation)
- [6. Sequence Diagram](#6-sequence-diagram)
- [7. Data Model & Constraints Required](#7-data-model--constraints-required)
- [8. Trace Tables (Naive vs Fixed)](#8-trace-tables-naive-vs-fixed)
- [9. Round Trips, Locks & Consistency Level](#9-round-trips-locks--consistency-level)
- [10. Failure Modes & Edge Cases](#10-failure-modes--edge-cases)
- [11. Security & Privacy Notes](#11-security--privacy-notes)
- [12. Datastore Variants](#12-datastore-variants)
- [13. Test Checklist](#13-test-checklist)
- [14. When NOT to Use It](#14-when-not-to-use-it)
- [15. Related Patterns](#15-related-patterns)
- [16. Interview Questions](#16-interview-questions)
- [17. Exercises](#17-exercises)
- [18. Summary](#18-summary)
- [19. Further Reading](#19-further-reading)

---

## 1. Problem
In fast-growing backend codebases, HTTP route handlers frequently start as 20-line functions that parse `req.body`, run SQL queries directly against a connection pool, call Stripe or an email provider, and return `res.status(200).json(row)`. Within months, that handler grows into a 300-line "fat controller" where HTTP status codes, SQL transactions, business invariants, and third-party retries are tangled together.

When this happens:
- **Unit testing requires booting a live database and HTTP server**, slowing CI suites from milliseconds to minutes.
- **Reusing a use case** (e.g., triggering the same order cancellation from an HTTP endpoint, a webhook handler, and a background CLI worker) forces copy-pasting business logic across entrypoints.
- **Schema refactors leak into HTTP responses** because raw database rows are returned directly to clients.

## 2. The Naive Approach (and Why It Fails)
```js
// Naive: Fat controller mixing HTTP parsing, business rules, SQL, and side effects
export async function registerUserHandler(req, res, db) {
  const { email, password } = req.body;
  if (!email || !password) return res.status(400).json({ error: "Missing fields" });

  // Extra round trip: check-then-act race condition
  const existing = await db.query("SELECT id FROM users WHERE email = $1", [email]);
  if (existing.rows.length > 0) {
    return res.status(409).json({ error: "Email already taken" });
  }

  const hash = await hashPassword(password);
  const inserted = await db.query(
    "INSERT INTO users (email, password_hash, created_at) VALUES ($1, $2, NOW()) RETURNING *",
    [email, hash]
  );

  // Leaks password_hash and mixes transport with persistence!
  return res.status(201).json(inserted.rows[0]);
}
```
**Why it fails:**
1. **Check-then-act race & extra round trip:** Two concurrent requests for the same email both pass the `SELECT`, then one crashes with an unhandled `23505` unique violation `500` error.
2. **Untestable without Postgres:** You cannot test the duplicate-email or clock logic without a live SQL database.
3. **Zero transport reuse:** A background job or gRPC handler cannot call `registerUserHandler` without faking Express `req`/`res` objects.
4. **Leaks persistence internals:** `RETURNING *` serializes `password_hash` straight into the HTTP response.

## 3. Forces and Constraints
- **Dependency Direction:** Inner business rules (Service) must never import HTTP frameworks (`express`, `fastify`) or SQL drivers (`pg`, `mysql2`). Dependencies point inward toward port interfaces.
- **Single-Hit Persistence:** Abstraction must not devolve into a generic CRUD repository (`findByEmail` + `save`) that forces multiple round trips and reintroduces check-then-act races. Port methods must represent atomic use-case operations (e.g., `createIfAbsent`).
- **Explicit Result Types:** Services should return structured `Result` objects (`ok: true/false`, typed error codes) rather than throwing HTTP-specific exceptions (`Http409Error`).
- **Deterministic Side Effects:** Time (`Clock`) and async dispatch (`Queue`) must be injected as ports so tests run deterministically without `sleep()` or real brokers.

## 4. The Pattern
Split every backend vertical slice into three distinct layers connected by **Ports (Interfaces)** and **Adapters**:

1. **Controller (Transport Adapter):** Parses HTTP/RPC input, validates schema at the boundary, invokes the Service, and maps the Service's `Result` to an HTTP status code + Response DTO. **Zero SQL.**
2. **Service (Use Case):** Pure application/domain orchestration. Depends only on abstract port interfaces (`UserRepository`, `Queue`, `Clock`, `PasswordHasher`) injected via constructor or parameter object.
3. **Repository (Persistence Adapter):** Implements the `UserRepository` port using single-round-trip SQL/store queries (`INSERT ... ON CONFLICT DO NOTHING RETURNING ...`), translating driver errors into domain outcomes.

```mermaid
flowchart LR
    HTTP["HTTP Request"] --> Ctrl["Controller (Transport Adapter)"]
    Ctrl -->|"Validated Command"| Svc["Service (Use Case)"]
    Svc -->|"Result / Domain Error"| Ctrl
    Ctrl -->|"Status + Response DTO"| Resp["HTTP Response"]
    Svc -->|"Port: UserRepository"| Repo["PostgresUserRepository (Adapter)"]
    Svc -->|"Port: Queue"| Q["OutboxQueueAdapter"]
    Svc -->|"Port: Clock"| Clk["SystemClockAdapter"]
    Repo -->|"1-Hit Atomic SQL"| DB[("PostgreSQL")]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
INTERFACE UserRepository
    FUNCTION insertUserIfAbsent(email, passwordHash, createdAt) -> Result<UserRecord, "EMAIL_EXISTS">
END INTERFACE

INTERFACE Queue
    FUNCTION enqueue(topic, payload) -> void
END INTERFACE

INTERFACE Clock
    FUNCTION now() -> Timestamp
END INTERFACE

FUNCTION registerUser(deps, command) -> Result<UserSummary, DomainError>
    normalizedEmail = lowercase(trim(command.email))
    passwordHash = deps.hasher.hash(command.password)
    now = deps.clock.now()

    repoResult = deps.userRepo.insertUserIfAbsent(normalizedEmail, passwordHash, now)
    IF NOT repoResult.ok THEN
        RETURN Err(code: "EMAIL_CONFLICT", message: "Account already exists")
    END IF

    deps.queue.enqueue("user.registered", { userId: repoResult.value.id, at: now })
    RETURN Ok({ id: repoResult.value.id, email: repoResult.value.email, createdAt: repoResult.value.createdAt })
END FUNCTION
```

### Clean JavaScript Implementation
```js
// --- 1. SERVICE LAYER (Zero HTTP, Zero SQL) ---
export class UserRegistrationService {
  /**
   * @param {{
   *   userRepo: { insertIfAbsent: (args: { email: string, passwordHash: string, createdAt: Date }) => Promise<{ ok: true, user: { id: string, email: string, createdAt: Date } } | { ok: false, reason: "EMAIL_EXISTS" }> },
   *   hasher: { hash: (plain: string) => Promise<string> },
   *   queue: { enqueue: (topic: string, payload: object) => Promise<void> },
   *   clock: { now: () => Date }
   * }} deps
   */
  constructor({ userRepo, hasher, queue, clock }) {
    this.userRepo = userRepo;
    this.hasher = hasher;
    this.queue = queue;
    this.clock = clock;
  }

  async register({ email, password }) {
    const normalizedEmail = email.trim().toLowerCase();
    const passwordHash = await this.hasher.hash(password);
    const createdAt = this.clock.now();

    const outcome = await this.userRepo.insertIfAbsent({
      email: normalizedEmail,
      passwordHash,
      createdAt,
    });

    if (!outcome.ok) {
      return { ok: false, error: { code: "EMAIL_CONFLICT", detail: "Email is already registered." } };
    }

    await this.queue.enqueue("user.registered", {
      userId: outcome.user.id,
      occurredAt: createdAt.toISOString(),
    });

    return {
      ok: true,
      value: {
        id: outcome.user.id,
        email: outcome.user.email,
        createdAt: outcome.user.createdAt.toISOString(),
      },
    };
  }
}

// --- 2. CONTROLLER LAYER (Transport Adapter: HTTP <-> Service) ---
export function makeRegisterUserController(registrationService) {
  return async function handleRegisterUser(req, res) {
    const { email, password } = req.validatedBody; // Produced by Validation Boundary
    const result = await registrationService.register({ email, password });

    if (!result.ok) {
      return res.status(409).json({
        type: "https://api.example.com/errors/email-conflict",
        title: "Email already registered",
        status: 409,
        detail: result.error.detail,
      });
    }

    return res.status(201).json({ data: result.value });
  };
}

// --- 3. REPOSITORY ADAPTER (1-Hit SQL Implementation of UserRepository Port) ---
export class PostgresUserRepository {
  constructor(pool) {
    this.pool = pool;
  }

  async insertIfAbsent({ email, passwordHash, createdAt }) {
    const sql = `
      INSERT INTO users (email, password_hash, created_at)
      VALUES ($1, $2, $3)
      ON CONFLICT (email) DO NOTHING
      RETURNING id, email, created_at
    `;
    const { rows } = await this.pool.query(sql, [email, passwordHash, createdAt]);
    if (rows.length === 0) {
      return { ok: false, reason: "EMAIL_EXISTS" };
    }
    return {
      ok: true,
      user: {
        id: rows[0].id,
        email: rows[0].email,
        createdAt: rows[0].created_at,
      },
    };
  }
}
```

### Step-by-Step Explanation
1. **Explicit Port Contract (`UserRegistrationService`):** The service receives `userRepo`, `hasher`, `queue`, and `clock` through dependency injection. It never knows whether `userRepo` talks to PostgreSQL, SQLite, or an in-memory `Map`.
2. **Result Object Instead of HTTP Exceptions:** Returning `{ ok: false, error: { code: "EMAIL_CONFLICT" } }` decouples domain outcomes from HTTP `409`. A CLI or gRPC adapter can map `"EMAIL_CONFLICT"` to an exit code or `ALREADY_EXISTS` status.
3. **Single-Hit Repository Method (`insertIfAbsent`):** Rather than exposing generic `findByEmail()` + `insert()`, the port exposes an atomic `insertIfAbsent()` method implemented with `ON CONFLICT (email) DO NOTHING RETURNING ...`.
4. **Thin Controller:** `handleRegisterUser` reads `req.validatedBody`, calls `registrationService.register`, and maps the result to `201` or `409` Problem Details. It contains zero SQL and zero business rules.
5. **Safe Projection:** `PostgresUserRepository` uses an explicit `RETURNING id, email, created_at` column list, ensuring `password_hash` never leaves the persistence adapter.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant Ctrl as Controller (HTTP)
    participant Svc as UserRegistrationService
    participant Repo as PostgresUserRepository
    participant DB as PostgreSQL
    participant Q as Queue Port

    C->>Ctrl: POST /v1/users { email, password }
    Ctrl->>Svc: register({ email, password })
    Svc->>Svc: normalize email + hash password + clock.now()
    Svc->>Repo: insertIfAbsent({ email, passwordHash, createdAt })
    Repo->>DB: INSERT ... ON CONFLICT (email) DO NOTHING RETURNING id, email, created_at
    DB-->>Repo: 1 row (or 0 rows on conflict)
    Repo-->>Svc: { ok: true, user } or { ok: false, reason: "EMAIL_EXISTS" }
    alt ok === true
        Svc->>Q: enqueue("user.registered", { userId })
        Svc-->>Ctrl: { ok: true, value: userDto }
        Ctrl-->>C: 201 Created + UserDTO
    else ok === false
        Svc-->>Ctrl: { ok: false, error: EMAIL_CONFLICT }
        Ctrl-->>C: 409 Conflict (application/problem+json)
    end
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE users (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email         TEXT NOT NULL,
    password_hash TEXT NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT uq_users_email UNIQUE (email)
);

-- Functional index if case-insensitive uniqueness is enforced at DB level too:
CREATE UNIQUE INDEX idx_users_lower_email ON users (LOWER(email));
```
- The `UNIQUE (email)` constraint is what makes `PostgresUserRepository.insertIfAbsent` atomic in 1 round trip without a prior `SELECT`.

## 8. Trace Tables (Naive vs Fixed)
**Naive (Fat Controller with `SELECT` then `INSERT`):**
| Step | Request A (`a@x.com`) | Request B (`a@x.com`) | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT` -> 0 rows | — | `{}` | A proceeds |
| 2 | — | `SELECT` -> 0 rows | `{}` | B proceeds (stale read!) |
| 3 | `INSERT` -> succeeds | — | `{ a@x.com }` | A returns `201` (with `password_hash` leaked!) |
| 4 | — | `INSERT` -> unique violation | `{ a@x.com }` | B crashes with unhandled `500` |

**Fixed (Layered Service + 1-Hit Atomic Port):**
| Step | Request A (`a@x.com`) | Request B (`a@x.com`) | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `insertIfAbsent` -> `INSERT ... ON CONFLICT DO NOTHING` | — | `{ a@x.com }` | DB returns 1 row; A gets `{ ok: true }` -> `201` |
| 2 | — | `insertIfAbsent` -> `INSERT ... ON CONFLICT DO NOTHING` | `{ a@x.com }` | DB waits on index lock, returns 0 rows; B gets `{ ok: false }` -> `409` |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 2 DB round trips (`SELECT` + `INSERT`) + unsafe race window.
- **Fixed round trips:** 1 DB round trip (`INSERT ... ON CONFLICT DO NOTHING RETURNING`).
- **Locking / Isolation:** Row/index-level unique constraint lock during the `INSERT` statement; safe under default `READ COMMITTED`.
- **Consistency:** Strong consistency for user uniqueness; eventual consistency for downstream `user.registered` queue consumers (pair with transactional outbox if queue enqueue must be atomic with user creation).

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Queue unavailable after DB insert** | User exists in DB, but `user.registered` event is never queued. | Implement `Queue` port via a Transactional Outbox inside the same DB transaction, or return `201` and reconcile via background sweeper. |
| **Leaky repository port (`save(entity)`)** | Generic ORM `save()` encourages `find()` + `save()` in the service, reintroducing 2-round-trip races. | Design narrow, use-case-specific port methods (`insertIfAbsent`, `debitIfSufficientBalance`). |
| **Transport types in Service** | Service reads `req.headers` or throws `HttpException(409)`. | Pass plain JS objects into Services and return typed `Result` objects; map to HTTP in Controllers only. |
| **DB driver timeout** | `pool.query` rejects with `ETIMEDOUT` or `57014`. | Catch infrastructure errors in global error middleware and return `503` / `500` Problem Details without exposing SQL text. |

## 11. Security & Privacy Notes
- **No `SELECT *` / `RETURNING *`:** Always project explicit safe columns in the Repository Adapter so `password_hash`, `mfa_secret`, or internal flags never cross into the Service or Controller.
- **Normalize before persisting:** Email normalization (`trim().toLowerCase()`) happens inside the Service before calling `userRepo`, preventing duplicate accounts via casing (`User@x.com` vs `user@x.com`).
- **Log hygiene:** Never log raw `password` or `passwordHash` in Service or Repository error handlers.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT ... ON CONFLICT (email) DO NOTHING RETURNING id, email, created_at` | `RETURNING` returns 0 rows on conflict—check `rows.length === 0`. |
| **MySQL** | `INSERT IGNORE INTO users ...` followed by `ROW_COUNT()` or catch `ER_DUP_ENTRY` (`1062`). | `INSERT IGNORE` also silences non-unique warnings (`NOT NULL`); catching `ER_DUP_ENTRY` is safer. |
| **SQLite** | `INSERT INTO users ... ON CONFLICT(email) DO NOTHING RETURNING id, email, created_at` | Supported since SQLite 3.35+; `RETURNING` yields empty array on conflict. |
| **Redis** | `SET user:email:<email> <id> NX` or Lua script | Volatile unless AOF `fsync=always`; use SQL as system of record for accounts. |
| **MongoDB** | `insertOne()` catching `E11000` duplicate key error on unique index | Requires unique index created upfront (`createIndex({ email: 1 }, { unique: true })`). |
| **DynamoDB** | `PutItem` with `ConditionExpression: "attribute_not_exists(email)"` | Throws `ConditionalCheckFailedException` on duplicate; catch and return `{ ok: false }`. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Service unit test (happy path) | In-memory `userRepo`, fake `Clock` (`2026-01-01T00:00:00Z`), spy `Queue` | Returns `{ ok: true }`, `queue.enqueue` called once with deterministic timestamp, 0 DB needed. |
| Service unit test (duplicate email) | Stub `userRepo.insertIfAbsent` returning `{ ok: false, reason: "EMAIL_EXISTS" }` | Returns `{ ok: false, error: { code: "EMAIL_CONFLICT" } }`; `queue.enqueue` NOT called. |
| Repository integration test | Real PostgreSQL/SQLite instance with `UNIQUE(email)` | Two concurrent `Promise.all` calls for same email: 1 returns `ok: true`, 1 returns `ok: false`. |
| Controller contract test | Mock `registrationService` returning `EMAIL_CONFLICT` | HTTP `409` with `Content-Type: application/problem+json` and no `password_hash`. |

## 14. When NOT to Use It
- **Trivial read-only BFF / health checks:** A `/healthz` or `/metrics` endpoint does not need a Controller + Service + Repository abstraction; a direct handler checking `pool.query("SELECT 1")` is clearer.
- **Throwaway prototypes or scripts:** One-off migration scripts do not benefit from port/adapter ceremony.
- **Over-abstracted CRUD pass-throughs:** If a Service literally does `return this.repo.getById(id)` for 30 endpoints with zero domain rules, consider CQRS-lite where read controllers call a read-only query object directly while write paths keep full Service + Port isolation.

## 15. Related Patterns
- [Request Validation Boundary](./01-request-validation-boundary.md)
- [DTO vs Domain vs Persistence Models](./02-dto-vs-domain-vs-persistence-models.md)
- [Error Contract and Problem Details](./03-error-contract-and-problem-details.md)
- [Enqueue via Outbox](../../async-and-caching/01-queues-and-workers/00-enqueue-via-outbox.md)

## 16. Interview Questions
<details>
<summary>1. Why shouldn't a Repository interface expose generic `findByEmail()` and `save()` methods?</summary>
Generic `find()` + `save()` forces the Service to perform a check-then-act sequence across two database round trips. Under concurrency, two requests both see no existing row and race to insert. Instead, Repository ports should expose atomic, use-case-aligned operations like `insertIfAbsent()` or `debitIfSufficient()` that execute in a single DB round trip.
</details>

<details>
<summary>2. How does injecting a `Clock` port improve backend reliability?</summary>
Hardcoding `new Date()` or SQL `NOW()` inside business logic makes expiration, rate-limit windows, and token-TTL tests flaky or dependent on `setTimeout`. Injecting a `Clock` port lets unit tests freeze or advance time deterministically in microseconds.
</details>

<details>
<summary>3. Should Services throw HTTP status exceptions like `NotFoundError(404)` or `ConflictError(409)`?</summary>
No. Services should be transport-agnostic and return typed `Result` objects or domain errors (e.g., `EMAIL_CONFLICT`, `INSUFFICIENT_STOCK`). The Controller adapter is responsible for translating domain outcomes into HTTP status codes (`409`), gRPC codes (`ALREADY_EXISTS`), or CLI exit codes.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Design an In-Memory `UserRepository` Test Double</summary>

```js
export class InMemoryUserRepository {
  constructor() {
    this.byEmail = new Map();
    this.seq = 1;
  }

  async insertIfAbsent({ email, passwordHash, createdAt }) {
    if (this.byEmail.has(email)) {
      return { ok: false, reason: "EMAIL_EXISTS" };
    }
    const user = { id: `usr_${this.seq++}`, email, passwordHash, createdAt };
    this.byEmail.set(email, user);
    return { ok: true, user: { id: user.id, email: user.email, createdAt: user.createdAt } };
  }
}
```
</details>

## 18. Summary
- **Controllers** handle transport (parse, validate, map `Result` to HTTP status + DTO) and contain **zero SQL**.
- **Services** orchestrate domain rules using injected **Port interfaces** (`Repository`, `Queue`, `Clock`) and return transport-agnostic `Result` values.
- **Repositories** implement ports with **single-round-trip atomic SQL** and explicit column projections.
- Keep port methods use-case-specific so abstraction never forces extra round trips or race conditions.

## 19. Further Reading
- [Hexagonal Architecture (Alistair Cockburn)](https://alistair.cockburn.us/hexagonal-architecture/)
- [PostgreSQL INSERT ... ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html)

---

**Navigation:** [Previous: —](—) | [Section Index](./README.md) | [Next: Request Validation Boundary](./01-request-validation-boundary.md)

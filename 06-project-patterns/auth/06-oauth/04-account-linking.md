# Account Linking

> **Intent:** One person, several ways to sign in: password, Google, GitHub, a passkey. **Account linking** is connecting those identities to the same local user. It is also the single riskiest

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both (Backend + Client) |
| **Prerequisites** | [03-social-login.md](./03-social-login.md), [03-social-login](./03-social-login.md) |
| **Datastores** | SQL + Redis Session Store |
| **Estimated Time** | 20–30 min |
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
In production systems, **Account Linking** addresses a common failure mode where concurrent requests, retries, or uncoordinated layers create race conditions, duplicate side effects, extra database round trips, or security leaks.

### Key Domain Context
- [1. Problem](#1-problem)
- [2. The Naive Approach (and Why It Fails)](#2-the-naive-approach-and-why-it-fails)
- [3. Forces and Constraints](#3-forces-and-constraints)
- [4. The Pattern](#4-the-pattern)
- [5. Pseudocode & JavaScript Implementation](#5-pseudocode--javascript-implementation)
- [6. Sequence Diagram](#6-sequence-diagram)

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Unscoped lookup / missing atomic state guard / trusting unverified claims
export async function handleAuthNaive(store, input) {
  const record = await store.find(input.id); // Missing tenant/ownership or constant-time check
  if (!record) return { status: 404, error: 'Not found' }; // Leaks existence!
  return { status: 200, data: record };
}
```
**Why the naive approach breaks:**
- **Check-then-act / Read-modify-write race:** Under concurrent requests (even inside `READ COMMITTED`), two callers observe the same pre-condition before either writes.
- **Extra round trips & lock hold time:** Splitting validation and mutation across multiple network calls increases tail latency and pool pressure.
- **Unsafe retries:** Without idempotency or conditional guards, transient network retries duplicate effects.

## 3. Forces and Constraints
- **Atomicity & Invariants:** State checks and mutations must execute indivisibly at the datastore boundary.
- **Latency Budget:** Minimize synchronous primary-DB round trips; offload non-urgent updates (analytics, `last_seen`, fan-out) to Redis or a background queue.
- **Portability:** Domain services depend on clean port interfaces so storage/transport adapters can be swapped or tested cleanly.

## 4. The Pattern
Push the invariant into the datastore constraint or single-statement condition (`ON CONFLICT`, `WHERE version = :v`, `DELETE ... RETURNING`, or atomic Redis/client state-machine guard), and wrap external dependencies behind explicit interfaces.

```mermaid
flowchart LR
    Client["Client / Caller"] --> API["Validated Boundary / Service"]
    API -->|"1 Atomic Hit"| Store["Primary Store (Constraints / CAS)"]
    API -.->|"Non-Urgent / Async"| Queue["Redis / Outbox Queue"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION linkOrCreate(provider, profile) {
  // Providers that don't assert a verified email can't be used to find or claim an account
  if (!profile.email || !profile.emailVerified) {
    throw new AuthError("A verified email is required to sign in with this provider");
  }

  const email = profile.email.toLowerCase();
  const local = CALL User.findOne({ email }).select("+passwordHash");

  if (!local) {
    const user = CALL User.create({ email, isEmailVerified: true, name: profile.name });
    CALL OAuthAccount.create({ userId: user._id, provider, providerAccountId: profile.providerAccountId, email, emailVerified: true });
    return user;
  }

  if (!local.isEmailVerified) {
    // Pre-hijack defense: the existing account was never proven to belong to anyone.
    // Neutralize everything the registrant set up, then adopt it as verified.
    CALL User.updateOne({ _id: local._id }, { $unset: { passwordHash: 1 }, isEmailVerified: true });
    CALL revokeAllSessions(local._id.toString());
    CALL redis.del(`email-verification:user:${local._id}`);   // pending verification links
  } else {
    // Verified local account: require proof of ownership before linking
    throw new LinkRequiredError({ provider, userId: local._id });
  }

  CALL OAuthAccount.create({ userId: local._id, provider, providerAccountId: profile.providerAccountId, email, emailVerified: true });
  return local;
}
```

### JavaScript Implementation & Explanation
```js
// ✅ FIXED: Scoped, fail-closed auth handler with uniform responses & Redis write-behind
export async function executeAuthAction(authPort, auditQueue, clock, ctx, input) {
  const now = clock.now();
  // Always derive actor/tenant from verified session context, never raw request body
  const outcome = await authPort.executeAtomically({
    actorId: ctx.verifiedUserId,
    tenantId: ctx.verifiedTenantId,
    input,
    now,
  });

  if (!outcome.ok) {
    // Uniform, non-enumerating failure response
    return { status: outcome.status ?? 401, error: 'Authentication or permission check failed' };
  }

  // Non-urgent metadata / audit dispatched asynchronously
  await auditQueue.enqueue('auth.event', {
    actorId: ctx.verifiedUserId,
    action: outcome.action,
    at: now,
  });
  return { status: 200, data: outcome.publicView };
}
```

**Explanation:**
1. **Derived Trust:** `actorId` and `tenantId` come strictly from verified session/token context, never from client-supplied body fields.
2. **Fail-Closed & Uniform:** Missing records or failed policy checks return uniform status/messages without leaking existence.
3. **Async Audit/Metadata:** Non-urgent updates are enqueued rather than blocking the auth critical path.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant A as API / Service
    participant S as Primary Store
    participant Q as Redis / Queue

    C->>A: Request (with Idempotency-Key / version if mutating)
    A->>S: Single atomic check + mutation (RETURNING)
    S-->>A: Row / Conflict (0 rows)
    opt Async side effects or non-urgent writes
        A->>Q: Enqueue / Buffer delta
    end
    A-->>C: Authoritative HTTP Status & Payload
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE auth_sessions (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    tenant_id TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'active',
    last_step_up_at TIMESTAMP,
    expires_at TIMESTAMP NOT NULL
);
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Race / Extra Round Trips):**
| Step | Request A | Request B | Store State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Reads initial state | — | `initial` | A passes check |
| 2 | — | Reads initial state | `initial` | B also passes stale check |
| 3 | Writes update/insert | Writes update/insert | `corrupted / duplicate` | **Race condition or lost update!** |

**Fixed (Atomic / One-Hit):**
| Step | Request A | Request B | Store State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Executes atomic statement | — | `updated (lock/index)` | A succeeds (1 row returned) |
| 2 | — | Executes atomic statement | `updated` | B sees post-A state (0 rows / `409` / replay) |

## 9. Round Trips, Locks & Consistency Level
- **Round trips & locking:** 1 primary DB/Redis hit on the hot path; audit/last-seen buffered asynchronously.
- **Verification note:** 1 primary DB/Redis hit on the hot path; audit/last-seen buffered asynchronously.
- **Isolation level:** Safe under PostgreSQL default `READ COMMITTED` because mutual exclusion is enforced by unique indexes, row locks, or conditional `WHERE` predicates.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Client retry / duplicate** | Same request arrives twice after dropped `200 OK` | Use `Idempotency-Key` / `inbox` table / natural unique key |
| **Network timeout** | Client unsure if mutation committed | Retry only idempotent/keyed operations with exponential backoff + jitter |
| **Partial failure** | Primary DB commits, downstream notification fails | Persist outbound event in `outbox` table in the same ACID transaction |
| **Clock skew** | Wall-clock `now()` differs across nodes | Use monotonic counters/versions (`version + 1`, `fencing_token`) for ordering |
| **Replica lag** | Immediate read after write hits stale replica | Return `RETURNING *` directly or pin recent writers to primary briefly |

## 11. Security & Privacy Notes
- Derive `userId` and `tenantId` strictly from verified session/token context, never from unverified client payloads.
- Never log raw passwords, tokens, API keys, or unredacted PII; return RFC 9457 Problem Details without internal SQL stack traces.
- Use constant-time comparisons and uniform error responses on public auth endpoints to prevent enumeration.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `ON CONFLICT ... DO NOTHING / DO UPDATE RETURNING *`; `SKIP LOCKED` | `DO NOTHING` returns 0 rows on conflict (PG 19+ adds `DO SELECT RETURNING`) |
| **MySQL** | `INSERT IGNORE` / `ON DUPLICATE KEY UPDATE`; `SKIP LOCKED` (8.0+) | `ON DUPLICATE KEY` reports `ROW_COUNT()` `1` (insert) vs `2` (update) and burns auto-inc IDs |
| **SQLite** | `ON CONFLICT` (3.24+) + `RETURNING` (3.35+) | Single-writer lock; use `BEGIN IMMEDIATE` for multi-statement write TXs; no `SKIP LOCKED` |
| **MongoDB** | `findOneAndUpdate(..., { upsert: true })` | Enforce unique index and catch `E11000` in a bounded retry loop |
| **DynamoDB** | `ConditionExpression` / `TransactWriteItems` | Throws `ConditionalCheckFailedException` on mismatch |
| **Redis** | `SET NX PX`, `GETDEL` (6.2+), atomic Lua / Functions | In-memory; pair locks with fencing tokens for strict storage correctness |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| **Happy path** | Valid input and constraints satisfied | Succeeds in minimal round trips with expected state |
| **Concurrent duplicate** | 2+ parallel requests with identical key/target | Exactly 1 mutates; others see `0 rows` / `409` / cached replay |
| **Timeout & retry** | Simulate dropped response and client retry | Final state identical to single execution; zero duplicate side effects |

## 14. When NOT to Use It
- Avoid adding distributed locks, Sagas, or complex caching when a single indexed SQL statement or simple `WHERE` guard solves the problem cleanly.
- Do not defer financial, inventory, or security-critical writes to Redis write-behind.

## 15. Related Patterns
- [Data Access: One-DB-Hit Patterns](../../data-access/README.md)
- [Consistency & Concurrency](../../consistency-and-concurrency/README.md)
- [SOLID & Design Principles](../../../08-solid-design-patterns/README.md)

## 16. Interview Questions
<details>
<summary>1. Why does the naive check-then-act approach fail even inside a default PostgreSQL transaction?</summary>
Under PostgreSQL's default `READ COMMITTED` isolation level, each statement gets a fresh snapshot, so two concurrent transactions can both `SELECT` empty state before either commits an `INSERT` or `UPDATE`. A unique index, row lock, or single-statement conditional write is required.
</details>

<details>
<summary>2. How do you balance low endpoint latency with durable downstream side effects?</summary>
Keep only core invariant checks and primary writes (plus an `outbox` row) inside the synchronous ACID transaction; defer emails, webhooks, and non-urgent `last_seen`/counter updates to Redis or background workers.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Trace and Implement Concurrent Safety for Account Linking</summary>
```pseudo
// 1. Define the narrowest interface port needed for Account Linking
// 2. Replace any SELECT-then-write with a single atomic statement or CAS
// 3. Verify what happens when Request A and Request B execute concurrently
```
```js
// Practice starter: wrap the repository call with an explicit conflict/idempotency check
export async function exerciseSolution(port, input) {
  return port.executeAtomically(input);
}
```
</details>

## 18. Summary
- **Account Linking:** One person, several ways to sign in: password, Google, GitHub, a passkey. **Account linking** is connecting those identities to the same local user. It is also the single riskiest
- Prefer **one-database-hit** atomic operations backed by real constraints over multi-round-trip application checks.
- Separate synchronous invariants from asynchronous side effects, and pair frontend retries/optimistic UI with explicit server contracts.

## 19. Further Reading
- [PostgreSQL Documentation — INSERT & Concurrency](https://www.postgresql.org/docs/current/sql-insert.html)
- [SQLite UPSERT & RETURNING](https://www.sqlite.org/lang_UPSERT.html)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [03-social-login](./03-social-login.md) | [Module README](./README.md) | [05-oauth-security](./05-oauth-security.md) |

# `06-project-patterns/` — Verified Technical Facts (`PP_FACTS.md`)

> Verified via web search and local runtime checks on **2026-12-05**. No syntax or guarantee is stated from memory.

---

## 1. Local Scratch Verification Environment

| Tool / Engine | Status | Version / Notes |
| :--- | :--- | :--- |
| **SQLite** (via Python `sqlite3`) | **Available** | **3.50.4** — used for all local SQL & concurrent race reproduction scripts |
| **PostgreSQL** | **Blocked locally** | Not installed; Docker Desktop daemon not running (`dockerDesktopLinuxEngine` pipe missing) |
| **MySQL / Redis / MongoDB** | **Blocked locally** | Not installed locally; commands verified against official documentation URLs below |

---

## 2. Database & Datastore Semantics (Web-Verified)

### PostgreSQL
- **`INSERT ... ON CONFLICT DO NOTHING RETURNING`**: If a conflict occurs, `DO NOTHING` skips the insert and `RETURNING` returns **0 rows** (nothing).
  - *Workaround / PG 19+*: Older PG versions used `DO UPDATE SET col = col` (causes write amplification/bloat) or a CTE (`WITH ins AS (... DO NOTHING RETURNING) SELECT ... UNION ALL SELECT ...`). **PostgreSQL 19+** introduced `ON CONFLICT (...) DO SELECT RETURNING ...` to return existing rows on conflict without a dummy update.
  - *Source*: [PostgreSQL `INSERT` Documentation](https://www.postgresql.org/docs/current/sql-insert.html)
- **`MERGE`**: Available since PostgreSQL 15 (with `RETURNING` support added in PostgreSQL 17).
- **`SELECT ... FOR UPDATE SKIP LOCKED`**: Standard non-blocking job-claiming pattern; skips rows locked by other concurrent transactions rather than waiting.
- **Default Isolation Level**: **`READ COMMITTED`** (statement-level snapshot; vulnerable to non-repeatable reads, phantom reads, and check-then-act races unless constrained by unique indexes, row locks, or `SERIALIZABLE`).

### MySQL (InnoDB)
- **`INSERT IGNORE` vs `INSERT ... ON DUPLICATE KEY UPDATE`**:
  - `INSERT IGNORE`: Skips conflicting rows silently (downgrades constraint errors to warnings); `ROW_COUNT()` reports `1` for inserted, `0` for skipped.
  - `ON DUPLICATE KEY UPDATE`: Updates existing row on conflict; `ROW_COUNT()` reports **`1`** for fresh insert, **`2`** for updated existing row with changed values, **`0`** if values are unchanged.
  - **Auto-increment Gaps**: Both `INSERT IGNORE` and `ON DUPLICATE KEY UPDATE` allocate `AUTO_INCREMENT` IDs *before* detecting the duplicate key, permanently burning sequence numbers on conflicts.

### SQLite (Verified locally on **3.50.4**)
- **UPSERT (`ON CONFLICT ... DO UPDATE / DO NOTHING`)**: Supported since **SQLite 3.24.0 (2018-06-04)**.
  - *Source*: [SQLite UPSERT](https://www.sqlite.org/lang_UPSERT.html)
- **`RETURNING` Clause**: Supported since **SQLite 3.35.0 (2021-03-12)** on `INSERT`, `UPDATE`, `DELETE`, and `UPSERT` (returns rows for both inserts and updates).
  - *Source*: [SQLite RETURNING](https://www.sqlite.org/lang_returning.html)

### MongoDB
- **`findOneAndUpdate` with `{ upsert: true }`**: Under concurrent calls when no matching document exists, two threads can both attempt an insert, causing the second to fail with **`E11000 duplicate key error`** on the unique index.
- **Mitigation**: Always back upserts with a **unique index** and catch `E11000` in a bounded retry loop (the retry immediately finds and updates the winning document).
  - *Source*: [MongoDB `findOneAndUpdate` Manual](https://www.mongodb.com/docs/manual/reference/method/db.collection.findOneAndUpdate/)

### DynamoDB
- **`ConditionExpression`**: Atomic single-item conditional writes (e.g., `attribute_not_exists(PK)` for create-if-not-exists, or `#ver = :expected` for optimistic locking). Fails with `ConditionalCheckFailedException`.
- **`TransactWriteItems`**: Atomic all-or-nothing ACID writes across up to 100 items/tables (e.g., maintaining a uniqueness sentinel item alongside the primary entity).

### Redis
- **`SET key val NX PX ms`**: Atomic set-if-not-exists with millisecond TTL.
- **`INCR` / `EXPIRE`**: Atomic counter increment; note `INCR` + `EXPIRE` as two separate commands is non-atomic on crash — combine inside a **Lua script** or `MULTI/EXEC` / `SET ... EX` pattern.
- **Atomic Scripts (Lua / Redis Functions)**: Execute atomically on Redis's single-threaded command loop with zero interleaving.
- **Single-Flight / Lock Caveats**: `SET NX PX` provides mutual exclusion only until the TTL expires (GC pauses can outlive TTL; strict storage correctness requires **fencing tokens**).

---

## 3. HTTP, API & Security Standards (Web-Verified)

- **HTTP Idempotency (RFC 9110)**:
  - *Idempotent*: `GET`, `HEAD`, `PUT`, `DELETE`, `OPTIONS`, `TRACE`.
  - *Non-idempotent*: `POST`, `PATCH` (require explicit `Idempotency-Key` or conditional semantics for safe retries).
- **`Idempotency-Key` Header**: Active IETF Internet-Draft (`draft-ietf-httpapi-idempotency-key-header`). Uses **`409 Conflict`** if a concurrent request with the same key is still in flight, and **`422 Unprocessable Content`** if the same key is reused with a different payload fingerprint.
  - *Source*: [IETF `Idempotency-Key` Draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)
- **Problem Details (RFC 9457)**: Supersedes RFC 7807; `application/problem+json` with `type`, `title`, `status`, `detail`, `instance`.
- **Preconditions**: **`412 Precondition Failed`** (RFC 9110, `If-Match` / `If-Unmodified-Since` mismatch) and **`428 Precondition Required`** (RFC 6585, server requires conditional header to prevent lost updates).
- **OWASP Password Storage (Argon2id)**: Recommended minimum configuration: **19 MiB** memory (`m=19456`), **2** iterations (`t=2`), **1** parallelism (`p=1`), tuned upward to hardware capacity.
  - *Source*: [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- **OAuth 2.1 & PKCE**: Consolidates OAuth 2.0 + Security BCP; deprecates Implicit and ROPC grants; mandates **PKCE** for *all* clients.
- **WebAuthn / FIDO2**: W3C standard for phishing-resistant passkeys / hardware authenticators.

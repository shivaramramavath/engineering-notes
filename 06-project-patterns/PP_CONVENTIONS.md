# `06-project-patterns/` Conventions (`PP_CONVENTIONS.md`)

## 1. Concept + Pseudocode Only Rule
- **Zero runnable or language-specific code** anywhere in `06-project-patterns/`.
- **Allowed code-fence tags ONLY**:
  - `pseudo` — language-neutral pseudocode
  - `sql` — portable SQL sketches (with dialect notes)
  - `redis` — Redis command sequences
  - `mermaid` — sequence, state, and architecture diagrams
  - `text` — ASCII diagrams, payload/HTTP wire sketches, observed scratch outputs
- **Forbidden**: `js`, `ts`, `tsx`, `jsx`, `python`, `java`, `bash`, `sh`, `lua`, `json`, `yaml`, `http`, `import`, `require`, framework names, or library package names inside code blocks.

## 2. Pseudocode Style
- Keywords: `FUNCTION`, `INTERFACE`, `IF` / `ELSE`, `FOR EACH`, `RETURN`, `TRANSACTION`, `TRY` / `CATCH`, `RETRY(n, backoff)`, `CALL` / `ASYNC CALL` / `ENQUEUE` (no `await`).
- Class-less style where possible; every replaceable dependency is an `INTERFACE` (`UserRepository`, `TokenStore`, `Clock`, `IdGenerator`, `Hasher`, `Queue`, `Cache`, `Notifier`, `HttpClient`).
- Services depend **only on interfaces** (Ports & Adapters).

## 3. Signature Patterns
- **One Database Hit**: Combine check + write in a single statement (`INSERT ... ON CONFLICT DO NOTHING RETURNING`, conditional `UPDATE ... WHERE version = :v RETURNING`, `DELETE ... RETURNING`) instead of check-then-act.
- **Non-Urgent Writes via Redis / Queue**: View counters, last-seen timestamps, analytics, feeds, and notification fan-out write to Redis or a Redis-backed queue and sync to the primary DB asynchronously (always stating the loss/delay trade-off).
- **Dialect Tables**: Show PostgreSQL, MySQL, SQLite, MongoDB, DynamoDB, and Redis variants in short comparison tables.

## 4. Naming & Structure
- Pattern-family folders: unnumbered kebab-case (`auth/`, `data-access/`, `consistency-and-concurrency/`, etc.).
- Modules & notes: `NN-kebab-case` (`00-foundations/`, `01-create-if-not-exists-in-one-statement.md`), with `README.md` in every folder.
- Every concurrency / one-DB-hit note includes: Naive vs Fixed pseudocode, **Trace Tables**, **Round-Trip Count**, required **Constraints/Locks**, **Observed SQLite 3.50.4 / verified results**, and **Failure Modes Table**.

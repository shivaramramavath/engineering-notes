# Debounced Writes

> **Intent:** Defer persisting bursty, rapidly changing state (draft autosaves, typing indicators, preference sliders) until activity settles for a quiet window, using a single Redis key with TTL or a delayed-queue generation token.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both (Backend + Frontend) |
| **Prerequisites** | [Batching and Coalescing Writes](./01-batching-and-coalescing-writes.md), [Scheduled and Delayed Jobs](../01-queues-and-workers/06-scheduled-and-delayed-jobs.md) |
| **Datastores** | Redis, Primary SQL DB, Client State |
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
- [10. Failure Modes & Edge Cases](#10-failure-modes-and-edge-cases)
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
Users dragging a UI slider, typing a document draft, or toggling filter checkboxes can emit 10–30 mutation requests per second. Writing every intermediate state to the primary database creates massive write amplification, triggers downstream webhooks/search-reindexing for half-typed words, and wastes I/O on states the user abandoned 200 milliseconds later.

Unlike periodic batching (which flushes on a fixed clock tick regardless of whether the user is still mid-keystroke), **debouncing** waits until the user pauses for a quiet period (e.g., 2 seconds) before committing the final settled state to the primary database.

## 2. The Naive Approach (and Why It Fails)
```js
// NAIVE: In-memory setTimeout on a single Node.js instance
const timers = new Map();

export function saveDraftNaive(db, draftId, content) {
  clearTimeout(timers.get(draftId));
  timers.set(draftId, setTimeout(() => {
    db.query("UPDATE drafts SET content = $1 WHERE id = $2", [content, draftId]);
  }, 2000));
}
```
**Why it fails in production:**
- **Fails across multiple servers:** Behind a load balancer, keystroke 1 hits Server A and keystroke 2 hits Server B. Server B cannot `clearTimeout` Server A's timer, so Server A overwrites the newer draft 2 seconds later!
- **Lost on deploy/restart:** An in-memory `setTimeout` vanishes if the container restarts during the 2-second window.

## 3. Forces and Constraints
- **Cluster-wide coordination:** Debouncing must work even when consecutive requests for the same `draftId` hit different API instances.
- **Maximum wait cap (anti-starvation):** If a user types continuously for 10 minutes without a 2-second pause, pure debouncing would never save. Pair debounce with a `maxWait` (e.g., flush at least every 15–30 seconds).
- **Generation / version check:** A delayed worker job must verify it is still the *latest* edit before writing to SQL, discarding stale jobs from earlier keystrokes.

## 4. The Pattern
Use a **Redis draft buffer + monotonic generation token** paired with a **delayed job**:
1. **On Edit:** Atomically store the latest payload and increment a per-entity generation counter in Redis (`INCR draft:gen:<id>`, `SET draft:buf:<id> <payload> EX 3600`). Enqueue a delayed job `{ draftId, gen }` for `now + 2000ms`.
2. **On Delayed Job Execution:** Read `currentGen = GET draft:gen:<id>`. If `job.gen !== currentGen`, a newer edit arrived—**skip** this job! If `job.gen === currentGen`, activity has settled: persist `draft:buf:<id>` to the primary SQL DB and clean up.

```mermaid
flowchart LR
    Edit1["Edit gen=1"] -->|"SET buf, gen=1 + Delay 2s"| Redis["Redis State"]
    Edit2["Edit gen=2 (0.5s later)"] -->|"SET buf, gen=2 + Delay 2s"| Redis
    Job1["Delayed Job gen=1"] -->|"gen 1 != current 2 -> Skip"| Discard["No-op"]
    Job2["Delayed Job gen=2"] -->|"gen 2 == current 2 -> Flush"| DB["Primary SQL DB"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION handleDraftEdit(redis, delayQueue, draftId, content)
    gen = CALL redis.incr("draft:gen:" + draftId)
    CALL redis.set("draft:buf:" + draftId, content, TTL=3600)
    CALL delayQueue.enqueueAfter(2000, { draftId, gen })
    RETURN gen
END FUNCTION

FUNCTION processDebouncedSave(redis, draftRepo, job)
    currentGen = INT(CALL redis.get("draft:gen:" + job.draftId))
    IF currentGen != job.gen THEN
        RETURN "SKIPPED_STALE"
    END IF

    content = CALL redis.get("draft:buf:" + job.draftId)
    IF content IS NOT NULL THEN
        CALL draftRepo.upsertDraft(job.draftId, content, job.gen)
    END IF
    RETURN "FLUSHED"
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Distributed debounced write with generation-token fencing (ES2024+)
export class DebouncedDraftWriter {
  #redis;
  #delayQueue;
  #draftRepo;
  #debounceMs;

  constructor({ redis, delayQueue, draftRepo, debounceMs = 2000 }) {
    this.#redis = redis;
    this.#delayQueue = delayQueue;
    this.#draftRepo = draftRepo;
    this.#debounceMs = debounceMs;
  }

  async onEdit(draftId, content) {
    const genKey = `draft:gen:${draftId}`;
    const bufKey = `draft:buf:${draftId}`;

    // Increment generation and store latest draft payload in Redis
    const gen = await this.#redis.incr(genKey);
    await this.#redis.set(bufKey, content, { exSeconds: 3600 });
    await this.#redis.expire(genKey, 3600);

    await this.#delayQueue.enqueueAfter(this.#debounceMs, { draftId, gen });
    return { gen, status: "buffered" };
  }

  async handleDelayedJob({ draftId, gen }) {
    const currentGen = Number(await this.#redis.get(`draft:gen:${draftId}`));

    // A newer edit arrived after this job was scheduled; discard this stale trigger
    if (currentGen !== gen) {
      return { status: "skipped_superseded", currentGen };
    }

    const content = await this.#redis.get(`draft:buf:${draftId}`);
    if (content === null) {
      return { status: "skipped_missing" };
    }

    await this.#draftRepo.upsertDraft({ draftId, content, gen });
    return { status: "persisted", gen };
  }
}
```

### Step-by-Step Explanation
1. **`onEdit(draftId, content)`** increments `draft:gen:<id>` atomically in Redis and overwrites `draft:buf:<id>` with the latest content.
2. **Delayed job scheduling** enqueues `{ draftId, gen }` to run after `debounceMs` (e.g., 2,000 ms). Even if 20 edits hit 5 different API servers, each schedules a lightweight delayed check.
3. **`handleDelayedJob`** compares `job.gen` against `currentGen` in Redis. Only the *final* job whose `gen` matches `currentGen` executes the SQL `UPSERT`.
4. **Monotonic SQL guard** (`WHERE drafts.gen < :gen`) ensures that even if two workers experience a race right at the 2-second boundary, an older generation can never overwrite a newer one in SQL.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User
    participant API as API Cluster
    participant R as Redis
    participant Q as Delay Queue / Worker
    participant DB as Primary SQL DB

    U->>API: Edit 1 ("He")
    API->>R: INCR draft:gen:9 -> 1; SET draft:buf:9 "He"
    API->>Q: Enqueue {draftId:9, gen:1} (+2s)
    Note over U: 400ms later
    U->>API: Edit 2 ("Hello")
    API->>R: INCR draft:gen:9 -> 2; SET draft:buf:9 "Hello"
    API->>Q: Enqueue {draftId:9, gen:2} (+2s)

    Note over Q: At t = 2.0s
    Q->>R: GET draft:gen:9 -> 2
    Note over Q: gen 1 != 2 (Skip!)

    Note over Q: At t = 2.4s (quiet for 2s)
    Q->>R: GET draft:gen:9 -> 2
    Q->>R: GET draft:buf:9 -> "Hello"
    Q->>DB: UPSERT drafts (id=9, content="Hello", gen=2)
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE drafts (
    id         TEXT PRIMARY KEY,
    content    TEXT NOT NULL,
    gen        BIGINT NOT NULL DEFAULT 0,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Monotonic UPSERT: prevents stale delayed jobs from regressing newer saved state
INSERT INTO drafts (id, content, gen, updated_at)
VALUES ($1, $2, $3, NOW())
ON CONFLICT (id) DO UPDATE
SET    content    = EXCLUDED.content,
       gen        = EXCLUDED.gen,
       updated_at = NOW()
WHERE  drafts.gen < EXCLUDED.gen;
```
```redis
# Generation counter & buffered draft payload
INCR draft:gen:9
SET draft:buf:9 "Hello" EX 3600
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Per-Instance `setTimeout` across 2 API Servers):**
| Time | User Action | Server A | Server B | SQL `drafts.content` |
| :--- | :--- | :--- | :--- | :--- |
| `0.0s` | Types `"He"` -> Server A | Schedules timer (2.0s) | Idle | `""` |
| `0.5s` | Types `"Hello"` -> Server B | Timer still active! | Schedules timer (2.5s) | `""` |
| `2.0s` | — | Fires! Writes `"He"` | Waiting | `"He"` |
| `2.5s` | — | — | Fires! Writes `"Hello"` | `"Hello"` (or `"He"` wins if B delayed!) |

**Fixed (Redis Generation Token + Delayed Queue):**
| Time | User Action | Redis `gen` / `buf` | Delayed Worker | SQL `drafts.content` |
| :--- | :--- | :--- | :--- | :--- |
| `0.0s` | Types `"He"` -> Server A | `gen=1`, `buf="He"` | Enqueues `gen=1` | `""` |
| `0.5s` | Types `"Hello"` -> Server B | `gen=2`, `buf="Hello"` | Enqueues `gen=2` | `""` |
| `2.0s` | — | `gen=2` | Job `gen=1` sees `1 != 2` -> Skips | `""` |
| `2.5s` | — | `gen=2`, `buf="Hello"` | Job `gen=2` sees `2 == 2` -> Flushes | `"Hello"` |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 1 SQL write per keystroke (or broken multi-node timers).
- **Fixed round trips:** 2–3 pipelined Redis commands per keystroke; 1 SQL `UPSERT` only after activity settles.
- **Locking / Isolation:** Zero SQL locks during active typing. The single `ON CONFLICT DO UPDATE WHERE drafts.gen < EXCLUDED.gen` runs in `READ COMMITTED` with a single-row lock.
- **Consistency:** Eventual persistence after `debounceMs` of inactivity. Reads by the same user can read `draft:buf:<id>` from Redis first to show instant live state.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Continuous typing (starvation)** | User types for 10 minutes without a 2s pause; nothing hits SQL. | Track `draft:first_dirty:<id>` (`SET ... NX EX 3600`); force a flush if `now - first_dirty > maxWaitMs` (e.g., 15s). |
| **Redis TTL expires before job runs** | `draft:buf:<id>` is `null` when delayed job executes. | Set Redis buffer TTL (e.g., 1 hour) much longer than `debounceMs` (2s). |
| **Delayed job `gen=2` runs while `gen=3` arrives** | `gen=2` reads `buf` containing `gen=3`'s content, then `gen=3` also runs. | Both write the latest content; `WHERE drafts.gen < EXCLUDED.gen` prevents `gen=2` from overwriting if `gen=3` commits first. |
| **Queue floods on rapid edits** | 1,000 edits enqueue 1,000 delayed jobs. | Use job deduplication/delay-update in Redis ZSET (`ZADD debounce_due <now+2000> <draftId>`) instead of 1,000 separate queue messages! |

## 11. Security & Privacy Notes
- **Payload size limits:** Bound `content` size (e.g., max 100 KB) at the API boundary so an attacker cannot exhaust Redis memory with 50 MB draft strings.
- **Tenant/owner authorization:** Verify `draft.ownerId === req.user.id` before writing to `draft:buf:<id>` so one user cannot overwrite another user's Redis buffer.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `ON CONFLICT (id) DO UPDATE SET content = EXCLUDED.content, gen = EXCLUDED.gen WHERE drafts.gen < EXCLUDED.gen` | `WHERE` clause on `DO UPDATE` guarantees monotonic writes. |
| **MySQL** | `INSERT INTO drafts (id, content, gen) VALUES (?, ?, ?) ON DUPLICATE KEY UPDATE content = IF(gen < VALUES(gen), VALUES(content), content), gen = GREATEST(gen, VALUES(gen))` | Both columns must use conditional expressions so `content` doesn't update when `gen` is older. |
| **SQLite** | `ON CONFLICT(id) DO UPDATE SET content = excluded.content, gen = excluded.gen WHERE drafts.gen < excluded.gen` | Supported since SQLite 3.24.0. |
| **Redis (ZSET Debounce)** | `ZADD debounce_due <now+2000> <draftId>` (overwrites score = resets timer automatically!) | A single ZSET entry per `draftId` avoids flooding the queue with superseded jobs. |
| **Client State (Frontend)** | `useEffect` + `setTimeout` + `AbortController` on the client *before* even calling the API | Always debounce on the client first to save HTTP requests, then debounce on the backend to protect SQL. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| **Burst of 5 edits** | Call `onEdit` 5 times within 500 ms; run delayed jobs 1–5. | Jobs 1–4 return `skipped_superseded`; Job 5 persists the 5th edit once. |
| **Stale SQL protection** | Execute `upsertDraft` with `gen=5`, then retry with `gen=3`. | SQL row retains `gen=5` content. |
| **Client-side + server-side** | Close tab immediately after last edit. | Server-side delayed job still fires and persists the buffered draft. |

## 14. When NOT to Use It
- **Explicit "Save" button clicks:** When a user clicks Save, they expect immediate synchronous confirmation, not a 2-second deferred write.
- **Real-time collaborative CRDTs/OT:** Multi-user Google Docs-style editing requires operational transforms or WebSocket state sync, not last-write-wins debouncing.
- **Critical state transitions:** Order placement, payment confirmation, or permission revocation must commit synchronously.

## 15. Related Patterns
- [Batching and Coalescing Writes](./01-batching-and-coalescing-writes.md) — Fixed-interval coalescing vs quiet-window debouncing.
- [Scheduled and Delayed Jobs](../01-queues-and-workers/06-scheduled-and-delayed-jobs.md) — Implementing reliable delayed execution.
- [Presence and Typing Indicators](../04-realtime/02-presence-and-typing-indicators.md) — Ephemeral TTL-based debouncing without SQL.

## 16. Interview Questions
<details>
<summary>1. Why does an in-memory `setTimeout` debounce fail in a horizontally scaled backend?</summary>
Because consecutive requests from the same user can be routed to different server instances. Server B cannot cancel a `setTimeout` scheduled in Server A's memory, causing Server A to fire later and overwrite newer data in the database.
</details>

<details>
<summary>2. How can you debounce in Redis without enqueuing 1,000 redundant delayed jobs for 1,000 keystrokes?</summary>
Store due timestamps in a Redis Sorted Set (`ZADD debounce_due <now + 2000> <draftId>`). Because `ZADD` updates the score of an existing member in-place, 1,000 keystrokes keep exactly 1 entry in the ZSET whose due time slides forward until typing stops.
</details>

<details>
<summary>3. What is debounce starvation and how do you solve it?</summary>
If a user keeps editing without ever pausing for the full `debounceMs` window, the write is delayed indefinitely. Solve it by tracking `firstDirtyAt` and forcing a flush whenever `now - firstDirtyAt >= maxWaitMs` (a hybrid debounce + throttle).
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Implement Redis ZSET-based debounce polling</summary>
```pseudo
FUNCTION scheduleDebounceZSet(redis, draftId, content, debounceMs)
    CALL redis.set("draft:buf:" + draftId, content, TTL=3600)
    dueAt = NOW_MS() + debounceMs
    // Updates score in place; no duplicate jobs!
    CALL redis.zAdd("debounce_due", dueAt, draftId)
END FUNCTION

FUNCTION pollDueDrafts(redis, draftRepo)
    dueIds = CALL redis.zRangeByScore("debounce_due", 0, NOW_MS(), LIMIT=100)
    FOR EACH draftId IN dueIds DO
        removed = CALL redis.zRem("debounce_due", draftId)
        IF removed == 1 THEN
            content = CALL redis.get("draft:buf:" + draftId)
            CALL draftRepo.upsertDraft(draftId, content)
        END IF
    END FOR
END FUNCTION
```
</details>

## 18. Summary
- Debouncing waits for a quiet window before hitting the primary DB, eliminating intermediate write amplification.
- Never use per-process `setTimeout` on multi-instance backends; coordinate via Redis generation tokens or a Redis Sorted Set (`ZADD`).
- Always enforce a monotonic guard (`WHERE drafts.gen < EXCLUDED.gen`) in SQL and a `maxWaitMs` cap to prevent starvation.

## 19. Further Reading
- [Redis Sorted Sets (`ZADD`, `ZRANGEBYSCORE`)](https://redis.io/docs/latest/develop/data-types/sorted-sets/)
- [PostgreSQL `INSERT ... ON CONFLICT`](https://www.postgresql.org/docs/current/sql-insert.html)

---

**Navigation:** [Previous: Batching and Coalescing Writes](./01-batching-and-coalescing-writes.md) | [Section Index](./README.md) | [Next: Reconciliation and Acceptable Loss](./03-reconciliation-and-acceptable-loss.md)

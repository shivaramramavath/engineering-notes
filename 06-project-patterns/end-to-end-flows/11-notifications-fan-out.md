# End-to-End Flow 11: Notifications Fan-Out

> **Intent:** Decouple fast domain writes from N-recipient notification delivery using the Transactional Outbox, cursor-paginated fan-out workers, bulk inserts, Redis unread badge counters, and real-time push.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend + Async Workers + Redis + Realtime |
| **Prerequisites** | [Enqueue via Outbox](../async-and-caching/01-queues-and-workers/00-enqueue-via-outbox.md), [Keyset Pagination](../data-access/04-read/03-keyset-pagination.md) |
| **Datastores** | PostgreSQL / SQLite, Redis (`HINCRBY`), Outbox Queue |
| **Estimated Time** | 25–35 min |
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
An author with 50,000 followers publishes a new post (`POST /posts`). Every follower who has not muted the author needs an in-app notification row, an incremented unread badge count, and a live toast if they are currently online. If the API tries to insert 50,000 notification rows inside the `POST /posts` request, the endpoint times out, holds database connections hostage, and fails halfway through on any transient error.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Synchronous loop inside the HTTP request handler
export async function publishPostNaive(db, ws, req) {
  const post = await db.insertPost(req.userId, req.body);

  // Blocks HTTP response for seconds/minutes if user has 50k followers!
  const followers = await db.query(
    'SELECT follower_id FROM follows WHERE followee_id = $1',
    [req.userId]
  );

  for (const f of followers.rows) {
    // 50,000 sequential round trips; crash at #25,000 leaves partial notifications!
    await db.query(
      'INSERT INTO notifications (user_id, post_id) VALUES ($1, $2)',
      [f.follower_id, post.id]
    );
    ws.push(f.follower_id, { type: 'new_post', postId: post.id });
  }
  return post;
}
```
**Why the naive approach breaks:**
1. **Unbounded request latency:** `POST /posts` latency scales linearly `O(N)` with follower count, causing gateway `504` timeouts for popular accounts.
2. **N+1 write amplification:** Sequential `INSERT`s exhaust DB connection pools and lock tables.
3. **No crash recovery:** If the process restarts at follower #25,000, the remaining 25,000 followers never get notified, and retrying from scratch duplicates the first 25,000.

## 3. Forces and Constraints
- **Fast write path:** `POST /posts` must commit and return in `< 10–30 ms` regardless of whether the author has 5 or 500,000 followers.
- **Bounded memory & batching:** Fan-out workers must stream followers in cursor-paginated batches (e.g., 500–1,000 IDs at a time) rather than loading 500,000 rows into memory.
- **Idempotency:** Workers run with at-least-once delivery; re-processing a batch must not create duplicate notifications or double-increment Redis unread badges.
- **Acceptable delay:** A `100 ms – 2 s` async notification delay is completely acceptable for social/activity notifications.

## 4. The Pattern
Split the flow into a **fast transactional outbox write** and a **resumable, batched fan-out worker**:
1. **HTTP Request:** Commit the domain row (`posts`) and an `outbox` event (`post.published`) in **1 ACID transaction**. Return `201 Created` immediately.
2. **Fan-Out Worker:** Claims the `post.published` outbox job, then reads `follows` in **cursor-paginated batches** (`WHERE followee_id = :author AND follower_id > :cursor ORDER BY follower_id LIMIT 1000`), filtering by notification preferences.
3. **Bulk Insert + Dedupe:** Executes a single bulk `INSERT INTO notifications ... ON CONFLICT (user_id, event_key) DO NOTHING RETURNING user_id` per batch.
4. **Badge & Live Push:** Only for the `user_id`s actually returned by `RETURNING user_id`, increments unread counters in Redis (`HINCRBY unread_badges <user_id> 1` pipelined) and publishes live toasts to WebSocket/SSE.

```mermaid
flowchart LR
    API["POST /posts"] -->|"1 TX: INSERT post + outbox"| DB[("PostgreSQL")]
    DB -->|"Poll / Listen"| Worker["Fan-Out Worker"]
    Worker -->|"Cursor-paginated batches (1000)"| DB
    Worker -->|"Bulk INSERT ON CONFLICT DO NOTHING RETURNING user_id"| DB
    Worker -->|"Pipelined HINCRBY"| Redis[("Redis Badges")]
    Worker -->|"Live Toast"| WS["WebSocket / SSE"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION publishPost(db, authorId, content)
    BEGIN TRANSACTION
        post = db.insertPost(authorId, content)
        db.insertOutbox("post.published", { postId: post.id, authorId: authorId })
    COMMIT
    RETURN post
END FUNCTION

FUNCTION processFanOutJob(db, redis, realtime, event)
    cursor = event.lastProcessedFollowerId OR MIN_UUID
    WHILE TRUE
        batch = db.fetchFollowerBatch(event.authorId, cursor, limit = 1000)
        IF batch is empty THEN BREAK

        insertedUserIds = db.bulkInsertNotifications(batch, event.postId)
        IF insertedUserIds is not empty THEN
            redis.pipelineIncrementBadges(insertedUserIds)
            realtime.pushToastBatch(insertedUserIds, event.postId)
        END IF

        cursor = batch.last.followerId
        db.checkpointOutboxCursor(event.id, cursor)
    END WHILE
    db.markOutboxDone(event.id)
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free Ports & Adapters implementation (ES2024+)
export async function publishPost(txStore, { authorId, title, body }) {
  // 1 ACID transaction: domain row + outbox event
  return txStore.runInTransaction(async (tx) => {
    const post = await tx.insertPost({ authorId, title, body });
    await tx.insertOutbox({
      eventType: 'post.published',
      payload: { postId: post.id, authorId },
    });
    return post;
  });
}

export async function runNotificationFanOut(store, badgeCache, realtime, job, batchSize = 500) {
  let cursor = job.checkpointCursor ?? null;

  while (true) {
    // Keyset-paginated read of eligible followers (excludes muted/disabled preferences)
    const recipientIds = await store.fetchEligibleFollowers({
      authorId: job.payload.authorId,
      afterFollowerId: cursor,
      limit: batchSize,
    });

    if (recipientIds.length === 0) break;

    // Bulk insert with ON CONFLICT DO NOTHING RETURNING user_id
    // Guarantees Redis HINCRBY only fires for newly created notifications
    const newlyNotifiedIds = await store.bulkInsertNotifications({
      userIds: recipientIds,
      eventKey: `post.published:${job.payload.postId}`,
      type: 'post.published',
      refId: job.payload.postId,
    });

    if (newlyNotifiedIds.length > 0) {
      await badgeCache.incrementUnreadBatch(newlyNotifiedIds);
      await realtime.pushBatch(newlyNotifiedIds, {
        type: 'post.published',
        postId: job.payload.postId,
      });
    }

    cursor = recipientIds[recipientIds.length - 1];
    await store.saveJobCheckpoint(job.id, cursor);
  }

  await store.markJobCompleted(job.id);
}
```

### Step-by-Step Explanation
1. **Atomic enqueue (`publishPost`):** Writing `posts` and `outbox` in the same transaction guarantees that a published post never misses its fan-out job, and a rolled-back post never triggers phantom notifications.
2. **Keyset batching (`fetchEligibleFollowers`):** Using `follower_id > cursor ORDER BY follower_id LIMIT 500` keeps each read `O(batchSize)` via index seek, avoiding `OFFSET` degradation at high follower counts.
3. **Idempotent bulk insert (`bulkInsertNotifications`):** `ON CONFLICT (user_id, event_key) DO NOTHING RETURNING user_id` ensures that if a worker crashes and retries a batch, already-notified users are skipped and **are not** returned in `newlyNotifiedIds`.
4. **Accurate Redis badges:** `badgeCache.incrementUnreadBatch` only runs for `newlyNotifiedIds`, preventing duplicate badge increments on worker retries.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Author Client
    participant API as Posts API
    participant DB as PostgreSQL
    participant W as Fan-Out Worker
    participant R as Redis Badges
    participant WS as WebSocket Gateway

    C->>API: POST /posts
    API->>DB: BEGIN; INSERT post; INSERT outbox; COMMIT
    DB-->>API: post
    API-->>C: 201 Created (< 10ms)
    loop Every batch of 500 followers
        W->>DB: SELECT follower_id WHERE follower_id > cursor LIMIT 500
        DB-->>W: recipientIds[]
        W->>DB: INSERT INTO notifications ... ON CONFLICT DO NOTHING RETURNING user_id
        DB-->>W: newlyNotifiedIds[]
        W->>R: Pipeline HINCRBY unread_badges <uid> 1
        W->>WS: Push live toast to online users
        W->>DB: Update job checkpoint cursor
    end
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE follows (
    followee_id UUID NOT NULL,
    follower_id UUID NOT NULL,
    muted       BOOLEAN NOT NULL DEFAULT FALSE,
    PRIMARY KEY (followee_id, follower_id)
);

CREATE TABLE notifications (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id    UUID NOT NULL,
    event_key  TEXT NOT NULL,
    type       TEXT NOT NULL,
    ref_id     UUID NOT NULL,
    read_at    TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT uq_notifications_user_event UNIQUE (user_id, event_key)
);

CREATE INDEX idx_notifications_user_unread
    ON notifications (user_id, created_at DESC)
    WHERE read_at IS NULL;

-- Bulk insert returning only newly inserted recipients
INSERT INTO notifications (user_id, event_key, type, ref_id)
SELECT unnest($1::uuid[]), $2, $3, $4
ON CONFLICT (user_id, event_key) DO NOTHING
RETURNING user_id;
```

```redis
# Pipeline unread badge increments for newly notified users
HINCRBY unread_badges user-101 1
HINCRBY unread_badges user-204 1
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Synchronous Loop + Crash):**
| Step | API Handler | DB `notifications` | Redis Badges | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `INSERT post` | 0 rows | 0 | Post created |
| 2 | Loop 1..500: 500 sequential `INSERT`s | 500 rows | 500 | 1.5s elapsed |
| 3 | Process OOMs at follower #501 | 500 rows | 500 | **49,500 followers never notified; HTTP 502** |

**Fixed (Outbox + Batched Idempotent Worker):**
| Step | API Handler | Worker | DB `notifications` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `INSERT post + outbox` -> `201` | — | 0 rows | Author gets `201` in `< 10 ms` |
| 2 | — | Batch 1 (500): bulk `INSERT` | 500 rows | `HINCRBY` for 500 users; checkpoint saved |
| 3 | — | Worker crashes, restarts at Batch 2 | 500 rows | Resumes cleanly from `cursor` |
| 4 | — | Even if Batch 1 re-runs: `ON CONFLICT DO NOTHING` | 500 rows | `RETURNING` = 0 rows; **no duplicate badges** |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** `1 + 2N` (1 post insert + `N` notification inserts + `N` push calls) inside the HTTP request.
- **Fixed round trips:** `1` SQL transaction on the HTTP path; `2` SQL round trips + `1` pipelined Redis call per 500-user batch in the background.
- **Locking / Isolation:** `READ COMMITTED`; bulk `INSERT` acquires row/index locks only on the newly inserted `notifications` rows, never locking `follows` or `posts`.
- **Consistency:** Eventual consistency (`100 ms – 2 s` lag) between post publish and follower notification visibility.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Worker crashes mid-fan-out** | Partial batches were committed | Resume from `checkpointCursor`; `ON CONFLICT DO NOTHING` skips any re-processed batch |
| **Celebrity account (1M+ followers)** | Single fan-out job takes minutes and starves other users | Split into range-sharded sub-jobs or use pull-on-read for celebrity feeds |
| **Redis badge drift** | Redis restart or eviction loses `unread_badges` | Recompute on cache miss via `SELECT COUNT(*) FROM notifications WHERE user_id = $1 AND read_at IS NULL` |
| **User unfollows mid-fan-out** | Follower list changes between batches | Acceptable eventual race; user can dismiss or ignore |
| **User has muted author** | Should not receive notification | Filter `muted = FALSE` in `fetchEligibleFollowers` |

## 11. Security & Privacy Notes
- **Authorization on read:** `GET /notifications` must always filter by `WHERE user_id = :authenticatedUserId`—never accept `userId` from query params.
- **Private posts:** If a post is restricted to specific groups/tiers, check visibility in `fetchEligibleFollowers` before inserting notifications so private post titles never leak into push payloads.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT INTO notifications SELECT unnest($1::uuid[]) ... ON CONFLICT DO NOTHING RETURNING user_id` | `unnest` keeps statement plan cached regardless of batch size |
| **MySQL** | Multi-row `INSERT IGNORE INTO notifications ...` | No `RETURNING`; must query or use `LAST_INSERT_ID` / separate dedupe |
| **SQLite** | Multi-row `INSERT OR IGNORE` in a transaction | Single writer; keep batch size small (e.g., 200) to avoid blocking reads/writes |
| **MongoDB** | `insertMany(docs, { ordered: false })` ignoring `11000` duplicate key errors | Catch bulk write error to identify inserted subset |
| **DynamoDB** | `BatchWriteItem` (max 25 items) or `TransactWriteItems` | No cross-item `ON CONFLICT` return; dedupe via conditional `PutItem` |
| **Redis** | `HINCRBY unread_badges <user_id> 1` in pipeline | Ephemeral unless backed by AOF; always treat SQL as source of truth |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path | Author with 1,200 followers publishes post | `POST` returns `< 20 ms`; 3 batches (500, 500, 200) insert 1,200 rows + badges |
| Worker retry mid-job | Fail after batch 1, re-run job from start | 1,200 total rows (no duplicates), each badge incremented exactly by 1 |
| Muted follower | 1 follower has `muted = true` | Muted follower receives 0 notifications |
| Redis cache miss | `DEL unread_badges` in Redis, fetch badge | Falls back to SQL `COUNT(*)` and repopulates Redis |

## 14. When NOT to Use It
- **1-to-1 direct messages or mentions of 1–3 users:** Direct single-row insert in the same transaction or a single lightweight outbox event is simpler than cursor-paginated batch fan-out.
- **Ultra-high fan-out (> 1M followers) on every post:** Pure push fan-out saturates DB writes; switch to hybrid push/pull (celebrities write to an author timeline and followers merge on read).

## 15. Related Patterns
- [Enqueue via Outbox](../async-and-caching/01-queues-and-workers/00-enqueue-via-outbox.md)
- [Keyset Pagination](../data-access/04-read/03-keyset-pagination.md)
- [Notifications and Badges](../frontend/04-realtime-and-media/04-notifications-and-badges.md)
- [Bulk Insert and Bulk Upsert](../data-access/01-create/04-bulk-insert-and-bulk-upsert.md)

## 16. Interview Questions
<details>
<summary>1. Why return `user_id` from `INSERT ... ON CONFLICT DO NOTHING RETURNING user_id` before calling Redis `HINCRBY`?</summary>
Because Redis `HINCRBY` is not idempotent. If a worker retries a batch after a crash, `ON CONFLICT DO NOTHING` prevents duplicate SQL rows, and `RETURNING user_id` tells the worker *only* the users who actually received a new row so Redis badges aren't double-incremented.
</details>

<details>
<summary>2. Why use keyset pagination instead of `LIMIT / OFFSET` when reading followers in the worker?</summary>
`OFFSET` scans and discards `k` rows on every batch, turning a 100,000-follower fan-out into `O(N^2)` work, and can skip or duplicate followers if someone follows/unfollows mid-job. Keyset pagination (`follower_id > cursor`) is `O(batchSize)` per batch via the primary key index.
</details>

<details>
<summary>3. How do you prevent a celebrity's 500k-follower fan-out from delaying notifications for normal users?</summary>
Use separate priority queues (e.g., `notifications.high` for direct mentions/small fan-out and `notifications.bulk` for large follower lists) or split large follower ranges into bounded parallel sub-jobs.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Implement `markAllRead` so SQL and Redis stay consistent</summary>

```sql
-- 1. Mark unread rows read in SQL and return count updated
WITH updated AS (
    UPDATE notifications
    SET read_at = now()
    WHERE user_id = $1 AND read_at IS NULL
    RETURNING id
)
SELECT count(*) AS cleared FROM updated;
```
```redis
# 2. Reset badge in Redis (or HDEL so next read recomputes)
HSET unread_badges user-101 0
```
</details>

## 18. Summary
- Commit domain state and an `outbox` event in 1 transaction so `POST` endpoints stay `< 10–30 ms`.
- Fan out in cursor-paginated batches with bulk `INSERT ... ON CONFLICT DO NOTHING RETURNING user_id`.
- Only increment Redis unread counters and push live toasts for newly inserted rows.

## 19. Further Reading
- [Designing Data-Intensive Applications — Fan-out Service](https://dataintensive.net/)
- [PostgreSQL unnest() and Bulk Inserts](https://www.postgresql.org/docs/current/functions-array.html)

---

**Navigation:** [Previous: 10-chat-message-send](./10-chat-message-send.md) | [Section Index](./README.md) | [Next: 12-likes-and-counters](./12-likes-and-counters.md)

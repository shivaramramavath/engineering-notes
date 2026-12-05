# System & Low-Level Design Cases (With Solutions)

> **Intent:** Synthesize one-database-hit atomicity, idempotency, write-behind buffering, presigned uploads, and transactional outbox across the 6 most common backend system-design interview cases.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Area** | Both (Backend + API + Async Workers) |
| **Prerequisites** | [Idempotency & Consistency Q&A](./02-idempotency-and-consistency-qa.md), [Auth Flows Q&A](./04-auth-flows-qa.md) |
| **Datastores** | PostgreSQL, Redis, Object Storage (S3/R2), Outbox Worker |
| **Estimated Time** | 30–40 min |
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

In senior system-design and low-level-design interviews, you are rarely asked about a single isolated table—you are handed one of 6 end-to-end production scenarios where concurrency, network failures, and scale collide:
1. **Signup at Scale** (timing enumeration + connection-pool exhaustion during hashing + dual-write email loss).
2. **Flash-Sale Seat/Ticket Booking** (10,000 users racing for the same seat + abandoned carts).
3. **Wallet Double-Spend** (concurrent withdrawals + retry storms).
4. **High-Traffic Likes/Views Feed** (hot-row lock contention on viral posts + `OFFSET` drift).
5. **500 MB File Upload** (API server OOM/timeout + synchronous transcoding blocking HTTP workers).
6. **Reliable Notifications** (losing notifications if broker fails after DB commit + fan-out spikes).

## 2. The Naive Approach (and Why It Fails)

```js
// Naive Flash-Sale Booking + Wallet Debit + Upload
async function naiveExamples(db, s3, mailer, req) {
  // 1. Seat booking: check-then-act race allows 2 users to book same seat
  const seat = await db.query("SELECT * FROM seats WHERE id = $1", [req.seatId]);
  if (seat.rows[0].status === "AVAILABLE") {
    await db.query("UPDATE seats SET status = 'HELD' WHERE id = $1", [req.seatId]);
  }

  // 2. Wallet: negative balance race + no Idempotency-Key + no audit ledger
  const w = await db.query("SELECT balance FROM wallets WHERE id = $1", [req.walletId]);
  if (w.rows[0].balance >= req.amount) {
    await db.query("UPDATE wallets SET balance = balance - $1 WHERE id = $2", [req.amount, req.walletId]);
  }

  // 3. Upload & Email: streaming 500 MB through Node API + sending email inside HTTP handler
  await s3.putObject({ Body: req.fileBuffer }); // OOMs Node process!
  await mailer.sendWelcome(req.email);          // Fails silently or rolls back TX!
}
```

**Why it fails:**
- **Races:** `SELECT` + `UPDATE` on seats and wallets corrupts inventory and balances under `READ COMMITTED`.
- **Dual Writes:** Sending emails or pushing notifications outside the DB transaction causes ghost events on rollback or lost events on crash.
- **Hot-Row & Memory Bottlenecks:** Updating `posts.like_count = like_count + 1` on every view/like serializes thousands of transactions on one row; buffering 500 MB uploads in API RAM crashes pods.

## 3. Forces and Constraints

- **Atomicity Without Giant Locks:** Hold DB row locks for microseconds, never across Argon2id (~200 ms), S3 uploads, or SMTP calls.
- **Zero Lost Side Effects:** Domain state + `outbox` row must commit in the same ACID transaction.
- **Backpressure & Bounded Work:** Buffer viral counters in Redis (`HINCRBY`), offload 500 MB payloads directly to object storage via presigned URLs, and batch follower fan-out in background workers.

## 4. The Pattern

Each of the 6 cases maps to a repeatable mechanical blueprint:

```mermaid
flowchart LR
    C1["1. Signup at Scale"] --> S1["Argon2id outside TX -> 1-hit ON CONFLICT + Outbox -> 202"]
    C2["2. Flash-Sale Booking"] --> S2["1-hit UPDATE ... WHERE (AVAILABLE OR expired) RETURNING + Reaper"]
    C3["3. Wallet Double-Spend"] --> S3["Idempotency-Key + Guarded UPDATE balance >= amt + CHECK + Ledger"]
    C4["4. Viral Likes/Views"] --> S4["Unique (post_id, user_id) + Redis HINCRBY flush 10s + Keyset"]
    C5["5. 500 MB Upload"] --> S5["Presigned S3 URL -> POST /complete -> 202 + Outbox Worker"]
    C6["6. Reliable Notifications"] --> S6["Domain + Outbox in 1 TX -> Batched Fan-out + Redis Badge + WS/SSE"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
// Case 2: Flash-Sale Seat Hold (1-Hit Atomic)
FUNCTION holdSeat(seatStore, seatId, userId, holdSeconds)
    seat = seatStore.atomicHold(seatId, userId, holdSeconds)
    IF seat == NULL THEN THROW ConflictError("Seat unavailable")
    RETURN seat
END FUNCTION

// Case 3: Wallet Debit (Idempotency-Key + Guarded Balance + Append-Only Ledger)
FUNCTION debitWallet(walletStore, idempotencyKey, walletId, amountCents)
    // Inside 1 ACID TX:
    // 1. Claim idempotency_key (return cached if COMPLETED, 409 if IN_PROGRESS)
    // 2. UPDATE wallets SET balance = balance - amountCents WHERE id = walletId AND balance >= amountCents RETURNING balance
    // 3. INSERT INTO ledger_entries (wallet_id, delta, idempotency_key) VALUES (walletId, -amountCents, idempotencyKey)
    // 4. Mark idempotency_key COMPLETED
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters implementations for Cases 1–6 (ES2024+)

export function createDesignCaseAdapters({ pool, redis, s3Signer, hasher }) {
  return {
    // Case 1: Signup at Scale (Argon2id outside TX -> 1-hit ON CONFLICT + Outbox -> 202)
    async signupAtScale(email, password) {
      const normalized = email.trim().toLowerCase();
      const passwordHash = await hasher.hash(password); // ~200 ms OUTSIDE DB TX

      const sql = `
        WITH ins AS (
          INSERT INTO users (id, email, password_hash)
          VALUES (gen_random_uuid(), $1, $2)
          ON CONFLICT (LOWER(email)) DO NOTHING
          RETURNING id, email
        ),
        evt AS (
          INSERT INTO outbox (topic, payload)
          SELECT 'user.welcome_email', jsonb_build_object('userId', id, 'email', email)
          FROM ins
        )
        SELECT id FROM ins;
      `;
      await pool.query(sql, [normalized, passwordHash]);
      return { status: 202, message: "Check your email to continue." };
    },

    // Case 2: Flash-Sale Seat/Ticket Booking (1-hit atomic hold)
    async holdSeat(seatId, userId, holdSeconds = 300) {
      const sql = `
        UPDATE seats
        SET status = 'HELD',
            held_by = $1,
            hold_expires_at = NOW() + ($2 || ' seconds')::interval
        WHERE id = $3
          AND (status = 'AVAILABLE' OR (status = 'HELD' AND hold_expires_at < NOW()))
        RETURNING id, status, held_by, hold_expires_at;
      `;
      const { rows } = await pool.query(sql, [userId, holdSeconds, seatId]);
      if (rows.length === 0) throw new Error("SEAT_UNAVAILABLE");
      return rows[0];
    },

    // Case 3: Wallet Double-Spend (Idempotency + Guarded UPDATE + Append-only Ledger)
    async debitWallet(client, { idempotencyKey, walletId, amountCents }) {
      if (amountCents <= 0) throw new Error("INVALID_AMOUNT");
      await client.query("BEGIN");
      try {
        const walletRes = await client.query(
          `UPDATE wallets
           SET balance_cents = balance_cents - $1
           WHERE id = $2 AND balance_cents >= $1
           RETURNING id, balance_cents`,
          [amountCents, walletId]
        );
        if (walletRes.rows.length === 0) {
          throw new Error("INSUFFICIENT_FUNDS");
        }
        await client.query(
          `INSERT INTO ledger_entries (id, wallet_id, delta_cents, idempotency_key)
           VALUES (gen_random_uuid(), $1, $2, $3)`,
          [walletId, -amountCents, idempotencyKey]
        );
        await client.query("COMMIT");
        return walletRes.rows[0];
      } catch (err) {
        await client.query("ROLLBACK");
        throw err;
      }
    },

    // Case 4: High-Traffic Likes (Unique pair + Redis write-behind buffer)
    async recordPostLike(postId, userId) {
      const { rowCount } = await pool.query(
        `INSERT INTO post_likes (post_id, user_id) VALUES ($1, $2) ON CONFLICT DO NOTHING`,
        [postId, userId]
      );
      if (rowCount === 1) {
        // Buffer hot counter in Redis; background worker flushes every 10s to SQL
        await redis.hincrby("likes:buffer", String(postId), 1);
      }
      return { liked: true, incremented: rowCount === 1 };
    },

    // Case 5: 500 MB File Upload (Presigned URL + 202 Outbox completion)
    async initAndCompleteUpload(uploadId, userId, contentType, sizeBytes) {
      if (sizeBytes > 500 * 1024 * 1024) throw new Error("FILE_TOO_LARGE");
      const objectKey = `uploads/${userId}/${uploadId}`;
      const uploadUrl = await s3Signer.presignPut({ objectKey, contentType, maxBytes: sizeBytes });
      await pool.query(
        `INSERT INTO uploads (id, user_id, object_key, status) VALUES ($1, $2, $3, 'PENDING')`,
        [uploadId, userId, objectKey]
      );
      return { uploadId, uploadUrl };
    },

    async completeUpload(uploadId, userId) {
      const sql = `
        WITH upd AS (
          UPDATE uploads
          SET status = 'PROCESSING'
          WHERE id = $1 AND user_id = $2 AND status = 'PENDING'
          RETURNING id, object_key
        )
        INSERT INTO outbox (topic, payload)
        SELECT 'media.transcode', jsonb_build_object('uploadId', id, 'objectKey', object_key)
        FROM upd
        RETURNING id;
      `;
      const { rows } = await pool.query(sql, [uploadId, userId]);
      if (rows.length === 0) throw new Error("UPLOAD_NOT_PENDING");
      return { status: 202, uploadId };
    },

    // Case 6: Reliable Notifications (Domain + Outbox in 1 TX)
    async publishPostWithNotification(authorId, title) {
      const sql = `
        WITH post AS (
          INSERT INTO posts (id, author_id, title)
          VALUES (gen_random_uuid(), $1, $2)
          RETURNING id, author_id, title
        )
        INSERT INTO outbox (topic, payload)
        SELECT 'post.published', jsonb_build_object('postId', id, 'authorId', author_id)
        FROM post
        RETURNING (payload->>'postId') AS post_id;
      `;
      const { rows } = await pool.query(sql, [authorId, title]);
      return { postId: rows[0].post_id };
    },
  };
}
```

### Step-by-Step Explanation
1. **Case 1 (`signupAtScale`):** Computes Argon2id before touching the DB, then uses one CTE to atomically insert the user and enqueue `'user.welcome_email'` into `outbox`, returning a uniform `202`.
2. **Case 2 (`holdSeat`):** Reclaims expired holds inline (`hold_expires_at < NOW()`) inside the `UPDATE ... WHERE`, so a seat whose previous holder abandoned checkout is immediately bookable even before the reaper cron runs.
3. **Case 3 (`debitWallet`):** Combines `WHERE balance_cents >= $1` with a schema-level `CHECK (balance_cents >= 0)` and an append-only `ledger_entries` table keyed by `idempotency_key` for full financial auditability.
4. **Case 4 (`recordPostLike`):** Deduplicates via `(post_id, user_id)` primary key, then increments a Redis hash (`HINCRBY`) only when `rowCount === 1`—preventing hot-row SQL lock contention.
5. **Case 5 (`initAndCompleteUpload` / `completeUpload`):** Bytes stream directly from browser to S3/R2; the API only signs the URL and later flips `PENDING -> PROCESSING` + writes to `outbox`, returning `202 Accepted`.
6. **Case 6 (`publishPostWithNotification`):** Commits the post and `outbox` event atomically in one statement; a separate worker batches follower reads, inserts `notifications`, calls Redis `HINCRBY` on unread badges, and pushes via WebSocket/SSE.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Upload API
    participant S3 as Object Storage (S3/R2)
    participant DB as PostgreSQL (uploads + outbox)
    participant W as Media Worker

    C->>API: POST /uploads/init (500 MB, video/mp4)
    API->>DB: INSERT uploads (status='PENDING')
    API-->>C: 200 OK (presigned PUT URL)
    C->>S3: PUT 500 MB directly to S3 (API bypassed!)
    S3-->>C: 200 OK (ETag)
    C->>API: POST /uploads/:id/complete
    API->>DB: UPDATE uploads='PROCESSING' + INSERT outbox('media.transcode')
    API-->>C: 202 Accepted
    W->>DB: Poll outbox (SKIP LOCKED)
    W->>S3: Stream & transcode 500 MB
    W->>DB: UPDATE uploads='READY'
```

## 7. Data Model & Constraints Required

```sql
-- Case 2: Flash-Sale Seats
CREATE TABLE seats (
    id              TEXT PRIMARY KEY,
    status          TEXT NOT NULL CHECK (status IN ('AVAILABLE', 'HELD', 'BOOKED')),
    held_by         TEXT NULL,
    hold_expires_at TIMESTAMPTZ NULL
);

-- Case 3: Wallets & Append-Only Ledger
CREATE TABLE wallets (
    id            UUID PRIMARY KEY,
    balance_cents BIGINT NOT NULL CHECK (balance_cents >= 0)
);
CREATE TABLE ledger_entries (
    id              UUID PRIMARY KEY,
    wallet_id       UUID NOT NULL REFERENCES wallets(id),
    delta_cents     BIGINT NOT NULL CHECK (delta_cents <> 0),
    idempotency_key TEXT NOT NULL UNIQUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Case 4: Deduplicated Likes
CREATE TABLE post_likes (
    post_id    UUID NOT NULL,
    user_id    UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (post_id, user_id)
);

-- Case 1, 5, 6: Transactional Outbox
CREATE TABLE outbox (
    id           BIGSERIAL PRIMARY KEY,
    topic        TEXT NOT NULL,
    payload      JSONB NOT NULL,
    status       TEXT NOT NULL DEFAULT 'PENDING',
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_outbox_pending ON outbox (id) WHERE status = 'PENDING';
```

## 8. Trace Tables (Naive vs Fixed)

**Case 2 — Naive (`SELECT` then `UPDATE` on Seat `A1`):**

| Step | User 1 | User 2 | `seats` (`A1`) | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT` -> `AVAILABLE` | `SELECT` -> `AVAILABLE` | `status='AVAILABLE'` | Both pass check |
| 2 | `UPDATE held_by='u1'` | — | `held_by='u1'` | User 1 thinks seat is theirs |
| 3 | — | `UPDATE held_by='u2'` | `held_by='u2'` | **Double-booked!** |

**Case 2 — Fixed (1-Hit Guarded `UPDATE ... WHERE`):**

| Step | User 1 | User 2 | `seats` (`A1`) | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `UPDATE ... WHERE status='AVAILABLE'` | — | Locked by User 1 | Updates `held_by='u1'` |
| 2 | — | `UPDATE ... WHERE status='AVAILABLE'` | Blocked on User 1 lock | Waits for commit |
| 3 | Commits (`RETURNING` 1 row) | Re-evaluates `WHERE` -> `FALSE` (0 rows) | `status='HELD', held_by='u1'` | **User 1 wins; User 2 gets `409`** |

## 9. Round Trips, Locks & Consistency Level

- **Signup / Booking / Complete Upload:** **1 SQL round trip** each via CTEs + `RETURNING`.
- **Wallet Debit:** 1 ACID transaction (`BEGIN` → guarded `UPDATE` → `INSERT ledger_entries` → `COMMIT`), protected by row-level lock on `wallets(id)` and unique `idempotency_key`.
- **Likes Write-Behind:** 1 SQL `INSERT ... ON CONFLICT DO NOTHING` + 1 Redis `HINCRBY`; background flusher drains Redis every 10s with `HGETALL` + `HDEL` (or Lua atomic swap) into `UPDATE posts SET like_count = like_count + $1`.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **User calls `/uploads/:id/complete` before S3 `PUT` finishes** | Worker gets 404 from S3 | Worker runs `HeadObject` first; if missing, retries with backoff or marks `FAILED` |
| **Redis flusher crashes mid-flush (Case 4)** | Unflushed counts could be lost or double-added | Use Redis `RENAME likes:buffer likes:flushing:<ts>` before reading so new increments go to a fresh hash |
| **Celebrity fan-out (1M followers in Case 6)** | Single outbox job times out | Chunk followers by cursor (`LIMIT 1000`) and enqueue sub-batches, or switch to pull-on-read for celebrities |
| **Abandoned seat holds (Case 2)** | Seat stays `'HELD'` if nobody else tries to book it | Periodic reaper resets `status='AVAILABLE'` where `status='HELD' AND hold_expires_at < NOW()` |

## 11. Security & Privacy Notes

- **Presigned URLs (Case 5):** Constrain `Content-Length` range and `Content-Type` in the S3/R2 signature so a user cannot upload a 50 GB file or executable HTML using a 500 MB video upload slot.
- **Wallet & Ledger (Case 3):** Never trust client-supplied `balance` or `price`; compute totals server-side and enforce `CHECK (balance_cents >= 0)` at the database layer.
- **Signup (Case 1):** Never return `409 Conflict` on signup; uniform `202` + outbox email prevents email harvesting.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | CTEs + `RETURNING`, `CHECK` constraints, partial indexes (`WHERE status = 'PENDING'`) | Best fit for transactional outbox + financial ledger |
| **MySQL 8+** | Guarded `UPDATE ... WHERE` + `ROW_COUNT()`; `FOR UPDATE SKIP LOCKED` for outbox | No `RETURNING` on `UPDATE`; use `SELECT` inside same TX if needed |
| **SQLite** | `UPDATE ... RETURNING *` + `CHECK` constraints | Single-writer lock limits flash-sale concurrency to one node |
| **Redis** | `HINCRBY` write-behind buffer (Case 4) + unread badge counts (Case 6) | Pair with `RENAME` or Lua `GETDEL`-style swap before SQL flush |
| **MongoDB** | `findOneAndUpdate` for seat holds; multi-doc TX for wallet + ledger | Requires replica set for multi-document ACID |
| **DynamoDB** | `UpdateItem` with `ConditionExpression: "balance >= :amt"` | TransactWriteItems supports up to 100 items atomically |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Flash-sale stampede | 50 concurrent `holdSeat` calls for 1 seat | Exactly 1 succeeds, 49 throw `SEAT_UNAVAILABLE` |
| Expired hold takeover | Seat held with `hold_expires_at` in past; new user calls `holdSeat` | New user acquires seat cleanly |
| Wallet double-spend | Balance `100`, two concurrent `debitWallet(60)` calls | Exactly 1 succeeds (`balance=40`), 1 throws `INSUFFICIENT_FUNDS`, 1 ledger row |
| Like deduplication | Same user likes same post 5 times | 1 `post_likes` row, Redis `HINCRBY` called once |

## 14. When NOT to Use It

- **Redis write-behind for financial balances:** Never buffer money or inventory in Redis `HINCRBY`—use ACID SQL with `CHECK` constraints. Reserve write-behind for eventually consistent engagement counters (likes, views).
- **Direct-to-S3 presigned URLs for tiny (<1 MB) JSON/avatars:** If payloads are tiny and need synchronous validation, a standard multipart upload may be simpler.

## 15. Related Patterns

- [Seat or Slot Booking Flow](../end-to-end-flows/08-seat-or-slot-booking.md)
- [File Upload and Processing Flow](../end-to-end-flows/09-file-upload-and-processing.md)
- [Notifications Fan-Out Flow](../end-to-end-flows/11-notifications-fan-out.md)
- [Likes and Counters Flow](../end-to-end-flows/12-likes-and-counters.md)
- [Dual Writes Anti-Pattern](../anti-patterns-and-decisions/02-dual-writes.md)

## 16. Interview Questions

<details>
<summary>1. In the Flash-Sale Seat Booking case, why check `(status = 'AVAILABLE' OR hold_expires_at < NOW())` inside the `UPDATE` instead of relying solely on a background reaper?</summary>
A background reaper runs on a schedule (e.g., every 30–60s), leaving expired seats unbookable in the meantime. Checking `hold_expires_at < NOW()` inline in the `UPDATE` lets the next user immediately reclaim an expired hold in 1 DB hit, while the reaper handles seats that nobody tries to re-book.
</details>

<details>
<summary>2. Why use both `WHERE balance_cents >= $1` AND `CHECK (balance_cents >= 0)` on the `wallets` table?</summary>
Defense in depth: `WHERE balance_cents >= $1` prevents negative balances cleanly in normal flow, while `CHECK (balance_cents >= 0)` guarantees at the storage engine level that no future bug, migration, or admin script can ever drive a wallet negative.
</details>

<details>
<summary>3. How do you avoid losing or double-counting Redis `HINCRBY` likes when flushing to PostgreSQL?</summary>
Atomically `RENAME likes:buffer likes:flushing:<batch_id>` in Redis (or use a Lua script to read and delete keys), then `UPDATE posts SET like_count = like_count + $1` in SQL. New likes during the flush safely accumulate in a fresh `likes:buffer`.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Design the Redis-to-PostgreSQL batch flusher for Case 4 (Likes/Views)</summary>

```pseudo
FUNCTION flushLikesBuffer(redis, pool, batchId)
    flushingKey = "likes:flushing:" + batchId
    IF NOT redis.renameIfExists("likes:buffer", flushingKey) THEN RETURN

    entries = redis.hgetall(flushingKey) // { postId: delta, ... }
    IF entries IS EMPTY THEN
        redis.del(flushingKey)
        RETURN
    END IF

    // Batch update in 1 SQL statement using UNNEST
    SQL:
      UPDATE posts AS p
      SET like_count = p.like_count + v.delta
      FROM UNNEST($1::uuid[], $2::bigint[]) AS v(post_id, delta)
      WHERE p.id = v.post_id;

    redis.del(flushingKey)
END FUNCTION
```
</details>

## 18. Summary

- **Signup at Scale:** Argon2id outside TX → 1-hit `ON CONFLICT DO NOTHING` + `outbox` → uniform `202`.
- **Flash-Sale & Wallet:** Guarded `UPDATE ... WHERE` + DB `CHECK` constraints + `Idempotency-Key` + append-only `ledger_entries`.
- **Viral Counters, Large Uploads, & Notifications:** Decouple hot paths with Redis `HINCRBY` write-behind, presigned direct-to-S3 URLs, and the Transactional Outbox pattern.

## 19. Further Reading

- [PostgreSQL Docs: Concurrency Control & `CHECK` Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [AWS S3 Docs: Uploading Objects Using Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html)
- [Microservices.io: Transactional Outbox Pattern](https://microservices.io/patterns/data/transactional-outbox.html)

---

**Navigation:** [Previous: Auth Flows Q&A](./04-auth-flows-qa.md) | [Section Index](./README.md) | —

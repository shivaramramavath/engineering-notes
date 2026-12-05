# End-to-End Flow 13: Comments and Threads

> **Intent:** Create idempotent threaded comments with a single-statement parent-existence and lock check, and load replies without N+1 queries using keyset pagination and batched author lookups.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both (Frontend + Backend + SQL) |
| **Prerequisites** | [Insert with Parent Existence Check](../data-access/01-create/05-insert-with-parent-existence-check.md), [Keyset Pagination](../data-access/04-read/03-keyset-pagination.md), [Avoiding N+1](../data-access/04-read/02-avoiding-n-plus-one.md) |
| **Datastores** | PostgreSQL / SQLite |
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
Users post comments and nested replies on articles or issues. A moderator may lock a thread at any moment (`posts.locked_at`), or a user may double-click **Post Comment** on a slow connection. Meanwhile, when rendering a thread with 200 comments, the UI must paginate smoothly even as new comments arrive, without triggering 200 separate `SELECT * FROM users WHERE id = ?` queries (the N+1 problem).

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Separate parent check, no idempotency key, N+1 author queries, OFFSET pagination
export async function addCommentNaive(db, req) {
  const post = await db.query('SELECT locked_at FROM posts WHERE id = $1', [req.postId]);
  if (!post.rowCount) throw new Error('Not found');
  if (post.rows[0].locked_at) throw new Error('Locked'); // Race: locked right after SELECT!

  // Retry creates duplicate comment!
  return db.query(
    'INSERT INTO comments (post_id, author_id, body) VALUES ($1, $2, $3) RETURNING *',
    [req.postId, req.userId, req.body]
  );
}

export async function listCommentsNaive(db, postId, page) {
  const rows = await db.query(
    'SELECT * FROM comments WHERE post_id = $1 ORDER BY created_at LIMIT 20 OFFSET $2',
    [postId, page * 20]
  );
  for (const c of rows.rows) {
    c.author = await db.query('SELECT id, name FROM users WHERE id = $1', [c.author_id]); // N+1!
  }
  return rows.rows;
}
```
**Why the naive approach breaks:**
1. **Lock-check race:** A moderator locking the post between `SELECT locked_at` and `INSERT INTO comments` still lets the comment through.
2. **Duplicate comments on retry:** Without `Idempotency-Key`, a network retry posts the exact same comment twice.
3. **N+1 reads & `OFFSET` drift:** Fetching authors in a loop executes 21 queries per page, and `OFFSET` skips or duplicates comments whenever a new comment is inserted or deleted.

## 3. Forces and Constraints
- **Write atomicity:** Post existence, `locked_at IS NULL`, optional `parentCommentId` belonging to the same `postId`, and idempotency must be enforced without extra round trips.
- **Read efficiency:** Loading a page of `K` comments must take at most **2** queries (1 keyset-paginated comment query + 1 batched author lookup `WHERE id = ANY(...)`), or 1 `JOIN` query.
- **Stable pagination:** Keyset cursor `(created_at, id)` guarantees deterministic ordering with zero page drift.

## 4. The Pattern
Combine **1-hit guarded `INSERT ... SELECT`** on the write path with **keyset pagination + batched author hydration** on the read path:
1. **Write (`POST /posts/:id/comments`):** Client sends `Idempotency-Key` and optional `parentCommentId`. The API executes **1 SQL statement** that `SELECT`s from `posts WHERE id = :pid AND locked_at IS NULL` (and validates `parentCommentId` belongs to `:pid` if provided), inserting with `ON CONFLICT (post_id, idempotency_key) DO NOTHING`.
2. **Read (`GET /posts/:id/comments?cursor=...`):** API fetches `limit + 1` comments using `WHERE post_id = :pid AND (created_at, id) > (:ts, :id) ORDER BY created_at ASC, id ASC LIMIT :limit + 1`, then batch-loads unique `author_id`s in 1 query (`WHERE id = ANY($1)`).

```mermaid
flowchart LR
    Write["POST /posts/:id/comments (Idempotency-Key)"] -->|"1 SQL: INSERT ... SELECT FROM posts WHERE locked_at IS NULL ON CONFLICT DO NOTHING"| DB[("PostgreSQL")]
    Read["GET /posts/:id/comments?cursor=..."] -->|"1. Keyset SELECT (limit+1)"| DB
    Read -->|"2. Batched SELECT authors WHERE id IN (...)"| DB
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION createComment(db, postId, authorId, idempotencyKey, parentCommentId, body)
    result = db.insertCommentGuarded(postId, authorId, idempotencyKey, parentCommentId, body)
    IF result.inserted THEN
        RETURN { status: 201, comment: result.comment }
    END IF
    IF result.existingComment != NULL THEN
        RETURN { status: 200, comment: result.existingComment }
    END IF
    IF NOT result.postExists THEN RETURN Error(404, "Post not found")
    IF result.postLocked THEN RETURN Error(403, "Thread is locked")
    RETURN Error(400, "Invalid parentCommentId")
END FUNCTION

FUNCTION listComments(db, postId, cursor, limit = 20)
    rows = db.fetchCommentsKeyset(postId, cursor, limit + 1)
    hasMore = rows.length > limit
    items = rows.slice(0, limit)

    authorIds = unique(items.map(c -> c.authorId))
    authorsById = db.fetchUsersByIds(authorIds)

    RETURN {
        items: items.map(c -> { ...c, author: authorsById[c.authorId] }),
        nextCursor: hasMore ? encodeCursor(items.last) : NULL
    }
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free Ports & Adapters implementation (ES2024+)
export async function createComment(commentStore, { postId, authorId, idempotencyKey, parentCommentId = null, body }) {
  const trimmed = typeof body === 'string' ? body.trim() : '';
  if (!trimmed || trimmed.length > 5000) {
    return { status: 400, error: 'Comment body must be 1..5000 characters' };
  }
  if (!idempotencyKey) {
    return { status: 400, error: 'Idempotency-Key header is required' };
  }

  // 1-hit SQL statement checks post existence, unlocked state, parent validity, and idempotency
  const res = await commentStore.insertGuarded({
    postId,
    authorId,
    idempotencyKey,
    parentCommentId,
    body: trimmed,
  });

  if (res.comment) {
    return { status: res.created ? 201 : 200, comment: res.comment };
  }
  if (!res.postExists) return { status: 404, error: 'Post not found' };
  if (res.postLocked) return { status: 403, error: 'Comments are locked on this post' };
  return { status: 400, error: 'Invalid parentCommentId for this post' };
}

export async function listComments(commentStore, userStore, { postId, cursor = null, limit = 20 }) {
  const safeLimit = Math.min(Math.max(Number(limit) || 20, 1), 100);
  const rows = await commentStore.fetchByPostKeyset({
    postId,
    cursor,
    limit: safeLimit + 1,
  });

  const hasMore = rows.length > safeLimit;
  const pageItems = hasMore ? rows.slice(0, safeLimit) : rows;

  // Batched author lookup: 1 query instead of N queries
  const uniqueAuthorIds = [...new Set(pageItems.map((c) => c.authorId))];
  const authors = uniqueAuthorIds.length
    ? await userStore.findPublicProfilesByIds(uniqueAuthorIds)
    : [];
  const authorMap = new Map(authors.map((u) => [u.id, u]));

  const items = pageItems.map((c) => ({
    ...c,
    author: authorMap.get(c.authorId) ?? { id: c.authorId, name: 'Deleted User' },
  }));

  const last = pageItems[pageItems.length - 1];
  const nextCursor = hasMore && last ? { createdAt: last.createdAt, id: last.id } : null;

  return { items, nextCursor };
}
```

### Step-by-Step Explanation
1. **Guarded single-hit insert (`insertGuarded`):** The SQL CTE inspects `posts` (`locked_at IS NULL`) and optionally `comments` (`parent_id` belongs to `post_id`) before inserting with `ON CONFLICT (post_id, idempotency_key) DO NOTHING`.
2. **Accurate failure diagnosis:** When no comment is returned, the same CTE projects `postExists` and `postLocked` flags so the API returns `404`, `403`, or `400` without an extra `SELECT` round trip.
3. **Keyset pagination (`limit + 1` trick):** Fetching `safeLimit + 1` rows tells us whether a next page exists (`hasMore`) without running a `COUNT(*)` query.
4. **Batched author lookup:** Deduplicating `authorId`s with `new Set(...)` and querying `findPublicProfilesByIds` turns `N` queries into `1` query (and handles deleted/missing users gracefully).

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant API as Comments API
    participant DB as PostgreSQL

    C->>API: POST /posts/p1/comments (Idempotency-Key: k1)
    API->>DB: CTE: check post unlocked + parent valid + INSERT ON CONFLICT DO NOTHING
    DB-->>API: { comment, created: true }
    API-->>C: 201 Created (comment)

    C->>API: GET /posts/p1/comments?limit=20
    API->>DB: SELECT ... WHERE post_id = p1 ORDER BY created_at, id LIMIT 21
    DB-->>API: 21 comments
    API->>DB: SELECT id, name, avatar FROM users WHERE id = ANY(authorIds)
    DB-->>API: authors[]
    API-->>C: 200 OK { items (20), nextCursor }
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE posts (
    id        UUID PRIMARY KEY,
    locked_at TIMESTAMPTZ
);

CREATE TABLE comments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    post_id         UUID NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
    parent_id       UUID REFERENCES comments(id) ON DELETE CASCADE,
    author_id       UUID NOT NULL,
    idempotency_key TEXT NOT NULL,
    body            TEXT NOT NULL CHECK (char_length(body) BETWEEN 1 AND 5000),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT uq_comment_idempotency UNIQUE (post_id, idempotency_key)
);

CREATE INDEX idx_comments_post_keyset ON comments (post_id, created_at ASC, id ASC);

-- 1-hit guarded insert CTE
WITH post_state AS (
    SELECT id, (locked_at IS NOT NULL) AS is_locked
    FROM posts
    WHERE id = $1
),
parent_ok AS (
    SELECT 1 AS ok
    WHERE $4::uuid IS NULL
       OR EXISTS (SELECT 1 FROM comments WHERE id = $4 AND post_id = $1)
),
inserted AS (
    INSERT INTO comments (post_id, author_id, idempotency_key, parent_id, body)
    SELECT $1, $2, $3, $4, $5
    FROM post_state ps
    JOIN parent_ok po ON TRUE
    WHERE ps.is_locked = FALSE
    ON CONFLICT (post_id, idempotency_key) DO NOTHING
    RETURNING *, TRUE AS created
),
existing AS (
    SELECT c.*, FALSE AS created
    FROM comments c
    WHERE c.post_id = $1 AND c.idempotency_key = $3
      AND NOT EXISTS (SELECT 1 FROM inserted)
)
SELECT
    EXISTS (SELECT 1 FROM post_state) AS post_exists,
    COALESCE((SELECT is_locked FROM post_state), FALSE) AS post_locked,
    COALESCE(i.id, e.id) AS id,
    COALESCE(i.created, e.created) AS created
FROM (SELECT 1) d
LEFT JOIN inserted i ON TRUE
LEFT JOIN existing e ON TRUE;
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Concurrent Moderator Lock):**
| Step | Commenter | Moderator | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT locked_at` -> `NULL` | — | `posts.locked_at = NULL` | Passes check |
| 2 | — | `UPDATE posts SET locked_at = now()` | `posts.locked_at = T1` | Thread locked |
| 3 | `INSERT INTO comments` | — | 1 comment added after lock! | **Policy violated** |

**Fixed (1-Hit Guarded CTE):**
| Step | Commenter | Moderator | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | — | `UPDATE posts SET locked_at = now()` | `posts.locked_at = T1` | Thread locked |
| 2 | CTE checks `ps.is_locked = FALSE` -> 0 rows | — | `comments`: 0 new rows | **Returns `403 Locked`** |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 2–3 on write; `1 + N` on read.
- **Fixed round trips:** 1 on write; 2 on read (or 1 if joined with `users`).
- **Locking / Isolation:** `READ COMMITTED`; `INSERT ... SELECT` reads the committed `posts.locked_at` snapshot and `ON CONFLICT` locks only the `(post_id, idempotency_key)` index entry.
- **Consistency:** Strong consistency for thread lock enforcement and idempotency.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Cross-post `parentCommentId`** | Attacker passes a `parentId` from another post | `parent_ok` CTE checks `WHERE id = $4 AND post_id = $1`, rejecting with `400` |
| **Client retry on timeout** | `ON CONFLICT DO NOTHING` + `existing` CTE | Returns `200 OK` with original comment; no duplicate |
| **Deeply nested replies** | Recursive rendering degrades UI | Cap visual indentation at depth 3–5 or use flat `parent_id` + "View replies" |
| **Deleted author** | `users` row missing | `authorMap.get(...)` falls back to `"Deleted User"` |

## 11. Security & Privacy Notes
- **Cross-post parent injection:** Always verify `parentCommentId` belongs to the target `postId` in SQL so users cannot link comments across private/public posts.
- **Body sanitization:** Escape or sanitize Markdown/HTML on render; enforce max length (`5000` chars) at API and DB `CHECK` constraint.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | CTE with `INSERT ... SELECT ... ON CONFLICT DO NOTHING` + keyset `(created_at, id)` | Tuple comparison `(created_at, id) > ($2, $3)` uses composite index cleanly |
| **MySQL** | `INSERT IGNORE INTO comments ... SELECT ...` | Expand tuple comparison to `(created_at > ? OR (created_at = ? AND id > ?))` for older versions |
| **SQLite** | `INSERT OR IGNORE ... SELECT ...` | Use `(created_at > ? OR (created_at = ? AND id > ?))` |
| **MongoDB** | Embed small comments or store in `comments` collection with `{ postId, createdAt, _id }` index | Parent lock check requires multi-doc transaction or post `commentCount` guard |
| **DynamoDB** | `PK = POST#<id>`, `SK = COMMENT#<ts>#<id>` | `TransactWriteItems` with `ConditionCheck` on post's `lockedAt` |
| **Redis** | Optional ZSET cache for hot comment IDs | SQL remains authoritative for persistence and locking |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path | Post unlocked, valid `Idempotency-Key` | `201 Created`, 1 comment row |
| Idempotent retry | Same `Idempotency-Key` sent twice | `201` then `200`, still 1 row |
| Locked post | Set `posts.locked_at = now()`, post comment | `403 Forbidden`, 0 rows inserted |
| Cross-post parent | `parentCommentId` belongs to post B, submit to post A | `400 Bad Request`, 0 rows inserted |
| Keyset + N+1 | 25 comments from 5 authors, `limit=20` | Page 1 returns 20 items + `nextCursor`; total 2 SQL queries |

## 14. When NOT to Use It
- **Real-time live chat:** Use [Chat Message Send](./10-chat-message-send.md) with WebSocket fan-out instead of polling/keyset `GET` pages.
- **Arbitrary deep tree reordering:** If comments need full-tree recursive CTEs at huge depth, consider materialized paths (`ltree`) or closure tables.

## 15. Related Patterns
- [Insert with Parent Existence Check](../data-access/01-create/05-insert-with-parent-existence-check.md)
- [Keyset Pagination](../data-access/04-read/03-keyset-pagination.md)
- [Avoiding N+1](../data-access/04-read/02-avoiding-n-plus-one.md)
- [Pagination Contract](../api-patterns/01-resources/01-pagination-contract.md)

## 16. Interview Questions
<details>
<summary>1. Why use `(created_at, id) > (:ts, :id)` instead of `created_at > :ts` for keyset pagination?</summary>
Two comments can be created in the same millisecond (identical `created_at`). Adding `id` as a deterministic tie-breaker guarantees no rows are skipped or duplicated across page boundaries.
</details>

<details>
<summary>2. How does the 1-hit CTE prevent a comment from slipping in when a moderator locks the post?</summary>
The `INSERT` reads `posts` in the same statement (`FROM post_state WHERE is_locked = FALSE`). In `READ COMMITTED`, if the moderator's `UPDATE` committed first, `is_locked` is `TRUE` and 0 rows are inserted.
</details>

<details>
<summary>3. Why fetch `limit + 1` rows instead of running a separate `SELECT COUNT(*)`?</summary>
`COUNT(*)` scans all matching index entries for the post just to answer "is there a next page?". Fetching `limit + 1` rows and discarding the extra row costs almost zero extra I/O and eliminates an entire DB round trip.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Write the keyset pagination SQL query for `comments`</summary>

```sql
SELECT id, post_id, parent_id, author_id, body, created_at
FROM comments
WHERE post_id = $1
  AND (
      $2::timestamptz IS NULL
      OR (created_at, id) > ($2::timestamptz, $3::uuid)
  )
ORDER BY created_at ASC, id ASC
LIMIT $4;
```
</details>

## 18. Summary
- Validate post existence, `locked_at IS NULL`, `parentCommentId`, and `Idempotency-Key` in 1 SQL statement.
- Use keyset pagination `(created_at, id)` with `limit + 1` for stable, fast thread scrolling.
- Batch author lookups (`WHERE id = ANY(...)`) to eliminate N+1 queries.

## 19. Further Reading
- [Use The Index, Luke — Keyset Pagination](https://use-the-index-luke.com/no-offset)
- [PostgreSQL Row-Value Comparisons](https://www.postgresql.org/docs/current/functions-comparisons.html#ROW-WISE-COMPARISON)

---

**Navigation:** [Previous: 12-likes-and-counters](./12-likes-and-counters.md) | [Section Index](./README.md) | [Next: 14-search-and-autocomplete](./14-search-and-autocomplete.md)

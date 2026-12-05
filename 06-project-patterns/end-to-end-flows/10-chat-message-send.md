# End-to-End Flow 10: Chat Message Send

> **Intent:** Deliver real-time chat messages with optimistic UI feedback, single-statement membership verification and idempotent persistence, and reliable WebSocket fan-out without duplicate messages on retry.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both (Frontend + Backend + SQL + Redis + WebSocket) |
| **Prerequisites** | [Optimistic Chat Send with Ack](../frontend/04-realtime-and-media/02-optimistic-chat-send-with-ack.md), [Create If Not Exists in One Statement](../data-access/01-create/00-create-if-not-exists-in-one-statement.md) |
| **Datastores** | PostgreSQL / SQLite, Redis Pub/Sub, WebSocket Gateway |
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
In a team chat or messaging application, a user types a message and hits **Send** on a flaky mobile network. The UI must display the message immediately so the conversation feels instantaneous, even before the server confirms persistence. If the HTTP request times out after the server has already committed the message—or if the user double-taps Send—the client retries. Without end-to-end idempotency, the channel receives duplicate messages, or a user who was just removed from a private channel manages to slip a message through between a separate membership check and the insert.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Separate membership SELECT, non-idempotent INSERT, synchronous WS push
export async function sendMessageNaive(db, wsGateway, req) {
  const member = await db.query(
    'SELECT 1 FROM channel_members WHERE channel_id = $1 AND user_id = $2',
    [req.channelId, req.userId]
  );
  if (!member.rowCount) throw new Error('Forbidden'); // Round trip 1

  // Round trip 2: If client retries after timeout, creates a duplicate row!
  const msg = await db.query(
    'INSERT INTO messages (id, channel_id, sender_id, body) VALUES ($1, $2, $3, $4) RETURNING *',
    [crypto.randomUUID(), req.channelId, req.userId, req.body]
  );

  // If process crashes here, DB has the message but online clients never see it
  await wsGateway.broadcast(req.channelId, msg.rows[0]);
  return msg.rows[0];
}
```
**Why the naive approach breaks:**
1. **No idempotency on retry:** Every network timeout retry inserts a brand-new row with a new server UUID, producing duplicate messages in the channel history.
2. **TOCTOU membership race:** Checking `channel_members` in query 1 and inserting into `messages` in query 2 allows a user removed between those two queries to still post a message.
3. **Dual-write gap:** If the API crashes after `INSERT` commits but before `wsGateway.broadcast` runs, online recipients never receive the real-time event until they manually refresh.
4. **Poor perceived latency:** Waiting for the server round trip before rendering the message makes the chat feel sluggish on 3G/4G connections.

## 3. Forces and Constraints
- **Latency budget:** Optimistic UI render must happen in `< 16 ms` (1 frame); server `POST` + DB commit should complete in `< 30 ms` p95.
- **Ordering:** Messages within a channel need a monotonic server-assigned sequence or `(created_at, id)` order so all clients converge on the same order regardless of client clock skew.
- **Idempotency scope:** Uniqueness must be scoped to `(channel_id, client_message_id)` so a client UUID collision across channels or users cannot block legitimate sends.
- **At-least-once delivery:** WebSocket gateways can drop frames during reconnects; clients must reconcile optimistic messages via both HTTP ACK and WebSocket echo/gap-fill.

## 4. The Pattern
Combine **client-generated `clientMessageId`**, a **single-statement CTE/guarded `INSERT`**, and **Outbox / Redis Pub/Sub fan-out**:
1. The client generates a UUIDv4 `clientMessageId`, inserts the message locally in `"SENDING"` state, and sends `POST /channels/:id/messages`.
2. The API executes **one SQL statement** that verifies `channel_members` membership via `WHERE EXISTS (...)` and inserts with `ON CONFLICT (channel_id, client_message_id) DO NOTHING`, returning the newly inserted row—or the existing row on retry—plus a `created` flag.
3. Only when `created === true` does the API write an outbox event (in the same TX) or publish to Redis Pub/Sub (`channel:<id>:events`), which WebSocket gateway nodes fan out to connected sockets.
4. The client reconciles its `"SENDING"` bubble to `"SENT"` upon receiving either the HTTP `201/200` ACK or the WebSocket broadcast matching `clientMessageId`.

```mermaid
flowchart LR
    UI["Client UI (Optimistic SENDING)"] -->|"POST /channels/:id/messages (clientMessageId)"| API["API Server"]
    API -->|"1 SQL: Membership check + ON CONFLICT DO NOTHING"| DB[("PostgreSQL (messages + outbox)")]
    DB -->|"Commit + Outbox / Redis PubSub"| Pub["Redis Pub/Sub"]
    Pub -->|"Broadcast"| WS["WebSocket Gateway"]
    WS -->|"Ack / Echo (clientMessageId)"| UI
    WS -->|"New Message"| Other["Other Channel Members"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
INTERFACE MessageStore
    METHOD insertIfMember(channelId, senderId, clientMessageId, body) -> { message, created, isMember }
END INTERFACE

INTERFACE EventBus
    METHOD publish(topic, payload) -> VOID
END INTERFACE

FUNCTION sendMessage(store, eventBus, input)
    IF input.body is empty OR length(input.body) > 4000 THEN
        RETURN Error(400, "Invalid message body")
    END IF

    result = store.insertIfMember(
        input.channelId,
        input.senderId,
        input.clientMessageId,
        input.body
    )

    IF NOT result.isMember THEN
        RETURN Error(403, "Not a member of this channel")
    END IF

    IF result.created THEN
        eventBus.publish("channel:" + input.channelId, {
            type: "message.created",
            message: result.message
        })
    END IF

    RETURN { status: result.created ? 201 : 200, message: result.message }
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free Ports & Adapters implementation (ES2024+)
export async function sendChatMessage(store, eventBus, { channelId, senderId, clientMessageId, body }) {
  const trimmed = typeof body === 'string' ? body.trim() : '';
  if (!trimmed || trimmed.length > 4000) {
    return { status: 400, error: 'Message body must be 1..4000 characters' };
  }
  if (!clientMessageId) {
    return { status: 400, error: 'clientMessageId is required' };
  }

  // 1 atomic DB round trip: verifies membership + idempotent insert (or returns existing row)
  const { isMember, created, message } = await store.insertMessageIfMember({
    channelId,
    senderId,
    clientMessageId,
    body: trimmed,
  });

  if (!isMember) {
    return { status: 403, error: 'Forbidden: user is not a channel member' };
  }

  // Only fan out on the first creation; retries return the existing row silently
  if (created) {
    await eventBus.publish(`channel:${channelId}`, {
      type: 'message.created',
      message,
    });
  }

  return { status: created ? 201 : 200, message };
}

// Client-side optimistic reconciliation helper
export function reconcileOptimisticSend(localMessages, serverMessage) {
  const idx = localMessages.findIndex(
    (m) => m.clientMessageId === serverMessage.clientMessageId
  );
  if (idx === -1) {
    return [...localMessages, { ...serverMessage, status: 'SENT' }];
  }
  const next = localMessages.slice();
  next[idx] = { ...serverMessage, status: 'SENT' };
  return next;
}
```

### Step-by-Step Explanation
1. **Input boundary validation:** `sendChatMessage` validates `body` length and `clientMessageId` presence before touching the database, rejecting malformed payloads in microseconds.
2. **Single-statement persistence (`insertMessageIfMember`):** The store adapter runs a CTE that checks `channel_members` and attempts an `INSERT ... ON CONFLICT (channel_id, client_message_id) DO NOTHING`. If a conflict occurs, the CTE `SELECT`s the already-committed row and returns `created: false`.
3. **Conditional fan-out:** `eventBus.publish` is only invoked when `created === true`. Retried HTTP requests still receive `200 OK` with the canonical `message` (including server `id` and `seq`), but never trigger duplicate WebSocket broadcasts.
4. **Client reconciliation:** `reconcileOptimisticSend` matches the incoming `clientMessageId` (whether it arrives first via HTTP response or via WebSocket broadcast) and promotes the local `"SENDING"` item to `"SENT"` with the authoritative server `id` and timestamp.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C1 as Sender Client
    participant API as Chat API
    participant DB as PostgreSQL
    participant Redis as Redis Pub/Sub
    participant WS as WS Gateway
    participant C2 as Recipient Client

    C1->>C1: Generate clientMessageId, render "SENDING"
    C1->>API: POST /channels/c1/messages (clientMessageId)
    API->>DB: CTE: check membership + INSERT ON CONFLICT DO NOTHING
    DB-->>API: { message, created: true, isMember: true }
    API->>Redis: PUBLISH channel:c1 (message.created)
    API-->>C1: 201 Created (message)
    C1->>C1: Reconcile "SENDING" -> "SENT"
    Redis-->>WS: Deliver message.created
    WS-->>C1: WS push (deduped by clientMessageId)
    WS-->>C2: WS push (append message)
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE channel_members (
    channel_id UUID NOT NULL,
    user_id    UUID NOT NULL,
    role       TEXT NOT NULL DEFAULT 'member',
    joined_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (channel_id, user_id)
);

CREATE TABLE messages (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    channel_id        UUID NOT NULL,
    sender_id         UUID NOT NULL,
    client_message_id UUID NOT NULL,
    seq               BIGINT GENERATED ALWAYS AS IDENTITY,
    body              TEXT NOT NULL CHECK (char_length(body) BETWEEN 1 AND 4000),
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT uq_channel_client_msg UNIQUE (channel_id, client_message_id)
);

CREATE INDEX idx_messages_channel_seq ON messages (channel_id, seq DESC);

-- Single-statement membership check + idempotent insert (PostgreSQL)
WITH member_check AS (
    SELECT 1 AS ok
    FROM channel_members
    WHERE channel_id = $1 AND user_id = $2
),
inserted AS (
    INSERT INTO messages (channel_id, sender_id, client_message_id, body)
    SELECT $1, $2, $3, $4
    FROM member_check
    ON CONFLICT (channel_id, client_message_id) DO NOTHING
    RETURNING *, TRUE AS created
),
existing AS (
    SELECT m.*, FALSE AS created
    FROM messages m
    JOIN member_check mc ON TRUE
    WHERE m.channel_id = $1 AND m.client_message_id = $3
      AND NOT EXISTS (SELECT 1 FROM inserted)
)
SELECT
    EXISTS (SELECT 1 FROM member_check) AS is_member,
    COALESCE(i.id, e.id) AS id,
    COALESCE(i.seq, e.seq) AS seq,
    COALESCE(i.created, e.created) AS created,
    COALESCE(i.created_at, e.created_at) AS created_at
FROM (SELECT 1) AS dummy
LEFT JOIN inserted i ON TRUE
LEFT JOIN existing e ON TRUE;
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Timeout Retry):**
| Step | Request 1 | Request 2 (Retry) | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT` member -> OK | — | `messages`: 0 rows | Membership verified |
| 2 | `INSERT` new UUID `m1` -> OK | — | `messages`: `[m1]` | Client times out before `201` |
| 3 | — | `SELECT` member -> OK | `messages`: `[m1]` | Client retries |
| 4 | — | `INSERT` new UUID `m2` -> OK | `messages`: `[m1, m2]` | **Duplicate message in channel** |

**Fixed (Idempotent `client_message_id` CTE):**
| Step | Request 1 | Request 2 (Retry) | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CTE: member OK, `INSERT` `cmid-1` -> `created=true` | — | `messages`: `[cmid-1]` | Published to Redis; client times out |
| 2 | — | CTE: member OK, `ON CONFLICT DO NOTHING` -> `existing` | `messages`: `[cmid-1]` | Returns `200` with `created=false` |
| 3 | — | No Redis publish | `messages`: `[cmid-1]` | **Zero duplicates in DB or WS** |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 3+ (membership `SELECT`, message `INSERT`, outbox/broadcast).
- **Fixed round trips:** 1 SQL round trip (membership check + idempotent insert + optional outbox insert) + 1 Redis `PUBLISH` (or 0 if outbox worker tails DB).
- **Locking / Isolation:** Works under `READ COMMITTED`. `ON CONFLICT (channel_id, client_message_id)` takes a brief index value lock on the unique key only if two identical retries arrive simultaneously.
- **Consistency:** Strong per-channel ordering via server-assigned `seq` / `created_at`; eventual real-time delivery over WebSocket with catch-up via `GET /channels/:id/messages?afterSeq=...`.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Client retry after timeout** | `ON CONFLICT` skips insert; `existing` CTE returns original row | Return `200 OK` with canonical row; skip Redis publish |
| **User kicked concurrently** | `member_check` returns 0 rows | `INSERT` inserts 0 rows; API returns `403 Forbidden` |
| **Redis Pub/Sub drop** | API commits DB row, Redis `PUBLISH` fails | Write to `outbox` table in same TX so relay worker retries publish |
| **WS arrives before HTTP ACK** | Client receives own message over WS while HTTP `POST` is still in flight | `reconcileOptimisticSend` matches `clientMessageId` and marks `"SENT"` |
| **Offline send** | Network unavailable | Keep message in local `"FAILED"` / `"QUEUED"` state with retry button using same `clientMessageId` |

## 11. Security & Privacy Notes
- **Membership enforcement:** Never trust `senderId` from request body; derive `senderId` from verified session/JWT and enforce `channel_members` inside the same SQL statement.
- **XSS prevention:** Store raw text and escape/sanitize on render; never store or broadcast unescaped HTML.
- **Rate limiting:** Apply per-user and per-channel token-bucket rate limits at the API/WebSocket gateway to prevent channel flooding.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | CTE with `INSERT ... ON CONFLICT (channel_id, client_message_id) DO NOTHING RETURNING *` | Requires `UNIQUE (channel_id, client_message_id)` |
| **MySQL** | `INSERT IGNORE` or `ON DUPLICATE KEY UPDATE id = LAST_INSERT_ID(id)` | `ROW_COUNT()` is 1 for insert, 0 for ignored |
| **SQLite** | `INSERT OR IGNORE` + follow-up `SELECT` inside `BEGIN IMMEDIATE` | Single-writer lock serializes concurrent writes |
| **MongoDB** | `findOneAndUpdate` with `$setOnInsert` + `upsert: true` + unique index | Requires separate membership check or embedded member array |
| **DynamoDB** | `PutItem` with `ConditionExpression: "attribute_not_exists(clientMessageId)"` | Membership check requires `TransactWriteItems` with `ConditionCheck` |
| **Redis** | `XADD` to stream + Lua script for `SET NX` dedupe key | Not durable as primary history unless AOF + DB sink is used |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path | Member sends valid message | `201 Created`, 1 DB row, 1 Redis event, client transitions `SENDING -> SENT` |
| Concurrent duplicate retry | Send same `clientMessageId` twice concurrently | 1 DB row total, 1 `201`, 1 `200`, only 1 WS broadcast |
| Removed member | Delete user from `channel_members`, send message | `403 Forbidden`, 0 rows inserted |
| WS-before-HTTP race | Delay HTTP response, deliver WS echo first | Client deduplicates by `clientMessageId`, no duplicate bubble |

## 14. When NOT to Use It
- **Ephemeral typing indicators or cursor presence:** Do not persist to SQL or assign `clientMessageId`—publish directly to Redis Pub/Sub / WebSocket with fire-and-forget semantics.
- **Single-user scratchpads:** If there are no concurrent recipients, simple `PUT` with versioned autosave is simpler.

## 15. Related Patterns
- [Optimistic Chat Send with Ack](../frontend/04-realtime-and-media/02-optimistic-chat-send-with-ack.md)
- [WebSocket Reconnect and Resume](../frontend/04-realtime-and-media/00-websocket-reconnect-and-resume.md)
- [Create If Not Exists in One Statement](../data-access/01-create/00-create-if-not-exists-in-one-statement.md)
- [Enqueue via Outbox](../async-and-caching/01-queues-and-workers/00-enqueue-via-outbox.md)

## 16. Interview Questions
<details>
<summary>1. Why scope the unique constraint to (channel_id, client_message_id) instead of just client_message_id?</summary>
Scoping to `(channel_id, client_message_id)` prevents a malicious or buggy client from colliding with another user's or another channel's UUID, and keeps the unique index partition-friendly if `messages` is sharded by `channel_id`.
</details>

<details>
<summary>2. How do you handle a WebSocket broadcast arriving at the sender before the HTTP POST response returns?</summary>
Both the HTTP response and the WebSocket payload include `clientMessageId`. The client's reducer (`reconcileOptimisticSend`) looks up any local message with that `clientMessageId` and updates it in place to `"SENT"` with the server `id` and `seq`, ignoring whichever confirmation arrives second.
</details>

<details>
<summary>3. Why not send chat messages exclusively over WebSocket without an HTTP POST?</summary>
HTTP `POST` gives standard status codes (`401`, `403`, `429`), straightforward load balancing, and easy retry semantics, whereas WebSocket frames lack built-in request/response semantics unless you build a custom RPC correlation layer. Many production apps use HTTP `POST` for sends and WebSocket for fan-out.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Extend the CTE to also insert an Outbox row atomically</summary>

```sql
WITH member_check AS (
    SELECT 1 AS ok FROM channel_members WHERE channel_id = $1 AND user_id = $2
),
inserted AS (
    INSERT INTO messages (channel_id, sender_id, client_message_id, body)
    SELECT $1, $2, $3, $4 FROM member_check
    ON CONFLICT (channel_id, client_message_id) DO NOTHING
    RETURNING *
),
outbox_ins AS (
    INSERT INTO outbox (event_type, payload)
    SELECT 'message.created', row_to_json(inserted)::jsonb
    FROM inserted
)
SELECT * FROM inserted;
```
</details>

## 18. Summary
- Generate `clientMessageId` on the client and render `"SENDING"` immediately for zero-latency UX.
- Combine membership verification and `ON CONFLICT (channel_id, client_message_id) DO NOTHING` in one SQL statement to eliminate TOCTOU races and duplicate retries.
- Fan out via Outbox / Redis Pub/Sub only when `created === true`, and reconcile on the client using `clientMessageId`.

## 19. Further Reading
- [PostgreSQL INSERT ... ON CONFLICT Documentation](https://www.postgresql.org/docs/current/sql-insert.html)
- [Discord: How Discord Stores Trillions of Messages](https://discord.com/blog/how-discord-stores-trillions-of-messages)

---

**Navigation:** [Previous: 09-file-upload-and-processing](./09-file-upload-and-processing.md) | [Section Index](./README.md) | [Next: 11-notifications-fan-out](./11-notifications-fan-out.md)

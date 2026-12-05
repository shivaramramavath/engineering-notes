# Delivery Acknowledgement and Ordering

> **Intent:** Guarantee exactly-once message display and identical timeline ordering across all clients by assigning a monotonic per-channel `seq` atomically on the server, returning an explicit `ACK`, and having clients deduplicate by `serverId`/`clientMessageId` and sort strictly by `seq`.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both |
| **Prerequisites** | [Fan-Out and Pub/Sub](./01-fan-out-and-pubsub.md), [Delivery Guarantees](../00-foundations/01-delivery-guarantees.md) |
| **Datastores** | SQL (PostgreSQL/MySQL/SQLite), Redis, Client State |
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
In real-time chat and collaborative feeds, users expect instant feedback ("optimistic send") and a consistent conversation order across every device. Over unreliable mobile networks and multi-node backends, three bugs constantly appear:
1. **Duplicate messages on retry:** Alice's client sends `"On my way"`, the `ACK` is lost over 3G, and her client retries—creating two identical `"On my way"` rows in the database.
2. **Divergent message order:** Bob and Alice have slightly skewed device clocks, or two API nodes commit concurrently and publish to Redis Pub/Sub out of order. Alice sees `[Msg A, Msg B]` while Bob sees `[Msg B, Msg A]`.
3. **Stuck "Sending..." state:** Because a broadcast arrived before or without correlating to the sender's optimistic bubble, the UI shows both a gray `"Sending..."` bubble and the confirmed message.

## 2. The Naive Approach (and Why It Fails)
```js
// Naive: trust client timestamp, no idempotency key, append in arrival order
socket.on("send_message", async (msg) => {
  const saved = await db.insertMessage({
    channelId: msg.channelId,
    body: msg.body,
    createdAt: msg.clientTimestamp, // Skewed client clock!
  });
  pubsub.publish(`channel:${msg.channelId}`, saved);
});
```
Why this fails:
- **No idempotency on retry:** Retrying after a dropped `ACK` inserts a second row with a new `serverId`.
- **Clock skew & tie collisions:** Client clocks can be minutes off or identical down to the millisecond; sorting by `clientTimestamp` causes messages to jump backward in the timeline.
- **Arrival-order race:** Even with server `NOW()`, Transaction 1 (`t=10.001ms`) might take 5ms to reach Redis Pub/Sub while Transaction 2 (`t=10.002ms`) reaches Redis first—causing subscribers to render `T2` before `T1`.

## 3. Forces and Constraints
- **Total Order per Channel:** All participants in `channel:42` must converge on the exact same message order, regardless of network jitter or clock skew.
- **Idempotent Retries:** Network retries of the same `clientMessageId` must return the original `serverId` and `seq` without creating a duplicate message.
- **Optimistic UI Reconciliation:** The sender's UI needs to match the server `ACK` (`clientMessageId` → `serverId`, `seq`) seamlessly.
- **Gap Detection:** Clients must be able to tell if they missed a message (`incoming.seq > lastSeenSeq + 1`) so they can trigger a targeted backfill.
- **Minimal Contention:** Sequencing per channel (not one global sequence across the entire platform) keeps row locks scoped to a single active room.

## 4. The Pattern
Combine **idempotent server-side sequencing** with **client-side deduplication and `seq` ordering**:
1. **Client Optimistic Send:** Client generates a UUID `clientMessageId`, inserts a `"pending"` bubble locally, and sends `{ channelId, clientMessageId, body }`.
2. **Server Atomic `seq` + Idempotency:** Inside a single database transaction, the server checks/inserts `(channel_id, sender_id, client_message_id)`. Only on a *new* insert does it atomically increment `channels.last_seq` (`UPDATE channels SET last_seq = last_seq + 1 RETURNING last_seq`) and store `seq` on the message.
3. **Server `ACK` + Fan-Out:** Server sends an explicit `ACK` `{ type: "ack", clientMessageId, serverId, seq }` to the sender and publishes `{ type: "message.created", serverId, clientMessageId, seq, ... }` to `channel:<id>`.
4. **Client Deduplicate & Order:** Client reconciles by `clientMessageId` (replacing the pending bubble), deduplicates by `serverId`, and maintains the list sorted by `seq`.

```mermaid
flowchart LR
    C["Client\n(Optimistic msg +\nclientMessageId)"] -->|send| S["API / Gateway"]
    S -->|"1. Atomic TX:\nIdempotent insert +\nper-channel seq"| DB["Database"]
    DB -->|"{serverId, seq}"| S
    S -->|"2a. ACK (clientMessageId, serverId, seq)"| C
    S -->|"2b. PUBLISH (serverId, seq)"| PS["Pub/Sub"]
    PS -->|"3. Client dedups by\nserverId & sorts by seq"| All["All Clients"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
INTERFACE MessageSequenceStore
    // Atomically deduplicates by (channelId, senderId, clientMessageId)
    // and assigns next monotonic per-channel seq on first insert.
    FUNCTION insertWithSequence(channelId, senderId, clientMessageId, body) -> { message, isDuplicate }
END INTERFACE

FUNCTION handleSendMessage(store, pubsub, input)
    result = store.insertWithSequence(
        input.channelId,
        input.senderId,
        input.clientMessageId,
        input.body
    )

    IF NOT result.isDuplicate THEN
        pubsub.publish("channel:" + input.channelId, result.message)
    END IF

    RETURN {
        type: "ack",
        clientMessageId: input.clientMessageId,
        serverId: result.message.serverId,
        seq: result.message.seq
    }
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free Server Sequencer & Client Timeline Buffer (ES2024+)

export class MessageSequencerService {
  #store;
  #pubsub;

  constructor(storePort, pubsubPort) {
    this.#store = storePort;
    this.#pubsub = pubsubPort;
  }

  async sendMessage({ channelId, senderId, clientMessageId, body }) {
    const { message, isDuplicate } = await this.#store.insertIdempotentWithSeq({
      channelId,
      senderId,
      clientMessageId,
      body,
    });

    if (!isDuplicate) {
      await this.#pubsub.publish(
        `channel:${channelId}`,
        JSON.stringify({ type: "message.created", ...message })
      );
    }

    return {
      type: "ack",
      clientMessageId,
      serverId: message.serverId,
      seq: message.seq,
    };
  }
}

export class ClientTimelineBuffer {
  #confirmedByServerId = new Map(); // serverId -> message
  #pendingByClientId = new Map();  // clientMessageId -> optimistic message
  #lastContiguousSeq = 0;

  addOptimistic(clientMessageId, body) {
    const optimistic = {
      clientMessageId,
      serverId: null,
      seq: Number.MAX_SAFE_INTEGER,
      status: "sending",
      body,
    };
    this.#pendingByClientId.set(clientMessageId, optimistic);
    return optimistic;
  }

  applyAck({ clientMessageId, serverId, seq }) {
    const pending = this.#pendingByClientId.get(clientMessageId);
    if (pending) {
      this.#pendingByClientId.delete(clientMessageId);
      if (!this.#confirmedByServerId.has(serverId)) {
        this.#confirmedByServerId.set(serverId, {
          ...pending,
          serverId,
          seq,
          status: "sent",
        });
      }
    }
    this.#advanceContiguousSeq();
  }

  applyIncoming(message) {
    if (this.#confirmedByServerId.has(message.serverId)) {
      return { gapDetected: false };
    }
    if (message.clientMessageId) {
      this.#pendingByClientId.delete(message.clientMessageId);
    }
    this.#confirmedByServerId.set(message.serverId, {
      ...message,
      status: "sent",
    });

    const gapDetected =
      this.#lastContiguousSeq > 0 && message.seq > this.#lastContiguousSeq + 1;
    this.#advanceContiguousSeq();
    return { gapDetected, expectedFromSeq: this.#lastContiguousSeq + 1 };
  }

  getOrderedMessages() {
    const confirmed = [...this.#confirmedByServerId.values()].sort(
      (a, b) => a.seq - b.seq
    );
    return [...confirmed, ...this.#pendingByClientId.values()];
  }

  #advanceContiguousSeq() {
    const seqs = new Set(
      [...this.#confirmedByServerId.values()].map((m) => m.seq)
    );
    while (seqs.has(this.#lastContiguousSeq + 1)) {
      this.#lastContiguousSeq++;
    }
  }
}
```

### Step-by-Step Explanation
1. **`MessageSequencerService.sendMessage`:** Calls `store.insertIdempotentWithSeq()`. If `isDuplicate` is `true` (a client retry), it skips re-publishing to Pub/Sub and still returns the original `ack` (`serverId`, `seq`) so the retrying client reconciles cleanly.
2. **`ClientTimelineBuffer.addOptimistic`:** Stores unconfirmed messages in `#pendingByClientId` so they render at the bottom of the chat while in flight.
3. **`applyAck` & `applyIncoming`:** Both methods deduplicate by `serverId` and clear any matching `clientMessageId` from `#pendingByClientId`—handling the common race where the Pub/Sub broadcast arrives *before* the HTTP/WS `ACK` (or vice versa).
4. **Total ordering by `seq`:** `getOrderedMessages()` sorts all confirmed messages strictly by `seq`, guaranteeing identical ordering across all clients regardless of arrival order or clock skew.
5. **Gap detection:** `#advanceContiguousSeq()` tracks the highest contiguous `seq`; if `message.seq > #lastContiguousSeq + 1`, `applyIncoming()` flags `gapDetected: true` so the client can fetch missing messages.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant Alice as Alice (Client)
    participant API as Gateway / API
    participant DB as PostgreSQL
    participant Redis as Redis Pub/Sub
    participant Bob as Bob (Client)

    Alice->>Alice: addOptimistic(cid="c1", "Hi")
    Alice->>API: send(channel=42, cid="c1", "Hi")
    API->>DB: TX: insert idempotent + next seq
    DB-->>API: {serverId:"s99", seq:108, isDuplicate:false}
    API->>Redis: PUBLISH channel:42 (s99, cid="c1", seq=108)
    API-->>Alice: ACK (cid="c1", s99, seq=108)

    Redis-->>Alice: message.created (s99, cid="c1", seq=108)
    Alice->>Alice: Dedup by serverId="s99", status="sent"
    Redis-->>Bob: message.created (s99, cid="c1", seq=108)
    Bob->>Bob: Insert at seq=108

    Note over Alice,API: If ACK was lost & Alice retries cid="c1":
    Alice->>API: retry(channel=42, cid="c1", "Hi")
    API->>DB: TX: ON CONFLICT returns (s99, seq=108)
    API-->>Alice: ACK (cid="c1", s99, seq=108)
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE channels (
    id          UUID PRIMARY KEY,
    last_seq    BIGINT NOT NULL DEFAULT 0
);

CREATE TABLE messages (
    server_id          UUID PRIMARY KEY,
    channel_id         UUID NOT NULL REFERENCES channels(id),
    seq                BIGINT NOT NULL,
    sender_id          UUID NOT NULL,
    client_message_id  UUID NOT NULL,
    body               TEXT NOT NULL,
    created_at         TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT uq_messages_channel_seq UNIQUE (channel_id, seq),
    CONSTRAINT uq_messages_idempotency UNIQUE (channel_id, sender_id, client_message_id)
);
```
Atomic PostgreSQL implementation pattern (using a CTE / `ON CONFLICT`):
```sql
-- Inside BEGIN ... COMMIT:
-- 1) Check idempotency first or lock channel row only on new insert
WITH existing AS (
    SELECT server_id, seq
    FROM messages
    WHERE channel_id = $1 AND sender_id = $2 AND client_message_id = $3
),
next_seq AS (
    UPDATE channels
    SET last_seq = last_seq + 1
    WHERE id = $1 AND NOT EXISTS (SELECT 1 FROM existing)
    RETURNING last_seq
)
INSERT INTO messages (server_id, channel_id, seq, sender_id, client_message_id, body)
SELECT $4, $1, next_seq.last_seq, $2, $3, $5
FROM next_seq
ON CONFLICT (channel_id, sender_id, client_message_id) DO NOTHING
RETURNING server_id, seq;
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (No `seq`, no `clientMessageId`):**
| Step | Event | DB State | Alice UI | Bob UI |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Alice sends `"Hi"` (`t=10:00:05`) | Row 1 (`"Hi"`) | Shows `"Hi"` | Shows `"Hi"` |
| 2 | `ACK` lost; Alice retries `"Hi"` | Row 2 (`"Hi"`) | Shows **2× `"Hi"`** | Shows **2× `"Hi"`** |
| 3 | Bob sends `"Yo"` (`t=10:00:02` skewed clock) | Row 3 (`"Yo"`) | Jumps `"Yo"` **above** `"Hi"` | Different order |

**Fixed (`seq` + `clientMessageId` + `serverId`):**
| Step | Event | DB State | Alice UI | Bob UI |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Alice sends `cid=c1` `"Hi"` | `(s99, seq=108, cid=c1)` | Pending `c1` → Sent `(s99, 108)` | Renders `(s99, 108)` |
| 2 | Alice retries `cid=c1` `"Hi"` | `ON CONFLICT` → returns `(s99, 108)` | Deduped (`s99` exists) | No duplicate broadcast |
| 3 | Bob sends `cid=c2` `"Yo"` | `(s100, seq=109, cid=c2)` | Renders `(s100, 109)` after `108` | Renders `(s100, 109)` after `108` |

## 9. Round Trips, Locks & Consistency Level
- **Write round trips:** 1 DB transaction (idempotency check + `channels.last_seq` increment + `messages` insert) + 1 Redis `PUBLISH`.
- **Locking:** `UPDATE channels SET last_seq = last_seq + 1 WHERE id = $1` acquires a short row-level lock on **only that single channel's row** for the duration of the commit (~1–2ms), serializing `seq` assignment per channel without blocking any other channel.
- **Consistency:** Strict linearizable per-channel ordering (`seq` 1, 2, 3...) backed by `UNIQUE (channel_id, seq)`.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **DB `seq` rollback leaves a gap** | Transaction 108 rolls back after 109 starts; `seq` jumps `107 → 109` | Treat `seq` as monotonically increasing, not necessarily gap-free—or only wait briefly (e.g. 500ms) before triggering backfill on gaps |
| **Broadcast arrives before `ACK`** | Sender receives `message.created` over WS before HTTP `POST` response returns | Both `applyIncoming` and `applyAck` check `clientMessageId` and `serverId`, making arrival order irrelevant |
| **Retry storm on offline client** | Client queues 20 messages offline and flushes all 20 at once | Send queued messages sequentially (or assign client send order) so `seq` matches the user's intended order |
| **Idempotency key reuse** | Buggy client reuses the same `clientMessageId` for two different messages | Always generate a fresh UUIDv4 per user send action; optionally verify `body` hash matches on conflict |

## 11. Security & Privacy Notes
- **Never trust client-supplied `seq` or `serverId`:** The server must always generate `serverId` and `seq` inside the database transaction; otherwise a malicious client could overwrite history or inject `seq=999999` to break gap detection.
- **Scope idempotency to `(channel_id, sender_id, client_message_id)`:** Scoping by `sender_id` prevents User B from colliding with or probing User A's `clientMessageId`.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `UPDATE channels SET last_seq = last_seq + 1 RETURNING last_seq` + `ON CONFLICT DO NOTHING` | Holds row lock on `channels` row until `COMMIT`; keep TX tiny |
| **MySQL** | `SELECT last_seq FROM channels WHERE id = ? FOR UPDATE` + `UPDATE` + `INSERT IGNORE` | Same per-channel row lock; avoid holding TX open across network calls |
| **SQLite** | `BEGIN IMMEDIATE` + `UPDATE ... RETURNING` | Single-writer lock applies database-wide; works well for moderate write rates |
| **Redis** | Lua script: `SETNX idemp:<cid> <sid>` + `INCR channel:<id>:seq` | Fast (`O(1)`), but volatile unless persisted via AOF/Streams or backed by SQL |
| **DynamoDB** | `TransactWriteItems`: `Update` channel `last_seq` + `Put` message with `attribute_not_exists(idempotencyKey)` | 100-item / 4 MB transaction limit; costs 2× WCUs |
| **Client State** | `Map<serverId, msg>` + `Map<clientMessageId, pendingMsg>` | Always sort by `seq`, never by `Date.now()` |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path `ACK` | Client sends `cid=c1`, server returns `(s1, seq=1)` | Pending bubble transitions from `"sending"` to `"sent"` at `seq=1` |
| Duplicate retry | Send `cid=c1` twice concurrently | DB contains 1 row; both calls return identical `(s1, seq=1)`; Pub/Sub fires once |
| Out-of-order arrival | Deliver `seq=3` then `seq=2` to `ClientTimelineBuffer` | `getOrderedMessages()` returns `[seq=2, seq=3]` |
| Gap detection | Client has `seq=1`, receives `seq=3` | `applyIncoming` returns `{ gapDetected: true, expectedFromSeq: 2 }` |
| Broadcast before `ACK` | Call `applyIncoming(s1, cid=c1, seq=1)` then `applyAck(c1, s1, 1)` | Single message rendered, zero duplicates |

## 14. When NOT to Use It
- **Ephemeral typing/cursor/telemetry streams:** High-frequency mouse cursors (60 Hz) or typing indicators don't need DB-backed `seq` or `ACK`s—drop stale frames and overwrite latest state.
- **Unordered analytics / fire-and-forget logs:** When total ordering per channel is unnecessary, an auto-generated UUID/ULID without a channel row lock scales higher.

## 15. Related Patterns
- [Fan-Out and Pub/Sub](./01-fan-out-and-pubsub.md)
- [Reconnect and Resume](./04-reconnect-and-resume.md)
- [Retries Without Idempotency (Anti-Pattern)](../../anti-patterns-and-decisions/07-retries-without-idempotency.md)
- [Optimistic Chat Send with Ack (Frontend)](../../frontend/04-realtime-and-media/02-optimistic-chat-send-with-ack.md)

## 16. Interview Questions
1. **Why can't we use `created_at` timestamps (or UUIDv7) instead of a per-channel `seq` for chat ordering?**
<details>
<summary>Answer</summary>
Even server-generated timestamps (`NOW()`) can tie under concurrent writes, suffer NTP clock adjustments, or fail to reveal whether a message was missed in transit. A monotonic per-channel integer `seq` (`1, 2, 3...`) provides an unambiguous total order and makes gap detection (`incoming.seq > lastSeenSeq + 1`) trivial.
</details>

2. **How do you prevent a retry from incrementing `last_seq` and wasting sequence numbers?**
<details>
<summary>Answer</summary>
Check for an existing `(channel_id, sender_id, client_message_id)` row *before* incrementing `channels.last_seq` (or use a CTE that only executes `UPDATE channels` when `NOT EXISTS` in `messages`), all inside the same transaction with a `UNIQUE` constraint as the final safety net.
</details>

3. **What happens if the WebSocket `message.created` broadcast arrives at the sender's client before the HTTP `ACK`?**
<details>
<summary>Answer</summary>
Because both the `ACK` and the broadcast carry `clientMessageId` and `serverId`, the client's `applyIncoming()` method removes the matching `clientMessageId` from the pending map and inserts the confirmed message keyed by `serverId`. When the `ACK` arrives milliseconds later, `applyAck()` sees `serverId` already exists and becomes a no-op.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Add a bounded gap-wait timer before triggering backfill</summary>
```pseudo
// Avoid triggering a REST backfill if seq=108 is just 50ms behind seq=109 in Pub/Sub
ON applyIncoming(message)
    IF message.seq > lastContiguousSeq + 1 THEN
        IF gapTimer IS NULL THEN
            gapTimer = setTimeout(() => fetchMissingSince(lastContiguousSeq), 500)
        END IF
    ELSE IF message.seq == lastContiguousSeq + 1 THEN
        advanceContiguousSeq()
        IF noGapsRemain() AND gapTimer IS NOT NULL THEN
            clearTimeout(gapTimer)
            gapTimer = NULL
        END IF
    END IF
END ON
```
</details>

## 18. Summary
- **Assign a monotonic per-channel `seq` on the server** inside the message commit transaction—never rely on client clocks or arrival order.
- **Deduplicate idempotently** on `(channel_id, sender_id, client_message_id)` on the server, and by `serverId`/`clientMessageId` on the client.
- **Return an explicit `ACK`** (`serverId`, `clientMessageId`, `seq`) so optimistic UI bubbles reconcile cleanly even when broadcasts and `ACK`s race.

## 19. Further Reading
- [PostgreSQL Docs: `INSERT ... ON CONFLICT`](https://www.postgresql.org/docs/current/sql-insert.html)
- [Martin Kleppmann: Designing Data-Intensive Applications — Total Order Broadcast](https://dataintensive.net/)

---

**Navigation:** [Previous: Presence and Typing Indicators](./02-presence-and-typing-indicators.md) | [Section Index](./README.md) | [Next: Reconnect and Resume](./04-reconnect-and-resume.md)

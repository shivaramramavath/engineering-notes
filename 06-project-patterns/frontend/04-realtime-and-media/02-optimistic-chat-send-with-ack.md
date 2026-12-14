# Optimistic Chat Send with Ack

> **Intent:** Render outgoing chat messages immediately using a client-generated `clientMessageId` and reconcile them idempotently against server acknowledgments and real-time broadcasts so retries never duplicate messages.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both |
| **Prerequisites** | [WebSocket Reconnect and Resume](./00-websocket-reconnect-and-resume.md), [Retries Without Idempotency](../../anti-patterns-and-decisions/07-retries-without-idempotency.md) |
| **Datastores** | Client State, SQL (`UNIQUE (channel_id, client_message_id)`) |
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

In messaging apps (Slack, Discord, WhatsApp), users expect pressing **Enter** to display their message in < 16ms—even on a 300ms 3G connection. Waiting for the server round trip before rendering makes the chat feel sluggish. However, rendering optimistically introduces two classic bugs:

1. **Duplicate bubbles:** The client appends an optimistic message, the server commits it and broadcasts it back over the WebSocket, and the client appends a *second* copy because it cannot correlate the broadcast with the optimistic item.
2. **Duplicate sends on retry:** A network timeout occurs after the server already inserted the row. The user clicks **Retry**, and without an idempotency key, the message is posted twice.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: waits for server or appends without a stable clientMessageId
async function sendMessageNaive(channelId, text, state) {
  const tempId = Date.now();
  state.messages.push({ id: tempId, text, status: 'SENDING' });
  const saved = await api.post(`/channels/${channelId}/messages`, { text });
  // Bug 1: If WS broadcast arrives before POST returns, message appears twice
  // Bug 2: Retrying after a 504 timeout inserts a second row in the DB
  state.messages.push(saved);
}
```

**Why this fails:**
- **No correlation key:** `tempId = Date.now()` is unknown to the server, so the WebSocket broadcast cannot replace the `"SENDING"` placeholder.
- **Non-idempotent retries:** Retrying `POST` without a `clientMessageId` creates duplicate rows whenever the original request succeeded on the server but the response was lost.
- **Lost ordering:** Optimistic messages have no server `seq` yet; if another user's message arrives concurrently, sorting blindly by `serverId` or `seq` can jump the optimistic message out of view.

## 3. Forces and Constraints

- **Instant Perceived Latency:** UI must update synchronously on submit (`status = "SENDING"`).
- **Idempotency Across Retries:** Retrying a failed or timed-out send must reuse the exact same `clientMessageId` (`crypto.randomUUID()`).
- **Race Between Ack and Broadcast:** Often the WebSocket broadcast `{ serverId, seq, clientMessageId }` arrives *before* the HTTP `POST` (or WS `ACK`) response resolves. Reconciliation must be commutative.
- **Canonical Ordering:** Once acknowledged, the message must adopt the server's `seq` and `createdAt` so all participants see the same history order.

## 4. The Pattern

1. **Generate `clientMessageId` (UUIDv4) on submit** and immediately insert `{ clientMessageId, text, status: 'SENDING', localOrder }` into the channel store.
2. **Send `{ clientMessageId, text }` to the server.**
3. **Server enforces `UNIQUE (channel_id, client_message_id)`** using `INSERT ... ON CONFLICT DO NOTHING` (returning the existing row if already inserted) and returns `{ serverId, seq, clientMessageId }`.
4. **Reconcile on both Ack and Broadcast:** Whether the HTTP Ack or the WebSocket broadcast arrives first, look up the message by `clientMessageId`:
   - If found, transition `status: 'SENDING' -> 'SENT'` and attach `serverId` and `seq`.
   - If not found (e.g., sent from another device or tab), append it normally.
5. **On failure/timeout:** Transition `status: 'SENDING' -> 'FAILED'`. Clicking **Retry** re-sends the *exact same* `clientMessageId`.

```mermaid
stateDiagram-v2
    [*] --> SENDING: User submits (generate clientMessageId)
    SENDING --> SENT: Ack or WS broadcast matches clientMessageId
    SENDING --> FAILED: Network error / timeout
    FAILED --> SENDING: User clicks Retry (reuse same clientMessageId)
    SENT --> [*]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION sendMessage(store, api, channelId, text)
    clientMessageId = generateUUID()
    optimistic = {
        clientMessageId: clientMessageId,
        serverId: NULL,
        seq: NULL,
        text: text,
        status: "SENDING"
    }
    store.upsertByClientId(optimistic)
    RETURN attemptSend(store, api, channelId, optimistic)
END FUNCTION

FUNCTION attemptSend(store, api, channelId, msg)
    TRY
        ack = api.post("/channels/" + channelId + "/messages", {
            clientMessageId: msg.clientMessageId,
            text: msg.text
        })
        reconcileMessage(store, ack)
    CATCH NetworkError
        store.markFailed(msg.clientMessageId)
    END TRY
END FUNCTION

FUNCTION reconcileMessage(store, serverMsg)
    // Idempotent: handles both HTTP Ack and WS Broadcast in any order
    existing = store.findByClientId(serverMsg.clientMessageId)
    IF existing != NULL THEN
        store.replace(existing, { ...serverMsg, status: "SENT" })
    ELSE
        store.append({ ...serverMsg, status: "SENT" })
    END IF
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free optimistic chat message store with idempotent reconciliation.
export function createChatChannelStore({ transport, generateId = () => crypto.randomUUID() }) {
  // Ordered array of messages; index map for O(1) lookup by clientMessageId
  const messages = [];
  const byClientId = new Map();
  const listeners = new Set();

  function notify() {
    const snapshot = messages.slice();
    for (const listener of listeners) listener(snapshot);
  }

  function reconcileServerMessage(serverMsg) {
    const existing = byClientId.get(serverMsg.clientMessageId);
    if (existing) {
      // Transition SENDING/FAILED -> SENT without duplicating
      Object.assign(existing, serverMsg, { status: 'SENT' });
    } else {
      const entry = { ...serverMsg, status: 'SENT' };
      byClientId.set(entry.clientMessageId, entry);
      messages.push(entry);
    }
    // Keep confirmed messages ordered by server seq; pending messages stay at the end
    messages.sort((a, b) => {
      if (a.seq != null && b.seq != null) return a.seq - b.seq;
      if (a.seq != null) return -1;
      if (b.seq != null) return 1;
      return a.createdAtMs - b.createdAtMs;
    });
    notify();
  }

  async function dispatchSend(entry) {
    entry.status = 'SENDING';
    notify();
    try {
      const ack = await transport.sendMessage({
        clientMessageId: entry.clientMessageId,
        text: entry.text,
      });
      reconcileServerMessage(ack);
    } catch {
      // Only mark FAILED if a WS broadcast hasn't already confirmed it
      if (entry.status !== 'SENT') {
        entry.status = 'FAILED';
        notify();
      }
    }
  }

  function send(text) {
    const entry = {
      clientMessageId: generateId(),
      serverId: null,
      seq: null,
      text,
      status: 'SENDING',
      createdAtMs: Date.now(),
    };
    byClientId.set(entry.clientMessageId, entry);
    messages.push(entry);
    notify();
    return dispatchSend(entry);
  }

  function retry(clientMessageId) {
    const entry = byClientId.get(clientMessageId);
    if (!entry || entry.status !== 'FAILED') return Promise.resolve();
    return dispatchSend(entry);
  }

  function subscribe(listener) {
    listeners.add(listener);
    listener(messages.slice());
    return () => listeners.delete(listener);
  }

  return { send, retry, reconcileServerMessage, subscribe };
}
```

### Step-by-Step Explanation

1. **Immediate Optimistic Append (`send`):** Generates a UUID `clientMessageId`, stores the message in both `messages` and `byClientId`, and calls `notify()` so the UI renders `"SENDING"` in the current frame.
2. **Commutative Reconciliation (`reconcileServerMessage`):** Both the `transport.sendMessage` acknowledgment and incoming WebSocket broadcasts call `reconcileServerMessage`. Whichever arrives first upgrades the existing entry to `status: 'SENT'`; the second call updates the same object in place—zero duplicates.
3. **Race-Safe Failure Guard (`dispatchSend`):** If the HTTP `POST` times out *after* the WebSocket broadcast already confirmed the message (`entry.status === 'SENT'`), the `catch` block does **not** overwrite `'SENT'` with `'FAILED'`.
4. **Idempotent Retry (`retry`):** Re-dispatches the exact same `entry` and `clientMessageId`, so the server's `UNIQUE (channel_id, client_message_id)` constraint guarantees at-most-once persistence.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client Store
    participant API as Chat API
    participant DB as PostgreSQL
    participant WS as WebSocket Fanout

    U->>C: send("Hey!")
    Note over C: Append { clientMessageId: "u1", status: "SENDING" }
    C->>API: POST /messages { clientMessageId: "u1", text: "Hey!" }
    API->>DB: INSERT ... ON CONFLICT (channel_id, client_message_id) DO NOTHING
    DB-->>API: { serverId: 901, seq: 55 }
    API-->>WS: Broadcast { serverId: 901, seq: 55, clientMessageId: "u1" }
    WS-->>C: Broadcast arrives first -> reconcile("u1") => SENT
    API-->>C: HTTP Ack arrives second -> reconcile("u1") => no-op (already SENT)
```

## 7. Data Model & Constraints Required

```sql
-- PostgreSQL: enforces idempotency per channel + clientMessageId
CREATE TABLE messages (
    server_id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    channel_id         UUID NOT NULL,
    seq                BIGINT NOT NULL,
    sender_id          UUID NOT NULL,
    client_message_id  UUID NOT NULL,
    body               TEXT NOT NULL,
    created_at         TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (channel_id, client_message_id),
    UNIQUE (channel_id, seq)
);

-- Idempotent insert returning existing row on retry
WITH inserted AS (
    INSERT INTO messages (channel_id, seq, sender_id, client_message_id, body)
    VALUES ($1, $2, $3, $4, $5)
    ON CONFLICT (channel_id, client_message_id) DO NOTHING
    RETURNING server_id, seq, client_message_id, created_at
)
SELECT * FROM inserted
UNION ALL
SELECT server_id, seq, client_message_id, created_at
FROM messages
WHERE channel_id = $1 AND client_message_id = $4
LIMIT 1;
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (No `clientMessageId`, new request on retry):**
| Step | Client Action | Network / Server | DB Rows | UI State |
| :--- | :--- | :--- | :--- | :--- |
| 1 | User sends `"Hello"` | `POST` succeeds, response drops | 1 row (`"Hello"`) | Shows `"FAILED"` |
| 2 | User clicks Retry | Second `POST` succeeds | 2 rows (`"Hello"`, `"Hello"`) | Shows 2 identical messages |

**Fixed (`clientMessageId` + `ON CONFLICT DO NOTHING` + `reconcileServerMessage`):**
| Step | Client Action | Network / Server | DB Rows | UI State |
| :--- | :--- | :--- | :--- | :--- |
| 1 | User sends `"Hello"` (`cid=u1`) | `POST` succeeds, response drops | 1 row (`cid=u1, seq=55`) | Shows 1 item (`SENDING` -> `FAILED`) |
| 2 | User clicks Retry (`cid=u1`) | `POST` hits `ON CONFLICT DO NOTHING`, returns `seq=55` | Still 1 row (`cid=u1, seq=55`) | Reconciles `u1` to `SENT` |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 1 `POST` (+1 per retry, creating duplicates).
- **Fixed round trips:** 1 `POST` (or WS frame); 0 extra round trips for deduplication.
- **Locking / Isolation:** PostgreSQL unique index `(channel_id, client_message_id)` serializes concurrent identical retries at the index level under `READ COMMITTED`.
- **Consistency:** Read-your-own-writes immediately in client UI; linearizable per-channel ordering once assigned `seq`.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **WS broadcast beats HTTP Ack** | Broadcast arrives while `POST` is still pending | `reconcileServerMessage` matches `clientMessageId` and marks `SENT`; HTTP Ack becomes a safe no-op |
| **HTTP timeout after DB commit** | `POST` throws `AbortError`/timeout, but WS broadcast arrived | `catch` checks `if (entry.status !== 'SENT')` before marking `FAILED` |
| **Page reload while `FAILED`** | In-memory `FAILED` messages disappear | Persist pending/failed drafts in `IndexedDB` or `localStorage` keyed by `channelId` |
| **Rapid double-click on Retry** | Two concurrent `retry(cid)` calls | Guard `retry()` with `if (entry.status !== 'FAILED') return` |
| **Server rejects (403 / 400)** | User muted or message too long | Do not mark as retryable network failure; show permanent error reason |

## 11. Security & Privacy Notes

- **Scope uniqueness to `(channel_id, client_message_id)` (or `(sender_id, ...)`):** Never let `client_message_id` be globally unique without scoping, or one user could probe/collide with another user's UUID.
- **Server-assigned `seq` and `sender_id`:** Never trust client-supplied timestamps, `seq`, or `sender_id`—derive `sender_id` from the authenticated session and `seq` on the server.
- **Sanitize message body:** Escape or sanitize markdown/HTML on render to prevent stored XSS.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT ... ON CONFLICT (channel_id, client_message_id) DO NOTHING` + `SELECT` fallback | `RETURNING` returns 0 rows on conflict, so always `UNION ALL` / `SELECT` the existing row |
| **MySQL** | `INSERT IGNORE INTO messages ...` + `SELECT ... WHERE channel_id=? AND client_message_id=?` | `INSERT IGNORE` also ignores other errors (like `NOT NULL`); prefer `ON DUPLICATE KEY UPDATE id=id` |
| **SQLite** | `INSERT INTO messages ... ON CONFLICT(channel_id, client_message_id) DO UPDATE SET client_message_id=excluded.client_message_id RETURNING *` | `DO UPDATE` no-op lets `RETURNING *` return the existing row in 1 statement |
| **MongoDB** | `collection.findOneAndUpdate({ channelId, clientMessageId }, { $setOnInsert: doc }, { upsert: true, returnDocument: 'after' })` | Requires unique compound index `{ channelId: 1, clientMessageId: 1 }` |
| **DynamoDB** | `PutItem` with `ConditionExpression: "attribute_not_exists(pk)"` | On `ConditionalCheckFailedException`, `GetItem` to return the existing ack |
| **Client State** | `Map<clientMessageId, Message>` + ordered list | Clear on logout / account switch |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path | `send("hi")`, mock Ack `{ serverId: 1, seq: 10 }` | Immediately `SENDING`, then transitions to `SENT` with 1 item |
| Broadcast beats Ack | Emit WS broadcast before `transport.sendMessage` resolves | Item becomes `SENT` on broadcast; Ack does not duplicate |
| Timeout after broadcast | WS broadcast marks `SENT`, then `transport.sendMessage` rejects | Status remains `SENT` (not overwritten to `FAILED`) |
| Retry after failure | Reject first `send`, call `retry(cid)` with success | Same `clientMessageId` sent; transitions `FAILED -> SENDING -> SENT` |

## 14. When NOT to Use It

- **Non-idempotent side-effect actions where user intent shouldn't be assumed** (e.g., irreversible wire transfers): Require explicit confirmation and a loading state rather than optimistic completion.
- **Low-frequency admin forms:** Standard pending spinner + disabled submit button is simpler and avoids reconciliation complexity.

## 15. Related Patterns

- [WebSocket Reconnect and Resume](./00-websocket-reconnect-and-resume.md)
- [Retries Without Idempotency](../../anti-patterns-and-decisions/07-retries-without-idempotency.md)
- [Mutations Module](../02-mutations/README.md)

## 16. Interview Questions

<details>
<summary>1. Why must the client generate `clientMessageId` instead of the server?</summary>
If the server generates the ID, the client doesn't know it until the first successful response. That means (a) the client cannot correlate an incoming WebSocket broadcast with its optimistic `"SENDING"` bubble if the broadcast arrives first, and (b) if the HTTP response is lost due to a network timeout, the client has no idempotency key to attach to its retry.
</details>

<details>
<summary>2. How do you handle the race condition where the WebSocket broadcast arrives before the HTTP `POST` acknowledgment?</summary>
Both the HTTP Ack handler and the WebSocket message handler route through the same idempotent `reconcileServerMessage(msg)` function keyed by `clientMessageId`. Whichever arrives first upgrades the `"SENDING"` entry to `"SENT"` with the server's `serverId` and `seq`; the second arrival updates the same entry in place.
</details>

<details>
<summary>3. Why does PostgreSQL `INSERT ... ON CONFLICT DO NOTHING RETURNING *` need a fallback `SELECT`?</summary>
In PostgreSQL, `RETURNING` only emits rows that were actually inserted or updated. When a conflict occurs and `DO NOTHING` skips the insert, `RETURNING` returns zero rows—so the API must `SELECT` the existing row by `(channel_id, client_message_id)` to return `{ serverId, seq }` to the retrying client.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Add offline queue persistence</summary>
Extend `createChatChannelStore` so `FAILED` messages are saved to `localStorage` under `pending_msgs_${channelId}` and rehydrated on page load.

```pseudo
FUNCTION loadPendingMessages(channelId)
    raw = localStorage.getItem("pending_msgs_" + channelId)
    IF raw == NULL THEN RETURN []
    items = JSON.parse(raw)
    FOR EACH item IN items
        item.status = "FAILED" // Prompt user to retry or auto-retry when online
    END FOR
    RETURN items
END FUNCTION
```
</details>

## 18. Summary

- Generate a UUID **`clientMessageId`** on the client and render immediately with `status = "SENDING"`.
- Enforce **`UNIQUE (channel_id, client_message_id)`** on the server with `ON CONFLICT DO NOTHING` so retries are 100% idempotent.
- Route both HTTP Acks and WebSocket broadcasts through a single **commutative `reconcileServerMessage`** function.

## 19. Further Reading

- [PostgreSQL Documentation: INSERT ... ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html)
- [MDN: Crypto.randomUUID()](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/randomUUID)

---

**Navigation:** [Previous: Consuming Server-Sent Events (SSE)](./01-consuming-sse.md) | [Section Index](./README.md) | [Next: Upload Progress and Resumable Uploads](./03-upload-progress-and-resumable-uploads.md)

# Notifications and Badges

> **Intent:** Maintain an accurate `unreadCount` and paginated notification feed with optimistic mark-read (`upToSeq`), cross-tab `BroadcastChannel` synchronization, and `visibilitychange` re-sync.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both |
| **Prerequisites** | [Multi-Tab Sync and Logout Everywhere](../03-auth-in-the-client/04-multi-tab-sync-and-logout-everywhere.md), [Consuming SSE](./01-consuming-sse.md) |
| **Datastores** | Client State (`BroadcastChannel`), SQL (`notifications` + `notification_cursors`), Redis |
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

A notification bell badge (`3`) looks deceptively simple, yet it is notorious for annoying UX bugs:
- A user opens the notification drawer in Tab A and clicks **"Mark all as read"**, but Tab B still shows a red `(3)` badge for hours.
- A user wakes their laptop from sleep after 4 hours, and the badge still says `0` because the WebSocket/SSE stream missed events while suspended.
- Marking 500 notifications read one-by-one (`POST /notifications/:id/read`) triggers 500 database updates and race conditions.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: local counter only, no cross-tab sync, no watermark, no visibility re-sync
async function markAllReadNaive(state, api) {
  for (const n of state.notifications) {
    if (!n.read) {
      await api.post(`/notifications/${n.id}/read`); // N+1 requests!
      n.read = true;
    }
  }
  state.unreadCount = 0; // Other open tabs still show old badge!
}
```

**Why this fails:**
- **N+1 mutations:** Marking 50 unread items individually creates 50 HTTP round trips.
- **Race with new arrivals:** If notification #51 arrives *while* "Mark all as read" is in flight, blindly setting `unreadCount = 0` hides #51 as read when the user never saw it.
- **Tab drift:** Other open tabs keep their stale `unreadCount` until a full page reload.
- **Stale background tabs:** Returning to a backgrounded tab after sleep leaves missed notifications invisible.

## 3. Forces and Constraints

- **Instant Badge Feedback:** Clicking "Mark all as read" must clear the badge immediately (optimistic update) and roll back or re-sync if the server call fails.
- **Watermark Semantics (`upToSeq`):** Instead of "mark *everything* read", sending `upToSeq: highestVisibleSeq` ensures a notification arriving 10ms later (`seq = highestVisibleSeq + 1`) stays unread.
- **Cross-Tab Consistency:** `BroadcastChannel` propagates `{ unreadCount, readUpToSeq }` across same-origin tabs in < 1ms without extra network calls.
- **Background Recovery:** Listening to `document.visibilitychange` (with a small cooldown, e.g., 15s) re-fetches `unreadCount` when a tab returns to the foreground.

## 4. The Pattern

1. **Cursor-Based Read Watermark (`upToSeq`):** Store a per-user `read_up_to_seq` watermark on the server alongside paginated notifications (`seq`).
2. **Optimistic Mark-Read:** When the user opens/clears notifications up to `seq`, optimistically update `readUpToSeq = Math.max(readUpToSeq, seq)`, recompute `unreadCount`, broadcast `{ type: 'READ_UP_TO', upToSeq, unreadCount }` over `BroadcastChannel`, and send `POST /notifications/mark-read` with `{ upToSeq }`.
3. **Live Updates:** Incoming SSE/WebSocket notifications increment `unreadCount` only if `notif.seq > readUpToSeq` (and deduplicate by `seq`).
4. **Visibility Re-Sync:** On `visibilitychange` when `document.visibilityState === 'visible'`, fetch `GET /notifications/summary` if the last sync was > 15s ago.

```mermaid
flowchart TD
    A[User clicks Mark Read upToSeq] --> B[Optimistically update readUpToSeq & unreadCount]
    B --> C[BroadcastChannel.postMessage to other tabs]
    B --> D[POST /notifications/mark-read upToSeq]
    D -->|Success| E[Keep state + update title badge]
    D -->|Error| F[Re-fetch GET /notifications/summary to reconcile]
    G[visibilitychange -> visible] --> F
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
STATE:
    unreadCount = 0
    readUpToSeq = 0
    items = []

FUNCTION markReadUpTo(seq)
    IF seq <= readUpToSeq THEN RETURN
    prevReadUpTo = readUpToSeq
    prevUnread = unreadCount

    readUpToSeq = seq
    unreadCount = COUNT(items WHERE item.seq > readUpToSeq)
    broadcastChannel.post({ type: "SYNC_READ", readUpToSeq, unreadCount })

    TRY
        res = api.post("/notifications/mark-read", { upToSeq: seq })
        unreadCount = res.unreadCount
    CATCH err
        // Rollback or re-sync authoritative count
        readUpToSeq = prevReadUpTo
        unreadCount = prevUnread
    END TRY
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free notification badge & feed controller with
// optimistic upToSeq mark-read, BroadcastChannel sync, and visibilitychange re-sync.
export function createNotificationStore({
  api,
  channelName = 'app-notifications',
  resyncCooldownMs = 15000,
}) {
  let state = {
    unreadCount: 0,
    readUpToSeq: 0,
    items: [],
  };
  let lastSyncAt = 0;
  const listeners = new Set();

  const channel =
    typeof BroadcastChannel !== 'undefined' ? new BroadcastChannel(channelName) : null;

  function notify() {
    const snapshot = { ...state, items: state.items.slice() };
    for (const fn of listeners) fn(snapshot);
  }

  async function syncSummary({ force = false } = {}) {
    const now = Date.now();
    if (!force && now - lastSyncAt < resyncCooldownMs) return;
    lastSyncAt = now;

    const summary = await api.getSummary(); // { unreadCount, readUpToSeq, items }
    state = {
      unreadCount: summary.unreadCount,
      readUpToSeq: Math.max(state.readUpToSeq, summary.readUpToSeq),
      items: summary.items,
    };
    notify();
  }

  function applyIncoming(notification) {
    if (state.items.some((n) => n.seq === notification.seq)) return;
    state.items = [notification, ...state.items];
    if (notification.seq > state.readUpToSeq) {
      state.unreadCount += 1;
    }
    notify();
    channel?.postMessage({ type: 'NEW_NOTIFICATION', notification });
  }

  async function markReadUpTo(upToSeq) {
    if (upToSeq <= state.readUpToSeq) return;
    const prev = { unreadCount: state.unreadCount, readUpToSeq: state.readUpToSeq };

    // Optimistic update: items > upToSeq remain unread
    state.readUpToSeq = upToSeq;
    const newlyRead = state.items.filter(
      (n) => n.seq > prev.readUpToSeq && n.seq <= upToSeq
    ).length;
    state.unreadCount = Math.max(0, state.unreadCount - newlyRead);
    notify();

    channel?.postMessage({
      type: 'READ_UP_TO',
      readUpToSeq: state.readUpToSeq,
      unreadCount: state.unreadCount,
    });

    try {
      const serverRes = await api.markRead(upToSeq);
      state.unreadCount = serverRes.unreadCount;
      notify();
    } catch {
      state.readUpToSeq = prev.readUpToSeq;
      state.unreadCount = prev.unreadCount;
      notify();
    }
  }

  if (channel) {
    channel.onmessage = ({ data }) => {
      if (data.type === 'READ_UP_TO' && data.readUpToSeq > state.readUpToSeq) {
        state.readUpToSeq = data.readUpToSeq;
        state.unreadCount = data.unreadCount;
        notify();
      } else if (data.type === 'NEW_NOTIFICATION') {
        if (!state.items.some((n) => n.seq === data.notification.seq)) {
          state.items = [data.notification, ...state.items];
          if (data.notification.seq > state.readUpToSeq) state.unreadCount += 1;
          notify();
        }
      }
    };
  }

  function onVisibilityChange() {
    if (typeof document !== 'undefined' && document.visibilityState === 'visible') {
      syncSummary();
    }
  }

  if (typeof document !== 'undefined') {
    document.addEventListener('visibilitychange', onVisibilityChange);
  }

  function subscribe(fn) {
    listeners.add(fn);
    fn({ ...state, items: state.items.slice() });
    return () => listeners.delete(fn);
  }

  function destroy() {
    channel?.close();
    if (typeof document !== 'undefined') {
      document.removeEventListener('visibilitychange', onVisibilityChange);
    }
  }

  return { syncSummary, applyIncoming, markReadUpTo, subscribe, destroy };
}
```

### Step-by-Step Explanation

1. **Watermark `readUpToSeq`:** `markReadUpTo(upToSeq)` only marks notifications with `seq <= upToSeq` as read. Any notification arriving concurrently with `seq = upToSeq + 1` stays counted in `unreadCount`.
2. **Optimistic Badge Update + Rollback:** The badge decrements immediately on click; if `api.markRead(upToSeq)` fails, `prev.readUpToSeq` and `prev.unreadCount` are restored.
3. **Cross-Tab Sync (`BroadcastChannel`):** `READ_UP_TO` and `NEW_NOTIFICATION` messages keep all open tabs synchronized without each tab polling the server.
4. **Cooldown-Gated `visibilitychange`:** Returning to a background tab triggers `syncSummary()` only if `resyncCooldownMs` (15s) has elapsed, preventing bursts when rapidly switching tabs.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant A as Tab A
    participant BC as BroadcastChannel
    participant B as Tab B
    participant API as Notifications API

    A->>A: markReadUpTo(seq=40) [Optimistic: unread=0]
    A->>BC: postMessage({ type: "READ_UP_TO", readUpToSeq: 40, unreadCount: 0 })
    BC-->>B: Update Tab B badge -> 0
    A->>API: POST /notifications/mark-read { upToSeq: 40 }
    API-->>A: 200 OK { unreadCount: 0 }
    Note over B: Tab B wakes from sleep later
    B->>API: GET /notifications/summary (on visibilitychange)
    API-->>B: { unreadCount: 2, readUpToSeq: 40, items: [...] }
```

## 7. Data Model & Constraints Required

```sql
-- PostgreSQL: notifications + monotonic watermark cursor per user
CREATE TABLE notifications (
    user_id     UUID NOT NULL,
    seq         BIGINT NOT NULL,
    type        TEXT NOT NULL,
    payload     JSONB NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, seq)
);

CREATE TABLE notification_cursors (
    user_id         UUID PRIMARY KEY,
    read_up_to_seq  BIGINT NOT NULL DEFAULT 0,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Monotonic watermark update (never moves backwards!)
UPDATE notification_cursors
SET read_up_to_seq = GREATEST(read_up_to_seq, $2),
    updated_at = NOW()
WHERE user_id = $1
RETURNING read_up_to_seq;
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (`unreadCount = 0`, no `upToSeq`, no `BroadcastChannel`):**
| Step | Tab A | Tab B | Server | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `seq=41` arrives right before click | Shows `(3)` | `seq=41` is unread | Tab A misses `seq=41` |
| 2 | User clicks Mark Read (`unread=0`) | Still shows `(3)` | `unread` set to `0` | `seq=41` lost; Tab B stale |

**Fixed (`upToSeq=40` + `GREATEST()` + `BroadcastChannel`):**
| Step | Tab A | Tab B | Server | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | User clicks Mark Read (`upToSeq=40`) | Receives `READ_UP_TO(40)` | `GREATEST(read_up_to_seq, 40)` | Both tabs agree on `40` |
| 2 | `seq=41` arrives | Receives `NEW_NOTIFICATION(41)` | `unreadCount = 1` | Both tabs show `(1)` |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** `N` `POST` calls (one per notification) + stale polling in every tab.
- **Fixed round trips:** 1 `POST /notifications/mark-read` regardless of whether 1 or 5,000 notifications were unread.
- **Locking / Isolation:** Single-row `UPDATE` on `notification_cursors` using `GREATEST(read_up_to_seq, $2)` makes out-of-order requests commutative.
- **Consistency:** Eventual cross-tab consistency in < 1ms via `BroadcastChannel`; authoritative server sync on `visibilitychange`.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Out-of-order `mark-read` requests** | `upToSeq=35` arrives after `upToSeq=40` | Server uses `GREATEST(read_up_to_seq, $2)` so cursor never regresses |
| **Safari Private Mode / old browsers** | `BroadcastChannel` may be unavailable or restricted | Guard with `typeof BroadcastChannel !== 'undefined'` and rely on `visibilitychange` sync |
| **User switches account in Tab A** | Old user's notifications stay in Tab B | Broadcast `{ type: 'LOGOUT' }` or namespace `channelName` per `userId` |
| **Large unread count (`99+`)** | Server counts `WHERE seq > read_up_to_seq` | Cap count query with `LIMIT 100` (`SELECT COUNT(*) FROM (SELECT 1 FROM notifications WHERE user_id=$1 AND seq > $2 LIMIT 100) t`) |

## 11. Security & Privacy Notes

- **Scope `BroadcastChannel` by origin & user:** `BroadcastChannel` is same-origin only, but if a user logs out and another logs in on the same browser, clear notification state immediately.
- **Avoid PII in `document.title` or OS notifications** on shared machines unless user opts in—keep badge counts numeric (`(3) App`).

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `UPDATE ... SET read_up_to_seq = GREATEST(read_up_to_seq, $2)` | Single-row update; pair with `COUNT(*)` bounded at `LIMIT 100` |
| **Redis** | `HSET notif:cursor:{userId} read_up_to_seq <seq>` (via Lua `max`) | Fast read path for badge count; persist to SQL asynchronously or as source of truth |
| **MongoDB** | `updateOne({ userId }, { $max: { readUpToSeq: seq } }, { upsert: true })` | `$max` operator natively prevents cursor regression |
| **DynamoDB** | `UpdateItem` with `ConditionExpression: "readUpToSeq < :seq"` | Catch `ConditionalCheckFailedException` as a safe no-op |
| **Client State** | `BroadcastChannel` + `visibilitychange` | Always call `channel.close()` and remove event listener on `destroy()` |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Optimistic mark-read | 3 unread items (`seq 1,2,3`), call `markReadUpTo(3)` | `unreadCount` becomes `0` immediately; `api.markRead(3)` called once |
| Concurrent arrival | Call `markReadUpTo(3)`, then `applyIncoming({ seq: 4 })` | `unreadCount` is `1` (`seq 4` not swallowed) |
| API failure rollback | Reject `api.markRead(3)` | `readUpToSeq` and `unreadCount` revert to previous values |
| Visibility re-sync | Simulate `visibilityState = 'visible'` after cooldown | `api.getSummary()` called and state updated |

## 14. When NOT to Use It

- **Per-item independent read/unread toggles** (like Gmail's "Mark single email unread"): A single `readUpToSeq` watermark assumes reading is monotonic; per-item toggles require individual `read_at` timestamps or a separate `unread_ids` set.

## 15. Related Patterns

- [Multi-Tab Sync and Logout Everywhere](../03-auth-in-the-client/04-multi-tab-sync-and-logout-everywhere.md)
- [Consuming Server-Sent Events (SSE)](./01-consuming-sse.md)
- [Pagination Contract](../../api-patterns/01-resources/01-pagination-contract.md)

## 16. Interview Questions

<details>
<summary>1. Why is `mark-read` with `{ upToSeq }` better than a parameterless `mark-all-read`?</summary>
A parameterless `mark-all-read` suffers from a race condition: if a new notification arrives on the server 5ms before the user's request hits the database, the server marks that unseen notification as read too. Passing `upToSeq` (the highest sequence number the user actually saw) guarantees newer notifications remain unread.
</details>

<details>
<summary>2. How do you keep the notification badge synchronized across multiple open browser tabs without polling?</summary>
Use the browser's `BroadcastChannel` API to broadcast `{ type: 'READ_UP_TO', readUpToSeq, unreadCount }` and `NEW_NOTIFICATION` events across same-origin tabs in memory, paired with a `visibilitychange` re-sync when a backgrounded tab becomes active.
</details>

<details>
<summary>3. How do you prevent out-of-order `mark-read` requests from moving the read cursor backwards?</summary>
On the server, use a monotonic update such as PostgreSQL's `GREATEST(read_up_to_seq, $2)` or MongoDB's `$max`, and on the client only apply updates where `newSeq > state.readUpToSeq`.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Sync `document.title` badge safely</summary>
Write a subscriber that updates `document.title` with `(N)` when `unreadCount > 0`, capping display at `99+`.

```pseudo
FUNCTION updateDocumentTitle(baseTitle, unreadCount)
    IF unreadCount <= 0 THEN
        document.title = baseTitle
    ELSE IF unreadCount > 99 THEN
        document.title = "(99+) " + baseTitle
    ELSE
        document.title = "(" + unreadCount + ") " + baseTitle
    END IF
END FUNCTION
```
</details>

## 18. Summary

- Replace N+1 per-item read calls with a single **monotonic `upToSeq` watermark** (`GREATEST(read_up_to_seq, $2)`).
- Update `unreadCount` **optimistically** on click, rolling back on API failure.
- Sync across tabs with **`BroadcastChannel`** and recover from laptop sleep via **`visibilitychange`**.

## 19. Further Reading

- [MDN: Broadcast Channel API](https://developer.mozilla.org/en-US/docs/Web/API/Broadcast_Channel_API)
- [MDN: Page Visibility API](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API)

---

**Navigation:** [Previous: Upload Progress and Resumable Uploads](./03-upload-progress-and-resumable-uploads.md) | [Section Index](./README.md) | [Next: —](—)

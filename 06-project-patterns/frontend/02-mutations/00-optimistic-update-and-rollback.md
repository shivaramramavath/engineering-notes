# Optimistic Update and Rollback

> **Intent:** Update the UI immediately on user action (like toggling a Like or checking a Todo) while keeping a snapshot to roll back cleanly if the server rejects it.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Frontend |
| **Prerequisites** | [Server State vs Client State vs URL State](../00-foundations/00-server-state-vs-client-state-vs-url-state.md), [UI State Machines](../00-foundations/01-ui-state-machines.md) |
| **Datastores** | Client Query Cache + Backend HTTP/SQL (`version` / `ETag` optimistic concurrency) |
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

Modern web and mobile applications feel sluggish when every low-stakes interaction—such as checking off a todo item, liking a post, or starring a repository—blocks the UI behind a loading spinner for 150–600 ms while waiting for a server round trip. Users expect instant visual feedback on high-probability-of-success actions.

However, mutating client state before the server confirms the write introduces three hard problems:

1. **Silent Divergence:** If the server rejects the mutation (`400`, `403`, `409`, `422`, `500`) or the network drops, the UI continues displaying a fake success state that never persisted.
2. **Stale Refetch Clobbering:** If a background `GET /todos` refetch was already in flight when the user clicked, that older `GET` response can arrive *after* the optimistic update and overwrite the UI back to the old state before the `PATCH` even completes.
3. **Concurrent Mutation Clobbering:** If the user toggles Todo A and then immediately toggles Todo B while Todo A is still in flight, a naive full-list snapshot rollback for Todo A will wipe out Todo B's legitimate change.

---

## 2. The Naive Approach (and Why It Fails)

A common first attempt updates local state immediately and restores a full-array snapshot on error—without canceling in-flight reads, tracking per-item versions, or isolating concurrent edits.

```js
// NAIVE: Full-list snapshot, no read cancellation, no version guard
async function toggleTodoNaive(cache, httpClient, todoId) {
  const previousTodos = cache.get("todos");

  cache.set(
    "todos",
    previousTodos.map((t) =>
      t.id === todoId ? { ...t, done: !t.done } : t
    )
  );

  try {
    await httpClient.patch(`/todos/${todoId}`, {
      done: !previousTodos.find((t) => t.id === todoId).done,
    });
  } catch (err) {
    // BUG 1: Overwrites any other todos toggled while this request was in flight!
    // BUG 2: A stale GET /todos response arriving mid-flight also corrupts state.
    cache.set("todos", previousTodos);
  }
}
```

### Why This Fails in Production

1. **Cross-Item Rollback Corruption:** User toggles Todo 1 (snapshot has `[1:false, 2:false]`), then 50 ms later toggles Todo 2 (`[1:true, 2:true]`). Todo 2's `PATCH` succeeds. Todo 1's `PATCH` fails with `500`. Restoring `previousTodos` sets Todo 2 back to `false` even though the server saved `true`.
2. **Stale Read Overwrite:** A background poll `GET /todos` started 100 ms *before* the click. It resolves 30 ms *after* the optimistic update with `[1:false]`, reverting the checkbox visually while the `PATCH` is still in flight.
3. **Missing Authoritative Sync:** On success, the naive code never merges the server's updated `version`, `updatedAt`, or computed fields back into the cache, causing the *next* edit on the same item to send a stale `version` and fail with `409 Conflict`.

---

## 3. Forces and Constraints

| Force | Tension |
| :--- | :--- |
| **Perceived Latency vs Truthfulness** | UI must update in `< 16 ms` (1 frame), yet the backend remains the single source of truth. |
| **Granularity of Rollback** | Full-cache snapshots are simple but unsafe under concurrent edits; per-item (or per-field) snapshots are safe but require stable item IDs and per-mutation tracking. |
| **In-Flight Read Races** | Active `GET` queries must be canceled or tagged with a monotonically increasing generation/epoch so stale reads cannot overwrite newer optimistic writes. |
| **Optimistic Concurrency** | The optimistic request must carry the item's `version` (or `ETag` via `If-Match`) so the server can reject stale updates instead of silently overwriting another user's edit. |
| **Reversibility** | Only safe when the action is cheap to reverse visually and has no irreversible real-world side effects. |

---

## 4. The Pattern

The **Optimistic Update and Rollback** pattern isolates each mutation with an **item-scoped snapshot**, **cancels or fences in-flight reads**, sends a **version-checked mutation**, and **reconciles** with the authoritative server record on success—or performs a **targeted rollback** on failure.

```mermaid
flowchart TD
    A["User clicks Toggle Todo"] --> B["Cancel in-flight GET /todos"]
    B --> C["Capture item-level snapshot (prevItem)"]
    C --> D["Apply optimistic update + mark item pending"]
    D --> E["Send PATCH /todos/:id with version"]
    E --> F{"Response status?"}
    F -- "200 OK" --> G["Replace item with server record (new version)"]
    F -- "409 / 412 Conflict" --> H["Roll back item to prevItem + prompt conflict UI"]
    F -- "4xx / 5xx / Network Error" --> I["Roll back ONLY target item to prevItem + toast error"]
    G --> J{"Any other mutations in flight?"}
    I --> J
    J -- "No" --> K["Trigger background refetch to reconcile list"]
    J -- "Yes" --> L["Wait for remaining mutations before refetch"]
```

### Core Rules
1. **Cancel Reads Before Writing:** Abort or ignore any `GET` request initiated before the optimistic write.
2. **Snapshot at Entity Granularity:** Store the pre-mutation state of the specific entity (`prevItem`)—never blindly overwrite unrelated sibling entities on rollback.
3. **Tag Pending State:** Mark the entity (e.g., `optimisticPending: true`) so you know not to trust its local `version` for chained edits until the server acks, or queue subsequent edits for the same item.
4. **Reconcile on Settle:** Replace the optimistic item with the server's returned entity on `2xx`, and schedule a list invalidation only when the last in-flight mutation settles (`inFlightCount === 0`).

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION toggleTodoOptimistic(cache, httpClient, todoId, notifyError)
    // 1. Prevent stale in-flight GETs from clobbering optimistic state
    CALL cache.cancelInFlightQueries("todos")

    // 2. Capture item-scoped snapshot (not whole list)
    prevItem = CALL cache.findItem("todos", todoId)
    IF prevItem == NULL THEN RETURN

    // 3. Apply optimistic update immediately
    optimisticItem = { ...prevItem, done: NOT prevItem.done, _pending: TRUE }
    CALL cache.replaceItem("todos", todoId, optimisticItem)
    CALL cache.incrementInFlight("todos")

    TRY
        // 4. Send versioned mutation to server
        res = CALL httpClient.patch("/todos/" + todoId, {
            done: optimisticItem.done,
            version: prevItem.version
        })

        IF res.status >= 200 AND res.status < 300 THEN
            // 5a. Sync authoritative server record (includes incremented version)
            CALL cache.replaceItem("todos", todoId, { ...res.data, _pending: FALSE })
        ELSE
            // 5b. Targeted rollback of only this item
            CALL cache.replaceItem("todos", todoId, prevItem)
            CALL notifyError("Could not save change (status " + res.status + ")")
        END IF
    CATCH networkError
        CALL cache.replaceItem("todos", todoId, prevItem)
        CALL notifyError("Network error — change reverted")
    FINALLY
        remaining = CALL cache.decrementInFlight("todos")
        IF remaining == 0 THEN
            CALL cache.invalidate("todos") // Reconcile once all mutations settle
        END IF
    END TRY
END FUNCTION
```

### Clean JavaScript Implementation

```js
/**
 * Manages optimistic mutations on a cached collection with targeted rollback,
 * read cancellation, and settled-queue invalidation.
 */
export function createOptimisticTodoMutator({ cache, httpClient, notifyError }) {
  let inFlightCount = 0;

  return {
    /**
     * Toggles a todo item optimistically and rolls back only that item on failure.
     * @param {string} todoId
     * @returns {Promise<{ ok: boolean, data?: object, error?: Error }>}
     */
    async toggleTodo(todoId) {
      // 1. Cancel any active GET /todos so an older read cannot overwrite us
      cache.cancelQueries("todos");

      // 2. Snapshot only the target item before mutating
      const currentList = cache.get("todos") || [];
      const prevItem = currentList.find((item) => item.id === todoId);
      if (!prevItem) {
        return { ok: false, error: new Error(`Todo ${todoId} not found in cache`) };
      }

      // Guard against concurrent mutations on the exact same item
      if (prevItem._pending) {
        return { ok: false, error: new Error("Mutation already in progress for this item") };
      }

      const nextDone = !prevItem.done;
      const optimisticItem = {
        ...prevItem,
        done: nextDone,
        _pending: true,
      };

      // 3. Apply optimistic state immediately
      cache.set("todos", (list) =>
        list.map((item) => (item.id === todoId ? optimisticItem : item))
      );

      inFlightCount += 1;

      try {
        // 4. Send PATCH with optimistic concurrency version
        const response = await httpClient.patch(`/todos/${todoId}`, {
          done: nextDone,
          version: prevItem.version,
        });

        // 5a. Authoritative server sync (clears _pending, updates version/updatedAt)
        const serverItem = { ...response.data, _pending: false };
        cache.set("todos", (list) =>
          list.map((item) => (item.id === todoId ? serverItem : item))
        );

        return { ok: true, data: serverItem };
      } catch (err) {
        // 5b. Targeted rollback: restore ONLY todoId to prevItem, preserving sibling edits
        cache.set("todos", (list) =>
          list.map((item) => (item.id === todoId ? prevItem : item))
        );

        const message =
          err.status === 409 || err.status === 412
            ? "This item was modified elsewhere. Reverted to your last known state."
            : "Could not save change. Reverted.";

        notifyError(message, err);
        return { ok: false, error: err };
      } finally {
        inFlightCount -= 1;
        // 6. Only refetch the whole list once all concurrent mutations have settled
        if (inFlightCount === 0) {
          cache.invalidate("todos");
        }
      }
    },
  };
}
```

### Step-by-Step Explanation

1. **Read Cancellation (`cache.cancelQueries("todos")`)**: Aborts any pending `GET /todos` `AbortController` so an older server snapshot cannot land after our optimistic write and revert the UI prematurely.
2. **Item-Level Snapshot (`prevItem`)**: Instead of cloning the entire `todos` array and restoring the whole array on failure, we capture only `prevItem`. We also reject or queue a second click on the same item while `_pending` is `true` so we never send a duplicate `PATCH` with a stale `version`.
3. **Functional Cache Update (`cache.set("todos", (list) => ...)`)**: Passing an updater function ensures that even if another item in `todos` changed between read and write, we map over the *latest* list rather than a stale closure.
4. **Versioned `PATCH`**: Sending `version: prevItem.version` (or `If-Match` header) lets the backend enforce optimistic concurrency control (`UPDATE todos SET done = $1, version = version + 1 WHERE id = $2 AND version = $3`).
5. **Targeted Rollback**: In `catch`, we restore `prevItem` only for `item.id === todoId`. Sibling items modified concurrently remain intact.
6. **Settled Invalidation (`inFlightCount === 0`)**: If two mutations are running, invalidating `"todos"` when the first finishes would trigger a `GET` that might still reflect the pre-mutation state of the second item. Waiting until `inFlightCount === 0` avoids flickering.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as UI / Query Cache
    participant Net as HTTP Client
    participant API as Backend API
    participant DB as PostgreSQL

    Note over UI,API: Background GET /todos may be in flight
    User->>UI: Click checkbox on Todo #42 (done: false, version: 3)
    UI->>UI: Cancel in-flight GET /todos
    UI->>UI: Save prevItem = {id: 42, done: false, version: 3}
    UI->>UI: Render optimistic {id: 42, done: true, _pending: true}
    UI->>Net: PATCH /todos/42 {done: true, version: 3}
    Net->>API: HTTP PATCH /todos/42
    API->>DB: UPDATE todos SET done = true, version = 4 WHERE id = 42 AND version = 3

    alt 200 OK (1 row updated)
        DB-->>API: {id: 42, done: true, version: 4}
        API-->>Net: 200 OK {id: 42, done: true, version: 4}
        Net-->>UI: Resolve with authoritative item
        UI->>UI: Replace #42 with server record (_pending: false, version: 4)
    else 409 Conflict (0 rows updated - stale version)
        DB-->>API: 0 rows updated
        API-->>Net: 409 Conflict {latest: ...}
        Net-->>UI: Reject (status 409)
        UI->>UI: Roll back ONLY #42 to prevItem
        UI->>User: Show conflict / error notification
    end
```

---

## 7. Data Model & Constraints Required

For optimistic updates to be safe, the server record must carry a monotonic `version` (or `ETag`) and enforce conditional updates atomically.

```sql
CREATE TABLE todos (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID NOT NULL,
    title       TEXT NOT NULL,
    done        BOOLEAN NOT NULL DEFAULT FALSE,
    version     INTEGER NOT NULL DEFAULT 1,
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Atomic conditional update used by PATCH /todos/:id
UPDATE todos
SET
    done       = $1,
    version    = version + 1,
    updated_at = NOW()
WHERE id = $2
  AND user_id = $3
  AND version = $4
RETURNING id, title, done, version, updated_at;
```

**Client Cache Item Shape:**
```text
TodoCacheItem {
  id: string
  title: string
  done: boolean
  version: number
  updatedAt: string
  _pending?: boolean   // Client-only UI flag; never sent to server
}
```

---

## 8. Trace Tables (Naive vs Fixed)

Scenario: Cache starts with `[Todo 1 (done: false, v: 1), Todo 2 (done: false, v: 1)]`. User toggles Todo 1 at `t=0` (network fails at `t=200`), and toggles Todo 2 at `t=50` (succeeds at `t=120`).

### Naive Approach (Full-List Snapshot)

| Time | Event | Cache State | Issue |
| :--- | :--- | :--- | :--- |
| `t=0` | Click Todo 1 | `[1: true, 2: false]` | Snapshot `S1 = [1: false, 2: false]` captured |
| `t=50` | Click Todo 2 | `[1: true, 2: true]` | Snapshot `S2 = [1: true, 2: false]` captured |
| `t=120` | Todo 2 `PATCH` returns `200` | `[1: true, 2: true]` | Server has `Todo 2 = true` |
| `t=200` | Todo 1 `PATCH` returns `500` | `[1: false, 2: false]` | **CORRUPTION:** Restoring `S1` clobbers Todo 2 back to `false`! |

### Fixed Pattern (Item-Scoped Snapshot + Targeted Rollback)

| Time | Event | Cache State | `inFlightCount` | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `t=0` | Click Todo 1 | `[1: true (_pending), 2: false]` | `1` | `prevItem1 = {id:1, done:false, v:1}` |
| `t=50` | Click Todo 2 | `[1: true (_pending), 2: true (_pending)]` | `2` | `prevItem2 = {id:2, done:false, v:1}` |
| `t=120` | Todo 2 `PATCH` returns `200` | `[1: true (_pending), 2: true (v:2)]` | `1` | Does not invalidate yet (`inFlightCount > 0`) |
| `t=200` | Todo 1 `PATCH` returns `500` | `[1: false (v:1), 2: true (v:2)]` | `0` | Rolls back **only** Todo 1; Todo 2 stays `true`; triggers final reconcile |

---

## 9. Round Trips, Locks & Consistency Level

| Aspect | Detail |
| :--- | :--- |
| **Network Round Trips** | `1` `PATCH` round trip per mutation (plus `1` optional background `GET` reconciliation when `inFlightCount` hits `0`). |
| **Server Locks** | Short row-level lock during the single `UPDATE ... WHERE id = $2 AND version = $4` statement (microseconds). Zero locks held across user think-time. |
| **Consistency Level** | **Eventual on the client (0 ms perceived)**, **Strong / Linearizable per row on the server**. If the optimistic assumption is wrong, client converges back to server truth on response. |

---

## 10. Failure Modes & Edge Cases

1. **Optimistic Create (Temporary IDs):** When creating a new item optimistically, assign a temporary client ID (e.g., `temp_uuid`) and disable edit/delete actions on that item until the `POST` returns the real server `id`, or map `temp_uuid -> server_id` in the cache.
2. **Rapid Double-Click on Same Item:** Clicking a Like button twice in 50 ms without a `_pending` guard (or serialization queue) sends two `PATCH` requests with the same `version: 1`; the second fails with `409 Conflict` and rolls back the first! Either disable/guard while `_pending` or queue the second toggle to run after the first resolves.
3. **Browser Tab Closed Mid-Flight:** If the user closes the tab 20 ms after clicking, the `PATCH` may be aborted by the browser. For critical edits, pair with `keepalive: true` on `fetch` or an offline mutation queue.
4. **Server Computed Fields:** If toggling a todo also updates a server-computed `completedCount` badge or `streak` counter, either update both optimistically or let the `onSettled` invalidation refresh the summary.

---

## 11. Security & Privacy Notes

- **Client State Is Never Authoritative:** Optimistic UI is purely a visual prediction. The backend must still authenticate the user, verify ownership (`AND user_id = $3`), and validate all fields on every `PATCH`/`POST`.
- **Privilege Escalation Illusion:** Never optimistically render an admin-only action or paywalled feature if the server might reject it with `403 Forbidden`; doing so leaks UI structure or confuses users when it snaps back.
- **Error Message Hygiene:** When rolling back on `403` or `500`, display a safe user-facing message rather than raw SQL/stack traces from the server response.

---

## 12. Datastore Variants

| Layer / Store | Implementation Detail |
| :--- | :--- |
| **Client Query Cache (TanStack Query / SWR)** | Use `onMutate` (`cancelQueries` + `getQueryData` + `setQueryData`), `onError` (targeted rollback), and `onSettled` (`invalidateQueries` gated on `isMutating() === 1`). |
| **Client Normalized Store (Redux / Zustand / Apollo)** | Store entities in a `Map<id, Entity>` by ID so targeted rollback is a single `byId[id] = prevItem` lookup without scanning arrays. |
| **PostgreSQL** | `UPDATE ... SET version = version + 1 WHERE id = $1 AND version = $2 RETURNING *`. Zero rows returned maps to `409 Conflict`. |
| **MySQL** | Same `UPDATE ... WHERE id = ? AND version = ?`; check `affectedRows === 0` (then `SELECT` to distinguish `404 Not Found` from `409 Conflict`). |
| **SQLite** | Same conditional `UPDATE` inside a `BEGIN IMMEDIATE` transaction if multiple tables are updated. |
| **Redis** | Use `WATCH key` + `MULTI` / `EXEC` or a Lua script comparing `cjson.decode(val).version == expectedVersion` before `SET`. |
| **MongoDB / DynamoDB** | MongoDB `findOneAndUpdate({ _id, version }, { $set: {...}, $inc: { version: 1 } })`; DynamoDB `UpdateItem` with `ConditionExpression: "version = :expected"`. |

---

## 13. Test Checklist

- [ ] **Happy Path:** UI updates synchronously (`< 1 frame`), `PATCH` succeeds with `200`, and cache adopts the new server `version`.
- [ ] **Server Error Rollback:** Mock `500` on `PATCH`; verify item reverts to `prevItem` and error notification fires.
- [ ] **Concurrent Sibling Edits:** Toggle Todo A (fails `500`) and Todo B (succeeds `200`) concurrently; verify Todo A reverts while Todo B remains toggled.
- [ ] **Stale Read Cancellation:** Start a slow `GET /todos` returning old data, trigger optimistic toggle, resolve `GET` after toggle; verify stale `GET` does not overwrite optimistic state.
- [ ] **Version Conflict (`409`):** Mock `409 Conflict`; verify rollback and conflict handling trigger cleanly.
- [ ] **Rapid Double-Click:** Click twice within 10 ms; verify second click is guarded or serialized rather than causing a self-inflicted `409`.

---

## 14. When NOT to Use It

- **Financial Transfers & Payments:** Never show `"$500 Sent"` optimistically before the bank/ledger commits. Use an explicit `SUBMITTING` spinner and idempotency keys.
- **Seat Bookings & Limited Inventory:** High contention means high rejection rates (`409`); optimistic `"Seat 12A Reserved!"` followed by a rollback creates severe user frustration.
- **Irreversible Destructive Actions:** Account deletion, publishing a broadcast email, or revoking API keys should require explicit confirmation and wait for server acknowledgment.
- **Complex Server-Derived Calculations:** Shipping rates, tax calculations, or multi-step workflow transitions where the client cannot reliably predict the resulting state.

---

## 15. Related Patterns

- [Double-Submit Prevention with Idempotency Keys](./01-double-submit-prevention-with-idempotency-keys.md)
- [Conflict Handling (409 and 412 UI)](./02-conflict-handling-409-412-ui.md)
- [Undo and Soft-Delete UX](./04-undo-and-soft-delete-ux.md)
- [Optimistic Chat Send with Ack](../04-realtime-and-media/02-optimistic-chat-send-with-ack.md)
- [UI State Machines](../00-foundations/01-ui-state-machines.md)
- [CRUD with Conflict Semantics](../../api-patterns/01-resources/00-crud-with-conflict-semantics.md)

---

## 16. Interview Questions

1. **Why does a naive full-array snapshot rollback break in real applications?**
   <details>
   <summary>Answer</summary>
   If two optimistic mutations are in flight concurrently (e.g., toggling Todo A and Todo B) and Todo A fails while Todo B succeeds, restoring the full-array snapshot captured before Todo A will overwrite Todo B's committed state back to its old value. The fix is item-scoped (or patch-inverse) rollback combined with functional cache updates.
   </details>

2. **Why must you cancel in-flight `GET` queries before applying an optimistic update?**
   <details>
   <summary>Answer</summary>
   An older `GET` request that started before the user clicked can resolve *after* the optimistic cache update and *before* the `PATCH` finishes. Without cancellation (via `AbortController` or query epoch checks), the stale `GET` payload overwrites the optimistic UI, causing a visible flicker back to the old state.
   </details>

3. **When should you avoid optimistic updates entirely?**
   <details>
   <summary>Answer</summary>
   Avoid optimistic updates when the cost of a false positive is high or the likelihood of conflict is high—such as financial transfers, seat/inventory reservations, irreversible deletes, or actions whose output depends on complex server-side computation.
   </details>

---

## 17. Exercises

1. **Per-Item Serial Queue:** Extend `createOptimisticTodoMutator` so that if a user clicks the *same* `todoId` while `_pending` is `true`, instead of rejecting the second click, it queues the intent and automatically sends the second `PATCH` using the `version` returned by the first `PATCH`.
2. **Optimistic Create with Temp ID:** Implement `createTodoOptimistic(title)` that inserts a temporary `{ id: "temp-...", title, done: false, _pending: true }` item immediately and swaps `temp-...` for the server-assigned UUID on `201 Created`.

---

## 18. Summary

Optimistic updates deliver instant `< 16 ms` perceived responsiveness for low-stakes, high-success mutations by predicting the server outcome in the client cache. Making them production-safe requires four disciplines: **canceling stale in-flight reads**, **capturing item-scoped snapshots** for targeted rollback, **attaching `version`/`If-Match`** on the `PATCH`, and **reconciling with authoritative server state** once all concurrent mutations settle.

---

## 19. Further Reading

- [TanStack Query — Optimistic Updates Guide](https://tanstack.com/query/latest/docs/framework/react/guides/optimistic-updates)
- [MDN — AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
- [RFC 9110 — HTTP Conditional Requests (`If-Match`)](https://www.rfc-editor.org/rfc/rfc9110#section-13.1.1)

---

**Navigation:** Previous: — | [Section Index](./README.md) | [Next: Double-Submit Prevention with Idempotency Keys](./01-double-submit-prevention-with-idempotency-keys.md)

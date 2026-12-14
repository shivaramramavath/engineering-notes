# Conflict Handling (`409` and `412` UI)

> **Intent:** Prevent silent lost updates when two users edit the same record concurrently by detecting `409 Conflict` / `412 Precondition Failed` responses and guiding the user through explicit conflict resolution.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Frontend |
| **Prerequisites** | [CRUD with Conflict Semantics](../../api-patterns/01-resources/00-crud-with-conflict-semantics.md), [ETags and Conditional Requests](../../api-patterns/01-resources/08-etags-and-conditional-requests.md) |
| **Datastores** | Client Form/Draft State + Backend Optimistic Locking (`version` / `ETag`) |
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

In collaborative or multi-tab applications (CRMs, admin dashboards, issue trackers, CMS editors), two users frequently open the same record at `version = 5`. Alice saves her changes first, bumping the server record to `version = 6`. Ten seconds later, Bob clicks **Save**.

If Bob's client blindly sends `PUT /tickets/42` without a concurrency token—or if the UI catches a `409`/`412` and simply shows *"Something went wrong"*—one of two bad outcomes happens:

1. **Silent Lost Update (Last-Write-Wins):** Bob's `PUT` overwrites Alice's changes without Bob ever knowing Alice edited the ticket.
2. **Dead-End Error:** The backend rejects Bob's stale save with `409 Conflict` or `412 Precondition Failed`, and the UI either discards Bob's 10 minutes of typing or leaves him stuck clicking **Save** repeatedly against a stale `version = 5`.

---

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE 1: No version/If-Match sent -> silent lost update
async function saveTicketNaive(ticketId, formValues) {
  return fetch(`/api/tickets/${ticketId}`, {
    method: "PATCH",
    body: JSON.stringify(formValues), // Missing version / If-Match!
  });
}

// NAIVE 2: Generic error toast on 409/412 -> dead-end UX
async function saveTicketWithGenericError(ticketId, formValues, version) {
  const res = await fetch(`/api/tickets/${ticketId}`, {
    method: "PATCH",
    headers: { "If-Match": `"v${version}"` },
    body: JSON.stringify(formValues),
  });
  if (!res.ok) {
    // BUG: User's draft is trapped; clicking Save again sends the same stale version!
    alert("Save failed. Please refresh the page.");
  }
}
```

### Why This Fails in Production

1. **Lost Work on Refresh:** Telling the user *"Please refresh the page"* wipes out Bob's unsaved form edits.
2. **Infinite `409` Loop:** If the UI doesn't update its tracked `version`/`ETag` from the server's latest state, any retry continues sending `version = 5` and failing forever.
3. **Blind Overwrite Hazard:** Even if the UI auto-retries by fetching `version = 6` and re-sending Bob's entire form, it silently clobbers Alice's edits—the exact bug optimistic locking was meant to prevent.

---

## 3. Forces and Constraints

| Force | Tension |
| :--- | :--- |
| **Data Integrity vs User Effort** | We must protect Alice's committed changes while never throwing away Bob's unsaved draft. |
| **HTTP Semantics (`409` vs `412`)** | `412 Precondition Failed` is the RFC-accurate response when `If-Match` fails; `409 Conflict` is common when a JSON `version` field or business rule conflicts. The UI must handle both identically for concurrency resolution. |
| **Three-Way Context** | To show *which* fields actually collided, the client needs the **base snapshot** (loaded at `v5`), the **local draft** (Bob's edits), and the **latest server record** (`v6`). |
| **Chained Conflicts** | While Bob is deciding between "Reload Latest" and "Overwrite Anyway", Charlie could save `v7`. "Overwrite Anyway" must carry `v6` and still be prepared for another `409`/`412`. |

---

## 4. The Pattern

When the user loads a record, store `baseRecord` (including `version` / `etag`). On save, send `version` (in body) and/or `If-Match: "<etag>"` (header). If the server returns `409` or `412` with the latest `serverRecord`, transition the editor into a **`CONFLICT` state** and present a conflict banner/diff with explicit resolution actions:

1. **Reload Latest (Discard Mine):** Replace `baseRecord` and `draft` with `serverRecord` (`v6`).
2. **Overwrite Anyway (Force Mine):** Re-send `draft` using `serverRecord.version` / `serverRecord.etag` (`v6`).
3. **Field-Level Merge (Optional for rich forms):** Highlight fields where `baseRecord[k] !== serverRecord[k]` AND `baseRecord[k] !== draft[k]`, letting the user pick per-field values before saving against `v6`.

```mermaid
flowchart TD
    A["Load record (v5) -> baseRecord & draft"] --> B["User edits draft"]
    B --> C["Click Save: PATCH with If-Match / version=5"]
    C --> D{"Server Response"}
    D -- "200 OK (v6)" --> E["Update baseRecord & draft to v6; clear dirty"]
    D -- "409 / 412 + latest (v6)" --> F["Enter CONFLICT state"]
    F --> G["Compute diff: baseRecord vs draft vs serverRecord"]
    G --> H{"User Choice"}
    H -- "Reload Latest" --> I["Set baseRecord = serverRecord (v6), draft = serverRecord"]
    H -- "Overwrite Anyway" --> J["Resend PATCH with draft + serverRecord.version (v6)"]
    J --> D
    H -- "Merge Fields" --> K["User picks per-field values -> PATCH with v6"]
    K --> D
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
STATE:
    baseRecord = NULL       // Record as originally fetched (e.g., v5)
    draft = NULL            // User's current form edits
    serverRecord = NULL     // Latest record returned in 409/412 response
    status = "IDLE"         // "IDLE" | "SAVING" | "CONFLICT" | "ERROR"

FUNCTION saveDraft(httpClient)
    status = "SAVING"
    res = CALL httpClient.patch("/tickets/" + baseRecord.id, draft, {
        headers: { "If-Match": baseRecord.etag },
        bodyExtra: { version: baseRecord.version }
    })

    IF res.status == 200 THEN
        baseRecord = res.data
        draft = clone(res.data)
        serverRecord = NULL
        status = "IDLE"
        RETURN { ok: TRUE }
    ELSE IF res.status == 409 OR res.status == 412 THEN
        // Fetch latest if not included in error body
        serverRecord = res.data.latest OR CALL httpClient.get("/tickets/" + baseRecord.id)
        status = "CONFLICT"
        RETURN { ok: FALSE, conflict: computeThreeWayDiff(baseRecord, draft, serverRecord) }
    ELSE
        status = "ERROR"
        RETURN { ok: FALSE, error: res.data }
    END IF
END FUNCTION

FUNCTION resolveReloadLatest()
    baseRecord = serverRecord
    draft = clone(serverRecord)
    serverRecord = NULL
    status = "IDLE"
END FUNCTION

FUNCTION resolveOverwriteAnyway(httpClient)
    // Advance base concurrency token to serverRecord's version so next PATCH can succeed
    baseRecord = { ...baseRecord, version: serverRecord.version, etag: serverRecord.etag }
    RETURN CALL saveDraft(httpClient)
END FUNCTION
```

### Clean JavaScript Implementation

```js
/**
 * Computes a field-by-field three-way diff between the original base record,
 * the user's local draft, and the latest server record from a 409/412 response.
 */
export function computeFieldConflicts(baseRecord, localDraft, serverRecord, fields) {
  const conflicts = [];

  for (const field of fields) {
    const baseVal = baseRecord[field];
    const localVal = localDraft[field];
    const serverVal = serverRecord[field];

    const localChanged = localVal !== baseVal;
    const serverChanged = serverVal !== baseVal;

    if (localChanged || serverChanged) {
      conflicts.push({
        field,
        baseValue: baseVal,
        localValue: localVal,
        serverValue: serverVal,
        hasTrueCollision: localChanged && serverChanged && localVal !== serverVal,
      });
    }
  }

  return conflicts;
}

/**
 * Manages optimistic-concurrency form saves and 409/412 conflict resolution.
 */
export function createConflictAwareEditor({
  initialRecord,
  editableFields,
  httpClient,
  resourcePath,
  onStateChange = () => {},
}) {
  let state = {
    status: "IDLE", // "IDLE" | "SAVING" | "CONFLICT" | "ERROR"
    baseRecord: structuredClone(initialRecord),
    draft: structuredClone(initialRecord),
    serverRecord: null,
    diff: [],
    errorMessage: null,
  };

  function emit(patch) {
    state = { ...state, ...patch };
    onStateChange(state);
    return state;
  }

  function updateField(field, value) {
    emit({
      draft: { ...state.draft, [field]: value },
    });
  }

  async function save(payloadOverride = null) {
    const payload = payloadOverride || state.draft;
    const { baseRecord } = state;

    emit({ status: "SAVING", errorMessage: null });

    try {
      const headers = {};
      if (baseRecord.etag) {
        headers["If-Match"] = baseRecord.etag;
      }

      const response = await httpClient.patch(
        resourcePath,
        {
          ...pickFields(payload, editableFields),
          version: baseRecord.version,
        },
        { headers }
      );

      const updated = response.data;
      return emit({
        status: "IDLE",
        baseRecord: structuredClone(updated),
        draft: structuredClone(updated),
        serverRecord: null,
        diff: [],
      });
    } catch (err) {
      if (err.status === 409 || err.status === 412) {
        // Prefer latest record returned in 409/412 body; fall back to GET
        const latest =
          err.data?.latest || (await httpClient.get(resourcePath)).data;

        const diff = computeFieldConflicts(
          baseRecord,
          payload,
          latest,
          editableFields
        );

        return emit({
          status: "CONFLICT",
          serverRecord: latest,
          diff,
          errorMessage:
            "This item was updated by someone else while you were editing.",
        });
      }

      return emit({
        status: "ERROR",
        errorMessage: err.message || "Failed to save changes.",
      });
    }
  }

  /**
   * Action 1: Discard local edits and adopt the latest server record.
   */
  function reloadLatest() {
    if (!state.serverRecord) return state;
    return emit({
      status: "IDLE",
      baseRecord: structuredClone(state.serverRecord),
      draft: structuredClone(state.serverRecord),
      serverRecord: null,
      diff: [],
      errorMessage: null,
    });
  }

  /**
   * Action 2: Keep local draft and re-attempt save against the new server version.
   */
  async function overwriteAnyway() {
    if (!state.serverRecord) return state;
    emit({
      baseRecord: {
        ...state.baseRecord,
        version: state.serverRecord.version,
        etag: state.serverRecord.etag,
      },
    });
    return save(state.draft);
  }

  /**
   * Action 3: Save a custom merged object (e.g., user picked per-field winners).
   */
  async function saveMerged(mergedFields) {
    if (!state.serverRecord) return state;
    const mergedDraft = { ...state.serverRecord, ...mergedFields };
    emit({
      baseRecord: structuredClone(state.serverRecord),
      draft: mergedDraft,
    });
    return save(mergedDraft);
  }

  return {
    updateField,
    save,
    reloadLatest,
    overwriteAnyway,
    saveMerged,
    getState: () => state,
  };
}

function pickFields(obj, keys) {
  const out = {};
  for (const k of keys) {
    out[k] = obj[k];
  }
  return out;
}
```

### Step-by-Step Explanation

1. **Dual Baseline (`baseRecord` vs `draft`)**: Keeping `baseRecord` untouched while the user edits `draft` allows us to compute a true **three-way diff** when a conflict occurs—distinguishing fields Bob changed from fields Alice changed.
2. **Conditional Request (`If-Match` + `version`)**: Sends both standard HTTP `If-Match` (when `etag` is present) and `version` in the body so backends using either convention reject stale writes atomically.
3. **`409`/`412` Interception**: Rather than throwing a generic error, the editor extracts `err.data.latest` (or falls back to `GET` if the backend only returned status `412` without a body) and enters `CONFLICT`.
4. **Explicit Resolution Actions**:
   - `reloadLatest()` resets both `baseRecord` and `draft` to `serverRecord`.
   - `overwriteAnyway()` advances `baseRecord.version`/`etag` to `serverRecord`'s token and re-sends `draft`.
   - `saveMerged(mergedFields)` lets the user combine Alice's and Bob's non-colliding fields and save against `serverRecord.version`.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Alice
    actor Bob
    participant BobUI as Bob's Editor UI
    participant API as Backend API
    participant DB as Database

    Bob->>BobUI: Load Ticket #42 (v5, status="Open", notes="...")
    Alice->>API: PATCH /tickets/42 {status: "In Progress", version: 5}
    API->>DB: UPDATE tickets SET status="In Progress", version=6 WHERE id=42 AND version=5
    DB-->>API: 1 row updated (v6)
    API-->>Alice: 200 OK (v6)

    Bob->>BobUI: Edits notes="Called customer", clicks Save
    BobUI->>API: PATCH /tickets/42 {notes: "Called customer", version: 5}
    API->>DB: UPDATE tickets ... WHERE id=42 AND version=5
    DB-->>API: 0 rows updated
    API->>DB: SELECT * FROM tickets WHERE id=42
    API-->>BobUI: 409 Conflict {latest: {version: 6, status: "In Progress", notes: "..."}}

    BobUI->>BobUI: Compute 3-way diff & show Conflict Banner
    Bob->>BobUI: Clicks "Overwrite Anyway" (or "Merge")
    BobUI->>API: PATCH /tickets/42 {notes: "Called customer", version: 6}
    API->>DB: UPDATE tickets ... WHERE id=42 AND version=6
    DB-->>API: 1 row updated (v7)
    API-->>BobUI: 200 OK (v7)
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE tickets (
    id          UUID PRIMARY KEY,
    title       TEXT NOT NULL,
    status      TEXT NOT NULL,
    notes       TEXT NOT NULL DEFAULT '',
    version     INTEGER NOT NULL DEFAULT 1,
    updated_by  UUID NOT NULL,
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

**Backend `409`/`412` Error Payload Contract (RFC 9457 Problem Details + `latest`):**
```text
HTTP/1.1 409 Conflict
ETag: "v6"
Content-Type: application/problem+json

{
  "type": "https://api.example.com/errors/version-conflict",
  "title": "Version Conflict",
  "status": 409,
  "detail": "Resource was modified since you loaded version 5.",
  "latest": {
    "id": "42",
    "status": "In Progress",
    "notes": "Initial notes",
    "version": 6,
    "etag": "\"v6\"",
    "updatedBy": "alice@example.com",
    "updatedAt": "2026-12-05T14:02:10Z"
  }
}
```

---

## 8. Trace Tables (Naive vs Fixed)

Scenario: Ticket #42 starts at `v5` (`status: "Open"`, `notes: "A"`). Alice changes `status` to `"Closed"` (`v6`). Bob changes `notes` to `"B"` and clicks Save.

### Naive Approach (No Version Check)

| Step | Actor | Request | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Alice | `PATCH {status: "Closed"}` | `status: "Closed", notes: "A"` | Alice's edit saved |
| 2 | Bob | `PATCH {status: "Open", notes: "B"}` | `status: "Open", notes: "B"` | **LOST UPDATE:** Alice's `"Closed"` status is silently wiped! |

### Fixed Pattern (`409`/`412` Conflict UI)

| Step | Actor | Request | Server Response | Bob's UI State |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Alice | `PATCH {status: "Closed", version: 5}` | `200 OK` (`v6`) | Still viewing `v5` |
| 2 | Bob | `PATCH {notes: "B", version: 5}` | `409 Conflict` (`latest: v6`) | Enters `CONFLICT`; shows Alice changed `status`, Bob changed `notes` |
| 3 | Bob | Clicks **Merge & Save** | `PATCH {status: "Closed", notes: "B", version: 6}` | `200 OK` (`v7`); both edits preserved! |

---

## 9. Round Trips, Locks & Consistency Level

| Aspect | Detail |
| :--- | :--- |
| **Network Round Trips** | `1` `PATCH` on no-conflict; `1` failed `PATCH` (`409`/`412`) + `1` resolution `PATCH` on conflict (plus `1` `GET` only if the `409`/`412` response omits `latest`). |
| **Locks** | Zero pessimistic locks held while users read or type. Row lock is held only for the single `UPDATE ... WHERE version = $v` statement. |
| **Consistency Level** | **Compare-and-Swap (CAS) / Optimistic Linearizability** per record. No write can silently clobber an intervening committed version. |

---

## 10. Failure Modes & Edge Cases

1. **`412` Without Body:** By HTTP convention, some servers return `412 Precondition Failed` with an empty body. The client must fall back to `GET <resourcePath>` to fetch `latest` before rendering the conflict UI.
2. **Record Deleted (`404` / `410`) While Editing:** If Alice *deleted* the ticket while Bob was editing, Bob's `PATCH` returns `404 Not Found` or `410 Gone`. Show *"This item was deleted by another user"* with an option to **Save as New Copy** or **Discard**.
3. **Second Conflict on "Overwrite Anyway":** If Charlie saves `v7` while Bob is reading the `v6` conflict banner, Bob's "Overwrite Anyway" (`version: 6`) will receive another `409` (`latest: v7`). Because `overwriteAnyway()` calls `save()`, it naturally re-enters `CONFLICT` with `v7`.
4. **ETag Quoting:** HTTP `ETag` values are quoted strings (e.g., `"v6"` or `W/"v6"`). Always echo the exact `ETag` header string in `If-Match` without stripping quotes.

---

## 11. Security & Privacy Notes

- **Authorization Before Version Check:** The backend must verify the user has write permission *before* returning `409` with `latest`; otherwise an unauthorized user could probe for the latest record contents via forced `409` responses.
- **PII in Conflict Attribution:** Only display `"updatedBy": "Alice Smith"` if the current user is authorized to see colleague identities in that workspace.
- **No Client-Side Version Forgery:** Even if a malicious client increments `version` manually, the server only checks `WHERE version = $client_version` against the real DB row; it cannot bypass authorization or validation.

---

## 12. Datastore Variants

| Layer / Store | Implementation Detail |
| :--- | :--- |
| **Client Form State** | Store `baseRecord` (immutable snapshot from server) separately from `draft` (controlled inputs) so 3-way diffing is always available. |
| **PostgreSQL** | `UPDATE items SET ..., version = version + 1 WHERE id = $1 AND version = $2 RETURNING *`. On 0 rows, `SELECT * FROM items WHERE id = $1` to return `404` vs `409 { latest }`. |
| **MySQL** | Same conditional `UPDATE`; inspect `affectedRows === 0` inside a transaction to return `409` with the latest row. |
| **SQLite** | Same conditional `UPDATE`; use `changes()` to detect stale version. |
| **Redis** | Store JSON with `version` field; Lua script checks `tonumber(current.version) == expected` and returns current JSON on mismatch. |
| **MongoDB / DynamoDB** | MongoDB `findOneAndUpdate({ _id, version }, ...)` returns `null` on mismatch; DynamoDB `ConditionExpression: "version = :v"` throws `ConditionalCheckFailedException` (with `ReturnValuesOnConditionCheckFailure: "ALL_OLD"` to get `latest` in 1 round trip!). |

---

## 13. Test Checklist

- [ ] **Normal Save:** `PATCH` includes `version` / `If-Match`; `200` updates `baseRecord` and clears dirty state.
- [ ] **`409` With `latest` Body:** Mock `409 { latest }`; verify UI enters `CONFLICT` without losing `draft` and computes accurate 3-way diff.
- [ ] **`412` Without Body:** Mock `412` empty body; verify fallback `GET` fetches `latest` and renders conflict UI.
- [ ] **Reload Latest:** Click "Reload Latest"; verify `draft` and `baseRecord` match `serverRecord` and `status === "IDLE"`.
- [ ] **Overwrite Anyway:** Click "Overwrite Anyway"; verify second `PATCH` sends `serverRecord.version` (not the old stale version).
- [ ] **Chained Conflict:** Mock `409` on "Overwrite Anyway"; verify UI updates `serverRecord` to `v7` and stays in `CONFLICT`.

---

## 14. When NOT to Use It

- **Real-Time Multi-Cursor Text Editing:** For Google Docs-style simultaneous character editing, `409` banners are unusable; use CRDTs (Yjs/Automerge) or Operational Transformation over WebSockets.
- **Append-Only Logs / Comments:** Adding a comment (`POST /tickets/42/comments`) does not overwrite another user's comment and needs no `409` merge UI.
- **Single-User Settings:** If only one user can ever own/edit a preference record and multi-tab overwrites are acceptable, last-write-wins may be simpler.

---

## 15. Related Patterns

- [CRUD with Conflict Semantics](../../api-patterns/01-resources/00-crud-with-conflict-semantics.md)
- [ETags and Conditional Requests](../../api-patterns/01-resources/08-etags-and-conditional-requests.md)
- [Optimistic Update and Rollback](./00-optimistic-update-and-rollback.md)
- [Autosave and Batched Saves](./05-autosave-and-batched-saves.md)
- [Optimistic vs Pessimistic Decision Guide](../../consistency-and-concurrency/02-locking/00-optimistic-vs-pessimistic-decision-guide.md)

---

## 16. Interview Questions

1. **What is the difference between `409 Conflict` and `412 Precondition Failed` in REST APIs?**
   <details>
   <summary>Answer</summary>
   `412 Precondition Failed` is specifically defined by HTTP (RFC 9110) for failed conditional request headers like `If-Match: "<etag>"` or `If-Unmodified-Since`. `409 Conflict` is used when the request conflicts with the current state of the resource—such as a stale `version` field in a JSON body or a domain state-machine violation. Frontend editors should handle both identically when resolving stale-version conflicts.
   </details>

2. **Why does "Overwrite Anyway" have to send `serverRecord.version` instead of `baseRecord.version`?**
   <details>
   <summary>Answer</summary>
   `baseRecord.version` is the stale version that the server just rejected. Re-sending it would trigger another `409`/`412` infinitely. "Overwrite Anyway" means the user has seen the newer server state (`v6`) and explicitly chooses to overwrite it, so the client must send `version: 6` to pass the server's CAS check.
   </details>

3. **Why keep `baseRecord` separate from `draft` in client state?**
   <details>
   <summary>Answer</summary>
   Without `baseRecord`, the client only has `draft` and `serverRecord`, making it impossible to tell whether a difference between them was caused by the local user editing the field or the remote user editing the field. `baseRecord` enables a true three-way diff.
   </details>

---

## 17. Exercises

1. **Auto-Merge Non-Conflicting Fields:** Write a helper `tryAutoMerge(base, draft, server, fields)` that automatically merges changes when `localChanged` and `serverChanged` touch *disjoint* fields, and only opens the conflict UI when `hasTrueCollision === true`.
2. **`410 Gone` Handling:** Extend `createConflictAwareEditor` to handle `404`/`410` during `save()` by entering a `DELETED_ON_SERVER` state with a `saveAsNew()` action (`POST` instead of `PATCH`).

---

## 18. Summary

Never silently overwrite concurrent edits or trap users with a generic *"Refresh the page"* error on `409`/`412`. Track `baseRecord` alongside `draft`, send `If-Match` / `version` on every save, and on conflict present a clear three-way diff with **Reload Latest**, **Overwrite Anyway** (re-sending with the new `version`), and optional **Field Merge**.

---

## 19. Further Reading

- [RFC 9110 — `412 Precondition Failed` & `If-Match`](https://www.rfc-editor.org/rfc/rfc9110#section-15.5.13)
- [RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
- [DynamoDB Conditional Writes & `ReturnValuesOnConditionCheckFailure`](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html#WorkingWithItems.ConditionalUpdate)

---

**Navigation:** [Previous: Double-Submit Prevention with Idempotency Keys](./01-double-submit-prevention-with-idempotency-keys.md) | [Section Index](./README.md) | [Next: Offline Queue and Sync](./03-offline-queue-and-sync.md)

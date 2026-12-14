# Double-Submit Prevention with Idempotency Keys

> **Intent:** Prevent duplicate charges, orders, or resource creations caused by double-clicks, slow networks, or automatic retries by pairing a `SUBMITTING` UI state guard with a client-generated `Idempotency-Key` header.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Frontend |
| **Prerequisites** | [UI State Machines](../00-foundations/01-ui-state-machines.md), [Idempotency Keys End-to-End](../../consistency-and-concurrency/01-idempotency/00-idempotency-keys-end-to-end.md) |
| **Datastores** | Client Component/Form State + Backend Idempotency Store (PostgreSQL / Redis) |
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

When a user clicks **"Pay $49.00"** or **"Create Order"**, a `POST /orders` request is **not naturally idempotent**. Three real-world conditions routinely turn one user intent into multiple `POST` requests:

1. **Impatient Double-Clicks & Keyboard Repeats:** The user clicks twice in 80 ms, or presses `Enter` twice before the UI framework commits a re-render to disable the button.
2. **Network Timeouts & Automatic Retries:** The `POST` reaches the server, charges the card, and commits—but the `201 Created` response drops on a flaky mobile connection. The HTTP client (or user clicking "Try Again") retries the `POST`, charging the card a second time.
3. **Browser Back / Resubmit:** Navigating back or refreshing after a stalled submission re-fires the `POST` without knowing whether the first attempt succeeded.

---

## 2. The Naive Approach (and Why It Fails)

Most teams start with either a simple `isLoading` boolean in the UI or by generating a UUID inside the `fetch` wrapper. Both fail in production.

```js
// NAIVE 1: UI-only flag (breaks on retries, timeouts, and fast double-clicks)
let isSubmitting = false;

async function submitPaymentNaive(payload) {
  if (isSubmitting) return;
  isSubmitting = true;
  try {
    // BUG 1: If this times out after the server already charged the card,
    // isSubmitting resets to false and the user clicks "Pay" again -> DOUBLE CHARGE!
    return await fetch("/api/payments", {
      method: "POST",
      body: JSON.stringify(payload),
    });
  } finally {
    isSubmitting = false;
  }
}

// NAIVE 2: Generating the UUID inside the retry loop
async function postWithRetryNaive(url, payload) {
  for (let attempt = 1; attempt <= 3; attempt++) {
    // BUG 2: Every retry gets a DIFFERENT key, completely defeating idempotency!
    const res = await fetch(url, {
      method: "POST",
      headers: { "Idempotency-Key": crypto.randomUUID() },
      body: JSON.stringify(payload),
    });
    if (res.ok) return res;
  }
}
```

### Why This Fails in Production

1. **Async State Lag:** In React/Vue, `setIsSubmitting(true)` schedules an asynchronous render; two rapid `submit` events in the same tick can both read `isSubmitting === false`. A synchronous ref/state-machine guard is required.
2. **Retry Key Rotation:** Generating `crypto.randomUUID()` inside the retry loop or `fetch` interceptor gives attempt #1 and attempt #2 different keys, so the backend treats them as two separate payments.
3. **Key Reuse Across Payload Edits:** Conversely, if you generate *one* key when the page mounts and never rotate it when the user changes the amount from `$49` to `$99` after a `422` validation error, the backend's payload-hash check will reject the second request with `422 Unprocessable Entity` (key reused with different payload).

---

## 3. Forces and Constraints

| Force | Tension |
| :--- | :--- |
| **UX Responsiveness vs Correctness** | Disabling the button prevents accidental double-clicks, but only a server-enforced `Idempotency-Key` prevents duplicate side effects across retries and network drops. |
| **Key Lifetime Scope** | The key must survive across automatic retries and manual "Retry" clicks for the *same* attempt, yet must be rotated as soon as the attempt succeeds or the user edits the form payload. |
| **Client Entropy** | Keys must be cryptographically random (`crypto.randomUUID()`, UUIDv4) to avoid collisions across users and tabs. |
| **Server Replay Contract** | The backend must store `(user_id, idempotency_key) -> (request_hash, status, response_body)` so retries return the original `201` response rather than creating a second row. |

---

## 4. The Pattern

Combine two complementary guards:

1. **Synchronous UI State Machine (`IDLE -> SUBMITTING -> SUCCEEDED | FAILED`):** Transition synchronously on the first click/submit event to block duplicate UI triggers immediately.
2. **Scoped `Idempotency-Key` Lifecycle:**
   - Generate **one UUID** when a distinct submission intent begins (or lazily when entering `SUBMITTING` if no key is currently active for the current payload).
   - Attach `Idempotency-Key: <uuid>` on the initial `POST` **and** every automatic or manual retry of that exact payload.
   - **Invalidate/rotate the key** only when: (a) the server returns a final `2xx` success, or (b) the user modifies any form field (new intent).

```mermaid
stateDiagram-v2
    [*] --> IDLE : Form mounted (key = null)
    IDLE --> IDLE : User edits field (key = null)
    IDLE --> SUBMITTING : Submit clicked (sync lock + key = key || uuid())
    SUBMITTING --> SUBMITTING : Auto-retry on 503/network error (SAME key)
    SUBMITTING --> SUCCEEDED : 200/201 OK (clear key)
    SUBMITTING --> FAILED : 4xx/5xx after retries (KEEP key for manual retry)
    FAILED --> SUBMITTING : User clicks "Try Again" (SAME key)
    FAILED --> IDLE : User edits form field (clear key!)
    SUCCEEDED --> IDLE : Reset form for new order (key = null)
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
STATE:
    status = "IDLE"          // "IDLE" | "SUBMITTING" | "SUCCEEDED" | "FAILED"
    currentKey = NULL
    lastPayloadHash = NULL

FUNCTION onFormFieldChanged()
    // Editing the payload creates a new intent -> discard old idempotency key
    currentKey = NULL
    IF status == "FAILED" THEN
        status = "IDLE"
    END IF
END FUNCTION

FUNCTION submitOrder(payload, httpClient)
    // 1. Synchronous UI guard against double-clicks
    IF status == "SUBMITTING" THEN
        RETURN { ignored: TRUE }
    END IF

    status = "SUBMITTING"
    payloadHash = hashJson(payload)

    // 2. Reuse key ONLY if retrying the exact same payload
    IF currentKey == NULL OR payloadHash != lastPayloadHash THEN
        currentKey = generateUUID()
        lastPayloadHash = payloadHash
    END IF

    // 3. Send POST + automatic retries with the SAME Idempotency-Key
    FOR attempt FROM 1 TO 3 DO
        TRY
            res = CALL httpClient.post("/orders", payload, {
                headers: { "Idempotency-Key": currentKey }
            })
            IF res.status >= 200 AND res.status < 300 THEN
                status = "SUCCEEDED"
                currentKey = NULL
                RETURN { ok: TRUE, data: res.data }
            ELSE IF res.status >= 400 AND res.status < 500 AND res.status != 429 THEN
                // Client error (400/422): do not retry automatically
                status = "FAILED"
                RETURN { ok: FALSE, status: res.status, error: res.data }
            END IF
        CATCH networkError
            // Transient error: continue loop with the SAME currentKey
        END TRY
        CALL sleepWithBackoff(attempt)
    END FOR

    status = "FAILED"
    RETURN { ok: FALSE, error: "Temporary network failure; safe to retry" }
END FUNCTION
```

### Clean JavaScript Implementation

```js
/**
 * Creates a double-submit-safe mutation controller with synchronous locking
 * and a payload-scoped Idempotency-Key lifecycle.
 */
export function createIdempotentSubmitter({
  endpoint,
  httpPost,
  maxAttempts = 3,
  baseDelayMs = 400,
  onStateChange = () => {},
}) {
  let status = "IDLE"; // "IDLE" | "SUBMITTING" | "SUCCEEDED" | "FAILED"
  let activeKey = null;
  let activePayloadSignature = null;

  function setStatus(nextStatus) {
    status = nextStatus;
    onStateChange({ status, hasPendingKey: activeKey !== null });
  }

  /**
   * Call whenever the user edits any form field so a modified payload
   * never reuses an old Idempotency-Key.
   */
  function invalidateKeyOnEdit() {
    activeKey = null;
    activePayloadSignature = null;
    if (status === "FAILED") {
      setStatus("IDLE");
    }
  }

  /**
   * Resets the controller for a brand-new submission after success.
   */
  function reset() {
    activeKey = null;
    activePayloadSignature = null;
    setStatus("IDLE");
  }

  /**
   * Submits the payload with synchronous double-click protection and
   * automatic retries using the same Idempotency-Key.
   * @param {object} payload
   */
  async function submit(payload) {
    // 1. Synchronous UI guard: blocks double-clicks within the same frame
    if (status === "SUBMITTING") {
      return { ok: false, ignored: true, reason: "ALREADY_SUBMITTING" };
    }

    const signature = JSON.stringify(payload);
    if (!activeKey || signature !== activePayloadSignature) {
      activeKey = crypto.randomUUID();
      activePayloadSignature = signature;
    }

    setStatus("SUBMITTING");

    for (let attempt = 1; attempt <= maxAttempts; attempt += 1) {
      try {
        const response = await httpPost(endpoint, payload, {
          headers: {
            "Idempotency-Key": activeKey,
          },
        });

        // 2xx Success: clear key so a future distinct submission gets a fresh UUID
        activeKey = null;
        activePayloadSignature = null;
        setStatus("SUCCEEDED");
        return { ok: true, data: response.data, status: response.status };
      } catch (err) {
        const httpStatus = err?.status;

        // Non-retryable 4xx (except 408 Request Timeout and 429 Too Many Requests)
        const isClientError =
          httpStatus >= 400 &&
          httpStatus < 500 &&
          httpStatus !== 408 &&
          httpStatus !== 429;

        if (isClientError) {
          // Keep activeKey only if user retries unchanged; invalidateKeyOnEdit clears it if edited
          setStatus("FAILED");
          return { ok: false, status: httpStatus, error: err };
        }

        // Transient 5xx / 429 / network drop: retry with the EXACT SAME activeKey
        if (attempt < maxAttempts) {
          const jitter = Math.floor(Math.random() * 150);
          const delayMs = baseDelayMs * 2 ** (attempt - 1) + jitter;
          await new Promise((resolve) => setTimeout(resolve, delayMs));
        }
      }
    }

    // All retries exhausted: keep activeKey so manual "Try Again" reuses it safely
    setStatus("FAILED");
    return {
      ok: false,
      error: new Error("Request failed after retries; safe to retry with same key"),
    };
  }

  return {
    submit,
    invalidateKeyOnEdit,
    reset,
    getState: () => ({ status, activeKey }),
  };
}
```

### Step-by-Step Explanation

1. **Synchronous Lock (`if (status === "SUBMITTING") return`)**: Because `status` is mutated synchronously *before* the first `await`, a second click 5 ms later—even before the DOM button has re-rendered as `disabled`—is dropped immediately.
2. **Payload Signature Check (`signature !== activePayloadSignature`)**: If a previous submission failed with `422` (e.g., invalid coupon) and the user removed the coupon, `activePayloadSignature` changes, forcing a fresh `crypto.randomUUID()`. If the user clicks **"Try Again"** without changing anything, the *exact same* `activeKey` is reused.
3. **Retry Loop with Preserved Key**: Transient failures (`502`, `503`, `504`, `429`, or `TypeError: Failed to fetch`) trigger exponential backoff with jitter while sending the *same* `Idempotency-Key` header.
4. **4xx Short-Circuit**: Deterministic client errors (`400`, `403`, `422`) exit immediately without wasting retries.
5. **Key Rotation on `2xx`**: Once the server confirms success, `activeKey` is cleared so submitting a second order later generates a new UUID.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Form as Checkout Form (State Machine)
    participant API as Payment API
    participant Store as Idempotency Store / DB

    User->>Form: Click "Pay $49" (t=0ms)
    Form->>Form: status = SUBMITTING, key = "k-9a1b"
    User->>Form: Double-click "Pay $49" (t=30ms)
    Form-->>User: Ignored (status === SUBMITTING)

    Form->>API: POST /payments (Idempotency-Key: k-9a1b)
    API->>Store: BEGIN; INSERT key="k-9a1b", status=IN_PROGRESS
    API->>Store: Charge $49 & COMMIT
    API--xForm: 201 Created (DROPPED by flaky Wi-Fi)

    Note over Form: Network timeout -> automatic retry
    Form->>API: POST /payments (Idempotency-Key: k-9a1b)
    API->>Store: Lookup key="k-9a1b" -> FOUND (201 Created)
    API-->>Form: Replay cached 201 Created (NO second charge!)
    Form->>Form: status = SUCCEEDED, key = null
    Form-->>User: Show "Payment Confirmed"
```

---

## 7. Data Model & Constraints Required

The frontend pattern depends on a matching backend idempotency table with a composite unique constraint:

```sql
CREATE TABLE idempotency_keys (
    user_id         UUID NOT NULL,
    idempotency_key UUID NOT NULL,
    request_hash    TEXT NOT NULL,
    status_code     INTEGER,
    response_body   JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at      TIMESTAMPTZ NOT NULL DEFAULT (NOW() + INTERVAL '24 hours'),
    PRIMARY KEY (user_id, idempotency_key)
);
```

**HTTP Contract:**
```text
Request:
  POST /api/payments
  Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
  Content-Type: application/json

Responses:
  201 Created          -> First execution succeeded (cached for replay)
  200/201 (replayed)   -> Duplicate key with identical payload
  409 Conflict         -> Original request with this key is still in flight
  422 Unprocessable    -> Same key reused with a different request payload
```

---

## 8. Trace Tables (Naive vs Fixed)

Scenario: User clicks "Pay $49" at `t=0`, double-clicks at `t=20`, and the first `POST` succeeds on the server at `t=300` but the HTTP response is lost at `t=350`, triggering a retry at `t=800`.

### Naive Approach (UI Flag Only + UUID Per `fetch`)

| Time | Event | `Idempotency-Key` Sent | Server State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| `t=0` | Click 1 | `uuid-1` | Charges `$49` (#1) | Response lost |
| `t=20` | Click 2 | — | — | Blocked by `isSubmitting` |
| `t=800` | Auto-retry | `uuid-2` (new!) | Charges `$49` (#2) | **DOUBLE CHARGE ($98)!** |

### Fixed Pattern (Sync State Machine + Scoped `Idempotency-Key`)

| Time | Event | UI Status | `activeKey` | Server Action |
| :--- | :--- | :--- | :--- | :--- |
| `t=0` | Click 1 | `IDLE -> SUBMITTING` | `k-9a1b` | Charges `$49` (#1), stores `k-9a1b -> 201` |
| `t=20` | Click 2 | `SUBMITTING` | `k-9a1b` | Dropped synchronously (`status === "SUBMITTING"`) |
| `t=350` | Timeout | `SUBMITTING` | `k-9a1b` | Schedules retry with same `k-9a1b` |
| `t=800` | Retry 1 | `SUBMITTING` | `k-9a1b` | Hits `k-9a1b` in DB; **replays `201` with $0 extra charge** |
| `t=850` | `201` received | `SUCCEEDED` | `null` | UI shows confirmation; key cleared |

---

## 9. Round Trips, Locks & Consistency Level

| Aspect | Detail |
| :--- | :--- |
| **Network Round Trips** | `1` `POST` in the normal case; `1 + R` on transient network failures (where all `R` retries carry the same key). |
| **Client Locks** | Synchronous in-memory state transition (`IDLE -> SUBMITTING`) prevents same-tab double submits. |
| **Server Consistency** | **Exactly-once side-effect semantics** within the idempotency TTL window (typically 24 hours), backed by `PRIMARY KEY (user_id, idempotency_key)`. |

---

## 10. Failure Modes & Edge Cases

1. **`409 Conflict` (Original Request Still In Flight):** If a retry fires before the first request finishes on the server, the backend may return `409 Conflict` (`Idempotency-Key` currently in progress). Treat `409` from an idempotency lock as transient and retry after a short backoff.
2. **`422` Key Mismatch:** Happens if the frontend forgets to clear `activeKey` when the user edits a field after an error. Always call `invalidateKeyOnEdit()` on form `onChange`.
3. **Multi-Tab Double Submit:** Two open tabs cannot share an in-memory `isSubmitting` flag, and each generates its own UUID. If business rules forbid two concurrent orders (e.g., one active subscription per user), the backend must *also* enforce a domain `UNIQUE` constraint (e.g., `UNIQUE (user_id) WHERE status = 'active'`).
4. **Page Reload During `SUBMITTING`:** If the user refreshes mid-flight, an in-memory `activeKey` is lost. For high-stakes checkouts, persist `{ draftId, idempotencyKey }` in `sessionStorage` until the server returns a terminal `2xx` or `4xx`.

---

## 11. Security & Privacy Notes

- **Scope Keys to Authenticated User on Backend:** Never trust `Idempotency-Key` globally across users; the server must key by `(authenticated_user_id, idempotency_key)` so User A cannot probe or replay User B's responses.
- **No Sensitive Data in the Key:** Always use random UUIDv4 (`crypto.randomUUID()`), never concatenate user emails, card last-4 digits, or order amounts into the `Idempotency-Key`.
- **CORS Header Whitelist:** Ensure the backend's `Access-Control-Allow-Headers` explicitly includes `Idempotency-Key` so browser preflight (`OPTIONS`) requests succeed.

---

## 12. Datastore Variants

| Layer / Store | Implementation Detail |
| :--- | :--- |
| **Client State (React / Vue / Vanilla)** | Keep `status` in component state for rendering `disabled` UI, and keep `activeKey` + synchronous lock in a `useRef` / module closure so rapid events in the same tick are blocked. |
| **Browser `sessionStorage`** | Store `{ key, payloadHash }` keyed by `checkoutDraftId` so a tab refresh during a slow payment preserves the same `Idempotency-Key`. |
| **PostgreSQL** | `INSERT INTO idempotency_keys ... ON CONFLICT (user_id, idempotency_key) DO NOTHING` inside the same ACID transaction as the business write. |
| **Redis** | `SET idemp:{userId}:{key} "IN_PROGRESS" NX EX 86400` before execution, then update with serialized response JSON. |
| **MongoDB / DynamoDB** | DynamoDB `PutItem` with `ConditionExpression: "attribute_not_exists(idempotencyKey)"` and TTL attribute for 24h cleanup. |

---

## 13. Test Checklist

- [ ] **Rapid Double-Click:** Dispatch `submit(payload)` twice synchronously; assert `httpPost` is called **once**.
- [ ] **Retry Preserves Key:** Mock `httpPost` to fail twice with `503` then succeed with `201`; assert all 3 calls receive the **exact same** `Idempotency-Key` header.
- [ ] **Edit Rotates Key:** Mock `422` failure, call `invalidateKeyOnEdit()`, submit modified payload; assert a **new** `Idempotency-Key` is sent.
- [ ] **Manual Retry Preserves Key:** Mock `503` across all retries (`FAILED`), call `submit(samePayload)` again without editing; assert the **same** `Idempotency-Key` is reused.
- [ ] **Success Clears Key:** After `201`, call `reset()` and submit again; assert a fresh UUID is generated.

---

## 14. When NOT to Use It

- **Idempotent Reads (`GET`, `HEAD`):** Reads have no side effects; use [In-Flight Request Sharing](../01-data-fetching/00-in-flight-request-sharing.md) instead of idempotency keys.
- **Natural-Key `PUT` / `DELETE`:** `PUT /users/123/avatar` or `DELETE /todos/42` are already idempotent by resource URI (though they may still use `If-Match` for concurrency).
- **High-Frequency Typing / Autosave:** Debounced `PATCH` requests should use `version`/`If-Match` and single-flight serial queues rather than accumulating thousands of idempotency records.

---

## 15. Related Patterns

- [Idempotency Keys End-to-End](../../consistency-and-concurrency/01-idempotency/00-idempotency-keys-end-to-end.md)
- [Optimistic Update and Rollback](./00-optimistic-update-and-rollback.md)
- [Offline Queue and Sync](./03-offline-queue-and-sync.md)
- [UI State Machines](../00-foundations/01-ui-state-machines.md)
- [Retries Without Idempotency (Anti-Pattern)](../../anti-patterns-and-decisions/07-retries-without-idempotency.md)

---

## 16. Interview Questions

1. **Why is disabling the submit button (`disabled={isSubmitting}`) not enough to prevent duplicate orders?**
   <details>
   <summary>Answer</summary>
   Disabling the button only blocks UI clicks while the tab is open and state has re-rendered. It does not protect against two clicks firing in the same event tick before React re-renders, nor against network timeouts where the server committed the order but the response dropped—causing an automatic retry or the user refreshing and submitting again.
   </details>

2. **Where in the frontend lifecycle should `Idempotency-Key` be generated, and when must it be rotated?**
   <details>
   <summary>Answer</summary>
   Generate it once when the user initiates a submission (never inside the `fetch` retry loop), reuse it across all automatic and manual retries of that exact payload, and rotate (clear) it only after a `2xx` success or when the user modifies the form payload.
   </details>

3. **What happens if a user submits an invalid form (`422`), fixes a field, and resubmits with the old `Idempotency-Key`?**
   <details>
   <summary>Answer</summary>
   A compliant backend compares the `request_hash` stored for that `Idempotency-Key` against the new payload and rejects it with `422` (key reused with different parameters). That is why the frontend must clear the active key whenever `onChange` alters the payload.
   </details>

---

## 17. Exercises

1. **Persist Across Refresh:** Extend `createIdempotentSubmitter` to save `{ activeKey, activePayloadSignature }` in `sessionStorage` so a page reload mid-checkout reuses the same key if the user submits the identical cart.
2. **Handle `409` In-Flight Lock:** Modify the retry loop so that if the server returns `409` with header `Retry-After: 1`, the client treats it as retryable and waits 1 second before polling the same `Idempotency-Key`.

---

## 18. Summary

Double-submit prevention requires two layers working together: a **synchronous UI state guard** (`IDLE -> SUBMITTING`) to stop rapid clicks at the glass, and a **payload-scoped `Idempotency-Key`** generated once per user intent and preserved across all retries so the server can safely deduplicate at-least-once network deliveries.

---

## 19. Further Reading

- [IETF Draft — The `Idempotency-Key` HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)
- [Stripe Engineering — Designing Robust and Predictable APIs with Idempotency](https://stripe.com/blog/idempotency)
- [MDN — `Crypto.randomUUID()`](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/randomUUID)

---

**Navigation:** [Previous: Optimistic Update and Rollback](./00-optimistic-update-and-rollback.md) | [Section Index](./README.md) | [Next: Conflict Handling (409 and 412 UI)](./02-conflict-handling-409-412-ui.md)

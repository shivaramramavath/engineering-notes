# Decision Guide: Backend vs Frontend Responsibility

> **Intent:** Define a strict security and UX boundary between frontend and backend across input validation, authorization/pricing, idempotency, and optimistic UI with conflict recovery.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Both |
| **Prerequisites** | [05-trusting-client-state](./05-trusting-client-state.md), [07-retries-without-idempotency](./07-retries-without-idempotency.md), [13-optimistic-vs-pessimistic](./13-optimistic-vs-pessimistic.md) |
| **Datastores** | Client State, API Boundary, Primary SQL DB |
| **Estimated Time** | 20–25 min |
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
Full-stack teams frequently blur the boundary between UX convenience and authoritative enforcement:
- **Trusting the frontend:** Validating forms only in React, hiding an "Admin Delete" button in CSS without checking RBAC on the server, or accepting `totalPrice` from the browser's `POST /checkout` body.
- **Overloading the backend for UX:** Making the user wait for a full round trip on every keystroke to check if an email is formatted, or leaving the UI frozen on double-click because the frontend didn't generate an `Idempotency-Key` or render optimistic feedback.

Every cross-cutting concern—**Input Validation**, **Auth/RBAC/Prices**, **Idempotency**, and **Optimistic UI**—has a distinct job on the frontend and a distinct, non-negotiable job on the backend.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE BACKEND: Trusts frontend validation, hidden UI buttons, and client-computed prices
export async function submitOrderNaive(db, req) {
  // 1. No schema validation -> trusts req.body directly
  // 2. No RBAC/ownership check -> assumes UI hid unauthorized actions
  // 3. Trusts req.body.totalCents -> attacker sends { sku: "laptop", qty: 1, totalCents: 1 }!
  // 4. No idempotency key -> double-click or retry creates 2 orders!
  return db.insertOrder(req.body);
}
```
**Why the naive approach breaks:**
- **DevTools & `curl` bypass all frontend checks:** Any user can open the Network tab, copy the `fetch` as `curl`, and send `totalCents: 1`, `role: "admin"`, or negative `qty: -5`.
- **Disabled buttons don't prevent double submits:** Network timeouts and mobile retries still replay `POST` requests without an `Idempotency-Key`.
- **Silent overwrites:** Without `version`/`ETag` enforcement on the backend and rollback on the frontend, optimistic UI lies to the user when a `409 Conflict` occurs.

## 3. Forces and Constraints
- **Zero Trust at the API Boundary:** Treat every HTTP request as if it came from an untrusted `curl` script.
- **Instant UX Feedback:** Users still expect immediate inline form validation, hidden/disabled unauthorized controls, single-click optimistic UI, and safe retries.
- **Shared Contract:** Frontend and backend cooperate via explicit HTTP primitives (`Idempotency-Key`, `If-Match` / `version`, `400`/`403`/`409`/`412` status codes).

## 4. The Pattern
Split every concern cleanly using the **Frontend = UX, Backend = Authority** responsibility matrix:

| Concern | Frontend (UX Layer) | Backend (Authoritative Layer) |
| :--- | :--- | :--- |
| **Input Validation** | Instant UX feedback (inline errors) | **Authoritative enforcement** (schema + bounds) |
| **Auth / RBAC / Prices** | Hide/disable UI controls | **Enforce RBAC & recompute prices from DB** |
| **Idempotency** | Generate UUID per click & reuse on retry | **Deduplicate & replay via DB constraint** |
| **Optimistic UI** | Render immediate feedback + rollback | **Return `409`/`412` + latest `version`** |

```mermaid
flowchart LR
    subgraph FE["Frontend (UX Only - Untrusted)"]
        F1["1. Instant field feedback"]
        F2["2. Hide/disable controls"]
        F3["3. Generate UUID Idempotency-Key"]
        F4["4. Optimistic UI + rollback"]
    end
    subgraph BE["Backend (Authoritative Source)"]
        B1["1. Strict schema validation"]
        B2["2. Enforce RBAC & recompute prices"]
        B3["3. Deduplicate via DB UNIQUE key"]
        B4["4. Enforce version -> 409/412 + latest"]
    end
    FE -->|"HTTPS + Idempotency-Key + version"| BE
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
// FRONTEND: Generate UUID per user action, render optimistic UI, rollback on 409
FUNCTION onSaveClick(apiClient, uiState, item, newQty)
    idempotencyKey = newUUID()               // Created once per click, reused on retries
    snapshot = clone(uiState.item)
    uiState.applyOptimistic(newQty)          // Instant UX feedback

    TRY
        updated = apiClient.putWithRetry("/orders/" + item.id, {
            headers: { "Idempotency-Key": idempotencyKey, "If-Match": item.version },
            body: { qty: newQty }            // Never send price/total from client
        })
        uiState.commit(updated)
    CATCH Conflict409 (err)
        uiState.rollback(snapshot)           // Undo optimistic state
        uiState.promptRefresh(err.latestVersion)
    END TRY
END FUNCTION

// BACKEND: Enforce validation, RBAC, DB price recomputation, idempotency, and version CAS
FUNCTION handleUpdateOrder(db, authUser, req)
    validateSchema(req.body)                 // qty must be positive integer
    idempotencyKey = requireHeader(req, "Idempotency-Key")
    expectedVersion = requireVersion(req)

    RETURN db.transaction(FUNCTION (tx)
        // Check idempotency record first; replay stored response if already processed
        existing = tx.findIdempotency(authUser.id, idempotencyKey)
        IF existing IS NOT NULL THEN RETURN existing.response

        // Enforce RBAC/ownership + recompute authoritative price from catalog
        order = tx.findOrderOwnedBy(req.params.id, authUser.id)
        IF order IS NULL THEN THROW ForbiddenOrNotFoundError()
        unitPrice = tx.getCatalogPrice(order.sku)
        authoritativeTotal = unitPrice * req.body.qty

        updated = tx.updateOrderIfVersionMatches(order.id, expectedVersion, req.body.qty, authoritativeTotal)
        IF updated IS NULL THEN THROW Conflict409(latestVersion = order.version)

        tx.saveIdempotency(authUser.id, idempotencyKey, updated)
        RETURN updated
    END FUNCTION)
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

/**
 * FRONTEND CONTROLLER:
 * - Generates one UUID Idempotency-Key per user click and reuses it across retries.
 * - Applies optimistic UI immediately and rolls back cleanly on 409/412 or fatal error.
 */
export async function submitOrderEditClient({
  apiFetch,
  uiStore,
  orderId,
  newQty,
  expectedVersion,
  generateUuid = () => crypto.randomUUID(),
}) {
  if (!Number.isInteger(newQty) || newQty <= 0) {
    uiStore.setFieldError('qty', 'Quantity must be at least 1');
    return { ok: false, reason: 'client_validation' };
  }

  const idempotencyKey = generateUuid();
  const previousSnapshot = uiStore.getSnapshot(orderId);
  uiStore.applyOptimisticUpdate(orderId, { qty: newQty });

  try {
    const res = await apiFetch(`/api/orders/${orderId}`, {
      method: 'PUT',
      headers: {
        'Content-Type': 'application/json',
        'Idempotency-Key': idempotencyKey,
        'If-Match': `"${expectedVersion}"`,
      },
      // Notice: NO totalCents or userId sent—backend recomputes & authenticates!
      body: JSON.stringify({ qty: newQty }),
    });

    if (res.status === 409 || res.status === 412) {
      const conflict = await res.json();
      uiStore.rollback(orderId, previousSnapshot);
      uiStore.showConflictBanner({ latestVersion: conflict.latestVersion });
      return { ok: false, reason: 'conflict', latestVersion: conflict.latestVersion };
    }

    if (!res.ok) {
      throw new Error(`Request failed with ${res.status}`);
    }

    const authoritativeOrder = await res.json();
    uiStore.commitServerState(orderId, authoritativeOrder);
    return { ok: true, order: authoritativeOrder };
  } catch (err) {
    uiStore.rollback(orderId, previousSnapshot);
    uiStore.showError(err.message);
    return { ok: false, reason: 'network_or_server_error' };
  }
}

/**
 * BACKEND HANDLER:
 * - Authoritative validation, RBAC ownership check, server-side price recomputation,
 *   DB-backed idempotency replay, and optimistic version enforcement.
 */
export async function updateOrderBackend(db, authUser, { orderId, idempotencyKey, expectedVersion, body }) {
  if (!authUser?.id) {
    const err = new Error('Unauthorized');
    err.statusCode = 401;
    throw err;
  }
  if (!idempotencyKey || !Number.isInteger(body?.qty) || body.qty <= 0 || body.qty > 100) {
    const err = new Error('Invalid input or missing Idempotency-Key');
    err.statusCode = 400;
    throw err;
  }

  return db.transaction(async (tx) => {
    const replayed = await tx.findIdempotencyRecord(authUser.id, idempotencyKey);
    if (replayed) {
      return { status: 200, body: replayed.responseBody, replayed: true };
    }

    // Enforce ownership + fetch authoritative catalog price (ignoring any client price)
    const order = await tx.findOrderForUser(orderId, authUser.id);
    if (!order) {
      const err = new Error('Order not found or access denied');
      err.statusCode = 403;
      throw err;
    }

    const unitPriceCents = await tx.getAuthoritativeUnitPrice(order.sku);
    const totalCents = unitPriceCents * body.qty;

    const updated = await tx.updateOrderWithVersion({
      orderId: order.id,
      userId: authUser.id,
      qty: body.qty,
      totalCents,
      expectedVersion,
    });

    if (!updated) {
      return {
        status: 409,
        body: { error: 'VERSION_CONFLICT', latestVersion: order.version },
      };
    }

    await tx.saveIdempotencyRecord(authUser.id, idempotencyKey, updated);
    return { status: 200, body: updated, replayed: false };
  });
}
```

### Step-by-Step Explanation
1. **Validation:** The client checks `newQty > 0` for instant feedback; the backend independently enforces `qty > 0 && qty <= 100` and requires `idempotencyKey`.
2. **Auth & Pricing:** The client never sends `userId` or `totalCents`. The backend uses the authenticated `authUser.id` for ownership (`findOrderForUser`) and recomputes `totalCents = unitPriceCents * body.qty` from the catalog table.
3. **Idempotency:** The client generates `crypto.randomUUID()` once per click and reuses it on retries; the backend deduplicates via `findIdempotencyRecord` / DB `UNIQUE` constraint and replays the stored response.
4. **Optimistic UI & Conflict:** The client applies `applyOptimisticUpdate` immediately, and if the backend returns `409`/`412` with `latestVersion`, the client rolls back to `previousSnapshot` and surfaces a conflict banner.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend (UX)
    participant BE as Backend (Authority)
    participant DB as SQL DB

    U->>FE: Clicks Save (qty=3)
    Note over FE: 1. Validate qty > 0<br/>2. Generate UUID Idempotency-Key<br/>3. Apply Optimistic UI
    FE->>BE: PUT /orders/7 (Idempotency-Key: uuid-1, If-Match: "2", { qty: 3 })
    BE->>DB: BEGIN; Check idempotency; Verify owner & recompute price; UPDATE ... WHERE version=2
    alt Version matches (v2)
        DB-->>BE: Updated (v3, totalCents=9000) + Save idempotency
        BE-->>FE: 200 OK { qty: 3, totalCents: 9000, version: 3 }
        FE->>FE: Commit authoritative server state
    else Stale version (DB is at v4)
        DB-->>BE: 0 rows updated (latestVersion=4)
        BE-->>FE: 409 Conflict { latestVersion: 4 }
        FE->>FE: Rollback optimistic UI + show conflict prompt
    end
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE idempotency_keys (
    user_id         BIGINT NOT NULL,
    idempotency_key TEXT NOT NULL,
    response_body   JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, idempotency_key)
);

CREATE TABLE orders (
    id          BIGSERIAL PRIMARY KEY,
    user_id     BIGINT NOT NULL,
    sku         TEXT NOT NULL,
    qty         INTEGER NOT NULL CHECK (qty > 0 AND qty <= 100),
    total_cents BIGINT NOT NULL CHECK (total_cents >= 0),
    version     BIGINT NOT NULL DEFAULT 1
);
```

## 8. Trace Tables (Naive vs Fixed)
**Scenario: Attacker tampers with `totalCents: 1` OR user double-clicks Save on stale `version = 2`:**
| Step | Action | Naive Backend | Fixed Boundary (FE + BE) |
| :--- | :--- | :--- | :--- |
| 1 | Attacker sends `{ qty: 3, totalCents: 1 }` via `curl` | Inserts order for `$0.01` | **Backend ignores client price; recomputes `3 * $30 = $90.00`** |
| 2 | User double-clicks Save (`Idempotency-Key: uuid-1`) | Creates 2 updates | **2nd request replays 1st response from `idempotency_keys`** |
| 3 | Tab B saves with stale `version = 2` (DB at `v3`) | Overwrites Tab A silently | **Backend returns `409 { latestVersion: 3 }`; FE rolls back** |

## 9. Round Trips, Locks & Consistency Level
- **Frontend validation & optimistic UI:** 0 network round trips for instant feedback.
- **Backend authoritative mutation:** 1 `BEGIN ... COMMIT` transaction checking idempotency, ownership, catalog price, and `version` CAS.
- **Consistency:** Backend SQL state is always strongly consistent; frontend state converges immediately on `200 OK` or rolls back on `409`/`412`.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Frontend reuses `Idempotency-Key` for a *different* edit** | Backend replays the old response for new input | Generate a fresh UUID per user click/intent; optionally hash request payload on backend to detect mismatch (`422`) |
| **Network drops after backend commits, before client gets `200`** | Optimistic UI thinks it failed and rolls back, though server saved it | Retry with the same `Idempotency-Key`, or re-fetch authoritative state on error |
| **Hidden admin button clicked via DevTools** | UI disabled check bypassed | Backend RBAC middleware + `WHERE user_id = $authUserId` rejects with `403 Forbidden` |

## 11. Security & Privacy Notes
- **Never trust client-derived `userId`, `role`, `permissions`, `discount`, or `price`:** Always derive identity from verified session/JWT on the backend and recompute monetary totals from authoritative DB tables.
- **Separate UX hiding from security:** Hiding a button in React improves UX; enforcing RBAC in the backend route handler is what prevents unauthorized access.

## 12. Datastore Variants
- **Primary SQL DB (PostgreSQL / MySQL / SQLite):** Enforces `PRIMARY KEY (user_id, idempotency_key)`, `CHECK` constraints, and `WHERE version = $v` CAS.
- **Redis:** Can store short-lived idempotency locks (`SET idem:u1:k1 "pending" NX EX 60`) if paired with durable DB fallback, though SQL `idempotency_keys` in the same TX is simpler and atomic.
- **Client State (React / TanStack Query / Redux):** Holds `previousSnapshot` for rollback, `idempotencyKey` per mutation attempt, and `version`/`ETag` for `If-Match`.

## 13. Test Checklist
- [ ] Send a raw request bypassing the frontend with `totalCents: 1` and verify the backend recomputes the catalog price.
- [ ] Send two identical `updateOrderBackend` calls with the same `idempotencyKey`; verify the second returns `replayed: true` without mutating DB state again.
- [ ] Simulate a `409` response in `submitOrderEditClient` and verify `uiStore.rollback` restores `previousSnapshot`.
- [ ] Verify unauthenticated or wrong-user requests return `401`/`403` regardless of UI state.

## 14. When NOT to Use It
- **Do NOT use Optimistic UI** for irreversible or high-stakes actions like wire transfers or account deletion—show a loading state and wait for backend confirmation.
- **Do NOT duplicate complex server-only business rules** (e.g., tax jurisdiction engines or dynamic fraud scoring) in the frontend; let the backend compute and return a preview endpoint if needed.

## 15. Related Patterns
- [05-trusting-client-state](./05-trusting-client-state.md)
- [07-retries-without-idempotency](./07-retries-without-idempotency.md)
- [13-optimistic-vs-pessimistic](./13-optimistic-vs-pessimistic.md)
- [Request Validation Boundary](../api-patterns/00-foundations/01-request-validation-boundary.md)
- [Authorisation Enforcement Points](../api-patterns/03-cross-cutting/02-authorisation-enforcement-points.md)
- [Optimistic UI with Rollback](../frontend/02-mutations/00-optimistic-update-and-rollback.md)

## 16. Interview Questions
1. **If you already validate forms with Zod/Yup on the frontend, why must you validate again on the backend?**
   <details><summary>Answer</summary>
   Frontend validation is purely for instant UX feedback and can be trivially bypassed with `curl`, Postman, or browser DevTools. Backend validation is the security and data-integrity boundary.
   </details>

2. **How do frontend and backend collaborate to make retries safe for `POST /orders`?**
   <details><summary>Answer</summary>
   The frontend generates a UUID `Idempotency-Key` once per user click and reuses that exact key on network retries. The backend stores `(user_id, idempotency_key)` in a unique DB constraint inside the same transaction and replays the saved response on duplicates.
   </details>

3. **What should happen on both sides when an optimistic UI update hits a `409 Conflict`?**
   <details><summary>Answer</summary>
   The backend rejects the stale `version`/`If-Match` and returns `409`/`412` along with the latest `version` (or resource state). The frontend rolls back its optimistic UI snapshot and prompts the user to review/refresh.
   </details>

## 17. Exercises
1. **Payload mismatch guard:** Extend `idempotency_keys` to store a SHA-256 `request_hash` so if a buggy client reuses an `Idempotency-Key` with different `qty`, the backend returns `422 Unprocessable Entity` instead of silently replaying an unrelated response.
2. **Checkout preview:** Design a `POST /checkout/preview` + `POST /checkout/confirm` flow where the backend always owns pricing and discounts while the frontend renders instant breakdowns.

## 18. Summary
- **Input Validation:** Frontend = instant UX; Backend = **authoritative enforcement**.
- **Auth / RBAC / Prices:** Frontend = hide/disable controls; Backend = **enforce & recompute**.
- **Idempotency:** Frontend = generate UUID per click & reuse on retry; Backend = **deduplicate & replay via DB constraint**.
- **Optimistic UI:** Frontend = immediate feedback + rollback; Backend = **return `409`/`412` + latest `version`**.

## 19. Further Reading
- [OWASP API Security Top 10 (Broken Object Level Authorization & Mass Assignment)](https://owasp.org/API-Security/)
- [Stripe API: Designing Idempotent Requests](https://stripe.com/docs/api/idempotent_requests)

---
**Navigation:** [Previous: Cache vs No Cache](./15-cache-vs-no-cache.md) | [Section Index](./README.md) | Next: —

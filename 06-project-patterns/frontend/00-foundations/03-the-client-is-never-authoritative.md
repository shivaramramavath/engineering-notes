# The Client Is Never Authoritative

> **Intent:** Treat all UI guards, hidden buttons, and client-calculated prices/roles as UX-only—recomputing totals, enforcing ownership/RBAC (`tenant_id`, `user_id`), and validating state transitions on the server for every request.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Frontend & Backend Boundary |
| **Prerequisites** | [Where Validation Lives](./02-where-validation-lives.md) |
| **Datastores** | Client State (Untrusted) + Backend DB (Authoritative) |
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

A checkout page computes the cart total (`$120.00`), applies a promo code, and disables the "Refund Order" button for non-admin users. If the backend trusts `totalCents: 100` from the request body, or assumes only admins can hit `POST /api/orders/:id/refund` because the button was hidden in the UI, any user can open DevTools, replay a `curl` command, or edit `localStorage` to buy items for `$0.01` or refund someone else's order.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: client sends computed prices and role flags; server trusts them
// Frontend:
await fetch("/api/checkout", {
  method: "POST",
  body: JSON.stringify({
    userId: localStorage.getItem("userId"),
    role: localStorage.getItem("role"),
    items: [{ sku: "SHOE-1", qty: 1, unitPriceCents: 1 }], // Tampered!
    totalCents: 1,
  }),
});
```

**Why this fails:**
- **DevTools & `curl` bypass everything:** Any user can intercept the HTTP request in the Network tab ("Copy as cURL"), change `unitPriceCents: 1` or `role: "admin"`, and replay it.
- **Disabled DOM elements are not security:** Removing `disabled` from `<button disabled>` in Chrome DevTools takes two seconds.
- **Client storage is user-writable:** `localStorage`, `sessionStorage`, and Redux/store state live on the attacker's machine and can be arbitrarily modified.

## 3. Forces and Constraints

- **UX Responsiveness vs Trust:** The frontend *must* still compute preview totals and hide unauthorized buttons so normal users get instant feedback and a clean UI.
- **Zero-Trust API Boundary:** Every HTTP request arriving at the backend must be treated as untrusted user input, even when sent by your own SPA.
- **Identity from Verified Session/JWT:** `user_id` and `tenant_id` must come from a verified server session or signed JWT, never from the JSON request body or query string.
- **Server-Side Pricing & Transitions:** The backend must look up item prices from the database, recompute totals, verify `order.status` transitions, and scope queries by `tenant_id` / `user_id`.

## 4. The Pattern

Maintain a strict **UX-only vs Authoritative** split:
- **Client (UX only):** Renders preview calculations, disables buttons during `LOADING`, and hides routes/actions based on user permissions. Sends **intent** (`{ items: [{ sku, qty }], couponCode }`), never authoritative prices, roles, or identities.
- **Server (Authoritative):** Extracts `user_id` / `tenant_id` from verified auth, loads prices from DB, enforces RBAC/ownership, validates state transitions, and returns the authoritative result for the UI to render.

```mermaid
flowchart LR
    Client["Client UI (Untrusted)<br/>Preview Total + Hidden Buttons"] -->|"Intent Only: { sku, qty }<br/>+ Verified Auth Token"| API["Backend API (Zero Trust)"]
    API --> Auth["1. Verify Token -> user_id, tenant_id, role"]
    Auth --> RBAC["2. Check Ownership / RBAC"]
    RBAC --> Price["3. Load DB Prices & Recompute Total"]
    Price --> DB["4. Enforce State Machine & Persist"]
    DB -->|"Authoritative Order"| Client
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
// CLIENT: Sends intent only; displays preview total labeled as estimate
FUNCTION submitCheckout(httpClient, cartItems, couponCode)
    payload = {
        items: MAP(cartItems, item -> { sku: item.sku, qty: item.qty }),
        couponCode: couponCode
        // NEVER send unitPrice, totalCents, userId, or role!
    }
    RETURN AWAIT httpClient.post("/api/checkout", payload)
END FUNCTION

// SERVER: Recomputes everything from authoritative sources
FUNCTION handleCheckout(req, authContext, db)
    userId = authContext.userId          // From verified JWT / session
    tenantId = authContext.tenantId

    IF NOT hasPermission(authContext.role, "ORDER_CREATE")
        RETURN 403 Forbidden
    END IF

    totalCents = 0
    FOR EACH item IN req.body.items
        IF item.qty <= 0 -> RETURN 400 Bad Request
        product = db.findProduct(tenantId, item.sku)
        IF product IS NULL -> RETURN 404 Not Found
        totalCents += product.priceCents * item.qty
    END FOR

    order = db.createOrder(tenantId, userId, req.body.items, totalCents)
    RETURN 201 Created (order)
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Client-side: UX preview + minimal intent payload (never authoritative)
export function calculatePreviewTotalCents(cartItems, catalogBySku) {
  let total = 0;
  for (const item of cartItems) {
    const product = catalogBySku.get(item.sku);
    if (!product || item.qty <= 0) continue;
    total += product.priceCents * item.qty;
  }
  return total;
}

export async function submitCheckoutIntent({ postJson, cartItems, couponCode }) {
  // Strip prices, totals, userId, and roles—send only item SKUs, quantities, and coupon code
  const intentPayload = {
    items: cartItems
      .filter((item) => item.qty > 0)
      .map((item) => ({ sku: item.sku, qty: item.qty })),
    couponCode: couponCode ? couponCode.trim() : null,
  };

  const response = await postJson("/api/checkout", intentPayload);
  if (!response.ok) {
    throw Object.assign(new Error(response.body?.detail ?? "Checkout failed"), {
      status: response.status,
    });
  }
  // Render the server's authoritative order total, replacing any local preview
  return response.body;
}

// Server-side handler (illustrative): zero-trust verification & recomputation
export async function handleCheckoutServer({ auth, body, productRepo, orderRepo }) {
  if (!auth?.userId || !auth?.tenantId) {
    return { status: 401, body: { detail: "Authentication required" } };
  }

  if (!Array.isArray(body?.items) || body.items.length === 0) {
    return { status: 400, body: { detail: "Cart cannot be empty" } };
  }

  let authoritativeTotalCents = 0;
  const verifiedLines = [];

  for (const line of body.items) {
    if (!Number.isInteger(line.qty) || line.qty <= 0) {
      return { status: 400, body: { detail: "Invalid item quantity" } };
    }
    const product = await productRepo.findBySku(auth.tenantId, line.sku);
    if (!product) {
      return { status: 404, body: { detail: `Unknown SKU: ${line.sku}` } };
    }
    const lineTotal = product.priceCents * line.qty;
    authoritativeTotalCents += lineTotal;
    verifiedLines.push({ sku: product.sku, qty: line.qty, unitPriceCents: product.priceCents });
  }

  const order = await orderRepo.create({
    tenantId: auth.tenantId,
    userId: auth.userId,
    lines: verifiedLines,
    totalCents: authoritativeTotalCents,
  });

  return { status: 201, body: order };
}
```

### Step-by-Step Explanation
1. **`calculatePreviewTotalCents`:** Gives the user instant feedback when they increment quantities in the browser. It is strictly for display.
2. **`submitCheckoutIntent`:** Explicitly strips `priceCents`, `totalCents`, `userId`, and `role` from the outbound payload, sending only `{ items: [{ sku, qty }], couponCode }`.
3. **`handleCheckoutServer`:** Never reads `userId` or `priceCents` from `body`. It derives `tenantId` and `userId` from `auth`, validates `Number.isInteger(line.qty) && line.qty > 0` (preventing negative-quantity refund exploits), fetches `product.priceCents` from `productRepo`, and persists the authoritative order.
4. **UI reconciliation:** The client renders `response.body` returned by the server, ensuring any price change that happened between page load and checkout is reflected accurately.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant A as Attacker / User
    participant UI as Browser UI
    participant API as Backend API
    participant DB as Database

    A->>UI: Edit DOM / replay curl with price=1, role="admin"
    UI->>API: POST /api/checkout { items: [{ sku: "SHOE-1", qty: 1 }], price: 1 }
    API->>API: Verify JWT -> userId=42, role="customer" (ignores body.role)
    API->>DB: SELECT price_cents FROM products WHERE sku = 'SHOE-1'
    DB-->>API: price_cents = 12000
    API->>DB: INSERT INTO orders (user_id=42, total_cents=12000)
    DB-->>API: Order created ($120.00)
    API-->>UI: 201 Created { totalCents: 12000 }
```

## 7. Data Model & Constraints Required

```sql
-- Authoritative ownership & state constraints in the backend database
CREATE TABLE orders (
    id          UUID PRIMARY KEY,
    tenant_id   UUID NOT NULL,
    user_id     UUID NOT NULL,
    status      TEXT NOT NULL CHECK (status IN ('PENDING', 'PAID', 'CANCELLED', 'REFUNDED')),
    total_cents INTEGER NOT NULL CHECK (total_cents >= 0),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Every query scopes by tenant_id (and user_id for non-admins)
CREATE INDEX idx_orders_tenant_user ON orders (tenant_id, user_id);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Server trusts client payload):**
| Step | Request Payload | Server Action | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `{ sku: "SHOE-1", qty: 1, totalCents: 1 }` | Inserts `totalCents: 1` | Order total = `$0.01` | **Critical financial exploit** |
| 2 | `{ userId: "victim-99", role: "admin" }` | Grants admin refund | Victim's order refunded | **IDOR / Privilege escalation** |

**Fixed (Client sends intent; server recomputes & enforces):**
| Step | Request Payload | Server Action | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `{ items: [{ sku: "SHOE-1", qty: 1 }], totalCents: 1 }` | Ignores `totalCents`; reads `12000` from `products` | Order total = `$120.00` | Tampering neutralized |
| 2 | `curl` to `/refund` with customer JWT | Checks `auth.role` & `tenant_id` | Unchanged | `403 Forbidden` |

## 9. Round Trips, Locks & Consistency Level

- **Preview Calculation:** 0 round trips (local memory).
- **Authoritative Checkout:** 1 HTTP round trip; server reads product prices and inserts the order inside a transaction (`READ COMMITTED` or `REPEATABLE READ` if locking inventory).

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Negative quantity (`qty: -5`)** | Multiplies `price * -5`, shrinking order total! | Enforce `Number.isInteger(qty) && qty > 0` on the server and `CHECK (qty > 0)` in SQL. |
| **Price changed while user was browsing** | Client preview showed `$100`, server charges `$120` | Pass `expectedTotalCents` as an *optimistic check*—if server's recomputed total differs, return `409 Conflict` so the user confirms the new price. |
| **IDOR via path param (`/orders/123`)** | User changes `123` to `124` in the URL | Always include `AND tenant_id = $tenantId AND user_id = $userId` (unless admin) in the DB query. |
| **Disabled button bypassed** | User removes `disabled` attribute and double-submits | Enforce state transitions (`WHERE status = 'PENDING'`) and idempotency keys on the server. |

## 11. Security & Privacy Notes

- **Never leak admin/internal fields in API responses:** Hiding a field in the UI does not hide it from the Network tab. Filter sensitive columns on the server before serializing JSON.
- **RBAC and Ownership checks on every endpoint:** Never assume a route is "internal" or "unreachable" just because no frontend link points to it.

## 12. Datastore Variants

- **Client State:** Holds preview calculations and UI permission flags (`canEdit`) purely for rendering.
- **PostgreSQL / MySQL / SQLite:** Enforce `CHECK (total_cents >= 0)`, `CHECK (qty > 0)`, foreign keys, and tenant-scoped queries.
- **Redis / JWT Claims:** Store signed or server-side session attributes (`user_id`, `tenant_id`, `role`); never trust unsigned cookies or `localStorage` values.

## 13. Test Checklist

- [ ] Sending tampered `unitPriceCents` or `totalCents` in `POST /api/checkout` is ignored and billed at the DB price.
- [ ] Sending `qty: -1` or `qty: 0` returns `400 Bad Request`.
- [ ] Calling an admin endpoint with a regular user's JWT returns `403 Forbidden` even if the UI hides the button.
- [ ] Accessing `/api/orders/:otherUserOrderId` returns `403` or `404`.

## 14. When NOT to Use It

- **Never skip this pattern.** Every application with authentication, money, multi-tenancy, or persistent state *must* treat the client as untrusted.

## 15. Related Patterns

- [Where Validation Lives](./02-where-validation-lives.md)
- [Route Guards and Permission-Based UI](../03-auth-in-the-client/03-route-guards-and-permission-based-ui.md)
- [Handling 401 vs 403](../03-auth-in-the-client/05-handling-401-vs-403.md)
- [Double-Submit Prevention with Idempotency Keys](../02-mutations/01-double-submit-prevention-with-idempotency-keys.md)

## 16. Interview Questions

1. **If we hide the "Delete User" button for non-admins in React, is that sufficient authorization?**
   <details><summary>Answer</summary>No. Hiding UI elements is strictly UX. Any user can inspect the JS bundle, find the endpoint, and call `DELETE /api/users/123` via `curl` or DevTools. The server must verify the caller's role and ownership on every request.</details>
2. **How should a checkout flow handle a price change between adding to cart and clicking "Pay"?**
   <details><summary>Answer</summary>The client sends its intent (SKUs + quantities) and optionally `expectedTotalCents`. The server always recomputes the authoritative price from the database; if it differs from `expectedTotalCents`, the server returns `409 Conflict` with the updated price so the user isn't surprised.</details>
3. **Why is `localStorage.getItem("userId")` unsafe as an API parameter?**
   <details><summary>Answer</summary>Anything in `localStorage` can be edited by the user in DevTools. User identity must be extracted on the backend from an `HttpOnly` session cookie or a cryptographically verified JWT.</details>

## 17. Exercises

1. Inspect a checkout or form submission payload in your app and remove any client-computed totals, prices, or user IDs.
2. Write an integration test that sends a `POST` request with `totalCents: 0` and verifies the server charges the database price.

## 18. Summary

- Any user can open DevTools, replay `curl`, modify `localStorage`, or bypass `<button disabled>`.
- **UI guards, hidden buttons, and client-side prices/roles are UX only.**
- The backend must recompute totals, enforce ownership/RBAC (`tenant_id`, `user_id`), and validate state transitions on every request.

## 19. Further Reading

- [OWASP Top 10: Broken Access Control (A01)](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
- [OWASP Cheat Sheet: Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

---
**Navigation:** [Previous: Where Validation Lives](./02-where-validation-lives.md) | [Section Index](./README.md) | [Next: —](—)

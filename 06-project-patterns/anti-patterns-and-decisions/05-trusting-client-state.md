# Anti-Pattern: Trusting Client State

> **Intent:** Prevent privilege escalation, price tampering, and cross-tenant data access (IDOR) by recomputing prices/totals from authoritative server data and deriving `userId`, `role`, and `tenantId` exclusively from verified session/token claims.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Both |
| **Prerequisites** | [The Client Is Never Authoritative](../frontend/00-foundations/03-the-client-is-never-authoritative.md), [Request Validation Boundary](../api-patterns/00-foundations/01-request-validation-boundary.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite), JWT / Session Store, Client State |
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

A checkout form sends `{ items: [{ sku: "PRO-ANNUAL", qty: 1, priceCents: 19900 }], totalCents: 19900, userId: "usr_42", tenantId: "org_9" }` to `POST /orders`. An attacker opens browser DevTools or `curl` and changes `priceCents` to `1`, `qty` to `-5`, `userId` to `"usr_victim"`, or `role` to `"admin"`.

If the server trusts any of those client-supplied values—even partially, such as spreading `...req.body` into an ORM `.create()` call—attackers can buy products for $0.01, steal another tenant's records (Broken Object Level Authorization / IDOR), or escalate their own privileges.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: accepts price, total, userId, and tenantId directly from req.body
app.post('/orders', async (req, res) => {
  const { userId, tenantId, items, totalCents } = req.body; // Attacker controls all 4!
  const order = await db.orders.create({
    data: { userId, tenantId, items, totalCents },
  });
  res.status(201).json(order);
});
```

Why this fails:

1. **Price and quantity tampering:** Any user can intercept the HTTP request and set `totalCents: 1` or `priceCents: 0`. Client-side JavaScript validation (`if (price <= 0) return`) is trivially bypassed with `curl`.
2. **Identity & tenant spoofing (IDOR):** Reading `userId` or `tenantId` from the request body lets an authenticated user create orders, read invoices, or delete resources belonging to another user or organization.
3. **Mass assignment:** Spreading `...req.body` into an update (`UPDATE users SET ...`) allows an attacker who adds `"role": "admin"` or `"emailVerified": true` to the JSON payload to overwrite protected columns.

## 3. Forces and Constraints

- **Zero-trust client boundary:** Everything in `req.body`, `req.query`, `req.params`, and unverified headers is untrusted input.
- **UX vs Authority:** The frontend *should* compute and display estimated prices and hide admin buttons for good UX, while the backend independently recomputes prices and enforces authorization on every request.
- **Price drift:** Catalog prices can change while a user has items in their cart. The server must use the current authoritative catalog price (and optionally reject if the user's `expectedTotalCents` no longer matches).

## 4. The Pattern

Treat client payloads as **intent only** (e.g., `[{ sku, qty }]`), never as authoritative facts. Derive `userId`, `tenantId`, and `role` exclusively from the **verified server-side session or signed JWT** (`authContext`), and recompute all prices, discounts, and permissions from the **database**.

```mermaid
flowchart LR
    Req["HTTP Request (Body: sku, qty + Auth Token)"] --> Auth["Verify Token / Session -> auth.userId, auth.tenantId, auth.role"]
    Req --> Val["Whitelist & Validate Input (sku, qty > 0)"]
    Auth & Val --> DB["Lookup Catalog Prices & Tenant Ownership in DB"]
    DB --> Calc["Server Recomputes Subtotal, Tax & Total"]
    Calc --> Persist["Persist Order Scoped to auth.tenantId & auth.userId"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE CatalogAndOrderStore
    FUNCTION getProductsBySkus(tenantId, skus) -> Map<sku, Product>
    FUNCTION createOrder(order) -> Order
END INTERFACE

FUNCTION checkoutOrder(store, authContext, rawBody)
    // 1. Derive identity strictly from verified authContext
    IF authContext IS NULL THEN
        RETURN Error(401, "Unauthorized")
    END IF

    // 2. Whitelist only intent fields (sku, qty); ignore price/role/userId
    items = validateLineItems(rawBody.items) // ensures qty is positive integer

    // 3. Load authoritative prices from DB
    skus = UNIQUE(MAP(items, i -> i.sku))
    catalog = store.getProductsBySkus(authContext.tenantId, skus)

    totalCents = 0
    pricedItems = []
    FOR EACH item IN items
        product = catalog.get(item.sku)
        IF product IS NULL THEN
            RETURN Error(400, "Unknown or unavailable SKU")
        END IF
        lineTotal = product.priceCents * item.qty
        totalCents = totalCents + lineTotal
        pricedItems.append({ sku: product.sku, qty: item.qty, unitPriceCents: product.priceCents })
    END FOR

    // Optional UX guard: detect if catalog price changed since user viewed cart
    IF rawBody.expectedTotalCents IS NOT NULL AND rawBody.expectedTotalCents != totalCents THEN
        RETURN Error(409, "Price changed; please review your cart")
    END IF

    RETURN store.createOrder({
        userId: authContext.userId,
        tenantId: authContext.tenantId,
        items: pricedItems,
        totalCents: totalCents
    })
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

export class BadRequestError extends Error {
  constructor(message) {
    super(message);
    this.name = 'BadRequestError';
    this.statusCode = 400;
  }
}

export class PriceChangedError extends Error {
  constructor(expectedCents, actualCents) {
    super(`Cart total changed from ${expectedCents} to ${actualCents}.`);
    this.name = 'PriceChangedError';
    this.statusCode = 409;
    this.actualCents = actualCents;
  }
}

/**
 * Creates an order using only verified authContext and DB catalog prices.
 * Any client-supplied price, total, userId, role, or tenantId is ignored.
 * @param {{
 *   getProductsBySkus: (tenantId: string, skus: string[]) => Promise<Array<{ sku: string, priceCents: number }>>,
 *   createOrder: (order: object) => Promise<object>
 * }} store
 * @param {{ userId: string, tenantId: string }} authContext
 * @param {{ items: Array<{ sku: string, qty: number }>, expectedTotalCents?: number }} rawBody
 */
export async function createAuthoritativeOrder(store, authContext, rawBody) {
  if (!authContext?.userId || !authContext?.tenantId) {
    throw new Error('Verified authContext with userId and tenantId is required.');
  }

  if (!Array.isArray(rawBody?.items) || rawBody.items.length === 0) {
    throw new BadRequestError('Order must contain at least one item.');
  }

  // Whitelist & validate only intent fields
  const requestedItems = rawBody.items.map((item) => {
    const sku = String(item?.sku ?? '').trim();
    const qty = Number(item?.qty);
    if (!sku || !Number.isInteger(qty) || qty < 1 || qty > 100) {
      throw new BadRequestError('Each item requires a valid sku and integer qty (1..100).');
    }
    return { sku, qty };
  });

  const uniqueSkus = [...new Set(requestedItems.map((i) => i.sku))];
  const products = await store.getProductsBySkus(authContext.tenantId, uniqueSkus);
  const catalogBySku = new Map(products.map((p) => [p.sku, p]));

  let totalCents = 0;
  const authoritativeItems = requestedItems.map(({ sku, qty }) => {
    const product = catalogBySku.get(sku);
    if (!product) {
      throw new BadRequestError(`Product ${sku} is not available.`);
    }
    totalCents += product.priceCents * qty;
    return { sku, qty, unitPriceCents: product.priceCents };
  });

  if (
    rawBody.expectedTotalCents !== undefined &&
    rawBody.expectedTotalCents !== totalCents
  ) {
    throw new PriceChangedError(rawBody.expectedTotalCents, totalCents);
  }

  return store.createOrder({
    userId: authContext.userId,
    tenantId: authContext.tenantId,
    items: authoritativeItems,
    totalCents,
  });
}
```

### Step-by-Step Explanation

1. **Identity from `authContext` only:** `userId` and `tenantId` come exclusively from the server-verified session/JWT middleware, never from `rawBody`.
2. **Explicit field whitelisting:** Only `sku` and `qty` are read from `rawBody.items`. Even if an attacker sends `priceCents: 1`, `role: 'admin'`, or `discount: 100`, those properties are never accessed.
3. **Bounded positive integers:** `qty` is validated as an integer between `1` and `100`, blocking negative-quantity credit exploits (`qty: -5`).
4. **Authoritative catalog lookup:** `getProductsBySkus` fetches current prices from the database scoped to `authContext.tenantId`.
5. **Price-drift check (`expectedTotalCents`):** Instead of trusting the client's price, the server can optionally compare its computed `totalCents` against `expectedTotalCents` and return `409 Conflict` if the catalog price changed while the user was checking out.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant Attacker as Client (Tampered Body: priceCents=1, userId=victim)
    participant Auth as Auth Middleware
    participant Svc as Order Service
    participant DB as Catalog & Orders DB

    Attacker->>Auth: POST /orders (Cookie: session_attacker)
    Auth-->>Svc: authContext = { userId: "usr_attacker", tenantId: "org_a" }
    Note over Svc: Ignores body.priceCents & body.userId; reads only { sku, qty }
    Svc->>DB: SELECT sku, price_cents FROM products WHERE tenant_id = 'org_a' AND sku = ANY($1)
    DB-->>Svc: [{ sku: "PRO-ANNUAL", priceCents: 19900 }]
    Note over Svc: Computes totalCents = 19900
    Svc->>DB: INSERT INTO orders (user_id='usr_attacker', tenant_id='org_a', total_cents=19900)
    DB-->>Svc: Order created
    Svc-->>Attacker: 201 Created (totalCents: 19900)
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE products (
    tenant_id   TEXT NOT NULL,
    sku         TEXT NOT NULL,
    price_cents BIGINT NOT NULL CHECK (price_cents >= 0),
    PRIMARY KEY (tenant_id, sku)
);

CREATE TABLE orders (
    id          TEXT PRIMARY KEY,
    tenant_id   TEXT NOT NULL,
    user_id     TEXT NOT NULL,
    total_cents BIGINT NOT NULL CHECK (total_cents >= 0),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Every tenant-scoped read/write must filter by tenant_id
CREATE INDEX orders_tenant_user_idx ON orders (tenant_id, user_id);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Trusting `req.body`):**

| Step | Attacker Payload | Server Action | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `{ userId: "victim", priceCents: 1, totalCents: 1 }` | Inserts `req.body` directly | `orders: [userId="victim", totalCents=1]` | **BREACH: $199 item bought for $0.01 under victim's account** |

**Fixed (Server-Authoritative Derivation):**

| Step | Attacker Payload | Server Action | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `{ userId: "victim", priceCents: 1, items: [{ sku: "PRO", qty: 1 }] }` | Derives `userId="attacker"` from session; queries DB price `19900` | `orders: [userId="attacker", totalCents=19900]` | **SAFE: Charged full $199 to attacker's own account** |

## 9. Round Trips, Locks & Consistency Level

- **Round trips:** 1 batched catalog `SELECT` + 1 `INSERT` (or 1 transaction if also reserving inventory).
- **Isolation:** Standard `READ COMMITTED` is sufficient for reading catalog prices; use `expectedTotalCents` check if the user must confirm price changes.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Negative `qty` or `discount`** | `price * (-2)` reduces order total or adds credit. | Validate `Number.isInteger(qty) && qty >= 1` and add SQL `CHECK (total_cents >= 0)`. |
| **Floating-point rounding (`19.99 * 3`)** | IEEE-754 float math produces `59.97000000000001`. | Store and compute all money in integer minor units (`price_cents`). |
| **Duplicate SKUs in `items` array** | `[{ sku: 'A', qty: 1 }, { sku: 'A', qty: 1 }]` bypasses per-line `qty <= 100` cap. | Merge duplicate SKUs before validating max quantity. |
| **Client-side feature flag / role UI** | User edits React state or localStorage `isAdmin = true`. | UI flags are for UX only; enforce RBAC/permissions on every API endpoint. |

## 11. Security & Privacy Notes

- **OWASP API1 (BOLA / IDOR) & API3 (Mass Assignment):** Never trust object IDs or ownership fields from the client without verifying `WHERE id = $1 AND tenant_id = $2` (or `user_id = $2`) using the verified `authContext`.
- **Signed state tokens (when stateless):** If the server intentionally delegates state to the client (e.g., an OAuth `state` parameter or multi-step quote token), sign it with HMAC-SHA256 or store it server-side—never pass raw unsigned JSON.

## 12. Datastore Variants

| Layer / Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | Row-Level Security (`SET LOCAL app.tenant_id = $1`) + explicit column `INSERT` | RLS requires setting session variables per transaction when using connection pooling. |
| **MySQL / SQLite** | Explicit `WHERE tenant_id = ?` on all queries; never spread `req.body` into ORM `.update()` | Always use a DTO/schema validator (e.g., Zod/Ajv) that strips unknown keys. |
| **MongoDB** | `findOne({ _id: orderId, tenantId: auth.tenantId })` | Never pass raw `req.body` into `$set: req.body` (allows `$where` or field injection). |
| **DynamoDB** | Include `tenantId` in Partition Key (`PK = TENANT#<auth.tenantId>`) | Key structure makes cross-tenant reads structurally impossible when `auth.tenantId` is used. |
| **Client State** | Store UI state & optimistic display only; treat server responses as truth | Never gate security or pricing solely in React/Vue state. |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Tampered price | Send `{ items: [{ sku: 'PRO', qty: 1, priceCents: 1 }] }` | Order created with DB price `19900`, ignoring `1`. |
| Tampered identity | Authenticated as `usr_A`, send `{ userId: 'usr_B', tenantId: 'org_B' }` | Order created with `userId: 'usr_A', tenantId: 'org_A'`. |
| Negative quantity | Send `{ items: [{ sku: 'PRO', qty: -1 }] }` | Rejected with `400 Bad Request`. |
| Price drift | Catalog price rises to `25000`; client sends `expectedTotalCents: 19900` | Rejected with `409 Conflict` (`PriceChangedError`). |

## 14. When NOT to Use It

- **Purely cosmetic client preferences** (e.g., dark mode, collapsed sidebar): storing and trusting those in `localStorage` is fine because they carry no security or financial impact.
- **HMAC-signed server quotes:** If you issue a time-limited, server-signed price quote (`HMAC(payload, secret)`), the client can carry the quote back without a catalog re-lookup—because the server verifies the cryptographic signature.

## 15. Related Patterns

- [The Client Is Never Authoritative](../frontend/00-foundations/03-the-client-is-never-authoritative.md)
- [Where Validation Lives](../frontend/00-foundations/02-where-validation-lives.md)
- [Request Validation Boundary](../api-patterns/00-foundations/01-request-validation-boundary.md)
- [Multi-Tenancy Scoping](../api-patterns/03-cross-cutting/01-multi-tenancy-scoping.md)
- [Authorisation Enforcement Points](../api-patterns/03-cross-cutting/02-authorisation-enforcement-points.md)

## 16. Interview Questions

1. **If the frontend already validates prices and hides admin buttons, why must the backend repeat all of it?**
   <details><summary>Answer</summary>Frontend code runs on the user's machine and can be bypassed in seconds with `curl`, browser DevTools, or a proxy like Burp Suite. Frontend validation is purely for UX; the backend is the sole security and data-integrity boundary.</details>

2. **How do you handle a legitimate UX where the user saw $199 in the cart, but the price changed to $249 before they clicked Pay?**
   <details><summary>Answer</summary>Never trust the client's $199 as the charge amount, and never silently charge $249 without telling them. Have the client send `expectedTotalCents: 19900`, recompute `totalCents` from the DB (`24900`), and if they differ, return `409 Conflict` with the new price so the UI can ask the user to confirm.</details>

3. **What is Mass Assignment, and how does it relate to trusting client state?**
   <details><summary>Answer</summary>Mass Assignment occurs when an endpoint passes `req.body` directly into an ORM `.create(req.body)` or `.update(req.body)`. An attacker can add undocumented fields like `role: "admin"` or `is_verified: true` to the JSON body and overwrite sensitive columns. The fix is strict schema whitelisting (DTOs) that only extract explicitly allowed fields.</details>

## 17. Exercises

1. **Mass-assignment audit:** Refactor a `PATCH /users/me` handler that does `await db.users.update(req.user.id, req.body)` so it only allows `{ displayName, timezone }` and rejects or strips `role`, `tenantId`, and `balance`.
2. **Coupon tampering:** Design a `POST /checkout` flow that accepts `couponCode` (string) from the client, validates expiration and minimum spend in the DB, and computes the discount server-side.

## 18. Summary

- Never accept `price`, `total`, `role`, `userId`, or `tenantId` from the request body as authoritative.
- Derive identity and tenancy exclusively from the verified server session or token.
- Whitelist client intent (`sku`, `qty`), validate bounds, and recompute all totals and permissions from the datastore.

## 19. Further Reading

- OWASP API Security Top 10: [API1:2023 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)
- OWASP Cheat Sheet: [Mass Assignment Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html)

---

**Navigation:** [Previous: Anti-Pattern: Chatty APIs](./04-chatty-apis.md) | [Section Index](./README.md) | [Next: Anti-Pattern: Unbounded Queries](./06-unbounded-queries.md)

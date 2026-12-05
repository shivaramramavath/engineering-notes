# Versioning and Compatibility

> **Intent:** Evolve HTTP APIs safely without breaking existing clients by prioritizing additive, backwards-compatible changes, and isolating unavoidable breaking changes behind `/v2/...`, RFC 8594 `Sunset`/`Deprecation` headers, and Tolerant Reader clients.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both (Backend API Contract + Frontend/SDK Consumers) |
| **Prerequisites** | [DTO vs Domain vs Persistence Models](../00-foundations/02-dto-vs-domain-vs-persistence-models.md), [Request Validation Boundary](../00-foundations/01-request-validation-boundary.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite), Redis, Client State |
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

A mobile app (v1.4) and third-party webhook integrations depend on `GET /v1/orders/:id` returning `{ total: 1999, currency: "USD" }`. A developer wants to support multi-currency formatting and renames `total` to `amountCents`—or changes `total` from an integer `1999` to `{ value: 1999, currency: "USD" }`—in place.

The moment the deployment finishes:
1. **Old mobile apps crash:** Native iOS/Android users who haven't updated from the App Store fail JSON deserialization and see blank checkout screens.
2. **Third-party integrations silently break:** Customer billing scripts read `undefined` for `total` and treat orders as `$0.00`.
3. **Emergency rollbacks:** The backend team is forced to roll back the entire release, blocking unrelated features.

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE: Mutating response shape in place or coupling DB columns directly to API JSON
async function getOrderNaive(db, orderId) {
  // Renamed DB column or reshaped JSON in place: breaks every existing v1 consumer!
  const row = await db.query('SELECT id, amount_cents, status FROM orders WHERE id = $1', [orderId]);
  return {
    id: row.id,
    amount: { value: row.amount_cents, currency: 'USD' }, // Was `total: 1999`!
    status: row.status
  };
}
```

Why this fails:
- **In-place breaking change:** Changing field names, removing fields, narrowing enums, or changing types (`number` -> `object`) breaks deployed clients immediately.
- **No deprecation signal:** Even when teams introduce `/v2/`, they leave `/v1/` undocumented without `Deprecation` or `Sunset` headers, so clients never know a migration deadline exists.
- **Brittle clients:** Clients that fail if an *unknown* new field appears in JSON prevent the server from even making safe additive changes.

## 3. Forces and Constraints

- **Additive evolution first:** Adding *optional* fields to responses or *optional* fields to requests is non-breaking when clients follow **Tolerant Reader** (ignore unknown fields).
- **Explicit DTO adapters:** Never serialize raw database rows directly; map internal domain models to versioned DTOs (`toOrderV1Dto`, `toOrderV2Dto`) so one DB schema serves both `/v1` and `/v2`.
- **Standard deprecation headers:** Emit `Deprecation: true` (or `@<unix-ts>`), `Sunset: <HTTP-date>` (RFC 8594), and `Link: <https://docs.example.com/v2-migration>; rel="sunset"` on deprecated `/v1/` endpoints.
- **Observability before removal:** Track `api_version` + `client_id` metrics so you only decommission `/v1/` after traffic drops to zero or stakeholders have migrated.

## 4. The Pattern

1. **Non-Breaking (Additive) Changes:** Keep the existing `/v1/` path. Add new optional fields alongside old ones (e.g., keep `total` while adding `amountCents` and `currency`). Never rename, remove, or change types of existing fields in place.
2. **Breaking Changes (`/v2/` + Deprecation Middleware):**
   - Expose the new contract at `/v2/orders/:id`.
   - Keep `/v1/orders/:id` backed by the same domain service via a `v1` DTO adapter.
   - Attach `Deprecation: true` and `Sunset: Wed, 01 Oct 2026 00:00:00 GMT` headers to `/v1/` responses.
   - After the sunset date (and traffic verification), return `410 Gone` with a Problem Details link to the `/v2/` migration guide.
3. **Tolerant Reader Clients:** Clients extract only the fields they need, ignore unknown JSON keys, and use safe defaults for newly added optional fields.

```mermaid
flowchart LR
    C1["Legacy Client (v1)"] --> V1["/v1/orders/:id + Deprecation & Sunset Headers"]
    C2["Modern Client (v2)"] --> V2["/v2/orders/:id"]
    V1 --> AdapterV1["toOrderV1Dto()"]
    V2 --> AdapterV2["toOrderV2Dto()"]
    AdapterV1 --> Domain["Shared Order Domain Service"]
    AdapterV2 --> Domain
    Domain --> DB["Single PostgreSQL Schema"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION toOrderV1Dto(domainOrder)
    RETURN {
        id: domainOrder.id,
        total: domainOrder.amountCents, // Preserved legacy field
        status: domainOrder.status
    }
END FUNCTION

FUNCTION toOrderV2Dto(domainOrder)
    RETURN {
        id: domainOrder.id,
        amount: {
            cents: domainOrder.amountCents,
            currency: domainOrder.currency
        },
        status: domainOrder.status,
        createdAt: domainOrder.createdAt
    }
END FUNCTION

FUNCTION handleGetOrderV1(orderService, request, sunsetDate)
    IF now() > sunsetDate THEN
        RETURN { status: 410, problem: "API v1 has been sunset; migrate to /v2/orders/:id" }
    END IF

    order = orderService.getOrder(request.tenantId, request.params.id)
    IF order IS NULL THEN RETURN { status: 404 } END IF

    RETURN {
        status: 200,
        headers: {
            "Deprecation": "true",
            "Sunset": formatHttpDate(sunsetDate),
            "Link": "<https://docs.example.com/migrations/v2>; rel=\"sunset\""
        },
        body: toOrderV1Dto(order)
    }
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

export function toOrderV1Dto(order) {
  return {
    id: order.id,
    total: order.amountCents,
    status: order.status
  };
}

export function toOrderV2Dto(order) {
  return {
    id: order.id,
    amount: {
      cents: order.amountCents,
      currency: order.currency
    },
    status: order.status,
    createdAt: order.createdAt
  };
}

export function createV1DeprecationHeaders(sunsetHttpDate, migrationDocUrl) {
  return {
    Deprecation: 'true',
    Sunset: sunsetHttpDate,
    Link: `<${migrationDocUrl}>; rel="sunset"`
  };
}

export async function handleGetOrderV1(orderStore, req, config) {
  const nowMs = config.nowMs ? config.nowMs() : Date.now();
  if (config.sunsetEpochMs && nowMs >= config.sunsetEpochMs) {
    return {
      status: 410,
      headers: {
        Link: `<${config.migrationDocUrl}>; rel="sunset"`
      },
      body: {
        type: 'https://example.com/probs/api-sunset',
        title: 'Gone',
        status: 410,
        detail: `API v1 was retired on ${config.sunsetHttpDate}. Please upgrade to /v2/orders/${req.params.id}.`
      }
    };
  }

  const order = await orderStore.findById(req.tenantId, req.params.id);
  if (!order) {
    return { status: 404, body: { title: 'Not Found', status: 404, detail: 'Order not found.' } };
  }

  return {
    status: 200,
    headers: createV1DeprecationHeaders(config.sunsetHttpDate, config.migrationDocUrl),
    body: toOrderV1Dto(order)
  };
}

export async function handleGetOrderV2(orderStore, req) {
  const order = await orderStore.findById(req.tenantId, req.params.id);
  if (!order) {
    return { status: 404, body: { title: 'Not Found', status: 404, detail: 'Order not found.' } };
  }
  return {
    status: 200,
    body: toOrderV2Dto(order)
  };
}

// Tolerant Reader client helper: ignores unknown fields, handles optional additions safely
export function parseOrderForUi(rawJson) {
  if (!rawJson || typeof rawJson.id !== 'string') {
    throw new Error('Malformed order payload');
  }
  const cents = rawJson.amount?.cents ?? rawJson.total ?? 0;
  const currency = rawJson.amount?.currency ?? 'USD';
  return {
    id: rawJson.id,
    cents,
    currency,
    status: typeof rawJson.status === 'string' ? rawJson.status : 'UNKNOWN'
  };
}
```

### Step-by-Step Explanation

1. **Isolated DTO Mappers (`toOrderV1Dto`, `toOrderV2Dto`):** Both `/v1` and `/v2` read from the exact same `orderStore` and domain entity, eliminating duplicate database schemas or dual-write bugs.
2. **RFC 8594 Deprecation Headers:** `/v1` responses include `Deprecation: true`, `Sunset: <HTTP-date>`, and a `Link` header pointing to the migration guide so automated API clients and monitoring dashboards can detect upcoming retirements.
3. **`410 Gone` After Sunset:** Once `nowMs >= sunsetEpochMs`, `/v1` stops serving data and returns `410 Gone` with actionable Problem Details.
4. **Tolerant Reader (`parseOrderForUi`):** Safely reads `amount.cents` or falls back to `total`, ignores extra fields, and avoids strict schema rejection on additive fields.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant Old as Legacy Client (v1)
    participant New as Modern Client (v2)
    participant API as Orders API
    participant DB as PostgreSQL

    Old->>API: GET /v1/orders/ord_1
    API->>DB: SELECT id, amount_cents, currency, status, created_at
    DB-->>API: Domain Order
    API-->>Old: 200 OK { id, total: 1999, status }, Deprecation: true, Sunset: ...

    New->>API: GET /v2/orders/ord_1
    API->>DB: SELECT id, amount_cents, currency, status, created_at
    DB-->>API: Domain Order
    API-->>New: 200 OK { id, amount: { cents: 1999, currency: "USD" }, status, createdAt }
```

## 7. Data Model & Constraints Required

```sql
-- Expand-and-contract DB evolution: never break old DTOs during schema migrations
CREATE TABLE orders (
    id           TEXT PRIMARY KEY,
    tenant_id    TEXT NOT NULL,
    amount_cents BIGINT NOT NULL,
    currency     CHAR(3) NOT NULL DEFAULT 'USD',
    status       TEXT NOT NULL,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
-- When evolving columns (e.g., splitting `name` -> `first_name`, `last_name`),
-- keep both populated via Expand-and-Contract until v1 is retired.
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (In-place breaking rename `total` -> `amount`):**

| Step | Event | v1 Client Expectation | Actual Server Response | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Deploy v1.1 | Expects `total: number` | `{ amount: { cents: 1999 } }` | **Client crashes / reads `undefined`** |

**Fixed (Additive Evolution + `/v2/` + `Sunset` Header):**

| Step | Event | v1 Client | v2 Client | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Deploy `/v2/` + `v1` DTO | Receives `{ id, total, status }` + `Sunset` header | Receives `{ id, amount, status, createdAt }` | **Zero downtime for both** |
| 2 | Sunset date passes | Receives `410 Gone` | Continues on `200 OK` | Clean, announced retirement |

## 9. Round Trips, Locks & Consistency Level

- **Round trips:** 1 DB read per `GET` regardless of API version; DTO translation happens in-memory in microseconds.
- **Consistency:** Because `/v1` and `/v2` share the same underlying table and domain service, there is zero data synchronization lag between API versions.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Client uses strict `additionalProperties: false` validation** | Adding a new optional field to `/v1` breaks the client | Document Tolerant Reader contract; never enable strict unknown-field rejection on client DTO parsers |
| **Caching proxy mixes `/v1` and `/v2` if header-versioned** | CDN serves `v2` JSON to a `v1` client | Prefer URI path versioning (`/v1/`, `/v2/`) or set `Vary: Accept-Version` on every response |
| **Forgotten webhook payload versioning** | Webhook consumer breaks even though REST API is `/v2` | Pin each webhook subscription to an explicit `api_version` at registration time |
| **New required field on `POST /v1/...`** | Old `v1` clients don't send the new field and get `400` | New fields on existing endpoints MUST be optional with sensible server-side defaults |

## 11. Security & Privacy Notes

- **Security fixes apply to all active versions:** Never leave an authorization bypass, IDOR, or injection vulnerability unpatched on `/v1/` just because `/v2/` exists.
- **Emergency sunsetting:** If a `/v1/` endpoint has a fundamental design flaw exposing PII, accelerate its `Sunset` or return `410 Gone` immediately with a security advisory.

## 12. Datastore Variants

| Layer / Store | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL / MySQL / SQLite** | Expand-and-Contract migrations (add nullable column -> backfill -> dual-read/write -> drop old) | Never `ALTER TABLE ... RENAME COLUMN` in a zero-downtime deploy without a compatibility view/trigger |
| **Redis** | Prefix cache keys by DTO version: `order:v1:<id>` vs `order:v2:<id>` (or cache domain model and map in app) | Caching raw domain JSON avoids duplicating Redis memory across API versions |
| **Client State** | Normalize into client-side domain model via Tolerant Reader adapter | Isolate API shape differences in the API client layer so UI components stay version-agnostic |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| `/v1` contract stability | Call `GET /v1/orders/:id` | Returns `total`, `Deprecation: true`, `Sunset`, `Link` headers |
| `/v2` contract | Call `GET /v2/orders/:id` | Returns `amount: { cents, currency }`, `createdAt` |
| Post-sunset `/v1` | Set `nowMs >= sunsetEpochMs` | Returns `410 Gone` Problem Details |
| Tolerant Reader client | Add extra `metadata: {}` field to response | Client parser succeeds without error |

## 14. When NOT to Use It

- **Private, single-client BFF deployed atomically:** If you control the only web frontend and deploy it in lockstep with the backend, additive changes suffice without maintaining `/v2/` indefinitely.
- **Early internal prototypes:** Pre-release endpoints with zero external consumers can iterate rapidly before locking down `/v1/`.

## 15. Related Patterns

- [DTO vs Domain vs Persistence Models](../00-foundations/02-dto-vs-domain-vs-persistence-models.md)
- [Request Validation Boundary](../00-foundations/01-request-validation-boundary.md)
- [ETags and Conditional Requests](./08-etags-and-conditional-requests.md)

## 16. Interview Questions

<details>
<summary>1. What makes an API change "backwards-compatible" vs "breaking"?</summary>

**Backwards-compatible (additive):** Adding an optional field to a response, adding an optional field to a request with a default value, or adding a new endpoint. **Breaking:** Removing or renaming a field, changing a field's type (`number` -> `string`/`object`), making an optional request field required, or removing/narrowing an enum value.

</details>

<details>
<summary>2. Why is URL path versioning (/v1/, /v2/) often preferred over custom header versioning?</summary>

URL path versioning is immediately visible in logs, browser address bars, curl commands, and OpenAPI specs, and CDNs/proxies cache `/v1/` and `/v2/` separately by default without risking cache poisoning from a missing `Vary` header.

</details>

<details>
<summary>3. What is the Tolerant Reader pattern?</summary>

A consumer principle where clients read only the fields they need, ignore any unrecognized fields added by the server, and apply safe defaults for optional fields—allowing servers to evolve responses additively without breaking clients.

</details>

## 17. Exercises

<details>
<summary>Exercise 1: Write a middleware that attaches Deprecation/Sunset headers and logs v1 usage</summary>

```pseudo
FUNCTION v1DeprecationMiddleware(sunsetDate, docUrl, metrics, next)
    RETURN FUNCTION(req, res)
        metrics.increment("api.request", { version: "v1", route: req.route })
        IF now() >= sunsetDate THEN
            RETURN { status: 410, body: { title: "Gone", status: 410 } }
        END IF
        response = next(req)
        response.headers["Deprecation"] = "true"
        response.headers["Sunset"] = formatHttpDate(sunsetDate)
        response.headers["Link"] = "<" + docUrl + ">; rel=\"sunset\""
        RETURN response
    END FUNCTION
END FUNCTION
```

</details>

## 18. Summary

- **Prefer additive evolution:** Add optional fields; never rename, remove, or change field types in place.
- When a breaking change is unavoidable, introduce `/v2/...`, keep `/v1/...` backed by the same domain service via a versioned DTO adapter, and emit `Deprecation: true` + `Sunset: <date>` headers.
- Follow the **Tolerant Reader** pattern on clients so additive server changes never break existing consumers.

## 19. Further Reading

- [RFC 8594 — The Sunset HTTP Response Header Field](https://www.rfc-editor.org/rfc/rfc8594)
- [Martin Fowler — Tolerant Reader](https://martinfowler.com/bliki/TolerantReader.html)

---

**Navigation:** [Previous: File Upload with Presigned and Resumable Uploads](./06-file-upload-with-presigned-and-resumable-uploads.md) | [Section Index](./README.md) | [Next: ETags and Conditional Requests](./08-etags-and-conditional-requests.md)

# DTO vs Domain vs Persistence Models

> **Intent:** Separate the public wire contract (DTO), business invariants and state transitions (Domain Model), and database schema mapping (Persistence Row) so internal refactors never break API clients or leak sensitive columns.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Backend |
| **Prerequisites** | [Layers and Interfaces](./00-layers-and-interfaces.md), [Request Validation Boundary](./01-request-validation-boundary.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite), MongoDB, DynamoDB |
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
Many APIs use a single object—often an ORM entity or raw SQL `SELECT *` row—as their database record, business object, and JSON HTTP response simultaneously.

That shortcut creates three painful failures as soon as the system evolves:
1. **Sensitive data leaks:** Adding `password_hash`, `mfa_secret`, or `internal_fraud_score` to the `users` table immediately exposes it in `GET /users/me` responses.
2. **Breaking API clients on schema refactors:** Renaming `total_cents` to `subtotal_cents` + `tax_cents` or splitting a table breaks mobile apps and third-party integrations because `snake_case` DB columns were your public API contract.
3. **Anemic or bypassed invariants:** Any handler can mutate `order.status = "shipped"` directly without checking whether the order was paid first.

## 2. The Naive Approach (and Why It Fails)
```js
// Naive: Single model = DB row = Domain = HTTP Response
export async function getInvoiceHandler(req, res, db) {
  const { rows } = await db.query("SELECT * FROM invoices WHERE id = $1", [req.params.id]);
  if (rows.length === 0) return res.status(404).json({ error: "Not found" });

  // Leaks internal columns (stripe_customer_id, cost_cents, internal_notes)
  // AND couples HTTP JSON keys (amount_cents) directly to Postgres column names!
  return res.status(200).json(rows[0]);
}

export async function markPaidHandler(req, res, db) {
  // No domain invariant check: allows transitioning "cancelled" -> "paid"!
  await db.query("UPDATE invoices SET status = 'paid' WHERE id = $1", [req.params.id]);
  return res.status(204).end();
}
```
**Why it fails:**
1. **Column leakage:** `SELECT *` returns every internal column added by future migrations.
2. **Schema lock-in:** Changing a Postgres column name or normalizing a JSONB blob breaks every API consumer.
3. **Invalid state transitions:** Without a Domain Model enforcing invariants, a `cancelled` invoice can be marked `paid` via a direct SQL update.

## 3. Forces and Constraints
- **Wire Stability vs Schema Agility:** Public JSON DTOs must remain backwards-compatible across months/years, while database tables must be free to normalize, partition, or rename columns.
- **Explicit Mapping Over Magic Reflection:** Avoid runtime `delete row.password_hash` blacklists or ORM `@JsonIgnore` annotations that silently fail when new columns are added; use explicit allowlisted mapper functions.
- **Zero Mapping Overhead on Hot Read Paths:** For high-throughput read endpoints, mapping `PersistenceRow -> ResponseDTO` can be a single pure function without instantiating heavy domain classes when no state transitions occur.

## 4. The Pattern
Define three distinct representations with explicit, one-way boundary mappers:
1. **Request / Response DTO (Wire Contract):** Flat, `camelCase` JSON shapes validated at the HTTP edge (`CreateInvoiceRequestDTO`) and explicitly projected on exit (`InvoiceResponseDTO`), excluding `password_hash` and internal metadata.
2. **Domain Model:** Encapsulates core business invariants and state transitions (e.g., `Invoice.markPaid()` refuses to transition from `cancelled` or `void`).
3. **Persistence Row:** Mirrors the database table/document (`snake_case` SQL columns, `version`, `deleted_at`, `internal_notes`). Mapped to/from Domain inside the Repository Adapter.

```mermaid
flowchart LR
    ReqDTO["Request DTO (camelCase JSON)"] -->|"Controller Maps"| Cmd["Domain Command"]
    Cmd --> Dom["Domain Model (Invariants & Transitions)"]
    Dom <-->|"Repository Maps"| Row["Persistence Row (snake_case SQL / Doc)"]
    Dom -->|"Controller Maps"| RespDTO["Response DTO (Allowlisted Public Fields)"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
// 1. Persistence Row (internal DB shape)
RECORD InvoiceRow
    id, customer_id, status, subtotal_cents, tax_cents, internal_audit_note, version, paid_at
END RECORD

// 2. Domain Model (invariants & state transitions)
CLASS Invoice
    FIELDS id, customerId, status, totalCents, version, paidAt

    METHOD markPaid(now) -> Result<Invoice, "INVALID_TRANSITION">
        IF status != "open" THEN
            RETURN Err("INVALID_TRANSITION")
        END IF
        RETURN Ok(Invoice with status="paid", paidAt=now, version=version+1)
    END METHOD
END CLASS

// 3. Response DTO (public wire contract)
RECORD InvoiceResponseDTO
    id, status, totalCents, currency, paidAt  // Excludes internal_audit_note, version, etc.
END RECORD
```

### Clean JavaScript Implementation
```js
// --- 1. DOMAIN MODEL (Core Invariants & State Transitions) ---
export class Invoice {
  constructor({ id, customerId, status, subtotalCents, taxCents, version, paidAt }) {
    this.id = id;
    this.customerId = customerId;
    this.status = status;
    this.subtotalCents = subtotalCents;
    this.taxCents = taxCents;
    this.version = version;
    this.paidAt = paidAt;
  }

  get totalCents() {
    return this.subtotalCents + this.taxCents;
  }

  markPaid(now) {
    if (this.status !== "open") {
      return {
        ok: false,
        error: { code: "INVALID_TRANSITION", detail: `Cannot pay invoice in '${this.status}' state.` },
      };
    }
    return {
      ok: true,
      value: new Invoice({
        id: this.id,
        customerId: this.customerId,
        status: "paid",
        subtotalCents: this.subtotalCents,
        taxCents: this.taxCents,
        version: this.version + 1,
        paidAt: now,
      }),
    };
  }
}

// --- 2. PERSISTENCE MAPPER (Repository Adapter Boundary) ---
export function rowToDomainInvoice(row) {
  return new Invoice({
    id: row.id,
    customerId: row.customer_id,
    status: row.status,
    subtotalCents: row.subtotal_cents,
    taxCents: row.tax_cents,
    version: row.version,
    paidAt: row.paid_at ? new Date(row.paid_at) : null,
  });
}

// --- 3. RESPONSE DTO MAPPER (Controller Boundary) ---
export function toInvoiceResponseDTO(invoice) {
  return {
    id: invoice.id,
    status: invoice.status,
    totalCents: invoice.totalCents,
    paidAt: invoice.paidAt ? invoice.paidAt.toISOString() : null,
    // Explicitly omits customerId (if internal), version, and internal_audit_note
  };
}
```

### Step-by-Step Explanation
1. **Domain Model (`Invoice`):** Computes `totalCents` from `subtotalCents + taxCents` and enforces the state machine in `markPaid(now)`. Even if the DB schema splits `amount_cents` into `subtotal_cents` and `tax_cents`, the domain model absorbs the change.
2. **Persistence Mapper (`rowToDomainInvoice`):** Translates `snake_case` SQL columns (`subtotal_cents`, `paid_at`) into domain properties, keeping database naming conventions out of business logic and HTTP JSON.
3. **Response DTO Mapper (`toInvoiceResponseDTO`):** Returns a plain object with an explicit allowlist of public fields (`id`, `status`, `totalCents`, `paidAt`), guaranteeing internal columns like `internal_audit_note` or `password_hash` are never serialized.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant Ctrl as Controller
    participant Svc as InvoiceService
    participant Repo as InvoiceRepository
    participant DB as PostgreSQL

    C->>Ctrl: POST /v1/invoices/inv_1/pay
    Ctrl->>Svc: payInvoice("inv_1")
    Svc->>Repo: findById("inv_1")
    Repo->>DB: SELECT id, customer_id, status, subtotal_cents, tax_cents, version, paid_at FROM invoices WHERE id = $1
    DB-->>Repo: InvoiceRow (snake_case + internal columns)
    Repo-->>Svc: Invoice (Domain Model via rowToDomainInvoice)
    Svc->>Svc: invoice.markPaid(clock.now())
    alt status !== "open"
        Svc-->>Ctrl: { ok: false, INVALID_TRANSITION }
        Ctrl-->>C: 409 Conflict
    else status === "open"
        Svc->>Repo: savePaid(updatedInvoice)
        Repo->>DB: UPDATE invoices SET status='paid', paid_at=$1, version=version+1 WHERE id=$2 AND version=$3
        DB-->>Repo: 1 row updated
        Repo-->>Svc: { ok: true }
        Svc-->>Ctrl: { ok: true, invoice: updatedInvoice }
        Ctrl->>Ctrl: toInvoiceResponseDTO(updatedInvoice)
        Ctrl-->>C: 200 OK + InvoiceResponseDTO
    end
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE invoices (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id         UUID NOT NULL,
    status              TEXT NOT NULL CHECK (status IN ('open', 'paid', 'cancelled')),
    subtotal_cents      INTEGER NOT NULL CHECK (subtotal_cents >= 0),
    tax_cents           INTEGER NOT NULL CHECK (tax_cents >= 0),
    internal_audit_note TEXT,           -- Never mapped to Response DTO
    version             INTEGER NOT NULL DEFAULT 1,
    paid_at             TIMESTAMPTZ
);
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (`SELECT *` + Direct JSON Return):**
| Step | Action | Internal Schema Change | API Response | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Migration adds `internal_audit_note` | `invoices` gains sensitive column | `{ id, status, internal_audit_note: "VIP fraud watch" }` | Internal note leaked to customer! |
| 2 | Migration splits `amount_cents` into `subtotal_cents` + `tax_cents` | `amount_cents` dropped | `{ subtotal_cents: 900, tax_cents: 100 }` | Mobile app crashes expecting `amountCents`! |

**Fixed (DTO / Domain / Persistence Separation):**
| Step | Action | Internal Schema Change | API Response | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Migration adds `internal_audit_note` | `invoices` gains sensitive column | `{ id, status, totalCents, paidAt }` | `toInvoiceResponseDTO` ignores new column; zero leak. |
| 2 | Migration splits `amount_cents` into `subtotal_cents` + `tax_cents` | `rowToDomainInvoice` updated | `{ id, status, totalCents: 1000, paidAt }` | Public wire contract unchanged; clients unaffected. |

## 9. Round Trips, Locks & Consistency Level
- **Round trips:** Separation of models adds **0 extra DB round trips**—mapping happens purely in CPU memory (sub-microsecond in V8).
- **Locking / Isolation:** Optimistic locking (`WHERE id = $2 AND version = $3`) prevents concurrent `markPaid` races without holding long row locks.
- **Consistency:** Domain invariants are enforced in memory before write, backed by SQL `CHECK` constraints and optimistic `version` checks at commit time.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Forgetting to update mapper on new public field** | New DB column isn't returned in API response. | Contract tests on `toInvoiceResponseDTO` catch missing fields immediately. |
| **Date / BigInt serialization mismatch** | `Date` or `BigInt` throws `TypeError` in `JSON.stringify` or serializes inconsistently. | Convert `Date` to `.toISOString()` and `BigInt`/money to string or integer cents inside the DTO mapper. |
| **Over-fetching in read queries** | Repository selects 25 columns only to map 4 into a list DTO. | Use a dedicated lightweight read projection (`SELECT id, status, subtotal_cents, tax_cents`) for list endpoints. |

## 11. Security & Privacy Notes
- **Never expose `password_hash`, `salt`, `mfa_secret`, `internal_notes`, or raw foreign keys (`stripe_customer_id`)** in Response DTOs.
- **Separate Public IDs vs Internal PKs:** If using sequential integer primary keys (`id: 42`) internally, map only `public_id` (`inv_01J...`) into the Response DTO to prevent enumeration attacks.
- **PII minimization:** Different endpoints for the same table should use different Response DTOs (e.g., `PublicAuthorDTO` returns `{ id, displayName }`, while `SelfProfileDTO` returns `{ id, displayName, email }`).

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | Explicit `SELECT col1, col2` + `rowToDomain` mapper | Avoid `SELECT *`; Postgres `TIMESTAMPTZ` returns JS `Date` via `pg`, `BIGINT` returns `string`. |
| **MySQL** | Explicit `SELECT col1, col2` + `rowToDomain` mapper | `TINYINT(1)` booleans may arrive as `0`/`1`—coerce to `Boolean()` in persistence mapper. |
| **SQLite** | Explicit `SELECT` + `rowToDomain` mapper | Booleans are `0`/`1` integers and dates are ISO strings or epoch ints; normalize in mapper. |
| **MongoDB** | Projection `{ passwordHash: 0 }` or explicit allowlist `{ id: 1, status: 1 }` + mapper | Always map `_id` (`ObjectId`) to string `id` in the DTO mapper so BSON types never leak. |
| **DynamoDB** | `ProjectionExpression` + attribute unmarshaling in Repository | Strip internal `PK`/`SK`/`GSI1PK` keys when mapping to Domain/DTO. |
| **Redis** | JSON/Hash deserialization in Repository adapter | Version your cached DTO/Domain schema (`v1:invoice:...`) so deploys don't crash on stale shapes. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Sensitive field exclusion | Pass `InvoiceRow` with `internal_audit_note: "secret"` to mapper | `toInvoiceResponseDTO` output has no `internal_audit_note` key. |
| Domain invariant enforcement | Call `invoice.markPaid(now)` on `status: "cancelled"` | Returns `{ ok: false, error: { code: "INVALID_TRANSITION" } }`. |
| Schema refactor resilience | Rename DB column in mock row & update `rowToDomainInvoice` | `toInvoiceResponseDTO` output remains byte-for-byte identical. |

## 14. When NOT to Use It
- **Simple read-only analytics/reporting queries:** Mapping a 50-row SQL `GROUP BY` report through a Domain class adds boilerplate with zero invariants; map the SQL projection directly to a `ReportRowDTO`.
- **Internal throwaway scripts:** Direct SQL rows are fine when there is no external wire contract.

## 15. Related Patterns
- [Layers and Interfaces](./00-layers-and-interfaces.md)
- [Request Validation Boundary](./01-request-validation-boundary.md)
- [Error Contract and Problem Details](./03-error-contract-and-problem-details.md)
- [CRUD with Conflict Semantics](../01-resources/00-crud-with-conflict-semantics.md)

## 16. Interview Questions
<details>
<summary>1. Why not just use ORM `@Exclude()` / `@JsonIgnore` decorators on a single entity class?</summary>
Decorators couple your domain logic to JSON serialization and fail open when a developer forgets `@Exclude()` on a newly added sensitive column. Explicit DTO mappers fail closed: only fields intentionally copied appear on the wire.
</details>

<details>
<summary>2. Does separating DTO, Domain, and Persistence models mean every `GET` endpoint must instantiate full Domain classes?</summary>
No. Write paths (commands) benefit from Domain models to enforce invariants and state transitions. High-throughput read paths can project directly from a Persistence Row (or SQL view) to a Response DTO, keeping the explicit column allowlist without unnecessary object allocations.
</details>

<details>
<summary>3. How does this separation help with zero-downtime database migrations?</summary>
During an expand-and-contract migration (e.g., replacing `amount_cents` with `subtotal_cents` + `tax_cents`), the Repository mapper can read from both columns during rollout while the Domain Model and Response DTO keep exposing `totalCents` uninterrupted.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Add a `cancel(reason)` transition to `Invoice` and a `UserProfileDTO` mapper</summary>

```js
export function toUserProfileDTO(userRow) {
  return {
    id: userRow.public_id,
    email: userRow.email,
    displayName: userRow.display_name,
    createdAt: new Date(userRow.created_at).toISOString(),
    // password_hash and mfa_secret are never included
  };
}
```
</details>

## 18. Summary
- **Request/Response DTOs** define the public wire contract and exclude sensitive columns like `password_hash`.
- **Domain Models** enforce business invariants and valid state transitions (`open -> paid`).
- **Persistence Rows** mirror database tables/documents and keep schema refactors internal.
- Explicit one-way mappers at the Controller and Repository boundaries prevent data leaks and breaking API changes.

## 19. Further Reading
- [Patterns of Enterprise Application Architecture — Data Transfer Object (Martin Fowler)](https://martinfowler.com/eaaCatalog/dataTransferObject.html)
- [OWASP API3:2023 Excessive Data Exposure](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/)

---

**Navigation:** [Previous: Request Validation Boundary](./01-request-validation-boundary.md) | [Section Index](./README.md) | [Next: Error Contract and Problem Details](./03-error-contract-and-problem-details.md)

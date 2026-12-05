# Request Validation Boundary

> **Intent:** Enforce strict schema validation—types, string lengths, numeric bounds (`limit <= 100`), enums, and unknown-field rejection—at the HTTP edge before any service or database call executes.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Backend |
| **Prerequisites** | [Layers and Interfaces](./00-layers-and-interfaces.md) |
| **Datastores** | Any (protects PostgreSQL / MySQL / SQLite / Redis downstream) |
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
Untrusted HTTP clients can send anything in query strings, path parameters, and JSON bodies: `limit=99999999`, a 10 MB `displayName` string, `price: "free"`, nested prototype-pollution keys (`__proto__`), or privileged fields like `role: "admin"` and `is_admin: true`.

If those unvalidated payloads reach the service layer or database:
- **Mass-assignment vulnerabilities** let attackers overwrite `role`, `is_admin`, `tenant_id`, or `credits` during a profile update.
- **Unbounded queries (`limit=1000000`)** exhaust DB memory, saturate connection pools, and cause cascading `503` outages.
- **Type mismatches (`"abc"` in an integer column)** trigger raw PostgreSQL `22P02` syntax errors that surface as `500 Internal Server Error` instead of `400` / `422`.

## 2. The Naive Approach (and Why It Fails)
```js
// Naive: Spreading req.body into an update and trusting query bounds
export async function updateProfileHandler(req, res, db) {
  const userId = req.user.id;
  // BUG 1: Mass-assignment! Attacker sends { "displayName": "Bob", "is_admin": true, "role": "owner" }
  const updates = { ...req.body };

  const columns = Object.keys(updates).map((col, idx) => `${col} = $${idx + 2}`).join(", ");
  const values = [userId, ...Object.values(updates)];

  // BUG 2: SQL column injection + arbitrary column overwrite
  await db.query(`UPDATE users SET ${columns} WHERE id = $1`, values);
  return res.status(204).end();
}

export async function listOrdersHandler(req, res, db) {
  // BUG 3: No upper bound or integer check; ?limit=5000000 scans entire table
  const limit = Number(req.query.limit ?? 20);
  const { rows } = await db.query("SELECT id, total_cents FROM orders LIMIT $1", [limit]);
  return res.json({ data: rows });
}
```
**Why it fails:**
1. **Mass-assignment & SQL injection:** Spreading `req.body` lets any user elevate themselves to `is_admin = true` or inject arbitrary column expressions.
2. **Resource exhaustion:** `Number(req.query.limit)` accepts `5000000`, `NaN`, or `-1`, crashing or stalling Postgres before any business check runs.
3. **Scattered ad-hoc checks:** Partial `if (!req.body.email)` checks inside services miss unknown keys and leave inconsistent error payloads across endpoints.

## 3. Forces and Constraints
- **Fail Fast Before I/O:** Validation must run synchronously in memory at the HTTP boundary—zero DB connections or downstream RPCs consumed for malformed requests.
- **Allowlist Over Denylist:** Explicitly declare permitted fields (`additionalProperties: false` / strict schema). Never try to strip `is_admin` via a denylist, because newly added sensitive columns will be exposed by default.
- **Syntactic vs Semantic Split:** Distinguish malformed syntax (`400 Bad Request`, e.g., invalid JSON or wrong JSON type) from structurally valid but semantically invalid inputs (`422 Unprocessable Content`, e.g., `limit: 500` when max is `100`, or unknown enum value), or standardize consistently per your error contract.
- **Bounded Cost:** Enforce payload size limits (e.g., `64 KB` JSON body) at the web server/parser *before* JSON parsing runs.

## 4. The Pattern
Place a declarative **Validation Boundary** at the controller edge that parses raw `req.body`, `req.query`, and `req.params` into a strictly typed, allowlisted **Validated Command**, rejecting unknown fields and out-of-bounds values before invoking the Service.

```mermaid
flowchart LR
    Raw["Raw HTTP Request (Untrusted)"] --> Size["Body Size Limit (<= 64 KB)"]
    Size --> Parse["JSON / Query Parser"]
    Parse -->|"Malformed JSON"| E400["400 Bad Request (Problem Details)"]
    Parse --> Schema["Strict Schema Validator (Allowlist, Bounds, Enums)"]
    Schema -->|"Unknown Field / Out of Bounds"| E422["422 Unprocessable Content (Field Errors)"]
    Schema -->|"Clean Validated Command"| Ctrl["Controller -> Service (Zero Raw req.body)"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
SCHEMA UpdateProfileSchema (strict: reject unknown keys)
    displayName : Optional String (minLen: 1, maxLen: 80, trimmed)
    timezone    : Optional Enum ["UTC", "America/New_York", "Europe/London", "Asia/Kolkata"]
END SCHEMA

SCHEMA ListOrdersQuerySchema (strict: reject unknown keys)
    limit  : Integer (default: 20, min: 1, max: 100)
    status : Optional Enum ["pending", "paid", "cancelled"]
END SCHEMA

FUNCTION validateBoundary(schema, rawInput) -> Result<ValidatedObject, ValidationError[]>
    errors = []
    FOR key IN keys(rawInput)
        IF key NOT IN schema.allowedFields THEN
            errors.append({ field: key, code: "UNKNOWN_FIELD", message: "Field is not allowed" })
        END IF
    END FOR
    // Validate types, lengths, bounds, enums for each allowed field
    IF length(errors) > 0 THEN RETURN Err(errors)
    RETURN Ok(constructedAllowlistedObject)
END FUNCTION
```

### Clean JavaScript Implementation
```js
const ALLOWED_TIMEZONES = new Set(["UTC", "America/New_York", "Europe/London", "Asia/Kolkata"]);
const ALLOWED_STATUSES = new Set(["pending", "paid", "cancelled"]);

/**
 * Validates and constructs an allowlisted UpdateProfile command.
 * Rejects unknown keys (prevents mass-assignment of role/is_admin).
 */
export function validateUpdateProfileBody(rawBody) {
  if (rawBody === null || typeof rawBody !== "object" || Array.isArray(rawBody)) {
    return { ok: false, status: 400, errors: [{ field: "$", message: "Request body must be a JSON object." }] };
  }

  const allowedKeys = new Set(["displayName", "timezone"]);
  const errors = [];

  for (const key of Object.keys(rawBody)) {
    if (!allowedKeys.has(key)) {
      errors.push({ field: key, message: `Unknown field '${key}' is not allowed.` });
    }
  }

  const clean = Object.create(null);

  if (rawBody.displayName !== undefined) {
    if (typeof rawBody.displayName !== "string") {
      errors.push({ field: "displayName", message: "Must be a string." });
    } else {
      const trimmed = rawBody.displayName.trim();
      if (trimmed.length < 1 || trimmed.length > 80) {
        errors.push({ field: "displayName", message: "Length must be between 1 and 80 characters." });
      } else {
        clean.displayName = trimmed;
      }
    }
  }

  if (rawBody.timezone !== undefined) {
    if (typeof rawBody.timezone !== "string" || !ALLOWED_TIMEZONES.has(rawBody.timezone)) {
      errors.push({ field: "timezone", message: "Must be a supported IANA timezone." });
    } else {
      clean.timezone = rawBody.timezone;
    }
  }

  if (Object.keys(clean).length === 0 && errors.length === 0) {
    errors.push({ field: "$", message: "At least one updatable field must be provided." });
  }

  if (errors.length > 0) {
    return { ok: false, status: 422, errors };
  }
  return { ok: true, value: clean };
}

/**
 * Validates query bounds for paginated list endpoints (1 <= limit <= 100).
 */
export function validateListOrdersQuery(rawQuery) {
  const allowedKeys = new Set(["limit", "status"]);
  const errors = [];

  for (const key of Object.keys(rawQuery ?? {})) {
    if (!allowedKeys.has(key)) {
      errors.push({ field: key, message: `Unknown query parameter '${key}'.` });
    }
  }

  let limit = 20;
  if (rawQuery?.limit !== undefined) {
    const parsed = Number(rawQuery.limit);
    if (!Number.isInteger(parsed) || parsed < 1 || parsed > 100) {
      errors.push({ field: "limit", message: "Must be an integer between 1 and 100." });
    } else {
      limit = parsed;
    }
  }

  let status;
  if (rawQuery?.status !== undefined) {
    if (typeof rawQuery.status !== "string" || !ALLOWED_STATUSES.has(rawQuery.status)) {
      errors.push({ field: "status", message: "Must be one of: pending, paid, cancelled." });
    } else {
      status = rawQuery.status;
    }
  }

  if (errors.length > 0) {
    return { ok: false, status: 422, errors };
  }
  return { ok: true, value: { limit, status } };
}
```

### Step-by-Step Explanation
1. **Top-Level Shape Check:** `validateUpdateProfileBody` first verifies that `rawBody` is a plain non-array object, returning `400` if a client sends `[1, 2, 3]` or `"hello"`.
2. **Allowlist Key Check:** Iterating `Object.keys(rawBody)` against `allowedKeys` immediately flags `is_admin`, `role`, or misspelled keys like `displyName` instead of silently ignoring them or spreading them into SQL.
3. **Prototype-Safe Output (`Object.create(null)`):** Constructing `clean` with a `null` prototype ensures even if someone passes a tricky key, no `Object.prototype` properties leak downstream.
4. **Strict Bounds & Normalization:** `displayName` is trimmed *before* checking `1..80` length so `"   "` is rejected. `limit` uses `Number.isInteger(parsed)` + `1 <= parsed <= 100` so `NaN`, `1.5`, `0`, and `100000` are all rejected.
5. **Aggregated Field Errors:** All validation failures are collected in `errors[]` and returned together in a single `422` response so clients fix all fields in one round trip.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant E as Validation Middleware
    participant Ctrl as Controller
    participant Svc as Service
    participant DB as Database

    C->>E: PATCH /v1/profile { "displayName": "Ada", "is_admin": true }
    E->>E: Check body size <= 64 KB
    E->>E: validateUpdateProfileBody(rawBody)
    Note over E: "is_admin" not in allowedKeys -> collect field error
    E-->>C: 422 Unprocessable Content (application/problem+json + errors[])
    Note over Ctrl,DB: Controller, Service, and DB are never touched!

    C->>E: PATCH /v1/profile { "displayName": "Ada" }
    E->>E: validateUpdateProfileBody(rawBody) -> ok: true
    E->>Ctrl: req.validatedBody = { displayName: "Ada" }
    Ctrl->>Svc: updateProfile(userId, req.validatedBody)
    Svc->>DB: UPDATE users SET display_name = $1 WHERE id = $2
    DB-->>Svc: 1 row updated
    Svc-->>Ctrl: { ok: true }
    Ctrl-->>C: 204 No Content
```

## 7. Data Model & Constraints Required
Validation at the edge is the **first** line of defense; database constraints remain the **last** line of defense against bugs or direct DB writes:
```sql
CREATE TABLE users (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    display_name TEXT NOT NULL CHECK (char_length(display_name) BETWEEN 1 AND 80),
    timezone     TEXT NOT NULL DEFAULT 'UTC'
                 CHECK (timezone IN ('UTC', 'America/New_York', 'Europe/London', 'Asia/Kolkata')),
    role         TEXT NOT NULL DEFAULT 'member'
                 CHECK (role IN ('member', 'admin')),
    is_admin     BOOLEAN NOT NULL DEFAULT FALSE
);
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (No Validation Boundary, Spread `req.body`):**
| Step | Client Sends | Server Action | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `PATCH /profile` `{ "is_admin": true }` | Spreads `req.body` into `UPDATE users SET is_admin = $2` | `is_admin = TRUE` | Privilege escalation! Client becomes admin (`204`). |
| 2 | `GET /orders?limit=9999999` | Runs `SELECT ... LIMIT 9999999` | Full table scan, OOM | Worker crashes or times out (`503`). |

**Fixed (Strict Validation Boundary):**
| Step | Client Sends | Boundary Check | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `PATCH /profile` `{ "is_admin": true }` | `"is_admin"` not in `allowedKeys` | Unchanged (`FALSE`) | `422` Problem Details; 0 DB queries executed. |
| 2 | `GET /orders?limit=9999999` | `9999999 > 100` | Unchanged | `422` Problem Details (`limit` max 100); 0 DB queries executed. |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 1+ wasted DB round trips on invalid input (or catastrophic full-table scan).
- **Fixed round trips:** **0 DB round trips** on invalid input; 1 DB round trip on valid input.
- **Locking / Isolation:** No locks acquired when validation fails.
- **Consistency:** Edge validation is stateless and deterministic; pair with DB `CHECK` constraints for defense-in-depth.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Deeply nested / huge JSON** | `JSON.parse` blocks the Node.js event loop (ReDoS / CPU DoS). | Enforce `limit: "64kb"` on the body parser and reject deeply nested objects. |
| **Prototype pollution (`__proto__`, `constructor`)** | `JSON.parse('{"__proto__":{"isAdmin":true}}')` pollutes naive object merges. | Reject unknown keys via `Object.keys()` allowlist and write validated output to `Object.create(null)`. |
| **Duplicate query params (`?limit=10&limit=9999`)** | Some frameworks parse duplicate keys as `["10", "9999"]` (an array). | `typeof` / `Number.isInteger` check rejects arrays cleanly with `422`. |
| **Unicode / invisible whitespace** | `"   \u200B  "` passes `length > 0` if not trimmed/normalized. | Trim strings and normalize Unicode (`NFC`) before length checks. |

## 11. Security & Privacy Notes
- **Prevents Mass-Assignment (OWASP API3:2023):** Only explicitly allowlisted fields ever reach the Service and Repository.
- **Prevents ReDoS:** Avoid catastrophic backtracking regexes when validating emails or URLs; prefer bounded length checks + standard parsers (`new URL()`).
- **Safe Error Echoing:** Never echo back sensitive raw values (e.g., `password` or `apiKey` values) in validation error `detail` messages—only echo the field name and rule violated.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | Edge allowlist + `CHECK` constraints + parameterized `$1, $2` | Never interpolate validated keys into SQL column names unless mapped via a static dictionary. |
| **MySQL** | Edge allowlist + `CHECK` constraints (MySQL 8.0.16+) | Older MySQL (< 8.0.16) parses `CHECK` syntax but silently ignores it—edge validation is mandatory. |
| **SQLite** | Edge allowlist + `CHECK` constraints + `STRICT` tables | Without `STRICT`, SQLite allows storing strings in `INTEGER` columns (type affinity). |
| **MongoDB** | Edge allowlist + `$jsonSchema` collection validator | Without strict edge validation, BSON accepts arbitrary extra keys and `$gt`/`$ne` operator objects in queries! |
| **DynamoDB** | Edge allowlist + explicit `UpdateExpression` attribute map | Never build `UpdateExpression` dynamically from `Object.keys(req.body)`. |
| **Redis** | Edge allowlist + bounded key/value lengths | Enforce max payload bytes so clients cannot store multi-megabyte strings in Redis keys. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Mass-assignment attempt | Send `{ displayName: "Ada", is_admin: true, role: "admin" }` | `422` with errors for `is_admin` and `role`; DB untouched. |
| Upper bound exceeded | `GET /orders?limit=101` | `422` with field error on `limit`. |
| Non-integer limit | `GET /orders?limit=10.5` or `?limit=abc` | `422` with field error on `limit`. |
| Empty / whitespace-only string | `{ displayName: "   " }` | `422` after trimming. |
| Oversized body | Send 128 KB JSON payload | `413 Payload Too Large` before schema validator runs. |

## 14. When NOT to Use It
- **Internal trusted service-to-service binary RPCs (e.g., Protobuf/gRPC):** Schema and types are already enforced by the wire protocol, though semantic bounds (`limit <= 100`) still apply.
- **Pass-through webhook raw-body signature verification:** Webhook receivers must read the *exact raw bytes* for HMAC verification before parsing/validating the JSON payload (see [Receiving Webhooks](../02-integrations/00-receiving-webhooks.md)).

## 15. Related Patterns
- [Layers and Interfaces](./00-layers-and-interfaces.md)
- [DTO vs Domain vs Persistence Models](./02-dto-vs-domain-vs-persistence-models.md)
- [Error Contract and Problem Details](./03-error-contract-and-problem-details.md)
- [Safe Defaults for Limits](../03-cross-cutting/06-safe-defaults-for-limits.md)

## 16. Interview Questions
<details>
<summary>1. Why is an allowlist schema superior to stripping sensitive fields like `delete req.body.is_admin`?</summary>
A denylist fails open: the moment a developer adds a new sensitive column like `plan_tier` or `credit_balance_cents` to the database, the old denylist forgets to strip it, immediately creating a mass-assignment vulnerability. An allowlist fails closed—new fields are rejected until explicitly permitted.
</details>

<details>
<summary>2. What is the difference between `400 Bad Request` and `422 Unprocessable Content` at the validation boundary?</summary>
`400` indicates the request could not be parsed syntactically (malformed JSON, invalid UTF-8, wrong top-level type). `422` indicates the syntax was valid JSON, but semantic/schema rules failed (e.g., `limit: 500` exceeds max `100`, or `status: "archived"` is not in the allowed enum).
</details>

<details>
<summary>3. Why must you validate `req.query.limit` even if your SQL uses parameterized queries (`LIMIT $1`)?</summary>
Parameterized queries prevent SQL injection, not resource exhaustion. Passing `limit = 5000000` as `$1` is completely valid SQL that can still cause a full-table scan, massive memory allocation, and high latency across the database.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Extend `validateUpdateProfileBody` with a bounded `bio` field (max 280 chars, nullable)</summary>

```js
// Add "bio" to allowedKeys, then:
if (rawBody.bio !== undefined) {
  if (rawBody.bio === null) {
    clean.bio = null; // Explicit clear allowed
  } else if (typeof rawBody.bio !== "string" || rawBody.bio.trim().length > 280) {
    errors.push({ field: "bio", message: "Must be null or a string up to 280 characters." });
  } else {
    clean.bio = rawBody.bio.trim();
  }
}
```
</details>

## 18. Summary
- Validate **types, lengths, bounds (`limit <= 100`), enums, and unknown fields** at the HTTP edge before touching the DB.
- **Never spread `req.body`** into SQL `INSERT`/`UPDATE` statements—construct a fresh allowlisted command object.
- Enforce body size limits (`64 KB`) before JSON parsing to prevent CPU/memory DoS.
- Return structured, aggregated field errors (`422` Problem Details) so clients can fix all mistakes in one request.

## 19. Further Reading
- [OWASP API3:2023 Broken Object Property Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/)
- [JSON Schema Specification (additionalProperties)](https://json-schema.org/understanding-json-schema/reference/object#additionalproperties)

---

**Navigation:** [Previous: Layers and Interfaces](./00-layers-and-interfaces.md) | [Section Index](./README.md) | [Next: DTO vs Domain vs Persistence Models](./02-dto-vs-domain-vs-persistence-models.md)

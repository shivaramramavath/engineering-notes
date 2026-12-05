# ETags and Conditional Requests

> **Intent:** Eliminate redundant read bandwidth (`304 Not Modified`) and prevent lost updates on writes (`412 Precondition Failed`) using RFC 9110 `ETag`, `If-None-Match`, and `If-Match` headers.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both (Backend HTTP + Client/CDN Caching) |
| **Prerequisites** | [CRUD with Conflict Semantics](./00-crud-with-conflict-semantics.md), [Cache-Aside, Write-Through, and Invalidation](../../async-and-caching/03-caching/00-cache-aside-write-through-and-invalidation.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite), Redis, MongoDB, DynamoDB, Client State |
| **Estimated Time** | 25–30 min |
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

A dashboard polls or re-fetches a 400 KB configuration/catalog JSON (`GET /tenants/:id/config`) every 30 seconds, even though it only changes twice a day. Meanwhile, two admins open the config editor and both hit Save (`PUT /tenants/:id/config`):
1. **Wasted egress & JSON parsing:** Without conditional `GET`s, the server serializes and transmits 400 KB on every poll, burning mobile battery and egress bandwidth.
2. **Lost updates on `PUT`/`PATCH`:** Without conditional writes, Admin B's save silently overwrites Admin A's changes.

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE: Unconditional GET (always sends full payload) + Unconditional PUT (blind overwrite)
async function getConfigNaive(db, tenantId) {
  const row = await db.query('SELECT data FROM configs WHERE tenant_id = $1', [tenantId]);
  return { status: 200, body: row.data }; // Sends 400 KB every single time!
}

async function putConfigNaive(db, tenantId, data) {
  await db.query('UPDATE configs SET data = $1 WHERE tenant_id = $2', [data, tenantId]);
  return { status: 200 }; // Blindly overwrites concurrent edits!
}
```

Why this fails:
- **Zero bandwidth savings:** Even when nothing changed, the server sends `200 OK` with 400 KB of identical JSON.
- **No optimistic concurrency:** `UPDATE` has no `version` guard, so concurrent editors clobber each other.
- **Stale `max-age` trap:** Setting `Cache-Control: public, max-age=3600` without revalidation serves stale config for up to an hour after an admin updates it.

## 3. Forces and Constraints

- **Version-backed ETag vs hash-based ETag:**
  - *Version-backed (`"v12"`)*: Derived from an integer `version` column. Allows `O(1)` lookup (`SELECT version` or Redis `GET ver:<id>`) and direct SQL `WHERE version = 12` on writes—no need to serialize 400 KB just to compute a SHA-256!
  - *Content-hash (`"sha256-..."`)*: Useful for static/immutable blobs or when no `version` column exists.
- **Strong vs Weak ETags:** Use **strong** ETags (`"v12"`) for `If-Match` write preconditions; **weak** ETags (`W/"v12"`) only for `If-None-Match` read caching (e.g., when gzip/brotli compression alters exact bytes).
- **Compression pitfall:** Some reverse proxies (Nginx) downgrade strong ETags to `W/"..."` when applying on-the-fly `gzip`. Ensure `If-Match` normalization or proxy configuration preserves strong ETags on API JSON endpoints.

## 4. The Pattern

Two complementary halves sharing a single `ETag` token (`"v12"`):
1. **Read Caching (`If-None-Match` -> `304 Not Modified`):**
   - Server returns `ETag: "v12"` and `Cache-Control: private, no-cache` (meaning: client *may* store it, but *must* revalidate with the server before using it).
   - Client sends `If-None-Match: "v12"`. If current version is still `12`, server returns **`304 Not Modified`** with `ETag: "v12"` and **0 body bytes**.
2. **Optimistic Writes (`If-Match` -> `412 Precondition Failed`):**
   - Client sends `If-Match: "v12"` on `PUT`/`PATCH`.
   - Server executes `UPDATE ... SET version = version + 1 WHERE id = $1 AND version = 12 RETURNING *`.
   - Mismatch returns **`412 Precondition Failed`** (and missing header returns `428` if required).

```mermaid
flowchart LR
    subgraph Read ["Conditional GET (Read Caching)"]
        G1["GET /config (If-None-Match: v12)"] --> G2{"DB version == 12?"}
        G2 -- Yes --> G3["304 Not Modified (0 body bytes)"]
        G2 -- No --> G4["200 OK + Full Body + ETag: v13"]
    end
    subgraph Write ["Conditional PUT (Optimistic Write)"]
        W1["PUT /config (If-Match: v12)"] --> W2["UPDATE ... WHERE id=$1 AND version=12"]
        W2 -- "1 row" --> W3["200 OK + ETag: v13"]
        W2 -- "0 rows" --> W4["412 Precondition Failed"]
    end
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION handleGetConfig(store, request)
    version = store.getVersionOnly(request.tenantId)
    IF version IS NULL THEN RETURN { status: 404 } END IF

    currentEtag = "\"v" + version + "\""
    clientTags = parseIfNoneMatch(request.headers["if-none-match"])

    IF "*" IN clientTags OR currentEtag IN clientTags THEN
        RETURN {
            status: 304,
            headers: { "ETag": currentEtag, "Cache-Control": "private, no-cache" }
        }
    END IF

    config = store.getFullConfig(request.tenantId)
    RETURN {
        status: 200,
        headers: { "ETag": "\"v" + config.version + "\"", "Cache-Control": "private, no-cache" },
        body: config.data
    }
END FUNCTION

FUNCTION handlePutConfig(store, request)
    ifMatch = request.headers["if-match"]
    IF ifMatch IS MISSING THEN RETURN { status: 428 } END IF

    expectedVersion = parseVersionFromStrongEtag(ifMatch)
    IF expectedVersion IS INVALID THEN RETURN { status: 400 } END IF

    updated = store.updateIfVersionMatches(request.tenantId, expectedVersion, request.body)
    IF updated IS PRESENT THEN
        RETURN {
            status: 200,
            headers: { "ETag": "\"v" + updated.version + "\"" },
            body: updated.data
        }
    END IF

    RETURN { status: 412, problem: "ETag mismatch; resource was modified" }
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

export function formatEtag(version) {
  return `"v${version}"`;
}

export function parseIfNoneMatch(headerValue) {
  if (typeof headerValue !== 'string' || headerValue.trim() === '') return [];
  // Handles comma-separated ETags: `"v11", "v12"` or `*`
  return headerValue
    .split(',')
    .map((tag) => tag.trim())
    .filter(Boolean);
}

export function matchesWeakOrStrong(clientTag, currentEtag) {
  if (clientTag === '*') return true;
  const normalizedClient = clientTag.startsWith('W/') ? clientTag.slice(2) : clientTag;
  return normalizedClient === currentEtag;
}

export function parseStrongVersion(headerValue) {
  if (typeof headerValue !== 'string') return null;
  const match = /^"v(\d+)"$/.exec(headerValue.trim());
  if (!match) return null;
  const v = Number(match[1]);
  return Number.isSafeInteger(v) && v > 0 ? v : null;
}

export async function handleGetConfig(store, req) {
  const meta = await store.getConfigVersion(req.tenantId);
  if (!meta) {
    return { status: 404, body: { title: 'Not Found', status: 404, detail: 'Config not found.' } };
  }

  const currentEtag = formatEtag(meta.version);
  const clientTags = parseIfNoneMatch(req.headers?.['if-none-match']);
  const isNotModified = clientTags.some((tag) => matchesWeakOrStrong(tag, currentEtag));

  if (isNotModified) {
    return {
      status: 304,
      headers: {
        ETag: currentEtag,
        'Cache-Control': 'private, no-cache'
      }
    };
  }

  const full = await store.getConfigFull(req.tenantId);
  return {
    status: 200,
    headers: {
      ETag: formatEtag(full.version),
      'Cache-Control': 'private, no-cache'
    },
    body: full.data
  };
}

export async function handlePutConfig(store, req) {
  const ifMatch = req.headers?.['if-match'];
  if (!ifMatch) {
    return {
      status: 428,
      body: { title: 'Precondition Required', status: 428, detail: 'If-Match header is required.' }
    };
  }

  const expectedVersion = parseStrongVersion(ifMatch);
  if (expectedVersion === null) {
    return {
      status: 400,
      body: { title: 'Bad Request', status: 400, detail: 'If-Match must be a strong ETag ("v<n>").' }
    };
  }

  const updated = await store.updateIfVersion(req.tenantId, expectedVersion, req.body);
  if (!updated) {
    return {
      status: 412,
      body: {
        type: 'https://example.com/probs/precondition-failed',
        title: 'Precondition Failed',
        status: 412,
        detail: `Config version changed; expected v${expectedVersion}.`
      }
    };
  }

  return {
    status: 200,
    headers: {
      ETag: formatEtag(updated.version),
      'Cache-Control': 'private, no-cache'
    },
    body: updated.data
  };
}
```

### Step-by-Step Explanation

1. **Lightweight Version Check (`getConfigVersion`):** On `GET`, the server only reads the integer `version` column (or a tiny Redis key) first. If `If-None-Match` matches `"v12"`, it returns `304 Not Modified` with 0 body bytes—never fetching or serializing the 400 KB `data` JSONB column!
2. **RFC 9110 `If-None-Match` Semantics:** Supports comma-separated ETags, `*`, and weak comparison (`W/"v12"` matches `"v12"` for `GET` caching per RFC 9110).
3. **Strong `If-Match` on `PUT`:** Rejects weak ETags (`W/"v12"`) on mutations, executes `UPDATE configs SET data = $2, version = version + 1 WHERE tenant_id = $1 AND version = $3 RETURNING *`, and returns `412 Precondition Failed` on 0 rows updated.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Config API
    participant DB as PostgreSQL

    C->>API: GET /config
    API->>DB: SELECT version, data FROM configs
    DB-->>API: version=12, data=(400 KB)
    API-->>C: 200 OK, ETag: "v12", Cache-Control: private, no-cache

    Note over C: 30 seconds later (poll)
    C->>API: GET /config (If-None-Match: "v12")
    API->>DB: SELECT version FROM configs (skips 400 KB data column!)
    DB-->>API: version=12
    API-->>C: 304 Not Modified, ETag: "v12" (0 body bytes)

    C->>API: PUT /config (If-Match: "v12")
    API->>DB: UPDATE configs SET data=$1, version=version+1 WHERE tenant_id=$2 AND version=12
    DB-->>API: 1 row (version=13)
    API-->>C: 200 OK, ETag: "v13"
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE configs (
    tenant_id  TEXT PRIMARY KEY,
    version    INTEGER NOT NULL DEFAULT 1 CHECK (version >= 1),
    data       JSONB NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Fast version-only check (avoids detoasting large JSONB `data` on 304!)
SELECT version FROM configs WHERE tenant_id = $1;

-- Conditional optimistic update
UPDATE configs
SET data = $2,
    version = version + 1,
    updated_at = NOW()
WHERE tenant_id = $1 AND version = $3
RETURNING version, data;
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Unconditional `GET` + `PUT`):**

| Step | Action | Bytes Transferred | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Poll `GET /config` x 10 (unchanged) | `4,000 KB` | `v12` | Wasted 4 MB bandwidth & JSON serialization |
| 2 | Admin A & B both `PUT /config` | — | B overwrites A | Lost update |

**Fixed (`If-None-Match` + `If-Match`):**

| Step | Action | Bytes Transferred | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `GET /config` (initial) | `400 KB` | `v12` | Cached with `ETag: "v12"` |
| 2 | Poll `GET /config` (`If-None-Match: "v12"`) x 9 | `0 KB` body (`304`) | `v12` | 90% bandwidth saved + DB skips TOAST JSONB read |
| 3 | Admin A `PUT` (`If-Match: "v12"`) | — | `v13` | `200 OK`, `ETag: "v13"` |
| 4 | Admin B `PUT` (`If-Match: "v12"`) | — | `v13` | `412 Precondition Failed` |

## 9. Round Trips, Locks & Consistency Level

- **Read round trips:** 1 lightweight `SELECT version` when `304` hits; if `200` (miss), either 1 combined `SELECT` (when `If-None-Match` is absent) or 1 `getConfigVersion` + 1 `getConfigFull` (or a single conditional SQL query `SELECT version, CASE WHEN version <> $2 THEN data END AS data`).
- **Write round trips:** 1 atomic `UPDATE ... WHERE tenant_id = $1 AND version = $2 RETURNING *`.
- **Locking / Isolation:** Row-level `EXCLUSIVE` lock on `UPDATE` under `READ COMMITTED` serializes concurrent writes cleanly.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Proxy weakens ETag (`"v12"` -> `W/"v12"`)** | Client sends `If-Match: W/"v12"` and server rejects it | Configure reverse proxy not to weaken API ETags, or strip `W/` only if your API controls compression |
| **Missing `Vary` header on compressed responses** | Proxy serves gzipped bytes to non-gzip client | Always emit `Vary: Accept-Encoding` (and `Vary: Authorization` if `Cache-Control` isn't `private`) |
| **304 response omits `ETag` or `Cache-Control`** | Browser/CDN fails to refresh cache metadata | RFC 9110 requires `304` to include `ETag`, `Cache-Control`, and `Vary` that would have been sent in `200` |
| **Client forgets to store `ETag` from `PUT` response** | Next `PUT` sends old `"v12"` and gets `412` from itself | Always update client cached `ETag` from `200`/`201` write responses |

## 11. Security & Privacy Notes

- **`Cache-Control: private, no-cache` for tenant/user data:** Never use `Cache-Control: public` on authenticated or tenant-scoped endpoints, or a shared CDN could serve Tenant A's `200 OK` to Tenant B.
- **ETag info leakage:** Sequential versions (`"v12"`) reveal edit counts; if that is sensitive, HMAC-sign `tenantId + ":" + version` into an opaque strong ETag.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `SELECT version` skips TOASTed `JSONB`; `UPDATE ... WHERE version = $2` | Combining `CASE WHEN version <> $2 THEN data END` does `304` check + `200` fetch in 1 query |
| **MySQL** | `SELECT version` + `UPDATE ... WHERE tenant_id = ? AND version = ?` | Check `affectedRows === 1` for `200` vs `412` |
| **SQLite** | `UPDATE ... WHERE tenant_id = ? AND version = ? RETURNING *` | Same single-statement pattern |
| **MongoDB** | `findOne({ _id }, { projection: { version: 1 } })` for `304`; `findOneAndUpdate({ _id, version }, { $set: ..., $inc: { version: 1 } })` | Projections avoid deserializing large nested BSON documents on `304` |
| **DynamoDB** | `GetItem` with `ProjectionExpression: "version"`; `PutItem`/`UpdateItem` with `ConditionExpression: "version = :v"` | `ProjectionExpression` still consumes RCU based on full item size, though network payload is tiny |
| **Redis** | `GET cfg:ver:<id>` -> `"12"` for instant `304` without hitting SQL | Bump/invalidate `cfg:ver:<id>` atomically on write |
| **Client State** | Browser `fetch()` handles `304` automatically if `Cache-Control` is set; for `If-Match`, store `etag` in state and pass header on `PUT`/`PATCH` | In SPAs, store `etag` per entity in TanStack Query / Redux metadata |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Initial `GET` | `GET /config` without `If-None-Match` | `200 OK`, `ETag: "v1"`, `Cache-Control: private, no-cache` |
| Conditional `GET` hit | `GET /config` with `If-None-Match: "v1"` | `304 Not Modified`, `ETag: "v1"`, empty body |
| Conditional `GET` miss | Update to `v2`, then `GET` with `If-None-Match: "v1"` | `200 OK`, `ETag: "v2"`, full body |
| Conditional `PUT` match | `PUT /config` with `If-Match: "v2"` | `200 OK`, `ETag: "v3"` |
| Conditional `PUT` mismatch | `PUT /config` with `If-Match: "v1"` | `412 Precondition Failed` |

## 14. When NOT to Use It

- **Tiny, rapidly changing responses (< 1 KB):** The `304` response headers (~300 bytes) save almost nothing over a 400-byte JSON body.
- **Append-only / immutable resources:** Immutable assets (e.g., content-hashed `/assets/app.a1b2c3.js`) should use `Cache-Control: public, max-age=31536000, immutable` so clients don't even send a conditional `GET`.

## 15. Related Patterns

- [CRUD with Conflict Semantics](./00-crud-with-conflict-semantics.md)
- [Versioning and Compatibility](./07-versioning-and-compatibility.md)
- [Cache-Aside, Write-Through, and Invalidation](../../async-and-caching/03-caching/00-cache-aside-write-through-and-invalidation.md)
- [Optimistic vs Pessimistic Locking](../../anti-patterns-and-decisions/13-optimistic-vs-pessimistic.md)

## 16. Interview Questions

<details>
<summary>1. What is the difference between Cache-Control: no-store and Cache-Control: no-cache when using ETags?</summary>

`no-store` forbids the browser/proxy from storing the response at all, so `ETag` + `If-None-Match` caching cannot work. `no-cache` allows the client to store the response and its `ETag`, but forces it to revalidate with the server (`If-None-Match`) before using the cached copy—enabling `304 Not Modified`.

</details>

<details>
<summary>2. Why should you use strong ETags for If-Match writes and weak ETags only for If-None-Match reads?</summary>

RFC 9110 defines weak comparison (`W/"..."`) for `If-None-Match` (safe for `GET` caching even if byte representations differ slightly, e.g., gzip), but requires **strong** comparison for `If-Match` on `PUT`/`PATCH`/`DELETE` so clients never accidentally overwrite a resource whose exact state has changed.

</details>

<details>
<summary>3. How do you avoid reading a 1 MB JSONB blob from PostgreSQL just to return 304 Not Modified?</summary>

First query `SELECT version FROM configs WHERE tenant_id = $1` (or use `CASE WHEN version <> $2 THEN data END`), which avoids detoasting the large `JSONB` column when `version` matches `If-None-Match`.

</details>

## 17. Exercises

<details>
<summary>Exercise 1: Write a single SQL query that returns either 304 metadata or full data</summary>

```sql
SELECT
    version,
    CASE WHEN version <> $2 THEN data ELSE NULL END AS data
FROM configs
WHERE tenant_id = $1;
```

</details>

## 18. Summary

- **Read Caching:** Return `ETag: "v12"` and `Cache-Control: private, no-cache`; when the client sends `If-None-Match: "v12"` and nothing changed, return **`304 Not Modified`** with 0 body bytes.
- **Optimistic Writes:** Require `If-Match: "v12"` on `PUT`/`PATCH`, enforce `WHERE id = :id AND version = 12` atomically, and return **`412 Precondition Failed`** on mismatch.
- Always update the client's stored `ETag` from write responses (`200`/`201`) so subsequent edits don't self-conflict.

## 19. Further Reading

- [RFC 9110 — HTTP Semantics: Conditional Requests (ETag, If-Match, If-None-Match)](https://www.rfc-editor.org/rfc/rfc9110#name-conditional-requests)
- [MDN — HTTP Conditional Requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Conditional_requests)

---

**Navigation:** [Previous: Versioning and Compatibility](./07-versioning-and-compatibility.md) | [Section Index](./README.md) | —

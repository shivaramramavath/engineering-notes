# End-to-End Flow 14: Search and Autocomplete

> **Intent:** Keep search indexes eventually consistent via Transactional Outbox + async indexer without synchronous dual-writes, and keep autocomplete UIs responsive and race-free using 300 ms debounce and `AbortController` cancellation.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both (Frontend + Backend + SQL + Search Engine) |
| **Prerequisites** | [Avoiding Dual Writes](../data-access/05-transactions/03-avoiding-dual-writes.md), [Search-as-You-Type Debounce and Cancel](../frontend/01-data-fetching/04-search-as-you-type-debounce-and-cancel.md) |
| **Datastores** | PostgreSQL / SQLite, Outbox, Search Engine (OpenSearch / Elasticsearch / Meilisearch) |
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
A catalog or document app needs fast full-text search and typeahead autocomplete. On the **write path**, if product updates synchronously call both SQL and Elasticsearch/OpenSearch, a transient search outage breaks product saves—or worse, SQL commits while Search fails, leaving stale or missing search results permanently. On the **read path**, a user typing `"laptop"` triggers 6 requests (`"l"`, `"la"`, ..., `"laptop"`). If `"la"` resolves *after* `"laptop"`, the dropdown overwrites the exact results with stale `"la"` results.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE WRITE: Synchronous dual-write (SQL + Search Engine)
export async function updateProductNaive(db, searchClient, product) {
  await db.saveProduct(product);          // Commits to SQL
  await searchClient.index(product);      // If this times out or crashes, index is permanently stale!
}

// ❌ NAIVE READ: No debounce, no AbortController, no latest-wins check
export async function onTypeNaive(query, setResults) {
  const res = await fetch(`/search?q=${encodeURIComponent(query)}`);
  setResults(await res.json());           // Slow earlier response overwrites newer response!
}
```
**Why the naive approach breaks:**
1. **Dual-write inconsistency:** SQL and Search Engine cannot share a 2-phase commit. If Search is down or slow, either `updateProduct` fails or SQL and Search silently diverge.
2. **Search storm on keystrokes:** Firing an HTTP request on every keystroke wastes backend/Search CPU.
3. **Out-of-order response race:** Network jitter causes an older query (`"la"`) to resolve after a newer query (`"laptop"`), displaying wrong autocomplete suggestions.

## 3. Forces and Constraints
- **Write resilience:** Product/document mutations must succeed even if the Search Engine is temporarily down or restarting.
- **Versioned indexing:** Out-of-order outbox retries must never overwrite a newer document version in the Search Engine with an older version.
- **Client responsiveness:** Debounce (`~300 ms`) reduces QPS by 5–10x while still feeling instant; `AbortController` cancels obsolete in-flight requests.

## 4. The Pattern
Separate **authoritative SQL + Outbox writes** from **async versioned indexing**, and pair with **debounce + abort** on the client:
1. **Write path:** Product/doc mutations write to SQL (`version = version + 1`) and `outbox` in **1 ACID transaction**.
2. **Async indexer:** Background worker reads outbox events and upserts/deletes into the Search Engine using `external_version = product.version` so stale retries are rejected.
3. **Read path:** Client debounces input by `300 ms`, aborts any previous in-flight `fetch` via `AbortController`, and calls `GET /search?q=...&cursor=...`.

```mermaid
flowchart LR
    Write["Product Mutation"] -->|"1 TX: SQL + outbox"| DB[("PostgreSQL")]
    DB -->|"Poll"| Indexer["Async Indexer Worker"]
    Indexer -->|"Upsert with version"| SE[("Search Engine")]
    UI["Client Input (300ms debounce + AbortController)"] -->|"GET /search?q=...&cursor=..."| API["Search API"]
    API --> SE
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
// Write path
FUNCTION saveProduct(db, product)
    BEGIN TRANSACTION
        saved = db.upsertProductWithIncrementedVersion(product)
        db.insertOutbox("product.upserted", { id: saved.id, version: saved.version, doc: saved })
    COMMIT
    RETURN saved
END FUNCTION

// Background indexer
FUNCTION indexOutboxEvent(searchEngine, event)
    searchEngine.indexDocument(
        id = event.payload.id,
        version = event.payload.version,
        document = event.payload.doc
    ) // Search engine ignores if existing version >= event.payload.version
END FUNCTION

// Client read path
FUNCTION createSearchController(fetchFn, delayMs = 300)
    timer = NULL
    activeController = NULL
    RETURN FUNCTION onQueryChange(query, onResults)
        clearTimeout(timer)
        IF activeController != NULL THEN activeController.abort()
        IF query.trim() is empty THEN RETURN onResults([])
        timer = setTimeout(() => {
            activeController = new AbortController()
            data = fetchFn("/search?q=" + encode(query), activeController.signal)
            onResults(data)
        }, delayMs)
    END FUNCTION
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Backend: Transactional Outbox write + versioned search indexing (ES2024+)
export async function upsertProduct(txStore, product) {
  return txStore.runInTransaction(async (tx) => {
    const saved = await tx.upsertProduct(product); // increments saved.version
    await tx.insertOutbox({
      eventType: saved.deletedAt ? 'product.deleted' : 'product.upserted',
      payload: { id: saved.id, version: saved.version, doc: saved },
    });
    return saved;
  });
}

export async function processSearchIndexJob(searchClient, event) {
  const { id, version, doc } = event.payload;
  if (event.eventType === 'product.deleted') {
    await searchClient.deleteIfOlderVersion(id, version);
  } else {
    await searchClient.upsertWithExternalVersion(id, version, {
      title: doc.title,
      category: doc.category,
      tenantId: doc.tenantId,
    });
  }
}

// Frontend: 300 ms debounce + AbortController cancellation
export function createAutocompleteFetcher(onResults, delayMs = 300) {
  let timerId = null;
  let controller = null;

  return function search(query) {
    if (timerId) clearTimeout(timerId);
    if (controller) controller.abort();

    const trimmed = query.trim();
    if (!trimmed) {
      onResults({ items: [], nextCursor: null });
      return;
    }

    timerId = setTimeout(async () => {
      controller = new AbortController();
      try {
        const res = await fetch(`/search?q=${encodeURIComponent(trimmed)}`, {
          signal: controller.signal,
        });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const data = await res.json();
        onResults(data);
      } catch (err) {
        if (err.name !== 'AbortError') {
          onResults({ items: [], nextCursor: null, error: err.message });
        }
      }
    }, delayMs);
  };
}
```

### Step-by-Step Explanation
1. **Single-TX Outbox (`upsertProduct`):** SQL is the single source of truth; writing the product and outbox event together guarantees every committed change will eventually reach the Search Engine.
2. **External versioning (`upsertWithExternalVersion`):** Passing `version` prevents an out-of-order retry of `version: 2` from overwriting `version: 3` in Elasticsearch/OpenSearch.
3. **Debounce + `AbortController` (`createAutocompleteFetcher`):** Waiting `300 ms` avoids firing requests mid-word, and `controller.abort()` cancels any still-in-flight previous request so stale responses never overwrite newer ones.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant Admin as Admin / Seller
    participant API as Catalog API
    participant DB as PostgreSQL
    participant Idx as Indexer Worker
    participant SE as Search Engine
    participant User as Search User

    Admin->>API: PUT /products/p1
    API->>DB: BEGIN; UPDATE products (v=5); INSERT outbox; COMMIT
    API-->>Admin: 200 OK
    Idx->>DB: Claim outbox job
    Idx->>SE: Index p1 (external_version=5)

    User->>User: Types "lap" -> debounce 300ms
    User->>API: GET /search?q=lap (req1)
    User->>User: Types "laptop" -> abort req1, debounce 300ms
    User->>API: GET /search?q=laptop (req2)
    API->>SE: Query "laptop" + cursor
    SE-->>API: Hits
    API-->>User: 200 OK (hits)
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE products (
    id         UUID PRIMARY KEY,
    tenant_id  UUID NOT NULL,
    title      TEXT NOT NULL,
    category   TEXT NOT NULL,
    version    BIGINT NOT NULL DEFAULT 1,
    deleted_at TIMESTAMPTZ,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE outbox (
    id           BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    event_type   TEXT NOT NULL,
    payload      JSONB NOT NULL,
    processed_at TIMESTAMPTZ,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_outbox_pending ON outbox (id) WHERE processed_at IS NULL;
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Dual-Write + Uncancelled Autocomplete):**
| Step | Write Path | Read Path | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | SQL `UPDATE` commits `title="Laptop Pro"` | User types `"la"` -> `req1` sent | Search Engine still down |
| 2 | `searchClient.index()` throws `503` | User types `"laptop"` -> `req2` sent | `req2` finishes first; shows `"laptop"` |
| 3 | Product missing from Search forever | `req1` (`"la"`) resolves late | **Dropdown overwritten with `"la"`** |

**Fixed (Outbox + Debounce/Abort):**
| Step | Write Path | Read Path | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | SQL + `outbox` commit in 1 TX -> `200` | User types `"la"` -> 300 ms timer | No wasted `req1` sent |
| 2 | Indexer retries until Search recovers | User types `"laptop"` -> timer resets | Only 1 request sent |
| 3 | Search indexes `v=5` | `GET /search?q=laptop` resolves | **Consistent index & accurate UI** |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 2 synchronous network hops on write (SQL + Search); `N` HTTP requests for `N` keystrokes on read.
- **Fixed round trips:** 1 SQL TX on write; 1 HTTP request per `300 ms` pause on read.
- **Locking / Isolation:** `READ COMMITTED`; `version = version + 1` in SQL prevents lost updates on concurrent edits.
- **Consistency:** Eventual consistency (`100 ms – 2 s` indexing lag) between SQL commit and search visibility.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Search Engine outage** | Indexer fails to push | Outbox retains pending events and retries with exponential backoff + jitter |
| **Out-of-order worker delivery** | `v=2` arrives after `v=3` | Search Engine rejects `version <= current` (`409` ignored by indexer) |
| **Empty / whitespace query** | Wasteful wildcard query | Short-circuit on client (`!trimmed`) and return `400` or empty set on server |
| **Cursor pagination on search** | `OFFSET` fails past 10k results | Use Search Engine `search_after` cursor (`GET /search?q=...&cursor=...`) |

## 11. Security & Privacy Notes
- **Tenant & ACL filtering:** Always enforce `tenant_id` (and user permissions) in the Search Engine query filter on the server—never trust client-supplied filter params.
- **Query length & rate limits:** Cap `q` length (e.g., 128 chars) and strip expensive regex/wildcard operators to prevent Search Engine DoS.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | Native `tsvector` + `GIN` index (for small/medium scale) or Outbox -> OpenSearch | `tsvector` avoids external Search Engine entirely up to millions of rows |
| **MySQL** | `FULLTEXT` index or Outbox / CDC (Debezium) -> OpenSearch | `FULLTEXT` has stopword/tokenization limits |
| **SQLite** | `FTS5` virtual table updated via triggers in same TX | Great for local/desktop/edge search |
| **MongoDB** | Atlas Search (`$search`) synced automatically from oplog | Built-in eventual consistency without custom outbox |
| **DynamoDB** | DynamoDB Streams -> Lambda -> OpenSearch | Streams preserve per-item order |
| **Client State** | `setTimeout(300)` + `AbortController` | Always clear timer and abort controller on component unmount |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path | Update product, worker runs, search title | SQL + outbox commit; Search returns updated product |
| Search down during write | Stop Search Engine, `PUT /products/p1` | `PUT` still returns `200`; when Search returns, indexer catches up |
| Out-of-order index events | Deliver `v=2` after `v=3` | Search retains `v=3` |
| Rapid typing | Type `"a"`, `"ab"`, `"abc"` within 100 ms | Only 1 `GET /search?q=abc` request is sent |

## 14. When NOT to Use It
- **Exact primary-key or small-table lookups (< 50k rows):** PostgreSQL `ILIKE` with `pg_trgm` GIN index or `tsvector` eliminates the operational overhead of a separate Search Engine.
- **Strict read-your-writes after creation:** If a user must immediately see a newly created item in a list, redirect to the SQL-backed detail/list view rather than relying on the async search index.

## 15. Related Patterns
- [Avoiding Dual Writes](../data-access/05-transactions/03-avoiding-dual-writes.md)
- [Search-as-You-Type Debounce and Cancel](../frontend/01-data-fetching/04-search-as-you-type-debounce-and-cancel.md)
- [Latest-Wins and Cancellation](../frontend/01-data-fetching/02-latest-wins-and-cancellation.md)
- [Filtering, Sorting, and Search Contract](../api-patterns/01-resources/02-filtering-sorting-and-search-contract.md)

## 16. Interview Questions
<details>
<summary>1. Why should you never dual-write directly to SQL and Elasticsearch inside an API handler?</summary>
There is no atomic commit across SQL and Elasticsearch. If Elasticsearch fails after SQL commits, the index misses the update; if SQL rolls back after Elasticsearch succeeds, search returns phantom records. Using a Transactional Outbox guarantees eventual synchronization.
</details>

<details>
<summary>2. How does `AbortController` complement debouncing in autocomplete?</summary>
Debouncing (300 ms) reduces how many requests are sent while typing, whereas `AbortController` cancels an *already-sent* request if the user resumes typing 350 ms later, preventing slow earlier responses from overwriting newer ones.
</details>

<details>
<summary>3. How do you prevent stale outbox retries from overwriting newer document versions in the Search Engine?</summary>
Include a monotonically increasing SQL `version` column in the outbox payload and pass it as `external_version` to the Search Engine. The Search Engine rejects any write with `version <= stored_version`.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Add PostgreSQL `pg_trgm` trigram index as a zero-infra autocomplete alternative</summary>

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX idx_products_title_trgm ON products USING GIN (title gin_trgm_ops);

SELECT id, title
FROM products
WHERE tenant_id = $1 AND deleted_at IS NULL AND title ILIKE '%' || $2 || '%'
ORDER BY similarity(title, $2) DESC, id ASC
LIMIT 10;
```
</details>

## 18. Summary
- Never dual-write synchronously to SQL and a Search Engine; commit SQL + `outbox` in 1 transaction.
- Pass monotonic `version` numbers to the Search Engine so out-of-order retries cannot regress documents.
- Debounce client autocomplete (`300 ms`) and cancel stale in-flight requests with `AbortController`.

## 19. Further Reading
- [MDN: AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
- [OpenSearch Optimistic Concurrency Control (External Versioning)](https://opensearch.org/docs/latest/api-reference/document-apis/index-document/)

---

**Navigation:** [Previous: 13-comments-and-threads](./13-comments-and-threads.md) | [Section Index](./README.md) | [Next: 15-admin-approval-workflow](./15-admin-approval-workflow.md)

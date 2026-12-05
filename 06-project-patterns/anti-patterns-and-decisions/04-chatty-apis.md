# Anti-Pattern: Chatty APIs

> **Intent:** Eliminate slow multi-hop frontend request waterfalls by aggregating screen data in a coarse-grained Backend-for-Frontend (BFF) endpoint or dispatching independent fetches in parallel with in-flight deduplication.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Both |
| **Prerequisites** | [Round Trips and Latency Budget](../data-access/00-foundations/00-round-trips-and-latency-budget.md), [In-Flight Request Sharing](../frontend/01-data-fetching/00-in-flight-request-sharing.md) |
| **Datastores** | HTTP / REST / GraphQL, Client State |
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

A user opens the Project Dashboard on a mobile 4G connection (80 ms round-trip time). To render one screen, the frontend first fetches `/me`, then uses `user.orgId` to fetch `/orgs/:id`, then fetches `/orgs/:id/projects`, then fetches `/orgs/:id/billing`, `/notifications/unread-count`, and `/feature-flags`—10 sequential HTTP round trips before the spinner disappears. Even if the backend answers every request in 15 ms, `10 * (80 + 15) = 950 ms` of pure network waterfall, plus TLS/CORS preflight overhead and UI layout shifts as each widget pops in.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: 10 sequential client-side fetches creating a network waterfall
export async function loadDashboardNaive(api) {
  const me = await api.get('/me');
  const org = await api.get(`/orgs/${me.orgId}`);
  const projects = await api.get(`/orgs/${me.orgId}/projects?limit=20`);
  const billing = await api.get(`/orgs/${me.orgId}/billing`);
  const unread = await api.get('/notifications/unread-count');
  const flags = await api.get('/feature-flags');
  // ...4 more sequential widget calls
  return { me, org, projects, billing, unread, flags };
}
```

Why this fails:

1. **Multiplicative latency:** Sequential `await` calls serialize network RTTs. On a 100 ms mobile link, 10 round trips guarantee > 1 second of dead time before any data renders.
2. **Duplicate component fetches:** Three sidebar/header components independently call `fetch('/me')` on mount, firing redundant HTTP requests for the same payload.
3. **Browser connection limits & head-of-line blocking:** Firing 15 uncoordinated requests saturates HTTP/1.1's 6-connection-per-origin limit and triggers extra `OPTIONS` CORS preflights if custom headers are used.
4. **Partial-render jank:** Each request resolves at a different time, causing 5–10 separate React re-renders and layout jumps.

## 3. Forces and Constraints

- **Mobile RTT vs Server-to-Server RTT:** Client-to-edge RTT is 50–150 ms; BFF-to-internal-service RTT inside the same VPC is 1–3 ms. Moving fan-out to the BFF cuts total latency dramatically.
- **Partial failure tolerance:** If the non-critical `notifications` widget times out, the entire `/dashboard` BFF response shouldn't fail with `500`—degrade gracefully with `unreadCount: null` or `status: 'unavailable'`.
- **Cacheability:** User-specific data (`/me`, `/unread`) should not poison shared CDN caches of public/catalog data; keep public cacheable resources separate or cacheable at the edge.

## 4. The Pattern

Replace chatty client waterfalls with two complementary mechanisms:
1. **BFF Screen Aggregation:** Expose a single coarse-grained endpoint (`GET /api/bff/dashboard`) that derives `userId`/`orgId` from the session and fans out internal calls in parallel (`Promise.allSettled`) over fast datacenter links.
2. **Client Parallelism + In-Flight Deduplication:** When multiple UI components need the same resource, share the in-flight Promise by cache key so only 1 HTTP request leaves the browser.

```mermaid
flowchart LR
    Client["Browser / Mobile App"] -->|"1 HTTP Round Trip: GET /bff/dashboard"| BFF["BFF Endpoint"]
    BFF -->|"Parallel (1-2 ms VPC)"| S1["Auth / Org Service"]
    BFF -->|"Parallel (1-2 ms VPC)"| S2["Projects DB"]
    BFF -->|"Parallel (1-2 ms VPC)"| S3["Notifications Service"]
    S1 & S2 & S3 --> BFF
    BFF -->|"1 Aggregated JSON Payload"| Client
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE DashboardPorts
    FUNCTION getOrgAndProjects(orgId) -> { org, projects }
    FUNCTION getBillingSummary(orgId) -> BillingSummary
    FUNCTION getUnreadCount(userId) -> Integer
END INTERFACE

FUNCTION getDashboardScreen(ports, session)
    // Fan out all independent calls concurrently with bounded timeout
    [orgResult, billingResult, unreadResult] = PARALLEL_SETTLED([
        ports.getOrgAndProjects(session.orgId),
        ports.getBillingSummary(session.orgId),
        ports.getUnreadCount(session.userId)
    ])

    // Critical data must succeed
    IF orgResult IS REJECTED THEN
        THROW ServiceUnavailable("Core dashboard data unavailable")
    END IF

    // Non-critical widgets degrade gracefully
    RETURN {
        org: orgResult.value.org,
        projects: orgResult.value.projects,
        billing: billingResult.isFulfilled ? billingResult.value : NULL,
        unreadCount: unreadResult.isFulfilled ? unreadResult.value : 0,
        degraded: {
            billing: billingResult.isRejected,
            notifications: unreadResult.isRejected
        }
    }
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

/**
 * Backend-for-Frontend (BFF) aggregator for the Dashboard screen.
 * @param {{
 *   getOrgAndProjects: (orgId: string) => Promise<{ org: object, projects: Array<object> }>,
 *   getBillingSummary: (orgId: string) => Promise<object>,
 *   getUnreadCount: (userId: string) => Promise<number>
 * }} ports
 * @param {{ userId: string, orgId: string }} session
 */
export async function getDashboardScreen(ports, session) {
  if (!session?.userId || !session?.orgId) {
    throw new Error('Authenticated session with userId and orgId is required.');
  }

  const [orgRes, billingRes, unreadRes] = await Promise.allSettled([
    ports.getOrgAndProjects(session.orgId),
    ports.getBillingSummary(session.orgId),
    ports.getUnreadCount(session.userId),
  ]);

  if (orgRes.status === 'rejected') {
    throw orgRes.reason;
  }

  return {
    org: orgRes.value.org,
    projects: orgRes.value.projects,
    billing: billingRes.status === 'fulfilled' ? billingRes.value : null,
    unreadCount: unreadRes.status === 'fulfilled' ? unreadRes.value : null,
    degraded: {
      billing: billingRes.status === 'rejected',
      notifications: unreadRes.status === 'rejected',
    },
  };
}

/**
 * Client-side in-flight request deduplicator so multiple mounted components
 * sharing a key trigger only 1 network request.
 */
export function createInFlightFetcher(fetchFn) {
  const inFlight = new Map();

  return function fetchDeduped(key) {
    if (inFlight.has(key)) {
      return inFlight.get(key);
    }

    const promise = Promise.resolve()
      .then(() => fetchFn(key))
      .finally(() => {
        inFlight.delete(key);
      });

    inFlight.set(key, promise);
    return promise;
  };
}
```

### Step-by-Step Explanation

1. **Session-derived context:** The BFF reads `userId` and `orgId` from the verified `session`, eliminating the client's need to fetch `/me` first just to discover `orgId`.
2. **Parallel server-side fan-out:** `Promise.allSettled` runs core data, billing, and notifications concurrently instead of sequentially.
3. **Graceful degradation:** Critical data (`orgRes`) is required, while secondary widgets (`billingRes`, `unreadRes`) fall back to `null` with explicit `degraded` flags so a slow notifications microservice doesn't break the whole page.
4. **Client in-flight deduplication:** `createInFlightFetcher` stores active Promises by `key` and cleans them up in `.finally()`, preventing duplicate concurrent `GET` calls from sibling UI components.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Mobile Client (80 ms RTT)
    participant BFF as Dashboard BFF (2 ms internal RTT)
    participant DB as Postgres (Org + Projects)
    participant Bill as Billing Service
    participant Notif as Notifications Service

    C->>BFF: GET /api/bff/dashboard (Cookie/Token)
    par Parallel Internal Fan-Out
        BFF->>DB: SELECT org + recent projects
        BFF->>Bill: GET /billing/summary
        BFF->>Notif: GET /unread-count
    end
    DB-->>BFF: { org, projects }
    Bill-->>BFF: { plan: "pro" }
    Notif--xBFF: Timeout (500 ms)
    BFF-->>C: 200 OK { org, projects, billing, unreadCount: null, degraded: { notifications: true } }
```

## 7. Data Model & Constraints Required

```sql
-- Server-side BFF query can fetch org + projects in 1-2 fast indexed queries
CREATE TABLE organizations (
    id   TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    plan TEXT NOT NULL
);

CREATE TABLE projects (
    id         TEXT PRIMARY KEY,
    org_id     TEXT NOT NULL REFERENCES organizations(id),
    name       TEXT NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX projects_org_updated_idx
    ON projects (org_id, updated_at DESC);
```

Client-side state shape returned by the BFF:

```text
DashboardResponse {
  org: { id, name, plan }
  projects: [{ id, name, updatedAt }]
  billing: { status, nextInvoiceDate } | null
  unreadCount: number | null
  degraded: { billing: boolean, notifications: boolean }
}
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (10 sequential client calls on 80 ms RTT):**

| Step | Network Call | Wait Time | Cumulative Time |
| :--- | :--- | :--- | :--- |
| 1 | `GET /me` | 80 ms + 10 ms | 90 ms |
| 2 | `GET /orgs/o1` | 80 ms + 10 ms | 180 ms |
| 3–10 | 8 more sequential widget calls | 8 * 90 ms | **900 ms** |

**Fixed (1 BFF call on 80 ms RTT + parallel 2 ms internal calls):**

| Step | Network Call | Wait Time | Cumulative Time |
| :--- | :--- | :--- | :--- |
| 1 | `GET /api/bff/dashboard` | 80 ms RTT | 80 ms |
| 2 | BFF parallel fan-out (`org+projects`, `billing`, `unread`) | max(10 ms, 15 ms, 12 ms) | 95 ms |
| 3 | Response arrives at client | — | **~95 ms (9.5x faster)** |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips (client-to-server):** 10 sequential HTTP round trips.
- **Fixed round trips (client-to-server):** 1 HTTP round trip.
- **Locking / Isolation:** Read-only aggregation; apply per-downstream timeouts (e.g., `AbortSignal.timeout(400)`) so one slow dependency cannot stall the BFF response.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **One downstream service hangs** | `Promise.allSettled` waits until the slowest call finishes or times out. | Wrap each downstream call in a strict timeout (`AbortSignal.timeout(300)`). |
| **Over-fetching for small views** | Mobile widget only needs `unreadCount`, not the full dashboard payload. | Keep lean resource endpoints alongside BFF screen endpoints, or support `?include=` fields. |
| **Cache busting / mixing TTLs** | Mixing 5-second `unreadCount` with 1-hour `catalog` prevents CDN caching. | Keep public/static catalog data in separate cacheable endpoints; aggregate only dynamic/user-scoped screen data in the BFF. |
| **In-flight dedup memory leak** | Rejected promise stays in `inFlight` Map forever if cleanup is in `.then` only. | Always delete the key in `.finally()`. |

## 11. Security & Privacy Notes

- **Never accept `userId` or `orgId` from query params in the BFF:** Derive identity from the verified session/JWT so a caller cannot request another tenant's dashboard (see [Anti-Pattern: Trusting Client State](./05-trusting-client-state.md)).
- **Payload minimization:** Strip internal fields (billing tokens, internal flags) in the BFF mapper before sending JSON to the browser.

## 12. Datastore Variants

| Layer / Tool | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **REST BFF (Node/Express/Fastify)** | `GET /api/bff/dashboard` with `Promise.allSettled` | Enforce per-upstream timeouts so tail latency stays bounded. |
| **GraphQL** | Single query `{ me { org { projects } } }` + DataLoader | Still suffers N+1 on the server without DataLoader; watch query depth/complexity attacks. |
| **PostgreSQL (Single-DB BFF)** | `json_build_object` or 2 parallel SQL queries on a pooled connection | Running 2 queries in parallel requires 2 connections from the pool; prefer sequential or single-query `JOIN` if pool is tight. |
| **Redis** | `MGET` or Redis Pipeline for session + flags + unread count | Single network round trip for multiple keys. |
| **Client State (React Query / SWR)** | `useQueries` (parallel) + built-in key deduplication | Avoid dependent `enabled: !!user` chains when the BFF can resolve both in 1 hop. |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path | All 3 ports resolve | Returns `{ org, projects, billing, unreadCount, degraded: { billing: false, notifications: false } }`. |
| Non-critical failure | `getUnreadCount` rejects / times out | BFF still returns `200` with `unreadCount: null` and `degraded.notifications: true`. |
| Critical failure | `getOrgAndProjects` rejects | BFF rejects / returns `503` rather than rendering a broken empty shell. |
| Client deduplication | Call `fetchDeduped('me')` 5 times concurrently | Underlying `fetchFn` is invoked exactly `1` time. |

## 14. When NOT to Use It

- **Public, highly cacheable resources:** Don't bundle a static product catalog (cacheable for 1 hour on a CDN) with a user's private shopping cart (`Cache-Control: private, no-store`).
- **Streaming / progressive heavy reports:** If one widget takes 3 seconds (e.g., AI summary) and the rest take 30 ms, don't block the fast widgets—load the slow widget asynchronously or via SSE.

## 15. Related Patterns

- [In-Flight Request Sharing](../frontend/01-data-fetching/00-in-flight-request-sharing.md)
- [Round Trips and Latency Budget](../data-access/00-foundations/00-round-trips-and-latency-budget.md)
- [Anti-Pattern: N+1 Queries](./03-n-plus-one.md)
- [Anti-Pattern: Trusting Client State](./05-trusting-client-state.md)

## 16. Interview Questions

1. **When does a BFF endpoint become an anti-pattern itself?**
   <details><summary>Answer</summary>When it turns into a "God endpoint" that mixes fast critical data with slow 5-second analytics queries (blocking Time to First Byte), or when it bundles public CDN-cacheable data with private per-user data, destroying edge cache hit rates.</details>

2. **Why use `Promise.allSettled` instead of `Promise.all` in a screen aggregator?**
   <details><summary>Answer</summary>`Promise.all` fails fast: if a non-critical notification badge service times out, the entire dashboard crashes. `Promise.allSettled` lets you distinguish critical dependencies (fail the request) from optional widgets (degrade gracefully with a fallback value).</details>

3. **How does client-side in-flight deduplication differ from response caching?**
   <details><summary>Answer</summary>In-flight deduplication only shares a Promise *while the request is currently in progress* and removes it in `.finally()`. Response caching (like SWR) keeps the resolved value around after completion for a TTL or stale-while-revalidate window.</details>

## 17. Exercises

1. **Timeout wrapper:** Add a `withTimeout(promise, ms)` helper using `AbortController` to `getDashboardScreen` so `billing` and `notifications` fail gracefully after 250 ms.
2. **Waterfall audit:** Given a screen that calls `/me` -> `/orgs/:id` -> `/orgs/:id/members` -> `/orgs/:id/roles`, design a single BFF contract and list which parts can run in parallel.

## 18. Summary

- Sequential client-side API waterfalls multiply network RTTs and wreck mobile UX.
- Aggregate dynamic screen data in a BFF endpoint using `Promise.allSettled` with strict timeouts and graceful degradation.
- Deduplicate concurrent identical client fetches with an in-flight Promise map, and keep long-lived CDN-cacheable endpoints separate.

## 19. Further Reading

- Sam Newman, *Pattern: Backends For Frontends*
- MDN: [`Promise.allSettled()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/allSettled)

---

**Navigation:** [Previous: Anti-Pattern: N+1 Queries](./03-n-plus-one.md) | [Section Index](./README.md) | [Next: Anti-Pattern: Trusting Client State](./05-trusting-client-state.md)

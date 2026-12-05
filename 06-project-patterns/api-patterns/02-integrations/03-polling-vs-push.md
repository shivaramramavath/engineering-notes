# Polling vs Push

> **Intent:** Choose between push (webhooks/SSE/WebSockets) and conditional polling (`ETag`, `If-Modified-Since`, cursor `since` + idle backoff), and always pair push integrations with periodic reconciliation polling so missed deliveries never leave state permanently stale.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Both |
| **Prerequisites** | [Receiving Webhooks](./00-receiving-webhooks.md), [Sending Webhooks](./01-sending-webhooks.md) |
| **Datastores** | SQL (Sync Cursor / Watermark), HTTP Conditional Headers, Redis |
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
When integrating with an external service (or updating a frontend client from a backend job), engineers must decide how state changes flow from producer to consumer:
- **Pure tight-loop polling** (`setInterval(fetchAll, 1000)`): Wastes 99% of bandwidth and API rate limits returning identical unchanged data.
- **Pure push (webhooks only)**: Looks clean on paper, but in production, webhooks get dropped during a 2-hour DNS/TLS outage, blocked by corporate NAT/firewalls, or silently disabled by the sender after a weekend incident—leaving your database stuck in `pending` forever.

## 2. The Naive Approach (and Why It Fails)
```js
// Naive 1: Unconditional full-table polling every 2 seconds (burns rate limits + bandwidth)
setInterval(async () => {
  const res = await fetch("https://api.vendor.com/v1/invoices"); // No ETag, no ?since cursor!
  const allInvoices = await res.json(); // Re-downloads 500 KB even when 0 changed!
  await syncAll(allInvoices);
}, 2000);

// Naive 2: Push-only webhook integration with zero reconciliation
// If a webhook is missed during a 10-minute deploy or firewall rule change,
// order #8821 stays "payment_pending" forever!
```
**Why it fails:**
1. **Unconditional polling:** Re-fetching the entire collection at a fixed 2s interval burns `429` rate limits, transfers megabytes of unchanged JSON, and hammers both databases.
2. **Push-only fragility:** Any missed webhook (expired cert, sender retry exhaustion, firewall block) causes permanent silent drift between your database and the source of truth.

## 3. Forces and Constraints
- **Network Topology (NAT / Firewalls):** Agents running inside private VPCs or customer browsers cannot accept inbound webhooks—they *must* initiate outbound polling, SSE, or WebSockets.
- **Freshness vs Cost:** Push gives sub-second latency with zero idle traffic; polling trades latency (poll interval) for simplicity and firewall friendliness.
- **Conditional Requests (`304 Not Modified`) & Cursors:** Polling must use `If-None-Match` (`ETag`), `If-Modified-Since`, or an incremental cursor (`?since=<watermark>&limit=100`) plus adaptive backoff when idle.
- **Push + Reconciliation Hybrid:** For critical state (payments, shipping, billing), use **Push for real-time speed + Periodic Reconciliation Polling** (e.g., every 15 minutes) to heal missed events.

## 4. The Pattern
Select the transport based on topology and latency budget, and apply the **Push + Reconciliation** or **Conditional Backoff Poller** pattern:

| Dimension | Push (Webhooks) | Conditional Polling | Hybrid (Push + Reconciliation) |
| :--- | :--- | :--- | :--- |
| **Latency** | Real-time (< 1s) | Poll interval (e.g., 5s–15m) | Real-time (< 1s) + bounded drift |
| **Idle Traffic** | Zero | Low (`304 Not Modified` / backoff) | Near zero |
| **Behind NAT/Firewall** | No (needs public HTTPS) | Yes (outbound only) | Public endpoint + outbound sweeper |
| **Missed-Event Recovery** | Relies on sender retries | Self-healing on next poll | Self-healing via cursor sweep |

```mermaid
flowchart LR
    Vendor["External Provider"] -->|"Push: Webhook (Real-time)"| Inbox["Webhook Inbox (Fast Path)"]
    Inbox --> State[("Local State + Sync Cursor")]
    Reconcile["Periodic Reconciliation Poller (Every 15m)"] -->|"GET /events?since=cursor + If-None-Match"| Vendor
    Vendor -->|"304 Not Modified / 200 Delta"| Reconcile
    Reconcile -->|"Upsert Missed Events + Advance Cursor"| State
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION pollWithConditionalAndBackoff(cursorStore, vendorClient, sleep)
    delayMs = 5000
    MAX_DELAY_MS = 300000  // 5 minutes when idle

    LOOP
        state = cursorStore.load()  // { cursor, etag }
        res = vendorClient.fetchSince({ cursor: state.cursor, ifNoneMatch: state.etag })

        IF res.status == 304 THEN
            delayMs = min(MAX_DELAY_MS, delayMs * 2)  // Back off when idle
        ELSE IF res.status == 200 THEN
            IF length(res.items) > 0 THEN
                cursorStore.applyBatchAndAdvanceCursor(res.items, res.nextCursor, res.etag)
                delayMs = 5000  // Reset to fast interval while active
            ELSE
                delayMs = min(MAX_DELAY_MS, delayMs * 2)
            END IF
        END IF

        sleep(delayMs)
    END LOOP
END FUNCTION
```

### Clean JavaScript Implementation
```js
/**
 * Adaptive conditional poller: uses ETag (If-None-Match) + cursor `since`
 * and backs off exponentially when idle.
 */
export class ConditionalPoller {
  constructor({ cursorStore, vendorApi, minIntervalMs = 5000, maxIntervalMs = 300_000 }) {
    this.cursorStore = cursorStore;
    this.vendorApi = vendorApi;
    this.minIntervalMs = minIntervalMs;
    this.maxIntervalMs = maxIntervalMs;
    this.currentIntervalMs = minIntervalMs;
  }

  /**
   * Executes one reconciliation poll cycle and returns the next recommended delay.
   */
  async pollOnce() {
    const { cursor, etag } = await this.cursorStore.getWatermark("billing_events");

    const response = await this.vendorApi.listEvents({
      since: cursor,
      ifNoneMatch: etag,
    });

    if (response.status === 304) {
      // Nothing changed on server; back off up to maxIntervalMs
      this.currentIntervalMs = Math.min(this.maxIntervalMs, this.currentIntervalMs * 2);
      return { changed: false, nextDelayMs: this.currentIntervalMs };
    }

    if (response.status === 200) {
      const { items, nextCursor, etag: newEtag } = response;
      if (items.length > 0) {
        // Idempotent upsert shared with webhook worker!
        await this.cursorStore.upsertEventsAndAdvanceWatermark("billing_events", {
          items,
          nextCursor,
          etag: newEtag,
        });
        this.currentIntervalMs = this.minIntervalMs;
        return { changed: true, count: items.length, nextDelayMs: this.currentIntervalMs };
      }

      this.currentIntervalMs = Math.min(this.maxIntervalMs, this.currentIntervalMs * 2);
      return { changed: false, nextDelayMs: this.currentIntervalMs };
    }

    // On 429/5xx, honor Retry-After if provided, otherwise back off
    const retryAfterMs = response.retryAfterSec ? response.retryAfterSec * 1000 : this.currentIntervalMs * 2;
    this.currentIntervalMs = Math.min(this.maxIntervalMs, retryAfterMs);
    return { changed: false, errorStatus: response.status, nextDelayMs: this.currentIntervalMs };
  }
}
```

### Step-by-Step Explanation
1. **Watermark Persistence (`cursor` + `etag`):** `cursorStore.getWatermark` loads the last processed cursor (`since`) and `ETag` so restarts resume from where they left off instead of re-scanning history.
2. **Conditional `If-None-Match` Request:** If nothing changed, the vendor returns `304 Not Modified` with zero JSON body, saving bandwidth and parsing CPU.
3. **Adaptive Idle Backoff:** When `304` or `items.length === 0` is returned, `currentIntervalMs` doubles (`5s -> 10s -> 20s ... -> 300s`). As soon as new events arrive, it resets to `minIntervalMs` (`5s`).
4. **Shared Idempotent Upsert:** Both the **Webhook Worker** (push path) and **Reconciliation Poller** (pull path) write through the same idempotent `upsertEvents` / `inbox_messages` logic, so overlapping deliveries never duplicate side effects.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant V as Vendor API
    participant WH as Webhook Inbox (Push)
    participant P as Reconciliation Poller (Pull)
    participant DB as Local DB

    Note over V,DB: 1. Normal Real-Time Push Path
    V->>WH: POST /webhook (evt_101)
    WH->>DB: Idempotent insert + process evt_101
    WH-->>V: 200 OK

    Note over V,DB: 2. Firewall Drop / Missed Webhook (evt_102)
    V--xWH: POST /webhook (evt_102) [Dropped!]

    Note over V,DB: 3. Periodic Reconciliation Poll Heals Drift
    P->>DB: Load watermark (cursor="cur_100", etag="W/99")
    P->>V: GET /events?since=cur_100 (If-None-Match: W/99)
    V-->>P: 200 OK [evt_101, evt_102], nextCursor="cur_102", ETag="W/102"
    P->>DB: Idempotent upsert (evt_101 skipped, evt_102 applied) + save cursor="cur_102"
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE sync_watermarks (
    stream_name TEXT PRIMARY KEY,
    cursor      TEXT NOT NULL,
    etag        TEXT,
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Tight Unconditional Polling OR Push-Only):**
| Step | Strategy | Network / Rate Limit Cost | Missed Webhook (`evt_102`) | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Unconditional 2s poll | 43,200 full-payload `200 OK` calls/day | Recovered | Burns rate limits & DB I/O even at 3 AM with 0 traffic. |
| 2 | Push-only (no poller) | 0 idle calls | Never recovered! | Order `evt_102` stuck `pending` permanently. |

**Fixed (Push + Conditional Reconciliation Poller with Idle Backoff):**
| Step | Strategy | Network / Rate Limit Cost | Missed Webhook (`evt_102`) | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Push active | Real-time < 1s; 0 idle traffic | — | Instant UX when webhooks work. |
| 2 | Reconciliation poll (idle) | `304 Not Modified` every 5m (backed off) | Healed on next poll! | Zero drift, minimal bandwidth, rate-limit safe. |

## 9. Round Trips, Locks & Consistency Level
- **Round trips:** 1 conditional `GET` per poll interval (`304` transfers headers only); 1 DB transaction to upsert delta + advance watermark.
- **Locking / Isolation:** Use a single leader/lease lock if running multiple worker pods so two pods don't poll the same vendor cursor simultaneously.
- **Consistency:** Eventual consistency bounded by the reconciliation poll interval (even in worst-case webhook outage).

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Clock skew on `If-Modified-Since`** | Using local wall-clock `now()` as `since` misses events committed with slightly earlier timestamps. | Always use the **server-provided opaque `cursor` / `nextCursor`** or `ETag`, never client-generated timestamps. |
| **Two poller instances running concurrently** | Both poll `since=cur_100` and race to apply the same batch. | Acquire a distributed lease (`pg_try_advisory_lock` or Redis `SET NX PX`) before polling, and keep `upsertEvents` idempotent. |
| **Webhook arrives *after* reconciliation already processed it** | Potential duplicate processing. | Share the same `inbox_messages` / `event_id` unique constraint between push and pull paths. |

## 11. Security & Privacy Notes
- **Outbound polling works behind NAT/firewalls** without exposing any public inbound port or TLS endpoint.
- **Never pass API keys in URL query strings** when polling; use `Authorization: Bearer <token>` headers so tokens aren't logged in proxy access logs.

## 12. Datastore Variants
| Datastore / Layer | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `sync_watermarks` table + `INSERT ... ON CONFLICT DO UPDATE` | Wrap event upsert + watermark advance in one atomic transaction. |
| **MySQL** | `INSERT INTO sync_watermarks ... ON DUPLICATE KEY UPDATE cursor=VALUES(cursor)` | Same single-transaction guarantee with InnoDB. |
| **SQLite** | `INSERT INTO sync_watermarks ... ON CONFLICT(stream_name) DO UPDATE SET ...` | Ideal for local edge agents polling a central API behind NAT. |
| **Redis** | `HSET sync:billing cursor "..." etag "..."` | Fast, but if Redis restarts without persistence, poller falls back to default lookback window. |
| **Client State (Browser)** | `fetch(url, { headers: { "If-None-Match": etag } })` + `visibilitychange` pause | Pause polling when `document.hidden === true` to save battery and backend load; see [Polling, SSE, or WebSocket Decision](../../async-and-caching/04-realtime/00-polling-sse-or-websocket-decision.md). |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| `304 Not Modified` backoff | Mock vendor returns `304` 3 times | `nextDelayMs` doubles (`5s -> 10s -> 20s -> 40s`), 0 DB writes. |
| Active delta reset | Mock vendor returns `200` with 3 items | Items upserted, watermark advances, `nextDelayMs` resets to `5s`. |
| Push + Pull overlap | Webhook delivers `evt_101`, then poller fetches `[evt_101, evt_102]` | `evt_101` deduplicated; `evt_102` applied once. |

## 14. When NOT to Use It
- **Sub-second bidirectional interactive apps (chat, collaborative editing):** Use WebSockets or SSE (see [Polling, SSE, or WebSocket Decision](../../async-and-caching/04-realtime/00-polling-sse-or-websocket-decision.md)) rather than HTTP polling.

## 15. Related Patterns
- [Receiving Webhooks](./00-receiving-webhooks.md)
- [Sending Webhooks](./01-sending-webhooks.md)
- [ETags and Conditional Requests](../01-resources/08-etags-and-conditional-requests.md)
- [Polling, SSE, or WebSocket Decision](../../async-and-caching/04-realtime/00-polling-sse-or-websocket-decision.md)

## 16. Interview Questions
<details>
<summary>1. Why should a webhook-based payment integration still run a periodic reconciliation poller?</summary>
Webhooks are not guaranteed to succeed 100% of the time—TLS certificate expirations, firewall misconfigurations, or multi-hour outages can exhaust the sender's retry budget. A periodic reconciliation poller (e.g., every 15 minutes querying `?since=last_cursor`) heals any missed events automatically.
</details>

<details>
<summary>2. Why is polling with an opaque server `cursor` safer than polling with `?since=<client_clock_timestamp>`?</summary>
Client and server clocks skew, and long-running DB transactions on the server can commit *after* a timestamp has already passed. An opaque server-generated cursor (or monotonic sequence ID) guarantees no gaps or missed boundary events.
</details>

<details>
<summary>3. When is polling actually *better* than webhooks?</summary>
When the consumer runs behind a corporate NAT/firewall, on a user's laptop/browser, or in a restricted VPC where opening a public inbound HTTPS endpoint is impossible or undesirable. Polling also gives the consumer natural backpressure control—it only pulls at the rate it can process.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Add Browser `Page Visibility` Pause to a Frontend Poller</summary>

```js
export function scheduleNextPoll(poller, timerRef) {
  if (typeof document !== "undefined" && document.hidden) {
    return; // Resume on 'visibilitychange' event instead of polling background tabs
  }
  poller.pollOnce().then(({ nextDelayMs }) => {
    timerRef.id = setTimeout(() => scheduleNextPoll(poller, timerRef), nextDelayMs);
  });
}
```
</details>

## 18. Summary
- **Webhooks (Push)** provide real-time updates with zero idle traffic—always pair with **periodic reconciliation polling** to heal missed deliveries.
- **Polling** is simpler behind NAT/firewalls; always use **`If-None-Match` (`ETag`) / `If-Modified-Since` / cursor `since`** + **exponential backoff when idle**.
- Share the same **idempotent ingestion path** between push and pull so overlapping events never duplicate work.

## 19. Further Reading
- [RFC 9110: Conditional Requests (ETag / If-None-Match)](https://www.rfc-editor.org/rfc/rfc9110#section-13)

---

**Navigation:** [Previous: Third-Party Clients with Timeouts, Retries & Circuit Breakers](./02-third-party-clients-with-timeouts-retries-and-circuit-breakers.md) | [Section Index](./README.md) | [Next: API Keys and Quotas](./04-api-keys-and-quotas.md)

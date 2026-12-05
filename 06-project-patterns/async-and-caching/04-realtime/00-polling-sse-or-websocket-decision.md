# Polling, SSE, or WebSocket Decision

> **Intent:** Match each realtime requirement—infrequent job status, unidirectional live streams, or bidirectional collaboration—to the simplest HTTP/socket transport (Polling with ETag/backoff, SSE with `Last-Event-ID`, or WebSocket) without over-engineering infrastructure or causing polling storms.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Both |
| **Prerequisites** | [Long-Running Operations with 202 and Polling](../../api-patterns/01-resources/05-long-running-operations-with-202-and-polling.md), [ETags and Conditional Requests](../../api-patterns/01-resources/08-etags-and-conditional-requests.md) |
| **Datastores** | SQL (PostgreSQL/MySQL/SQLite), Redis, Client State |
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
Product teams building modern web applications inevitably hit three distinct "live update" needs:
1. **Infrequent job status:** A user triggers a `POST /exports` (`202 Accepted`) that takes 15–90 seconds to generate a CSV.
2. **Unidirectional live streams:** A user watches an AI assistant stream tokens, a live CI build log, or a notification bell.
3. **Bidirectional low-latency interaction:** Two users type in a support chat, move collaborative cursors, or play a multiplayer game.

Teams often pick a single hammer for all three—either polling every endpoint on a 1-second `setInterval`, or standing up a stateful WebSocket cluster for a simple notification badge. Both extremes hurt: naive polling saturates databases and API pods during traffic spikes, while unnecessary WebSockets break through corporate proxies, complicate load balancing, and lose built-in HTTP caching and `Last-Event-ID` resumption.

## 2. The Naive Approach (and Why It Fails)
```js
// Naive: fixed-interval polling without ETag, backoff, or visibility checks
function watchExportNaive(jobId, onUpdate) {
  return setInterval(async () => {
    const res = await fetch(`/api/exports/${jobId}`);
    const data = await res.json();
    onUpdate(data);
  }, 1000);
}
```
Why this fails at scale:
- **Polling storms:** 10,000 open browser tabs polling every 1 second generate 10,000 QPS of identical `SELECT * FROM export_jobs` queries even when nothing changed.
- **No backoff or terminal stop:** If the job takes 5 minutes or the server returns `503`, the client keeps hammering at 1s intervals forever (even in background tabs).
- **Full payload serialization:** Without `If-None-Match` / `ETag` (`304 Not Modified`), the server serializes and ships the entire JSON body on every tick.
- **Wrong-tool-for-chat:** Conversely, if you use polling for chat or AI token streaming, latency averages `interval / 2` (500ms+) and wastes 95% of HTTP requests on empty responses.

## 3. Forces and Constraints
- **Directionality:** Is data flowing Client → Server → Client on demand, Server → Client continuously, or full-duplex Bidirectional?
- **Proxy & Firewall Traversal:** Standard HTTP/1.1 & HTTP/2 (`Polling` and `SSE`) pass cleanly through CDNs, corporate firewalls, and stateless L7 load balancers; `WebSocket` requires `101 Switching Protocols` upgrade support and stateful connection management.
- **Connection Limits:** Under HTTP/1.1, browsers allow only ~6 concurrent connections per origin (which SSE shares across tabs unless served over HTTP/2 multiplexing).
- **Reconnection & Resume:** SSE natively reconnects and sends `Last-Event-ID`; Polling is naturally stateless; WebSockets require custom heartbeat + sequence-based resume logic.
- **Battery & Bandwidth:** Mobile clients and background tabs suffer severely from unthrottled timers or chatty keepalives.

## 4. The Pattern
Choose the transport strictly by **directionality, update frequency, and latency budget**:

| Transport | Direction | Best For | Built-in Resume | Infrastructure Complexity |
| :--- | :--- | :--- | :--- | :--- |
| **Polling (with backoff/ETag)** | Client → Server | Infrequent job status (`202` exports) | Stateless (`ETag` / `If-None-Match`) | Lowest (standard stateless HTTP) |
| **SSE (Server-Sent Events)** | Server → Client | Live feeds, notifications, AI token streams | Built-in `Last-Event-ID` | Low–Medium (HTTP/2 streaming, long timeouts) |
| **WebSocket** | Bidirectional | Chat, collaborative cursors, multiplayer state | Custom (`lastSeenSeq` on reconnect) | High (stateful gateways + Pub/Sub fan-out) |

```mermaid
flowchart TD
    Start["Need live updates?"] --> Q1{"Client also pushes\nhigh-frequency frames?"}
    Q1 -- Yes --> WS["WebSocket\n(Chat, cursors, multiplayer)"]
    Q1 -- No --> Q2{"Latency < 1s or\ncontinuous stream?"}
    Q2 -- Yes --> SSE["SSE (EventSource)\n(Feeds, notifications, AI tokens)"]
    Q2 -- No --> Poll["Adaptive Polling + ETag\n(202 export jobs, batch status)"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION selectTransport(requirements)
    IF requirements.bidirectional AND requirements.latencyBudgetMs < 500 THEN
        RETURN "websocket"
    END IF
    IF requirements.serverPushStream OR requirements.latencyBudgetMs < 2000 THEN
        RETURN "sse"
    END IF
    RETURN "polling"
END FUNCTION

FUNCTION pollWithEtagAndBackoff(fetchPort, url, initialDelayMs, maxDelayMs, onData)
    etag = NULL
    delay = initialDelayMs
    WHILE NOT cancelled DO
        response = fetchPort.get(url, headers={ "If-None-Match": etag })
        IF response.status == 304 THEN
            delay = MIN(maxDelayMs, delay * 2)
        ELSE IF response.status == 200 THEN
            etag = response.headers["ETag"]
            delay = initialDelayMs
            onData(response.body)
            IF response.body.status IN ["completed", "failed"] THEN
                BREAK
            END IF
        ELSE IF response.status >= 500 OR response.status == 429 THEN
            delay = MIN(maxDelayMs, delay * 2) + randomJitter(0, 500)
        END IF
        sleep(delay)
    END WHILE
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free transport selector and adaptive ETag poller (ES2024+)

export function selectRealtimeTransport({
  bidirectional = false,
  continuousStream = false,
  latencyBudgetMs = 5000,
}) {
  if (bidirectional && latencyBudgetMs < 500) {
    return "websocket";
  }
  if (continuousStream || latencyBudgetMs < 2000) {
    return "sse";
  }
  return "polling";
}

export function createAdaptivePoller(httpPort, {
  url,
  initialDelayMs = 1500,
  maxDelayMs = 30000,
  isTerminal = (body) => body?.status === "completed" || body?.status === "failed",
  onUpdate,
  onError = () => {},
}) {
  const controller = new AbortController();
  let etag = null;
  let delayMs = initialDelayMs;

  async function run() {
    while (!controller.signal.aborted) {
      try {
        const headers = etag ? { "If-None-Match": etag } : {};
        const res = await httpPort.get(url, { headers, signal: controller.signal });

        if (res.status === 304) {
          delayMs = Math.min(maxDelayMs, Math.round(delayMs * 1.5));
        } else if (res.status === 200) {
          etag = res.headers.get("ETag") ?? etag;
          delayMs = initialDelayMs;
          const body = await res.json();
          onUpdate(body);
          if (isTerminal(body)) break;
        } else if (res.status === 429 || res.status >= 500) {
          const retryAfter = Number(res.headers.get("Retry-After")) * 1000;
          const jitter = Math.floor(Math.random() * 500);
          delayMs = Number.isFinite(retryAfter) && retryAfter > 0
            ? retryAfter + jitter
            : Math.min(maxDelayMs, delayMs * 2) + jitter;
        } else {
          throw new Error(`Unexpected polling status: ${res.status}`);
        }
      } catch (err) {
        if (controller.signal.aborted) break;
        onError(err);
        delayMs = Math.min(maxDelayMs, delayMs * 2);
      }

      await new Promise((resolve) => {
        const timer = setTimeout(resolve, delayMs);
        controller.signal.addEventListener("abort", () => {
          clearTimeout(timer);
          resolve();
        }, { once: true });
      });
    }
  }

  run();
  return { stop: () => controller.abort() };
}
```

### Step-by-Step Explanation
1. **`selectRealtimeTransport`:** Encodes the architectural decision rule as a pure function—bidirectional low-latency workloads get `"websocket"`, unidirectional continuous streams get `"sse"`, and periodic status checks get `"polling"`.
2. **Conditional `If-None-Match`:** `createAdaptivePoller` caches the latest `ETag` and sends it on subsequent requests so unchanged resources return `304 Not Modified` with an empty body.
3. **Exponential backoff + jitter:** On `304`, `429`, or `5xx`, the delay grows up to `maxDelayMs` (respecting `Retry-After` if present) with random jitter to prevent synchronized client waves.
4. **Terminal state termination:** Once `isTerminal(body)` returns `true` (e.g., `completed` or `failed`), the loop exits cleanly instead of leaking timers.
5. **Cancellation via `AbortController`:** Calling `stop()` aborts any in-flight `fetch` and clears the pending sleep timer immediately.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant API as HTTP / Gateway
    participant Store as DB / Redis

    Note over C,Store: Option A: Adaptive Polling (202 Job)
    C->>API: GET /exports/42 (If-None-Match: "v1")
    API->>Store: Check version/etag
    Store-->>API: Still "v1"
    API-->>C: 304 Not Modified (0 bytes body)

    Note over C,Store: Option B: SSE (Live Feed / AI Stream)
    C->>API: GET /stream (Accept: text/event-stream, Last-Event-ID: 105)
    API->>Store: Replay events > 105 & subscribe
    API-->>C: 200 text/event-stream (id: 106, data: ...)

    Note over C,Store: Option C: WebSocket (Bidirectional Chat)
    C->>API: GET /ws (Upgrade: websocket)
    API-->>C: 101 Switching Protocols
    C->>API: Frame: send message
    API->>Store: Persist & publish
    API-->>C: Frame: broadcast / ack
```

## 7. Data Model & Constraints Required
For Polling (`202` async jobs), store a monotonic `version` column so the API can compute a cheap weak/strong `ETag` (`"job-<id>-v<version>"`) without hashing large payloads:
```sql
CREATE TABLE export_jobs (
    id          UUID PRIMARY KEY,
    tenant_id   UUID NOT NULL,
    status      TEXT NOT NULL CHECK (status IN ('pending', 'running', 'completed', 'failed')),
    version     BIGINT NOT NULL DEFAULT 1,
    result_url  TEXT,
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_export_jobs_tenant_id ON export_jobs (tenant_id, id);
```
For SSE, events must carry a monotonic `id:` line so `EventSource` automatically sends `Last-Event-ID` on reconnect:
```text
id: 106
event: token
data: {"delta":"Hello"}

```

## 8. Trace Tables (Naive vs Fixed)
**Naive (1s `setInterval` polling for a 10s export job):**
| Step | Time | Client Action | Server Work | Payload |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 1s | `GET /exports/42` | Full row read + JSON serialize | `200 OK` (1.2 KB) |
| 2 | 2s–9s | 8× `GET /exports/42` | 8× full row reads + JSON serialize | 8× `200 OK` (9.6 KB) |
| 3 | 10s | `GET /exports/42` (`completed`) | Full row read | `200 OK` (1.2 KB) |
| 4 | 11s+ | Keeps polling (`setInterval` not cleared) | Wasted DB queries indefinitely | `200 OK` forever |

**Fixed (Adaptive ETag polling with backoff):**
| Step | Time | Client Action | Server Work | Payload |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 1.5s | `GET /exports/42` | Read status + `ETag: "v1"` | `200 OK` (1.2 KB) |
| 2 | 3.75s | `GET /exports/42` (`If-None-Match: "v1"`) | Compare version `"v1"` | `304 Not Modified` (0 B) |
| 3 | 7.1s | `GET /exports/42` (`If-None-Match: "v1"`) | Compare version `"v1"` | `304 Not Modified` (0 B) |
| 4 | 10.5s | `GET /exports/42` (`If-None-Match: "v1"`) | Version is `"v2"` (`completed`) | `200 OK` (1.2 KB) → Stops |

## 9. Round Trips, Locks & Consistency Level
- **Polling:** 1 stateless HTTP round trip per poll; `READ COMMITTED` read on `export_jobs` with zero locks held between polls.
- **SSE:** 1 HTTP connection setup; server holds an open response stream (and optionally a Redis Pub/Sub subscription). No database locks held.
- **WebSocket:** 1 HTTP upgrade (`101`) + persistent TCP/TLS socket; stateful connection memory on the gateway node.
- **Latency trade-off:** Polling trades `O(interval)` latency for zero persistent connection state; SSE and WebSocket deliver sub-100ms push at the cost of open file descriptors and proxy timeout tuning.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **HTTP/1.1 6-connection limit** | Multiple tabs using SSE exhaust the browser's 6-connection-per-origin pool | Serve SSE over HTTP/2 (multiplexed streams) or share one connection via `BroadcastChannel` / `SharedWorker` |
| **Corporate proxy / CDN buffering** | Proxy buffers SSE chunks or strips `Upgrade: websocket` | Send `X-Accel-Buffering: no` and `Cache-Control: no-cache` for SSE; send periodic `: keepalive` comments every 15–30s |
| **Idle proxy timeout (60s)** | Load balancer closes silent SSE or WebSocket connections | Emit SSE `: ping` comment or WebSocket `PING` frame every 20–25s |
| **Background tab throttling** | Browsers throttle `setInterval`/`setTimeout` in hidden tabs | Pause polling on `document.hidden` and trigger an immediate refresh on `visibilitychange` |
| **SSE auth headers** | Native browser `EventSource` cannot set custom `Authorization: Bearer` headers | Use `HttpOnly` SameSite cookies or `fetch()` + `ReadableStream` SSE parser |

## 11. Security & Privacy Notes
- **Never put JWTs in WebSocket/SSE query strings (`?token=...`):** Query parameters leak into proxy access logs, browser history, and `Referer` headers. Prefer `HttpOnly` cookies on the same origin or a short-lived single-use ticket exchanged via `POST /ws-ticket`.
- **Origin validation on WebSockets:** Browsers do not enforce CORS on `new WebSocket(...)`; the server **must** validate the `Origin` header during the `101` handshake to prevent Cross-Site WebSocket Hijacking (CSWSH).
- **Per-tenant authorization on reconnect:** Re-verify channel/job ownership when handling `Last-Event-ID` or `If-None-Match`, not just on initial creation.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `version` column for `ETag`; `LISTEN/NOTIFY` for low-volume SSE | `NOTIFY` payload limit is 8 KB and requires a dedicated connection; use Redis for high fan-out |
| **MySQL** | `version` or `updated_at` indexed for `ETag` polling | No native `LISTEN/NOTIFY`; pair with Redis Pub/Sub or Streams for SSE/WS |
| **SQLite** | `version` column for `ETag` polling in single-node apps | Great for local/edge polling; concurrent SSE writers should not hold write transactions open |
| **Redis** | `HGETALL job:<id>` for polling; `PUBLISH` / `XADD` for SSE & WS | Pub/Sub has no history (`Last-Event-ID` requires Redis Streams `XREAD` or DB fallback) |
| **MongoDB** | `version` field for `ETag`; Change Streams for SSE/WS push | Change Streams require a replica set |
| **Client State** | `AbortController` + `ETag` for polling; `EventSource` for SSE | Native `EventSource` only supports `GET` and cannot send custom headers |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Adaptive polling `304` | Server returns `304` for unchanged `ETag` | Client backs off delay and does not re-render |
| Terminal job stop | Server returns `status: "completed"` | Poller invokes `onUpdate` once and stops timer |
| SSE `Last-Event-ID` | Drop SSE connection after `id: 10` | Browser reconnects with `Last-Event-ID: 10` |
| WebSocket upgrade rejected | Invalid `Origin` header on `/ws` | Server responds `403 Forbidden` before `101` |
| Tab hidden / visible | Switch tab away during polling | Polling pauses or backs off; resumes on focus |

## 14. When NOT to Use It
- **Don't use WebSockets** when updates are strictly server-to-client (dashboards, AI token streams, notifications)—SSE is simpler, HTTP/2-friendly, and resumes automatically.
- **Don't use SSE or WebSockets** for 30-second batch exports or rare status checks—adaptive polling with `ETag` costs almost nothing and keeps your backend 100% stateless.
- **Don't use Polling** for sub-second collaborative editing or chat—it wastes bandwidth and feels sluggish.

## 15. Related Patterns
- [Polling Storms (Anti-Pattern)](../../anti-patterns-and-decisions/10-polling-storms.md)
- [Long-Running Operations with 202 and Polling](../../api-patterns/01-resources/05-long-running-operations-with-202-and-polling.md)
- [ETags and Conditional Requests](../../api-patterns/01-resources/08-etags-and-conditional-requests.md)
- [Polling vs Push (Integrations)](../../api-patterns/02-integrations/03-polling-vs-push.md)
- [Consuming SSE (Frontend)](../../frontend/04-realtime-and-media/01-consuming-sse.md)

## 16. Interview Questions
1. **Why choose SSE over WebSockets for AI token streaming or live notifications?**
<details>
<summary>Answer</summary>
AI token streams and notifications are strictly unidirectional (server to client). SSE runs over standard HTTP/1.1 or HTTP/2, traverses corporate proxies without `101 Upgrade` issues, multiplexes over a single TCP connection in HTTP/2, and provides built-in automatic reconnection with `Last-Event-ID`—avoiding the stateful connection and custom resume protocol overhead of WebSockets.
</details>

2. **How do you prevent a polling storm when 50,000 clients poll a `202` export endpoint?**
<details>
<summary>Answer</summary>
Combine four controls: (1) `ETag` + `If-None-Match` returning `304 Not Modified` to eliminate serialization/bandwidth, (2) exponential backoff with random jitter so clients spread out, (3) `Retry-After` headers when under load (`429`/`503`), and (4) stopping immediately on terminal states or pausing in background tabs via `visibilitychange`.
</details>

3. **What are the security risks of WebSockets compared to standard REST/SSE endpoints?**
<details>
<summary>Answer</summary>
Browsers do not enforce CORS preflight checks on `new WebSocket(url)`, and they automatically attach cookies—making WebSockets vulnerable to Cross-Site WebSocket Hijacking (CSWSH) unless the server strictly validates the `Origin` header during the handshake. Additionally, passing bearer tokens in the WebSocket URL query string leaks credentials into server and proxy logs.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Add visibility-aware pause/resume to the adaptive poller</summary>
```pseudo
// Extend pollWithEtagAndBackoff to pause when tab is hidden
ON visibilityChange(isHidden)
    IF isHidden THEN
        pauseTimer()
    ELSE
        delay = initialDelayMs
        triggerImmediatePoll()
    END IF
END ON
```
</details>

<details>
<summary>Exercise 2: Pick the right transport for 4 product features</summary>
1. Stripe webhook delivery status page refreshed manually or every 15s → **Polling with ETag**.
2. LLM chat response streaming word-by-word → **SSE** (with `POST` for user prompt + SSE for response stream).
3. Live multiplayer Figma-style cursor positions → **WebSocket**.
4. Order shipment tracking updated a few times per day → **Polling with ETag** (or push notification).
</details>

## 18. Summary
- **Polling (with ETag + backoff)** is the right default for infrequent `202` job status checks—stateless, cacheable, and proxy-proof.
- **SSE** is the sweet spot for unidirectional server pushes (live feeds, notifications, AI token streams) thanks to HTTP/2 multiplexing and built-in `Last-Event-ID`.
- **WebSockets** should be reserved for true low-latency bidirectional workloads (chat, collaborative cursors, multiplayer state) where the extra gateway complexity pays for itself.

## 19. Further Reading
- [MDN: Server-Sent Events (`EventSource`)](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
- [MDN: The WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)
- [RFC 9110: HTTP Semantics — Conditional Requests (`ETag` / `If-None-Match`)](https://www.rfc-editor.org/rfc/rfc9110#section-13)

---

**Navigation:** Previous: — | [Section Index](./README.md) | [Next: Fan-Out and Pub/Sub](./01-fan-out-and-pubsub.md)

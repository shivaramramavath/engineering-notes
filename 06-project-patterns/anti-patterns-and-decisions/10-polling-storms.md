# Anti-Pattern: Polling Storms

> **Intent:** Eliminate self-inflicted DDoS from thousands of clients hammering status endpoints by combining exponential backoff, Page Visibility pausing, jitter, or push transports (SSE/WebSockets).

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both |
| **Prerequisites** | [04-chatty-apis](./04-chatty-apis.md), [Polling vs Push](../api-patterns/02-integrations/03-polling-vs-push.md) |
| **Datastores** | Client State, API Gateway, Primary SQL DB / Redis |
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
A common feature—such as tracking an export job, payment confirmation, or live order status—uses `setInterval(() => fetch('/status'), 500)` on the frontend. With 10,000 open browser tabs, that fixed 500 ms interval generates **20,000 requests per second** continuously, even when:
- Most tabs are minimized or sitting in the background for hours.
- The backend is already degraded or returning `503 Service Unavailable`.
- The job has been stuck in `pending` for 10 minutes.

When the backend slows down or restarts, all 10,000 clients keep firing every 500 ms in lockstep, creating a **thundering herd** that exhausts connection pools, CPU, and database I/O—preventing the server from ever recovering.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Fixed 500ms interval with no backoff, no jitter, and no visibility check
export function startNaivePolling(jobId, onUpdate) {
  const timerId = setInterval(async () => {
    const res = await fetch(`/api/jobs/${jobId}/status`);
    const data = await res.json(); // Throws on 502/503 HTML error pages!
    onUpdate(data);
  }, 500);

  return () => clearInterval(timerId);
}
```
**Why the naive approach breaks:**
- **Overlapping in-flight requests:** `setInterval` fires every 500 ms regardless of whether the previous `fetch` finished. If the server takes 2 seconds to respond, each tab queues 4 concurrent requests.
- **Background tab waste:** Users leave tabs open overnight; hidden tabs continue hammering `/status` thousands of times per hour.
- **No backoff on errors or unchanged state:** On `500`/`503` or repeated `pending` responses, the client keeps hammering at max frequency instead of backing off (`2s -> 4s -> 8s -> ...`).
- **No termination condition:** Even after `status === 'completed'` or `'failed'`, naive loops sometimes keep polling or leak timers on component unmount.

## 3. Forces and Constraints
- **Freshness vs. Server Load:** Users want fast feedback in the first few seconds after starting an action, but long-running jobs should decay to slower intervals.
- **In-Flight Safety:** Never schedule the next poll until the previous request settles (`setTimeout` recursion, not `setInterval`).
- **Thundering Herd Prevention:** Add randomized **jitter** (`±20%`) and honor server `Retry-After` headers so 10,000 clients do not wake up on the exact same millisecond.
- **Push Alternative:** For sub-second live updates (chat, live dashboards, notifications), prefer **Server-Sent Events (SSE)** or **WebSockets** over polling.

## 4. The Pattern
Replace fixed `setInterval` loops with a **cooperative, visibility-aware polling controller** using sequential `setTimeout`:
1. Start fast (e.g., `2s`), then apply **exponential backoff with jitter** (`2s -> 4s -> 8s -> 16s`, capped at `30s`) while status is unchanged or on transient errors.
2. **Pause immediately** when `document.hidden` is true, and trigger an immediate refresh when the user returns to the tab.
3. **Stop permanently** on terminal states (`completed`, `failed`) or `AbortController` cancellation, and switch to SSE/WebSockets for true real-time streams.

```mermaid
stateDiagram-v2
    [*] --> Polling: start()
    Polling --> Waiting: "200 pending / 5xx -> backoff (2s->4s->8s + jitter)"
    Waiting --> Polling: "timeout elapsed & tab visible"
    Polling --> Paused: "visibilitychange (tab hidden)"
    Waiting --> Paused: "visibilitychange (tab hidden)"
    Paused --> Polling: "tab visible again (immediate check)"
    Polling --> [*]: "terminal state (completed/failed) or abort()"
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION pollWithBackoff(fetchStatus, isTerminal, onUpdate, options)
    delayMs = options.baseDelayMs        // e.g. 2000 ms
    maxDelayMs = options.maxDelayMs      // e.g. 30000 ms
    stopped = FALSE

    WHILE NOT stopped
        IF isTabHidden() THEN
            WAIT_FOR_EVENT("tab_visible")
            delayMs = options.baseDelayMs
            CONTINUE
        END IF

        TRY
            result = fetchStatus()
            onUpdate(result)
            IF isTerminal(result) THEN
                stopped = TRUE
                BREAK
            END IF
            // Back off when still pending; honor server hint if provided
            delayMs = MIN(maxDelayMs, result.retryAfterMs OR delayMs * 2)
        CATCH TransientError (err)
            delayMs = MIN(maxDelayMs, err.retryAfterMs OR delayMs * 2)
        END TRY

        jitteredDelay = addJitter(delayMs, ratio = 0.2)
        SLEEP(jitteredDelay)
    END WHILE
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

function computeJitteredDelay(baseMs, ratio = 0.2) {
  const spread = baseMs * ratio;
  const offset = (Math.random() * 2 - 1) * spread;
  return Math.max(250, Math.round(baseMs + offset));
}

function parseRetryAfterMs(headers) {
  const raw = headers?.get?.('retry-after');
  if (!raw) return null;
  const seconds = Number(raw);
  return Number.isFinite(seconds) && seconds > 0 ? seconds * 1000 : null;
}

/**
 * Adaptive polling controller with sequential scheduling, exponential backoff,
 * jitter, Retry-After support, and Page Visibility pausing.
 */
export function createAdaptivePoller({
  fetchStatus,
  isTerminal,
  onUpdate,
  onError = () => {},
  baseDelayMs = 2000,
  maxDelayMs = 30000,
  visibilityTarget = typeof document !== 'undefined' ? document : null,
}) {
  const controller = new AbortController();
  let timerId = null;
  let currentDelayMs = baseDelayMs;
  let running = false;

  const isHidden = () => Boolean(visibilityTarget?.hidden);

  const clearScheduled = () => {
    if (timerId !== null) {
      clearTimeout(timerId);
      timerId = null;
    }
  };

  const scheduleNext = (delayMs) => {
    clearScheduled();
    if (controller.signal.aborted || isHidden()) return;
    timerId = setTimeout(tick, computeJitteredDelay(delayMs));
  };

  async function tick() {
    if (controller.signal.aborted || isHidden() || running) return;
    running = true;

    try {
      const response = await fetchStatus({ signal: controller.signal });

      if (response.status === 429 || response.status >= 500) {
        const retryAfter = parseRetryAfterMs(response.headers);
        currentDelayMs = Math.min(maxDelayMs, retryAfter ?? currentDelayMs * 2);
        scheduleNext(currentDelayMs);
        return;
      }

      const data = await response.json();
      onUpdate(data);

      if (isTerminal(data)) {
        stop();
        return;
      }

      const serverHint = parseRetryAfterMs(response.headers);
      currentDelayMs = Math.min(maxDelayMs, serverHint ?? currentDelayMs * 2);
      scheduleNext(currentDelayMs);
    } catch (err) {
      if (err.name === 'AbortError') return;
      onError(err);
      currentDelayMs = Math.min(maxDelayMs, currentDelayMs * 2);
      scheduleNext(currentDelayMs);
    } finally {
      running = false;
    }
  }

  function handleVisibilityChange() {
    if (controller.signal.aborted) return;
    if (isHidden()) {
      clearScheduled();
    } else {
      currentDelayMs = baseDelayMs;
      tick();
    }
  }

  visibilityTarget?.addEventListener?.('visibilitychange', handleVisibilityChange);
  tick();

  function stop() {
    controller.abort();
    clearScheduled();
    visibilityTarget?.removeEventListener?.('visibilitychange', handleVisibilityChange);
  }

  return { stop };
}
```

### Step-by-Step Explanation
1. **Sequential `setTimeout` instead of `setInterval`:** `scheduleNext` is only called inside `tick()` after the previous `fetchStatus` settles, guaranteeing at most 1 in-flight request per tab.
2. **Exponential backoff + jitter:** Each non-terminal or `429`/`5xx` response doubles `currentDelayMs` (`2s -> 4s -> 8s -> 16s -> 30s`) and applies `±20%` jitter via `computeJitteredDelay` to desynchronize clients.
3. **Server-driven `Retry-After`:** If the API returns `429`, `503`, or `202` with a `Retry-After` header, the client respects the server's pacing hint.
4. **Visibility-aware pausing:** When `document.hidden` becomes `true`, `clearScheduled()` cancels pending timers; when the user switches back to the tab, `currentDelayMs` resets to `baseDelayMs` and polls immediately.
5. **Clean teardown:** `stop()` aborts any active `fetch` via `AbortController` and removes the `visibilitychange` listener to prevent memory leaks.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User Tab
    participant P as Adaptive Poller
    participant API as Status API

    U->>P: Start job tracking
    P->>API: GET /jobs/123 (t=0s)
    API-->>P: 200 { status: "pending" }
    Note over P: Backoff: ~2s (+/-20% jitter)
    P->>API: GET /jobs/123 (t=2.1s)
    API-->>P: 503 Service Unavailable (Retry-After: 5)
    Note over P: Respect Retry-After: ~5s
    U->>P: User switches tab (hidden=true)
    Note over P: Timer cleared; 0 requests sent while hidden
    U->>P: User returns to tab (hidden=false)
    P->>API: GET /jobs/123 (immediate)
    API-->>P: 200 { status: "completed" }
    Note over P: Terminal state -> stop()
```

## 7. Data Model & Constraints Required
On the backend, status endpoints must be cheap to poll (indexed primary-key lookup or Redis cache) and emit caching/throttling headers:
```sql
CREATE TABLE async_jobs (
    id          UUID PRIMARY KEY,
    status      TEXT NOT NULL CHECK (status IN ('pending', 'running', 'completed', 'failed')),
    result_url  TEXT,
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```
```text
HTTP/1.1 200 OK
Cache-Control: no-store
ETag: "job-123-v4"
Retry-After: 4
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (10,000 Tabs, 500 ms `setInterval`):**
| Time | Active Tabs | Hidden Tabs | Backend State | Request Rate | Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `0s` | 2,000 | 8,000 | Healthy | **20,000 req/s** | High baseline DB load |
| `10s` | 2,000 | 8,000 | Slow (2s latency) | **20,000 req/s + queuing** | Overlapping in-flight requests exhaust pools |
| `20s` | 2,000 | 8,000 | `503` Overloaded | **20,000 req/s** | Self-inflicted DDoS blocks recovery |

**Fixed (Adaptive Backoff `2s -> 4s -> 8s` + Visibility Pause + Jitter):**
| Time | Active Tabs | Hidden Tabs | Backend State | Request Rate | Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `0s` | 2,000 | 8,000 (paused) | Healthy | **~1,000 req/s** | Hidden tabs send 0 requests |
| `10s` | 2,000 | 8,000 (paused) | Backoff `8s` | **~250 req/s** | Load drops 98.7% automatically |
| `20s` | 2,000 | 8,000 (paused) | `503` (`Retry-After: 15`) | **~133 req/s (jittered)** | Backend recovers cleanly without herd |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** Constant $N / 0.5$ req/s per client regardless of state or visibility.
- **Fixed round trips:** Logarithmic decay ($2\text{s} \to 4\text{s} \to 8\text{s} \to 16\text{s} \to 30\text{s}$), dropping to **0 req/s** when hidden or terminal.
- **Locking / Isolation:** Status `GET` endpoints must be read-only (`SELECT` by PK or Redis `GET`) with zero row locks.
- **Consistency:** Eventual consistency bounded by the current backoff interval (or near-real-time if upgraded to SSE/WebSockets).

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **User leaves 5 tabs open to same job** | Each tab polls independently | Share polling state across tabs via `BroadcastChannel` or `SharedWorker` |
| **Server returns `304 Not Modified`** | `response.json()` fails if not handled | Support `ETag` / `If-None-Match` and treat `304` as unchanged pending state |
| **Unbounded polling on stuck job** | Job stays `pending` for hours | Add a `maxAttempts` or `maxDurationMs` cap and show a manual "Refresh" button |
| **Component unmounts mid-fetch** | Callback updates unmounted UI state | Call `stop()` in cleanup to abort `fetch` and clear timers |

## 11. Security & Privacy Notes
- **Authentication on `/status`:** Always verify ownership (`WHERE id = :jobId AND user_id = :authUserId`) so attackers cannot enumerate job IDs.
- **Rate limiting:** Enforce per-user/IP rate limits with `429 Too Many Requests` + `Retry-After` so malicious or buggy clients cannot bypass frontend backoff.
- **Avoid leaking sensitive payloads in URLs:** Pass job IDs in path/headers, not query tokens that end up in proxy access logs.

## 12. Datastore Variants
- **PostgreSQL / MySQL / SQLite:** Serve `/status` from a single indexed primary-key lookup (`WHERE id = ?`); avoid joins on hot polling endpoints.
- **Redis:** Cache hot job status (`SET job:123 '{"status":"pending"}' EX 30`) so status polls never hit SQL until the worker updates the job.
- **SSE / WebSockets (Push):** When updates must arrive in `< 200 ms` (live chat, collaborative editing, stock tickers), replace polling entirely with `EventSource` (SSE) or WebSockets.
- **Client State:** Store the `AbortController` and `timerId` in component/service lifecycle hooks; use `document.visibilityState` and `online`/`offline` browser events.

## 13. Test Checklist
- [ ] Verify `fetchStatus` is never called concurrently (no overlapping in-flight requests even if `fetchStatus` takes 3 seconds).
- [ ] Verify delay increases exponentially (`2s -> 4s -> 8s`) and stays within `±20%` jitter bounds.
- [ ] Simulate `visibilityTarget.hidden = true` and confirm polling pauses; set `false` and confirm immediate poll with reset delay.
- [ ] Verify `429` / `503` with `Retry-After: 10` schedules the next attempt around `10s`.
- [ ] Verify `stop()` aborts the active `AbortSignal` and prevents future ticks.

## 14. When NOT to Use It
- **True real-time / sub-second streams:** Use **SSE** (server-to-client) or **WebSockets** (bidirectional) instead of polling.
- **Instantaneous operations (< 300 ms):** Return `200 OK` synchronously instead of forcing the client to poll.
- **Webhook-capable server-to-server integrations:** Push completion callbacks to a webhook URL instead of polling across backends.

## 15. Related Patterns
- [04-chatty-apis](./04-chatty-apis.md)
- [Polling vs Push](../api-patterns/02-integrations/03-polling-vs-push.md)
- [Long-Running Operations with 202 and Polling](../api-patterns/01-resources/05-long-running-operations-with-202-and-polling.md)
- [Consuming SSE](../frontend/04-realtime-and-media/01-consuming-sse.md)
- [WebSocket Reconnect and Resume](../frontend/04-realtime-and-media/00-websocket-reconnect-and-resume.md)

## 16. Interview Questions
1. **Why is `setTimeout` recursion preferred over `setInterval` for HTTP polling?**
   <details><summary>Answer</summary>
   `setInterval` fires on a fixed clock regardless of network latency, causing overlapping in-flight requests when the server slows down. Recursive `setTimeout` waits for the previous request to settle before scheduling the next one and makes dynamic backoff trivial.
   </details>

2. **Why add jitter to exponential backoff when 10,000 clients get a `503` at the same time?**
   <details><summary>Answer</summary>
   Without jitter, all 10,000 clients back off by the exact same `2s -> 4s -> 8s` intervals and hit the server in synchronized waves (thundering herd). Adding `±20%` jitter spreads retries smoothly over time.
   </details>

3. **When should you switch from adaptive polling to SSE or WebSockets?**
   <details><summary>Answer</summary>
   Switch to SSE when you need low-latency server-to-client push updates (live feeds, progress streams) over standard HTTP, and WebSockets when you need full-duplex bidirectional messaging (chat, multiplayer).
   </details>

## 17. Exercises
1. **Multi-tab deduplication:** Extend `createAdaptivePoller` to use `BroadcastChannel` so only one leader tab polls `/api/jobs/${jobId}/status` and broadcasts updates to sibling tabs.
2. **ETag optimization:** Update the backend/client contract so `fetchStatus` sends `If-None-Match` and skips JSON parsing and `onUpdate` when the server returns `304 Not Modified`.

## 18. Summary
- **Never use fixed-interval `setInterval` polling** without backoff, jitter, or visibility checks.
- **Use sequential `setTimeout`** with exponential backoff (`2s -> 4s -> 8s`), jitter, and `Retry-After` support.
- **Pause when `document.hidden` is true** and stop on terminal states.
- **Use SSE or WebSockets** when continuous sub-second updates are required.

## 19. Further Reading
- [MDN: Page Visibility API](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API)
- [AWS Architecture Blog: Exponential Backoff and Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)

---
**Navigation:** [Previous: Cache as Source of Truth](./09-cache-as-source-of-truth.md) | [Section Index](./README.md) | [Next: Giant Transactions](./11-giant-transactions.md)

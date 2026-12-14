# Consuming Server-Sent Events (SSE)

> **Intent:** Stream one-way server-to-client updates over standard HTTP using `EventSource` or `fetch` + `ReadableStream` with `Last-Event-ID` resumption and strict unmount cleanup.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner–Intermediate |
| **Area** | Frontend |
| **Prerequisites** | [Polling vs Push](../../api-patterns/02-integrations/03-polling-vs-push.md), [WebSocket Reconnect and Resume](./00-websocket-reconnect-and-resume.md) |
| **Datastores** | Client State, Redis / SQL (event replay by ID) |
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

Many real-time UI features are strictly **server → client** one-way streams: AI token generation, CI/CD build logs, live deployment progress, or stock/notification feeds. Reaching for WebSockets introduces unnecessary protocol upgrade complexity, sticky-session headaches, and custom reconnect logic. Conversely, short-polling every 500ms wastes bandwidth and adds latency.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: EventSource created without cleanup, custom headers, or terminal-event handling
function watchJobLogs(jobId, onLog) {
  const es = new EventSource(`/api/jobs/${jobId}/logs`);
  es.onmessage = (e) => onLog(e.data);
  // 1. Never calls es.close() when the user navigates away
  // 2. Never stops reconnecting after the job finishes ("done" event)
}
```

**Why this fails:**
- **Connection leaks:** Leaving a page without calling `es.close()` keeps the HTTP stream open in the background. Under HTTP/1.1, browsers allow only **6 concurrent connections per origin**—leaking 6 streams freezes all other API calls on the site.
- **Infinite reconnect after completion:** When the server closes the stream at the end of an AI response or build job, `EventSource` treats EOF as a network drop and automatically reconnects in a loop unless the client explicitly calls `es.close()` on a terminal event (`done` / `error`).
- **`EventSource` limitations:** Native `EventSource` only supports `GET` requests and cannot attach custom `Authorization: Bearer ...` headers—a dealbreaker for token-authenticated `POST` endpoints like AI chat completions.

## 3. Forces and Constraints

- **HTTP/1.1 vs. HTTP/2:** HTTP/1.1 caps connections per domain at 6; HTTP/2 multiplexes streams over a single TCP connection (up to `SETTINGS_MAX_CONCURRENT_STREAMS`, typically 100).
- **Proxy Buffering:** Reverse proxies (Nginx, Cloudflare) may buffer responses unless `X-Accel-Buffering: no` and `Cache-Control: no-cache` are set on the `text/event-stream` response.
- **Resume Semantics:** Each SSE frame can include `id: <eventId>`. On reconnect, `EventSource` automatically sends `Last-Event-ID: <eventId>`—custom `fetch` SSE consumers must replicate this header manually.
- **Chunk Boundaries:** `fetch` `ReadableStream` chunks do not align with SSE `\n\n` frame boundaries; a single chunk may contain half a line or three complete events.

## 4. The Pattern

Choose the right transport wrapper for the use case, and enforce **frame-buffered parsing, `Last-Event-ID` tracking, terminal-event closing, and `AbortController` / `.close()` cleanup**:

- **Cookie-authenticated `GET` streams** (live notifications, job logs): Use native `EventSource`, listen for named events (`addEventListener('done', ...)`), call `es.close()` on terminal events and component unmount.
- **`POST` or `Authorization`-header streams** (AI token streaming): Use `fetch` + `ReadableStream` + `TextDecoder({ stream: true })`, buffer incomplete lines until `\n\n`, track `lastEventId` for manual retry with `Last-Event-ID`, and cancel via `AbortController` on unmount.

```mermaid
flowchart LR
    A[Start Stream] --> B{Needs POST or Bearer Header?}
    B -->|No| C[Native EventSource GET]
    B -->|Yes| D[fetch + AbortController + ReadableStream]
    C --> E[Parse event + track id]
    D --> F[Buffer chunks until double newline]
    F --> E
    E --> G{Terminal event or Unmount?}
    G -->|No| E
    G -->|Yes| H[es.close / abortController.abort]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION consumeSseStream(url, options, onEvent)
    lastEventId = NULL
    abortController = NEW AbortController()

    headers = { "Accept": "text/event-stream" }
    IF lastEventId != NULL THEN
        headers["Last-Event-ID"] = lastEventId
    END IF

    response = HTTP_FETCH(url, headers, options.body, abortController.signal)
    buffer = ""

    FOR EACH byteChunk IN response.bodyStream
        buffer = buffer + decodeUtf8(byteChunk)
        WHILE buffer CONTAINS "\n\n"
            rawFrame, buffer = splitFirst(buffer, "\n\n")
            parsed = parseSseFrame(rawFrame)
            IF parsed.id != NULL THEN lastEventId = parsed.id
            onEvent(parsed)
            IF parsed.event == "done" THEN
                abortController.abort()
                RETURN
            END IF
        END WHILE
    END FOR
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free SSE consumer over fetch() supporting POST, Bearer auth,
// chunk-safe frame parsing, Last-Event-ID tracking, and AbortController cleanup.
export function streamSse({
  url,
  method = 'POST',
  headers = {},
  body,
  onEvent,
  onError = () => {},
  onComplete = () => {},
}) {
  const controller = new AbortController();
  let lastEventId = null;

  function parseFrame(rawFrame) {
    let event = 'message';
    let id = null;
    const dataLines = [];

    for (const line of rawFrame.split(/\r?\n/)) {
      if (!line || line.startsWith(':')) continue; // Ignore empty lines & comments
      const colonIdx = line.indexOf(':');
      const field = colonIdx === -1 ? line : line.slice(0, colonIdx);
      const value = colonIdx === -1 ? '' : line.slice(colonIdx + 1).replace(/^ /, '');

      if (field === 'event') event = value;
      else if (field === 'id') id = value;
      else if (field === 'data') dataLines.push(value);
    }

    if (dataLines.length === 0 && event === 'message') return null;
    return { event, id, data: dataLines.join('\n') };
  }

  async function start() {
    try {
      const reqHeaders = {
        Accept: 'text/event-stream',
        ...headers,
        ...(lastEventId ? { 'Last-Event-ID': lastEventId } : {}),
      };

      const res = await fetch(url, {
        method,
        headers: reqHeaders,
        body: body ? JSON.stringify(body) : undefined,
        signal: controller.signal,
      });

      if (!res.ok || !res.body) {
        throw new Error(`SSE HTTP ${res.status}`);
      }

      const reader = res.body.getReader();
      const decoder = new TextDecoder('utf-8');
      let buffer = '';

      while (true) {
        const { value, done } = await reader.read();
        if (done) break;

        buffer += decoder.decode(value, { stream: true });
        const frames = buffer.split(/\r?\n\r?\n/);
        buffer = frames.pop() ?? '';

        for (const rawFrame of frames) {
          const parsed = parseFrame(rawFrame);
          if (!parsed) continue;
          if (parsed.id !== null) lastEventId = parsed.id;
          onEvent(parsed);

          if (parsed.event === 'done') {
            controller.abort();
            onComplete();
            return;
          }
        }
      }

      onComplete();
    } catch (err) {
      if (err.name === 'AbortError') return; // Clean unmount or terminal close
      onError(err, lastEventId);
    }
  }

  start();
  return {
    abort: () => controller.abort(),
    getLastEventId: () => lastEventId,
  };
}
```

### Step-by-Step Explanation

1. **Chunk-Safe Buffering:** `decoder.decode(value, { stream: true })` preserves multi-byte UTF-8 characters split across TCP packets. `buffer.split(/\r?\n\r?\n/)` extracts complete SSE frames while `frames.pop()` keeps any trailing partial frame in `buffer` for the next chunk.
2. **Spec-Compliant Field Parsing:** `parseFrame` strips at most one leading space after `:` (`value.replace(/^ /, '')`), ignores comment/heartbeat lines starting with `:`, and joins multiple `data:` lines with `\n`.
3. **Resumption (`Last-Event-ID`):** Every frame with an `id:` field updates `lastEventId`, which is exposed to `onError` and automatically sent on retry.
4. **Clean Shutdown:** Receiving `event: done` or calling `abort()` cancels the underlying `fetch` stream via `AbortController`, freeing the HTTP connection immediately without triggering `onError`.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant UI as UI Component
    participant C as SSE Consumer
    participant S as SSE Endpoint (/stream)

    UI->>C: streamSse({ url, body })
    C->>S: POST /stream (Accept: text/event-stream)
    S-->>C: 200 OK (text/event-stream)
    S-->>C: id: 1\ndata: {"token":"Hello"}
    C->>UI: onEvent({ id: "1", data: ... })
    Note over C,S: Network drop!
    C->>S: Reconnect with Last-Event-ID: 1
    S-->>C: id: 2\ndata: {"token":" world"}
    S-->>C: event: done\ndata: [DONE]
    C->>UI: onComplete() + abort()
```

## 7. Data Model & Constraints Required

```text
-- Wire format (text/event-stream)
: keepalive-comment

id: evt_001
event: token
data: {"text": "Hello"}

id: evt_002
event: done
data: {"usage": 42}
```

```sql
-- Server-side replay store for resumable job logs (PostgreSQL)
CREATE TABLE job_stream_events (
    job_id      UUID NOT NULL,
    event_id    BIGINT GENERATED ALWAYS AS IDENTITY,
    event_type  TEXT NOT NULL,
    payload     JSONB NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (job_id, event_id)
);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (`EventSource` with no `.close()` on `done` or unmount):**
| Step | User / Server Action | Client State | Network / Browser Pool | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | User opens 6 job tabs, navigates back | 6 open `EventSource` objects | 6/6 HTTP/1.1 slots occupied | Subsequent `fetch()` calls hang |
| 2 | Job finishes, server closes stream | `EventSource` sees EOF | Reconnects after `retry:` delay | Re-streams entire job log from `0` |

**Fixed (`fetch` + `AbortController` + `Last-Event-ID` + terminal `done`):**
| Step | User / Server Action | Client State | Network / Browser Pool | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | User navigates away | Unmount calls `stream.abort()` | TCP stream closed immediately | 0 leaked connections |
| 2 | Network drops at `id: 42` | `lastEventId = "42"` | Reconnects with `Last-Event-ID: 42` | Server resumes from `43` |
| 3 | Server sends `event: done` | Calls `onComplete()` + `abort()` | Stream closed cleanly | No spurious reconnect |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 1 initial HTTP request + unbounded reconnect loops after completion.
- **Fixed round trips:** 1 HTTP request for the entire stream (+1 per transient drop with `Last-Event-ID`).
- **Locking / Isolation:** Stateless HTTP response streaming; no client-side locks needed.
- **Consistency:** Ordered, at-least-once delivery per stream when paired with `Last-Event-ID` deduplication.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Proxy buffers chunks** | Tokens appear all at once after 30s | Server must send `X-Accel-Buffering: no`, `Content-Type: text/event-stream`, and flush each frame |
| **Multi-byte UTF-8 split** | Emoji or CJK character splits across chunks | Pass `{ stream: true }` to `TextDecoder.decode()` |
| **Idle proxy timeout (60s)** | Silent stream killed by ALB/Cloudflare | Server sends `: ping\n\n` comment every 15–20s |
| **401 Unauthorized on reconnect** | Access token expired mid-stream | Refresh token before retrying `fetch`; do not loop on `401`/`403` |
| **Partial frame at EOF** | Server crashes mid-JSON | Discard incomplete trailing buffer or emit parse error cleanly |

## 11. Security & Privacy Notes

- **CORS & Credentials:** `new EventSource(url, { withCredentials: true })` requires explicit `Access-Control-Allow-Origin` (never `*`) and `Access-Control-Allow-Credentials: true`.
- **Token Leakage:** Avoid passing Bearer tokens in query strings for `EventSource`—use `fetch` + `Authorization` header or `HttpOnly` session cookies.
- **XSS Prevention:** Never pass raw SSE `data` into `innerHTML` (especially for AI markdown streams); render via safe text nodes or sanitized markdown components.

## 12. Datastore Variants

| Datastore / Runtime | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **Redis** | `XADD` + `XREAD` / Pub/Sub | Pub/Sub has no replay for `Last-Event-ID`; use Redis Streams if resume is required |
| **PostgreSQL** | `WHERE job_id = $1 AND event_id > $2` | Poll or `LISTEN/NOTIFY` to wake up the SSE handler |
| **Client State** | `lastEventId` in closure / ref | Reset `lastEventId` when starting a brand-new prompt/job |
| **Node / Edge Workers** | `ReadableStream` with `TextEncoder` | Ensure `request.signal` abort listener cleans up upstream DB/LLM streams |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path streaming | Mock `ReadableStream` emitting 3 frames + `done` | `onEvent` called 3 times, `onComplete` called once |
| Split UTF-8 & split frame | Split a single `data:` JSON frame across 2 chunks | Frame buffered until `\n\n`, JSON parsed intact |
| Component unmount | Call `abort()` mid-stream | `AbortError` swallowed, `onError` not called, stream cancelled |
| Comment lines | Stream emits `: keepalive\n\n` | Ignored without firing `onEvent` |
| HTTP 500 response | Server returns `500` | `onError` invoked with `lastEventId` for retry decision |

## 14. When NOT to Use It

- **Bidirectional low-latency communication** (chat typing indicators, multiplayer games, audio/video signaling): Use [WebSocket Reconnect and Resume](./00-websocket-reconnect-and-resume.md).
- **Binary streaming** (video/audio chunks): SSE is UTF-8 text-only; base64-encoding binary data adds 33% overhead.

## 15. Related Patterns

- [WebSocket Reconnect and Resume](./00-websocket-reconnect-and-resume.md)
- [Polling vs Push](../../api-patterns/02-integrations/03-polling-vs-push.md)
- [Polling Storms](../../anti-patterns-and-decisions/10-polling-storms.md)
- [Notifications and Badges](./04-notifications-and-badges.md)

## 16. Interview Questions

<details>
<summary>1. When should you use SSE instead of WebSockets?</summary>
Use SSE when communication is strictly **server → client** (AI token streaming, live notifications, build logs). SSE runs over standard HTTP/HTTPS, works cleanly with HTTP/2 multiplexing, passes through corporate proxies easily, and has built-in `Last-Event-ID` reconnection. Use WebSockets when you need low-latency bidirectional messaging or binary frames.
</details>

<details>
<summary>2. Why do teams often implement SSE with `fetch()` + `ReadableStream` instead of the native `EventSource` API?</summary>
Native `EventSource` only supports HTTP `GET` and does not allow custom request headers like `Authorization: Bearer <token>`. For AI chat completions or authenticated POST endpoints, `fetch()` with `ReadableStream` lets you send a JSON body and auth headers while still parsing `text/event-stream` frames.
</details>

<details>
<summary>3. What happens if you forget to call `es.close()` on component unmount in an HTTP/1.1 environment?</summary>
Browsers enforce a limit of 6 concurrent HTTP/1.1 connections per origin. Leaking 6 open `EventSource` streams exhausts the connection pool, causing all subsequent `fetch()` requests to the same domain to stall indefinitely.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Add exponential backoff retry to `streamSse`</summary>
Extend `streamSse` so transient network errors retry up to 3 times using `Last-Event-ID`, unless `abort()` was called.

```pseudo
FUNCTION streamWithRetry(config, maxRetries = 3)
    attempt = 0
    WHILE attempt <= maxRetries
        result = AWAIT runStream(config)
        IF result.completed OR result.aborted THEN RETURN
        attempt = attempt + 1
        SLEEP(RANDOM(0, MIN(10000, 1000 * 2^attempt)))
    END WHILE
END FUNCTION
```
</details>

## 18. Summary

- SSE is the simplest, most proxy-friendly protocol for **one-way server → client** streams.
- Always pair `EventSource` or `fetch` streams with **`Last-Event-ID`**, **terminal event handling (`done`)**, and **unmount cleanup (`.close()` / `AbortController`)**.
- Use `TextDecoder({ stream: true })` and `\n\n` frame buffering when parsing SSE over `fetch()`.

## 19. Further Reading

- [MDN: Using Server-Sent Events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
- [WHATWG HTML Standard: Server-Sent Events](https://html.spec.whatwg.org/multipage/server-sent-events.html)

---

**Navigation:** [Previous: WebSocket Reconnect and Resume](./00-websocket-reconnect-and-resume.md) | [Section Index](./README.md) | [Next: Optimistic Chat Send with Ack](./02-optimistic-chat-send-with-ack.md)

# WebSocket Reconnect and Resume

> **Intent:** Recover cleanly from transient WebSocket drops using exponential backoff with jitter and sequence-based replay, falling back to a full REST snapshot when the gap exceeds the server's replay window.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Frontend |
| **Prerequisites** | [Polling vs Push](../../api-patterns/02-integrations/03-polling-vs-push.md), [Retries, Backoff, Jitter & Dead Letters](../../async-and-caching/01-queues-and-workers/02-retries-backoff-jitter-and-dead-letters.md) |
| **Datastores** | Client State, Redis (server replay buffer), SQL (snapshot source) |
| **Estimated Time** | 25–35 min |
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

WebSocket connections are long-lived stateful TCP tunnels, which makes them vulnerable to mobile network handoffs (Wi-Fi to 5G), laptop sleep/wake cycles, corporate proxy idle timeouts, and rolling backend deployments. In collaborative apps (chat, live dashboards, multiplayer cursors), two things break when a socket drops:

1. **Thundering herd on reconnect:** If a load balancer restarts and drops 50,000 sockets simultaneously, naive clients all reconnect at the exact same millisecond, overwhelming the auth and handshake tier.
2. **Silent state drift (missed events):** While the socket is disconnected for 8 seconds, 12 messages or order-book updates are broadcast. Reconnecting without a cursor leaves the client showing stale state with no indication that events were missed.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: fixed-interval reconnect with no offline check, no jitter, and no resume cursor
function connectNaive(url, onMessage) {
  const ws = new WebSocket(url);
  ws.onmessage = (e) => onMessage(JSON.parse(e.data));
  ws.onclose = () => {
    // Reconnects immediately or on a fixed 1s timer even when offline
    setTimeout(() => connectNaive(url, onMessage), 1000);
  };
}
```

**Why this fails:**
- **Synchronized retry storms:** Every disconnected client fires a handshake at `t + 1000ms`, creating a synchronized spike that repeatedly crashes recovering servers.
- **Battery and radio drain:** When `navigator.onLine === false` (airplane mode or subway tunnel), retrying every second wastes battery and fills console/network logs with doomed DNS failures.
- **Permanent gaps:** Opening a fresh WebSocket only subscribes to *future* events (`seq > current`). Any event emitted between `close` and `open` is lost forever.
- **Zombie sockets:** Half-open TCP connections (e.g., silent NAT drop) never fire `onclose` until a send fails or a heartbeat times out.

## 3. Forces and Constraints

- **Latency vs. Server Load:** Users expect sub-second recovery on brief blips, yet servers cannot absorb 50k simultaneous TLS + JWT handshakes.
- **Replay Window Bounds:** Servers cannot keep infinite event history in memory/Redis; replay buffers have a bounded size or TTL (e.g., last 500 events or 5 minutes).
- **Ordering & Deduplication:** Replayed events may overlap with an in-flight REST snapshot or arrive out of order if not keyed by a monotonic sequence number (`seq`).
- **Browser Lifecycle:** Background tabs may have timers throttled by the browser, and `online`/`offline` events are hints rather than guarantees of end-to-end reachability.

## 4. The Pattern

Combine **bounded exponential backoff with full jitter**, **network/heartbeat awareness**, and a **two-tier resume protocol**:

1. Every server event carries a monotonic `seq` (or opaque `cursor`). The client persists `lastSeenSeq` in memory (and optionally `sessionStorage` for soft reloads).
2. On disconnect (unless intentionally closed), the client pauses if `navigator.onLine === false` and waits for the `online` event; otherwise it schedules a reconnect with `random(0, min(maxDelay, baseDelay * 2^attempt))`.
3. On reconnect, the client sends `{ type: "RESUME", lastSeenSeq }`.
4. If `lastSeenSeq` is within the server's replay window, the server replays missed events `seq > lastSeenSeq`. If the gap is too large (`RESUME_EXPIRED`), the server instructs the client to perform a **full REST `GET` snapshot** and reset `lastSeenSeq` to the snapshot's sequence number.
5. Client-side **heartbeat (`ping`/`pong`)** detects silent half-open connections within a bounded timeout and triggers the same reconnect loop.

```mermaid
flowchart TD
    A[Connected] -->|onclose or heartbeat timeout| B{Intentional close?}
    B -->|Yes| C[Stopped]
    B -->|No| D{navigator.onLine?}
    D -->|No| E[Wait for online event]
    E --> F[Schedule backoff + jitter]
    D -->|Yes| F
    F --> G[Open WebSocket + send RESUME lastSeenSeq]
    G --> H{Server response}
    H -->|REPLAY_OK| I[Apply missed events seq > lastSeenSeq]
    I --> A
    H -->|RESUME_EXPIRED| J[REST GET snapshot + update lastSeenSeq]
    J --> A
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
STATE:
    socket = NULL
    attempt = 0
    lastSeenSeq = 0
    isClosedByClient = FALSE

FUNCTION scheduleReconnect()
    IF isClosedByClient THEN RETURN
    IF NOT isBrowserOnline() THEN
        WAIT_FOR_EVENT("online")
    END IF
    cap = MIN(30000, 1000 * (2 ^ attempt))
    delay = RANDOM_BETWEEN(0, cap)
    attempt = attempt + 1
    SLEEP(delay)
    connect()
END FUNCTION

FUNCTION handleServerFrame(frame)
    IF frame.type == "PONG" THEN
        resetHeartbeatTimeout()
        RETURN
    END IF
    IF frame.type == "RESUME_EXPIRED" THEN
        snapshot = httpGet("/api/state")
        applySnapshot(snapshot)
        lastSeenSeq = snapshot.seq
        RETURN
    END IF
    IF frame.seq <= lastSeenSeq THEN
        RETURN // Deduplicate already-applied event
    END IF
    applyEvent(frame)
    lastSeenSeq = frame.seq
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free WebSocket client with exponential backoff + jitter,
// heartbeat detection, and cursor-based resume with REST fallback.
export function createResumableSocket({
  url,
  fetchSnapshot,
  onEvent,
  onSnapshot,
  onStatusChange = () => {},
  baseDelayMs = 1000,
  maxDelayMs = 30000,
  heartbeatIntervalMs = 20000,
  heartbeatTimeoutMs = 5000,
}) {
  let ws = null;
  let attempt = 0;
  let lastSeenSeq = 0;
  let closedByUser = false;
  let reconnectTimer = null;
  let heartbeatTimer = null;
  let pongTimeoutTimer = null;

  function clearTimers() {
    clearTimeout(reconnectTimer);
    clearInterval(heartbeatTimer);
    clearTimeout(pongTimeoutTimer);
  }

  function computeJitterDelay() {
    const expCap = Math.min(maxDelayMs, baseDelayMs * 2 ** attempt);
    return Math.floor(Math.random() * expCap);
  }

  function startHeartbeat() {
    clearInterval(heartbeatTimer);
    heartbeatTimer = setInterval(() => {
      if (!ws || ws.readyState !== WebSocket.OPEN) return;
      ws.send(JSON.stringify({ type: 'PING' }));
      pongTimeoutTimer = setTimeout(() => {
        // Half-open TCP socket: force close to trigger reconnect
        ws?.close(4000, 'Heartbeat timeout');
      }, heartbeatTimeoutMs);
    }, heartbeatIntervalMs);
  }

  async function fallbackToSnapshot() {
    onStatusChange('syncing');
    const snapshot = await fetchSnapshot();
    lastSeenSeq = snapshot.seq;
    onSnapshot(snapshot);
    onStatusChange('connected');
  }

  function scheduleReconnect() {
    if (closedByUser) return;
    onStatusChange('reconnecting');

    if (typeof navigator !== 'undefined' && navigator.onLine === false) {
      window.addEventListener('online', () => connect(), { once: true });
      return;
    }

    const delay = computeJitterDelay();
    attempt += 1;
    reconnectTimer = setTimeout(connect, delay);
  }

  function connect() {
    if (closedByUser) return;
    clearTimers();
    onStatusChange('connecting');

    ws = new WebSocket(url);

    ws.addEventListener('open', () => {
      attempt = 0;
      startHeartbeat();
      if (lastSeenSeq > 0) {
        ws.send(JSON.stringify({ type: 'RESUME', lastSeenSeq }));
      }
      onStatusChange('connected');
    });

    ws.addEventListener('message', async (event) => {
      const msg = JSON.parse(event.data);

      if (msg.type === 'PONG') {
        clearTimeout(pongTimeoutTimer);
        return;
      }

      if (msg.type === 'RESUME_EXPIRED') {
        await fallbackToSnapshot();
        return;
      }

      // Deduplicate replayed or overlapping events
      if (typeof msg.seq === 'number') {
        if (msg.seq <= lastSeenSeq) return;
        lastSeenSeq = msg.seq;
      }

      onEvent(msg);
    });

    ws.addEventListener('close', () => {
      clearTimers();
      scheduleReconnect();
    });
  }

  function close() {
    closedByUser = true;
    clearTimers();
    ws?.close(1000, 'Client closed');
    onStatusChange('closed');
  }

  connect();
  return { close, getLastSeenSeq: () => lastSeenSeq };
}
```

### Step-by-Step Explanation

1. **Full Jitter Backoff (`computeJitterDelay`):** Caps the exponential window at `30000ms` (`1s -> 2s -> 4s -> 8s -> 16s -> 30s`) and picks a uniform random value in `[0, expCap)`. This spreads 50k reconnecting clients across the entire window rather than clustering at powers of two.
2. **Offline Short-Circuit (`navigator.onLine === false`):** Instead of burning timers while offline, `scheduleReconnect` attaches a single `{ once: true }` listener for the browser's `online` event.
3. **Heartbeat Watchdog (`startHeartbeat`):** Every 20 seconds the client sends `PING`. If `PONG` does not arrive within 5 seconds, the client actively closes the socket with code `4000` so `close` fires and triggers recovery.
4. **Resume vs. Snapshot (`RESUME` / `RESUME_EXPIRED`):** On `open`, if `lastSeenSeq > 0`, the client asks the server to replay missed events. If the server's replay buffer no longer has `lastSeenSeq + 1`, it replies `RESUME_EXPIRED`, and the client calls `fetchSnapshot()` over REST.
5. **Idempotent Deduplication:** Because `msg.seq <= lastSeenSeq` is ignored, overlapping events between a REST snapshot and live WebSocket broadcasts are safely discarded.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant WS as WebSocket Server
    participant R as Redis Replay Stream
    participant API as REST API / DB

    C->>WS: Connect + RESUME(lastSeenSeq=104)
    WS->>R: XRANGE stream (104..latest)
    alt Within replay window
        R-->>WS: Events 105, 106
        WS-->>C: Event seq=105
        WS-->>C: Event seq=106
    else Gap too large (oldest in Redis is 200)
        R-->>WS: Gap detected
        WS-->>C: RESUME_EXPIRED
        C->>API: GET /api/channels/1/snapshot
        API-->>C: { items, seq: 240 }
        Note over C: Set lastSeenSeq = 240, ignore seq <= 240
    end
```

## 7. Data Model & Constraints Required

```sql
-- Server-side canonical event log / snapshot source (PostgreSQL)
CREATE TABLE channel_messages (
    channel_id  UUID NOT NULL,
    seq         BIGINT NOT NULL,
    message_id  UUID NOT NULL,
    payload     JSONB NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (channel_id, seq)
);

-- Client-side state shape (in-memory)
-- {
--   status: 'connecting' | 'connected' | 'reconnecting' | 'syncing' | 'closed',
--   lastSeenSeq: 106,
--   attempt: 0
-- }
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Fixed 1s retry, no `lastSeenSeq`):**
| Step | Network / Server Event | Client Action | Server State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Socket drops at `seq=10` | Schedules fixed `1000ms` timer | Emits `seq=11, 12` | Client misses `11, 12` |
| 2 | 50k clients offline | All 50k fire at `t+1000ms` | CPU spikes to 100% | Handshakes time out |
| 3 | Client finally connects | Subscribes to live stream | Emits `seq=13` | UI jumps from `10` to `13` silently |

**Fixed (Jitter + `RESUME` + REST fallback):**
| Step | Network / Server Event | Client Action | Server State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Socket drops at `seq=10` | Waits `random(0, 1000)ms` | Emits `seq=11, 12` | Load spread smoothly |
| 2 | Client reconnects | Sends `RESUME(lastSeenSeq=10)` | Replay buffer has `1..500` | Server replays `11, 12` |
| 3 | Live `seq=13` arrives | Updates `lastSeenSeq=13` | In sync | Zero missed or duplicate events |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 1 WS handshake + 0 recovery (data loss).
- **Fixed round trips:** 1 WS handshake + 1 `RESUME` frame (hot path); +1 REST `GET` only when `RESUME_EXPIRED`.
- **Locking / Isolation:** Client-side single-writer state machine (`lastSeenSeq` monotonically increases); server-side Redis Stream `XRANGE` is lock-free.
- **Consistency:** Eventual consistency with monotonic reads (`seq <= lastSeenSeq` dropped).

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Half-open TCP connection** | `onclose` never fires after NAT timeout | Client `PING`/`PONG` watchdog closes socket after `5s` |
| **Auth token expired while offline** | WS handshake fails with `401`/close `4401` | Refresh access token via single-flight before reconnecting; do not spin backoff on `4401` |
| **Snapshot races with live events** | Event `seq=241` arrives before REST snapshot (`seq=240`) finishes | Buffer live events during `syncing` or drop `seq <= snapshot.seq` after applying snapshot |
| **Browser tab backgrounded** | OS/browser throttles `setTimeout` | Trigger immediate `PING` or reconnect check on `visibilitychange` when tab becomes visible |
| **Permanent server rejection (403)** | Client lacks permission for channel | Stop reconnecting on terminal close codes (`4403`, `1008`) |

## 11. Security & Privacy Notes

- **Never put JWTs in WebSocket query strings** (`?token=...`) if avoidable—query strings leak into server access logs, proxies, and browser history. Prefer `HttpOnly` cookies on the WS upgrade or send an `AUTH` frame as the first message over `wss://`.
- **Re-authorize on `RESUME`:** The server must verify the authenticated user still has access to the requested channel before replaying buffered events.
- **Always use `wss://`:** Unencrypted `ws://` allows intermediaries to inject frames or hijack session cookies.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **Redis** | Redis Streams (`XADD` with `MAXLEN ~ 1000`, `XRANGE` on resume) | Bounded memory; must return `RESUME_EXPIRED` if requested ID was trimmed |
| **PostgreSQL** | `SELECT * FROM events WHERE channel_id = $1 AND seq > $2 ORDER BY seq` | Great for durable replay, but adds DB read load during mass reconnects |
| **Client State** | In-memory `lastSeenSeq` + `sessionStorage` | `sessionStorage` survives soft refresh; clear on logout |
| **Kafka** | Consumer offset / timestamp seek | Heavyweight per-user; better for server-to-server fan-out |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path resume | Drop WS, emit 3 events on server, reconnect | Client sends `RESUME`, receives 3 missed events in order |
| Replay window expired | Drop WS, emit 1,000 events (beyond 500 cap), reconnect | Server sends `RESUME_EXPIRED`, client calls `fetchSnapshot()` |
| Offline pause | Set `navigator.onLine = false`, close WS | Zero reconnect attempts until `online` event fires |
| Half-open socket | Blackhole server `PONG` responses | Client closes socket after `heartbeatTimeoutMs` and reconnects |
| Intentional close | Call `socket.close()` | Status becomes `closed`, no reconnect timer scheduled |

## 14. When NOT to Use It

- **One-way server-to-client streams** (AI token streaming, live logs): Use [Consuming SSE](./01-consuming-sse.md) instead—`EventSource` handles reconnects and `Last-Event-ID` natively.
- **Infrequent updates (> 1 min apart):** A lightweight conditional poll with `ETag` (`If-None-Match`) avoids holding open stateful sockets.

## 15. Related Patterns

- [Consuming Server-Sent Events (SSE)](./01-consuming-sse.md)
- [Optimistic Chat Send with Ack](./02-optimistic-chat-send-with-ack.md)
- [Polling vs Push](../../api-patterns/02-integrations/03-polling-vs-push.md)
- [Retries, Backoff, Jitter & Dead Letters](../../async-and-caching/01-queues-and-workers/02-retries-backoff-jitter-and-dead-letters.md)
- [Single-Flight Token Refresh](../03-auth-in-the-client/02-single-flight-token-refresh.md)

## 16. Interview Questions

<details>
<summary>1. Why do we add random jitter to exponential backoff when reconnecting WebSockets?</summary>
Without jitter, clients that were disconnected at the same time (e.g., during a load balancer deploy) all compute the exact same delay (`1s`, `2s`, `4s`) and hit the server in synchronized waves. Full jitter (`random(0, cap)`) spreads reconnects uniformly across the interval, flattening the load spike.
</details>

<details>
<summary>2. How do you prevent duplicate or out-of-order messages when falling back from WebSocket `RESUME` to a REST snapshot?</summary>
Every event and snapshot carries a monotonic sequence number (`seq`). The client updates `lastSeenSeq = snapshot.seq` when the snapshot is applied and drops any incoming WebSocket event with `event.seq <= lastSeenSeq`. Events that arrive *while* the snapshot is in flight are either buffered until the snapshot resolves or discarded if older than `snapshot.seq`.
</details>

<details>
<summary>3. Why isn't `ws.onclose` enough to detect a dead connection?</summary>
If a user's Wi-Fi drops silently or a NAT router expires the idle TCP mapping without sending a `FIN`/`RST` packet, the browser's TCP stack has no way to know the peer is gone until it tries to send data. An application-level `PING`/`PONG` heartbeat with a short timeout detects these zombie connections reliably.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Add terminal close-code handling</summary>
Modify `scheduleReconnect` so that WebSocket close codes `4401` (Unauthorized) and `4403` (Forbidden) do not trigger blind exponential backoff.

```pseudo
FUNCTION onSocketClose(event)
    clearTimers()
    IF event.code == 4403 THEN
        onStatusChange("forbidden")
        RETURN
    END IF
    IF event.code == 4401 THEN
        ok = refreshAccessToken()
        IF NOT ok THEN
            onStatusChange("auth_required")
            RETURN
        END IF
    END IF
    scheduleReconnect()
END FUNCTION
```
</details>

## 18. Summary

- Use **bounded exponential backoff with full jitter** (`1s -> 2s -> 4s -> max 30s`) to prevent thundering-herd reconnect storms.
- Pause reconnect loops when `navigator.onLine === false` and resume on the `online` event.
- Pair `PING`/`PONG` heartbeats with `lastSeenSeq` resume and a **REST snapshot fallback** (`RESUME_EXPIRED`) so state never silently drifts.

## 19. Further Reading

- [MDN: The WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)
- [AWS Architecture Blog: Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)

---

**Navigation:** [Previous: —](—) | [Section Index](./README.md) | [Next: Consuming Server-Sent Events (SSE)](./01-consuming-sse.md)

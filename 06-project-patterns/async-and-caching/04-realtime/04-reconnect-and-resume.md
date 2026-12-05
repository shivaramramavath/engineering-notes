# Reconnect and Resume

> **Intent:** Recover seamlessly from dropped WebSocket/SSE connections without silent gaps or gateway OOMs by having clients send `lastSeenSeq` (or SSE `Last-Event-ID`) with jittered backoff, while the server either replays a bounded window from Redis Streams/DB or instructs the client to perform a fresh REST snapshot sync.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both |
| **Prerequisites** | [Delivery Acknowledgement and Ordering](./03-delivery-acknowledgement-and-ordering.md), [Fan-Out and Pub/Sub](./01-fan-out-and-pubsub.md) |
| **Datastores** | Redis Streams, SQL (PostgreSQL/MySQL/SQLite), Client State |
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
Long-lived WebSocket and SSE connections drop constantly in the real world: users walk into elevators, switch from Wi-Fi to 5G, close laptop lids, or get disconnected during a rolling gateway deploy. Because Redis Pub/Sub is fire-and-forget, any event published during those disconnected seconds or minutes is never delivered to the offline socket.

When the client reconnects, two things go wrong if resume isn't designed carefully:
- If the client simply re-subscribes, it silently misses every message sent while offline.
- If the server tries to replay *all* missed events over the socket unconditionally, a user returning after a 3-day weekend in a busy channel triggers a 50,000-message replay that OOMs the gateway and freezes the browser.
- If a gateway pod restarts and 20,000 clients reconnect at the exact same millisecond, they create a thundering herd against your auth and database tiers.

## 2. The Naive Approach (and Why It Fails)
```js
// Naive: immediate reconnect with zero backoff and unbounded replay
ws.onclose = () => {
  setTimeout(() => reconnect(lastSeenSeq), 100); // Thundering herd!
};

// Server:
socket.on("resume", async ({ channelId, lastSeenSeq }) => {
  // Unbounded query! Could return 100,000 rows if user was offline for days
  const missed = await db.query(
    "SELECT * FROM messages WHERE channel_id = $1 AND seq > $2 ORDER BY seq ASC",
    [channelId, lastSeenSeq]
  );
  for (const msg of missed) socket.send(JSON.stringify(msg));
});
```
Why this fails:
- **Unbounded replay OOM:** Fetching and serializing tens of thousands of missed messages per reconnecting socket spikes database CPU, gateway heap, and WebSocket send buffers.
- **Thundering herd on deploy:** Fixed 100ms reconnect timers synchronize all dropped clients into a simultaneous spike that crashes restarting pods.
- **Live-vs-replay race:** Events arriving via Pub/Sub *while* the DB replay query is running can arrive out of order or be missed unless the client deduplicates by `seq`/`serverId`.

## 3. Forces and Constraints
- **Bounded Memory & Latency:** Replay queries must have a strict upper bound (e.g., `MAX_REPLAY = 200` events).
- **Clean Fallback for Stale Clients:** Clients that are too far behind (`latestSeq - lastSeenSeq > MAX_REPLAY`, or `lastSeenSeq` evicted from the Redis Stream) must be told to reset via a paginated REST snapshot.
- **Thundering Herd Protection:** Reconnects must use exponential backoff with full jitter.
- **Seamless Overlap:** Replaying `[lastSeenSeq + 1 .. latestSeq]` while subscribing to live Pub/Sub can produce brief overlaps—clients must deduplicate using [Delivery Acknowledgement and Ordering](./03-delivery-acknowledgement-and-ordering.md).

## 4. The Pattern
Implement a **two-tier resume protocol** driven by `lastSeenSeq` (or SSE `Last-Event-ID`):
1. **Jittered Reconnect:** On disconnect, the client waits `random(0, min(maxDelay, baseDelay * 2^attempt))` before reconnecting and sends `{ channelId, lastSeenSeq }` (or `Last-Event-ID` header for SSE).
2. **Bounded Replay Check:** Server fetches `latestSeq` and `oldestReplayableSeq`:
   - If `lastSeenSeq >= latestSeq`: return `{ mode: "up_to_date", latestSeq }`.
   - If `latestSeq - lastSeenSeq <= MAX_REPLAY` and `lastSeenSeq >= oldestReplayableSeq`: replay `[lastSeenSeq + 1 .. latestSeq]` from the bounded Redis Stream or indexed DB query, then attach to live Pub/Sub.
   - Otherwise: return `{ mode: "snapshot_required", latestSeq }`. The client fetches the latest page via `GET /channels/:id/messages?limit=50`, replaces its local state, and updates `lastSeenSeq = latestSeq`.

```mermaid
flowchart TD
    Drop["Connection Drops"] --> Backoff["Client: Exponential Backoff\n+ Full Jitter"]
    Backoff --> Reconn["Send lastSeenSeq\n(or SSE Last-Event-ID)"]
    Reconn --> Check{"latestSeq - lastSeenSeq\n<= MAX_REPLAY?"}
    Check -- "Yes (0 gap)" --> Live["mode: up_to_date\nAttach to Pub/Sub"]
    Check -- "Yes (small gap)" --> Replay["mode: replay\nSend bounded events\n+ Attach to Pub/Sub"]
    Check -- "No (too far behind)" --> Snap["mode: snapshot_required\nClient fetches REST snapshot\n& resets lastSeenSeq"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
INTERFACE ReplayStorePort
    FUNCTION getChannelBounds(channelId) -> { latestSeq, oldestReplayableSeq }
    FUNCTION fetchEventsAfter(channelId, lastSeenSeq, limit) -> List<Event>
END INTERFACE

FUNCTION handleResume(store, channelId, lastSeenSeq, maxReplay)
    bounds = store.getChannelBounds(channelId)

    IF lastSeenSeq >= bounds.latestSeq THEN
        RETURN { mode: "up_to_date", latestSeq: bounds.latestSeq, events: [] }
    END IF

    gap = bounds.latestSeq - lastSeenSeq
    IF gap > maxReplay OR lastSeenSeq < bounds.oldestReplayableSeq THEN
        RETURN { mode: "snapshot_required", latestSeq: bounds.latestSeq, events: [] }
    END IF

    events = store.fetchEventsAfter(channelId, lastSeenSeq, maxReplay)
    RETURN { mode: "replay", latestSeq: bounds.latestSeq, events: events }
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free Server Resume Coordinator & Client Jittered Backoff (ES2024+)

export class ResumeCoordinator {
  #replayStore;
  #maxReplay;

  constructor(replayStorePort, { maxReplay = 200 } = {}) {
    this.#replayStore = replayStorePort;
    this.#maxReplay = maxReplay;
  }

  async resume(channelId, lastSeenSeq) {
    if (!Number.isInteger(lastSeenSeq) || lastSeenSeq < 0) {
      throw new Error("Invalid lastSeenSeq");
    }

    const { latestSeq, oldestReplayableSeq } =
      await this.#replayStore.getChannelBounds(channelId);

    if (lastSeenSeq >= latestSeq) {
      return { mode: "up_to_date", latestSeq, events: [] };
    }

    const gap = latestSeq - lastSeenSeq;
    if (gap > this.#maxReplay || lastSeenSeq < oldestReplayableSeq) {
      return { mode: "snapshot_required", latestSeq, events: [] };
    }

    const events = await this.#replayStore.fetchEventsAfter(
      channelId,
      lastSeenSeq,
      this.#maxReplay
    );

    return { mode: "replay", latestSeq, events };
  }
}

// Client-side full-jitter exponential backoff calculator
export function computeReconnectDelayMs(attempt, { baseMs = 500, maxMs = 30000 } = {}) {
  const exponential = Math.min(maxMs, baseMs * 2 ** Math.min(attempt, 10));
  return Math.floor(Math.random() * exponential);
}
```

### Step-by-Step Explanation
1. **Input validation:** `ResumeCoordinator.resume()` rejects negative or non-integer `lastSeenSeq` values before touching any datastore.
2. **Fast path (`up_to_date`):** If `lastSeenSeq >= latestSeq`, no replay query is executed at all.
3. **Bounded window check:** If `gap > maxReplay` or the requested sequence has already been trimmed from the Redis Stream (`lastSeenSeq < oldestReplayableSeq`), the server immediately returns `snapshot_required` instead of running an expensive query.
4. **Bounded replay:** `fetchEventsAfter()` pulls at most `maxReplay` (200) events in order, keeping memory and latency predictable.
5. **Full-jitter backoff:** `computeReconnectDelayMs()` spreads 20,000 simultaneously dropped clients uniformly across `[0, exponential]` milliseconds, preventing reconnect storms.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant GW as Gateway
    participant Stream as Redis Stream / DB
    participant REST as REST API

    Note over C,GW: Case A: Short 15s disconnect (gap = 4 <= 200)
    C->>GW: resume(channel=42, lastSeenSeq=104)
    GW->>Stream: Subscribe live channel:42 + query > 104 (LIMIT 200)
    Stream-->>GW: Events [105, 106, 107, 108]
    GW-->>C: {mode: "replay", events: [105..108]}
    C->>C: Dedup by serverId/seq & advance lastSeenSeq=108

    Note over C,REST: Case B: Offline for 4 days (gap = 12,000 > 200)
    C->>GW: resume(channel=42, lastSeenSeq=108)
    GW->>Stream: getChannelBounds -> latest=12108
    GW-->>C: {mode: "snapshot_required", latestSeq: 12108}
    C->>REST: GET /channels/42/messages?limit=50
    REST-->>C: Latest 50 messages (12059..12108)
    C->>C: Replace local state, set lastSeenSeq=12108
```

## 7. Data Model & Constraints Required
Option A — **Bounded Redis Stream** (fast in-memory replay buffer per channel):
```redis
# Append event while capping stream to ~500 recent events
XADD stream:channel:42 MAXLEN ~ 500 * seq 108 payload "{\"serverId\":\"s99\",...}"

# Read events after a Stream ID (or filter by seq)
XRANGE stream:channel:42 (1733410000000-0 + COUNT 200
```
Option B — **SQL Index** (durable fallback using the `(channel_id, seq)` primary/unique key):
```sql
SELECT server_id, seq, sender_id, client_message_id, body, created_at
FROM messages
WHERE channel_id = $1 AND seq > $2
ORDER BY seq ASC
LIMIT 200;
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Unbounded replay + 100ms fixed reconnect):**
| Step | Scenario | Gateway Action | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | Pod restarts with 15k clients | All 15k reconnect in 100ms | **CPU 100%, auth/DB saturation** |
| 2 | User offline 5 days (`gap=50,000`) | `SELECT ... WHERE seq > 10` (no `LIMIT`) | **Gateway OOM / socket buffer blowup** |

**Fixed (Jittered backoff + bounded replay / snapshot fallback):**
| Step | Scenario | Gateway Action | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | Pod restarts with 15k clients | Clients spread across `0..30s` with jitter | **Smooth, steady reconnect curve** |
| 2 | User offline 15s (`gap=4`) | Replays 4 events (`LIMIT 200`) | **Zero missed messages** |
| 3 | User offline 5 days (`gap=50,000`) | Returns `{ mode: "snapshot_required" }` | **Client fetches 50 latest via REST; zero OOM** |

## 9. Round Trips, Locks & Consistency Level
- **Short disconnect:** 1 WebSocket `resume` round trip + 1 bounded `XRANGE` or indexed SQL `LIMIT 200` read (zero locks).
- **Long disconnect:** 1 `resume` check (`snapshot_required`) + 1 paginated REST `GET` snapshot.
- **Subscribe-before-replay ordering:** Always subscribe the socket to live Pub/Sub *before* (or atomically with) querying the replay buffer, then let the client deduplicate any overlap by `serverId`/`seq`—guaranteeing zero gaps in the boundary window.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Gap between replay and live Pub/Sub** | Event `seq=109` is published *after* the DB replay query finishes but *before* `SUBSCRIBE` completes | Always `SUBSCRIBE` to Pub/Sub **first**, buffer incoming live frames during replay, then flush replay + live frames through client deduplication |
| **SSE `Last-Event-ID` parsing** | Client sends `Last-Event-ID: 104` on HTTP `GET /stream` | Parse integer/stream ID server-side; if stale, emit an `event: snapshot_required` SSE frame so client triggers REST sync |
| **Client offline queue vs server resume** | Client has unsent local drafts when connection drops | Keep unsent `pendingByClientId` drafts separate from confirmed `lastSeenSeq`; flush drafts only *after* resume completes |
| **Infinite reconnect loop on `401`/`403`** | Expired JWT causes client to reconnect every few seconds forever | Do not auto-reconnect on terminal auth/permission close codes (`4001`, `4003`); refresh token first or prompt re-login |

## 11. Security & Privacy Notes
- **Re-authorize on every resume:** Never trust `lastSeenSeq` or `channelId` without verifying the user is *still* a member of `channelId`—they may have been removed from the room while offline!
- **Redact deleted messages on replay:** If a message at `seq=106` was deleted or tombstoned while the user was offline, replay must serve the tombstone (or omit the body), never leak deleted content.
- **Rate-limit reconnects:** Enforce per-user/per-IP connection rate limits at the edge so buggy or malicious clients stuck in a tight loop cannot exhaust file descriptors.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **Redis Streams** | `XADD stream:channel:<id> MAXLEN ~ 500` + `XRANGE` | `~` (approximate trimming) is `O(1)` amortized; ideal for fast recent-event replay |
| **PostgreSQL** | `WHERE channel_id = $1 AND seq > $2 ORDER BY seq ASC LIMIT 200` | Backed by `UNIQUE (channel_id, seq)` index; supports any retention window |
| **MySQL / SQLite** | Same indexed `WHERE channel_id = ? AND seq > ? ORDER BY seq ASC LIMIT 200` | Ensure composite index `(channel_id, seq)` is leading in `EXPLAIN` |
| **SSE (`EventSource`)** | Browser automatically sends `Last-Event-ID` header | Browser's built-in retry delay is fixed (usually ~3s) unless server sends `retry: <ms>`; use `fetch` + `ReadableStream` if you need custom jitter |
| **Client State** | Persist `lastSeenSeq` per channel in memory (or IndexedDB for offline-first) | Clear/reset `lastSeenSeq` when switching accounts or receiving `snapshot_required` |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Up-to-date resume | `lastSeenSeq == latestSeq` | Returns `{ mode: "up_to_date", events: [] }` |
| Bounded replay | `latestSeq - lastSeenSeq == 5 <= 200` | Returns `{ mode: "replay", events: [5 items] }` |
| Snapshot fallback | `latestSeq - lastSeenSeq == 500 > 200` | Returns `{ mode: "snapshot_required" }`, zero replay rows fetched |
| Trimmed stream fallback | `lastSeenSeq < oldestReplayableSeq` | Returns `{ mode: "snapshot_required" }` |
| Subscribe-before-replay | Publish `seq=109` mid-replay | Client deduplicates `seq=109` and renders `[105..109]` once |

## 14. When NOT to Use It
- **Stateless live tickers / sports scores / cursors:** If only the *current* state matters (e.g., latest stock price or mouse position), skip replay buffers—just push the latest snapshot immediately upon reconnect.
- **One-off `202` job status:** Use [Adaptive Polling](./00-polling-sse-or-websocket-decision.md) instead of maintaining replay streams.

## 15. Related Patterns
- [Delivery Acknowledgement and Ordering](./03-delivery-acknowledgement-and-ordering.md)
- [Fan-Out and Pub/Sub](./01-fan-out-and-pubsub.md)
- [Polling, SSE, or WebSocket Decision](./00-polling-sse-or-websocket-decision.md)
- [WebSocket Reconnect and Resume (Frontend)](../../frontend/04-realtime-and-media/00-websocket-reconnect-and-resume.md)

## 16. Interview Questions
1. **Why do we cap replay at a `MAX_REPLAY` threshold and fall back to a REST snapshot?**
<details>
<summary>Answer</summary>
Replaying unbounded history over a WebSocket/SSE stream after a multi-day disconnect can fetch tens of thousands of rows, exhausting gateway memory, saturating socket write buffers, and freezing the client UI. Capping replay (e.g. 200 events) bounds latency and memory; anything older triggers a standard paginated REST snapshot of the latest state.
</details>

2. **How do you avoid missing an event that is published *during* the replay query?**
<details>
<summary>Answer</summary>
Subscribe the reconnected socket to the Redis Pub/Sub channel **before** running the replay query, buffering any live frames that arrive while the replay query is in flight. Once replay finishes, flush the replay batch followed by the buffered live frames, relying on client-side deduplication by `serverId`/`seq` to eliminate any overlap.
</details>

3. **Why is full jitter essential in WebSocket reconnect backoff?**
<details>
<summary>Answer</summary>
Without jitter, deterministic exponential backoff (e.g., 1s, 2s, 4s) still causes clients that disconnected together during a pod restart or network blip to reconnect in synchronized waves. Full jitter (`random(0, exponentialCap)`) spreads reconnect load evenly across the entire window.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Implement subscribe-before-replay buffering on the gateway</summary>
```pseudo
FUNCTION attachAndResume(socket, pubsub, replayStore, channelId, lastSeenSeq)
    buffer = []
    replaying = TRUE

    // 1. Subscribe FIRST so nothing published during replay is lost
    pubsub.subscribe("channel:" + channelId, (event) => {
        IF replaying THEN
            buffer.push(event)
        ELSE
            socket.send(event)
        END IF
    })

    // 2. Execute bounded replay
    result = handleResume(replayStore, channelId, lastSeenSeq, 200)
    socket.send(result)

    // 3. Flush buffered live events (client deduplicates overlap by serverId/seq)
    replaying = FALSE
    FOR EACH event IN buffer DO
        socket.send(event)
    END FOR
END FUNCTION
```
</details>

## 18. Summary
- **Send `lastSeenSeq` (or SSE `Last-Event-ID`) on reconnect** with exponential backoff and full jitter to prevent thundering herds.
- **Bound server-side replay** (e.g., `MAX_REPLAY = 200` from Redis Streams or an indexed SQL query) and instruct stale clients to run a `snapshot_required` REST sync.
- **Subscribe before replaying** and let the client deduplicate by `serverId`/`seq` so zero messages slip through the handoff.

## 19. Further Reading
- [Redis Docs: Redis Streams (`XADD` / `XRANGE`)](https://redis.io/docs/latest/develop/data-types/streams/)
- [AWS Architecture Blog: Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)

---

**Navigation:** [Previous: Delivery Acknowledgement and Ordering](./03-delivery-acknowledgement-and-ordering.md) | [Section Index](./README.md) | Next: —

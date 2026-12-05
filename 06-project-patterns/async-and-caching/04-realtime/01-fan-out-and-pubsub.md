# Fan-Out and Pub/Sub

> **Intent:** Decouple stateful WebSocket/SSE gateway instances from message producers by having each gateway maintain reference-counted subscriptions to a shared Redis Pub/Sub backplane (`channel:<id>`) and forward incoming events only to its locally connected sockets.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Polling, SSE, or WebSocket Decision](./00-polling-sse-or-websocket-decision.md), [Queue vs Cache vs Database Decision](../00-foundations/02-queue-vs-cache-vs-database-decision.md) |
| **Datastores** | Redis (Pub/Sub / Sharded Pub/Sub), SQL (PostgreSQL/MySQL/SQLite for durable commit) |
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
- [11. Security & Privacy Notes](#11-security-and-privacy-notes)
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
A single Node.js or Go server can hold tens of thousands of WebSockets in memory and broadcast messages with a simple `for (const ws of roomSockets) ws.send(payload)`. The moment you scale horizontally to multiple gateway instances behind a load balancer—or separate your REST API workers from your WebSocket gateways—that in-memory map breaks:
- Alice's socket is terminated on **Gateway A**.
- Bob's socket is terminated on **Gateway B**.
- Charlie posts a message via an HTTP `POST /channels/42/messages` handled by **API Pod C**.

API Pod C has no direct reference to Alice's or Bob's TCP sockets. Without a cross-node fan-out backplane, Alice and Bob never receive Charlie's message in real time.

## 2. The Naive Approach (and Why It Fails)
```js
// Naive: process-local socket registry without a shared Pub/Sub backplane
const localRooms = new Map(); // channelId -> Set<WebSocket>

function onPostMessageNaive(channelId, message) {
  const sockets = localRooms.get(channelId) ?? [];
  for (const ws of sockets) {
    ws.send(JSON.stringify(message));
  }
}
```
Why this fails in production:
- **Split-brain delivery:** Only users who happen to land on the exact same pod as the writer receive the broadcast. Users on other pods experience silent message loss until a manual refresh.
- **Naive "1 Redis connection per socket" anti-pattern:** A second common mistake is opening a dedicated Redis `SUBSCRIBE` client for every connected user socket. At 50,000 sockets, that creates 50,000 idle Redis connections and exhausts `maxclients`.
- **Unbounded send buffers:** Broadcasting synchronously to a slow mobile client without checking `bufferedAmount` causes the gateway's Node.js heap to balloon until OOM.

## 3. Forces and Constraints
- **Horizontal Scaling:** Gateways must be stateless with respect to *which* node holds *which* user—any gateway can accept any user's socket.
- **Connection Multiplexing:** Each gateway should hold **one** shared Redis subscriber connection (or a small shard pool) regardless of how many thousands of local sockets are connected.
- **Commit-Before-Publish:** Never broadcast a message over Pub/Sub before the database transaction commits; otherwise clients see "phantom" messages that later roll back.
- **Fire-and-Forget Semantics:** Redis Pub/Sub is at-most-once and ephemeral—if a gateway is disconnected during a publish, that message is not retained by Pub/Sub (which is why durable storage + [Reconnect and Resume](./04-reconnect-and-resume.md) remain mandatory).
- **Backpressure:** One slow consumer must never stall fan-out to healthy sockets in the same room.

## 4. The Pattern
Separate **durable write** from **ephemeral fan-out** using a shared Pub/Sub backplane (`channel:<id>`):
1. **Gateway Reference Counting:** Each gateway maintains a local `Map<channelId, Set<Socket>>`. When the *first* local socket joins `channel:42`, the gateway calls `SUBSCRIBE channel:42` on its shared Redis subscriber connection. When the *last* local socket leaves, it calls `UNSUBSCRIBE channel:42`.
2. **Publish After Commit:** When any API node commits a message to PostgreSQL/DB, it calls `PUBLISH channel:42 <json>` on Redis.
3. **Local Fan-Out:** Redis delivers the message to every gateway subscribed to `channel:42`. Each gateway loops over its local `Set<Socket>`, enforces a per-socket `bufferedAmount` cap, and writes the frame.

```mermaid
flowchart LR
    API["API Node\n(Commits to DB)"] -->|PUBLISH channel:42| Redis["Redis Pub/Sub\nBackplane"]
    Redis -->|Deliver| GW1["Gateway 1\n(Local Map)"]
    Redis -->|Deliver| GW2["Gateway 2\n(Local Map)"]
    GW1 --> S1["Socket: Alice"]
    GW1 --> S2["Socket: Dave"]
    GW2 --> S3["Socket: Bob"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
INTERFACE PubSubPort
    FUNCTION subscribe(topic, handler)
    FUNCTION unsubscribe(topic)
    FUNCTION publish(topic, payload)
END INTERFACE

CLASS GatewayFanOut
    FIELD channels = Map<ChannelId, Set<Socket>>()

    FUNCTION join(channelId, socket)
        topic = "channel:" + channelId
        IF NOT channels.has(channelId) THEN
            channels.set(channelId, Set())
            pubsub.subscribe(topic, (payload) => deliverLocal(channelId, payload))
        END IF
        channels.get(channelId).add(socket)
    END FUNCTION

    FUNCTION leave(channelId, socket)
        IF NOT channels.has(channelId) THEN RETURN
        channels.get(channelId).delete(socket)
        IF channels.get(channelId).isEmpty() THEN
            channels.delete(channelId)
            pubsub.unsubscribe("channel:" + channelId)
        END IF
    END FUNCTION

    FUNCTION deliverLocal(channelId, payload)
        FOR EACH socket IN channels.get(channelId) DO
            IF socket.bufferedBytes > MAX_BUFFER_BYTES THEN
                socket.closeSlowConsumer()
            ELSE
                socket.send(payload)
            END IF
        END FOR
    END FUNCTION
END CLASS
```

### Clean JavaScript Implementation
```js
// Dependency-free Ports & Adapters Gateway Fan-Out (ES2024+)

export class GatewayFanOut {
  #pubsub;
  #maxBufferedBytes;
  #channels = new Map(); // channelId -> Set<SocketPort>

  constructor(pubsubPort, { maxBufferedBytes = 1024 * 1024 } = {}) {
    this.#pubsub = pubsubPort;
    this.#maxBufferedBytes = maxBufferedBytes;
  }

  async join(channelId, socket) {
    let sockets = this.#channels.get(channelId);
    const isFirstLocalSubscriber = !sockets;

    if (isFirstLocalSubscriber) {
      sockets = new Set();
      this.#channels.set(channelId, sockets);
      await this.#pubsub.subscribe(`channel:${channelId}`, (rawPayload) => {
        this.#deliverLocal(channelId, rawPayload);
      });
    }

    sockets.add(socket);
  }

  async leave(channelId, socket) {
    const sockets = this.#channels.get(channelId);
    if (!sockets) return;

    sockets.delete(socket);
    if (sockets.size === 0) {
      this.#channels.delete(channelId);
      await this.#pubsub.unsubscribe(`channel:${channelId}`);
    }
  }

  async broadcastAfterCommit(channelId, event) {
    const serialized = JSON.stringify(event);
    await this.#pubsub.publish(`channel:${channelId}`, serialized);
  }

  #deliverLocal(channelId, rawPayload) {
    const sockets = this.#channels.get(channelId);
    if (!sockets) return;

    for (const socket of sockets) {
      if (!socket.isOpen()) {
        sockets.delete(socket);
        continue;
      }
      if (socket.bufferedAmount() > this.#maxBufferedBytes) {
        socket.close(4008, "Slow consumer");
        sockets.delete(socket);
        continue;
      }
      socket.send(rawPayload);
    }
  }
}
```

### Step-by-Step Explanation
1. **Ports & Adapters:** `GatewayFanOut` depends only on `pubsubPort` (`subscribe`, `unsubscribe`, `publish`) and `SocketPort` (`isOpen`, `bufferedAmount`, `send`, `close`), making it trivial to unit-test with in-memory fakes.
2. **Reference-counted `subscribe`:** `join()` only calls `pubsub.subscribe('channel:<id>')` when `isFirstLocalSubscriber` is true, avoiding duplicate Redis subscriptions when 500 users on the same gateway join the same room.
3. **Reference-counted `unsubscribe`:** `leave()` removes the socket and only unsubscribes from Redis when `sockets.size === 0`, preventing premature unsubscription for other local users.
4. **Single serialization:** `broadcastAfterCommit()` serializes the event to JSON once before publishing, so gateways forward `rawPayload` verbatim without re-serializing per socket.
5. **Slow-consumer protection:** `#deliverLocal()` checks `socket.bufferedAmount() > maxBufferedBytes` and disconnects stalled clients with code `4008` so a single dead mobile connection cannot exhaust gateway memory.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant Alice as Alice (GW 1)
    participant Bob as Bob (GW 2)
    participant API as API Node
    participant DB as PostgreSQL
    participant Redis as Redis Pub/Sub

    Alice->>GW1: Join channel:42
    GW1->>Redis: SUBSCRIBE channel:42
    Bob->>GW2: Join channel:42
    GW2->>Redis: SUBSCRIBE channel:42

    Alice->>API: POST /channels/42/messages
    API->>DB: BEGIN; INSERT INTO messages ...; COMMIT;
    DB-->>API: Committed (seq=108)
    API->>Redis: PUBLISH channel:42 {"seq":108,...}
    API-->>Alice: 201 Created

    Redis-->>GW1: message(channel:42, {"seq":108,...})
    Redis-->>GW2: message(channel:42, {"seq":108,...})
    GW1-->>Alice: WS Frame (seq=108)
    GW2-->>Bob: WS Frame (seq=108)
```

## 7. Data Model & Constraints Required
Durable messages live in SQL; Redis Pub/Sub only carries ephemeral notifications referencing the committed sequence:
```sql
CREATE TABLE channel_messages (
    channel_id  UUID NOT NULL,
    seq         BIGINT NOT NULL,
    sender_id   UUID NOT NULL,
    body        TEXT NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (channel_id, seq)
);
```
Redis Pub/Sub topic convention:
```text
Topic:   channel:<channelId>
Payload: {"type":"message.created","channelId":"...","seq":108,"senderId":"...","body":"Hello"}
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Process-local Map across 2 nodes):**
| Step | Action | Node 1 Local Map | Node 2 Local Map | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Alice connects to Node 1 | `{42: [Alice]}` | `{}` | Alice subscribed locally |
| 2 | Bob connects to Node 2 | `{42: [Alice]}` | `{42: [Bob]}` | Bob subscribed locally |
| 3 | API Node 1 broadcasts to `42` | Sends to `[Alice]` | Never notified | **Bob misses the message** |

**Fixed (Redis Pub/Sub backplane):**
| Step | Action | Redis Subscriptions | Gateways Notified | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Alice joins `42` on GW 1 | `channel:42 -> [GW1]` | — | GW1 subscribed |
| 2 | Bob joins `42` on GW 2 | `channel:42 -> [GW1, GW2]` | — | GW2 subscribed |
| 3 | API commits & `PUBLISH channel:42` | Fans out to `GW1, GW2` | GW1 → Alice, GW2 → Bob | **Both receive frame** |

## 9. Round Trips, Locks & Consistency Level
- **Write path:** 1 DB transaction (`COMMIT`) + 1 Redis `PUBLISH` round trip.
- **Fan-out path:** `O(G)` Redis pushes (where `G` = gateways with at least 1 local subscriber to `channel:<id>`), then `O(S_local)` non-blocking socket writes per gateway.
- **Locking:** Zero database locks held during Pub/Sub or socket delivery.
- **Consistency:** Eventual real-time delivery (at-most-once over Pub/Sub); clients reconcile any missed frames using `seq` against the durable DB.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Publish before DB commit** | Subscribers receive a message that subsequently rolls back | Publish only **after** `COMMIT` succeeds (or use the [Transactional Outbox](../01-queues-and-workers/00-enqueue-via-outbox.md) for critical events) |
| **Redis subscriber reconnect** | Gateway loses its Redis connection briefly and misses `PUBLISH` events | Re-subscribe to all active keys in `#channels` on Redis `ready` event and trigger a client resync/resume |
| **Mega-channel ("celebrity room")** | 100k users in 1 channel saturate a single gateway's event loop | Partition channels by shard (`channel:<id>:shard:<n>`) or cap users per gateway pod |
| **Join/Leave race condition** | Rapid `join` + `leave` interleaving causes `UNSUBSCRIBE` after a new socket joined | Serialize `join`/`leave` per `channelId` with a micro-queue or re-check `sockets.size === 0` after `await` |
| **Large payloads in Pub/Sub** | Publishing 5 MB blobs over Redis Pub/Sub blocks Redis's single thread | Publish lightweight metadata/IDs (or < 16 KB payloads) and let clients fetch large attachments via CDN/REST |

## 11. Security & Privacy Notes
- **Authorize before `join()`:** Never allow a WebSocket client to send `{"action":"subscribe","channelId":"..."}` without verifying `channel_members` / tenant permissions on the server first.
- **Revoke on membership removal:** When a user is kicked from a channel, publish a `member.removed` control event so gateways immediately call `leave(channelId, socket)` and stop forwarding future messages.
- **Tenant-prefix topics:** Use explicit namespaces (`tenant:<tid>:channel:<cid>`) if channel IDs are not globally unique UUIDs.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **Redis (Standard)** | `SUBSCRIBE channel:<id>` / `PUBLISH channel:<id> <msg>` | In Redis Cluster, standard `PUBLISH` broadcasts to *all* cluster nodes regardless of subscribers |
| **Redis 7+ Cluster** | `SSUBSCRIBE channel:<id>` / `SPUBLISH channel:<id> <msg>` | Sharded Pub/Sub routes messages only to the shard owning the hash slot, scaling linearly |
| **PostgreSQL** | `LISTEN "channel_42"` / `NOTIFY "channel_42", '...'` | 8 KB payload limit; holds a dedicated connection; unsuitable for >10k active channels |
| **MySQL / SQLite** | Not supported natively | Must pair with Redis, NATS, or an external broker for cross-node fan-out |
| **NATS / Kafka** | NATS core subjects (`channel.<id>`) | NATS excels at millions of ephemeral subjects; Kafka is overkill for ephemeral per-room routing |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Cross-gateway delivery | Alice on GW1, Bob on GW2, both in `channel:42` | `broadcastAfterCommit` delivers to both Alice and Bob |
| Reference-counted subscribe | 3 sockets join `channel:42` on GW1 | `pubsub.subscribe` called **once**; `unsubscribe` called only after all 3 leave |
| Slow consumer eviction | Mock socket with `bufferedAmount() > maxBufferedBytes` | Socket closed with `4008` and removed from set; other sockets unaffected |
| Redis reconnect | Simulate Redis drop and reconnect | Gateway re-subscribes to all channels in `#channels` |

## 14. When NOT to Use It
- **Single-instance deployment:** If you run a single process (e.g., an internal tool on one VM with SQLite), an in-memory `Map` is simpler and has zero network hops.
- **Durable work queues:** Redis Pub/Sub drops messages if no subscriber is listening. Use Redis Streams, RabbitMQ, or SQS for background jobs that *must* be processed.
- **Ultra-low-volume updates:** If events happen once per minute per user, [Adaptive Polling](./00-polling-sse-or-websocket-decision.md) avoids stateful gateways altogether.

## 15. Related Patterns
- [Polling, SSE, or WebSocket Decision](./00-polling-sse-or-websocket-decision.md)
- [Presence and Typing Indicators](./02-presence-and-typing-indicators.md)
- [Reconnect and Resume](./04-reconnect-and-resume.md)
- [Enqueue via Outbox](../01-queues-and-workers/00-enqueue-via-outbox.md)
- [Backpressure and Concurrency Limits](../01-queues-and-workers/07-backpressure-and-concurrency-limits.md)

## 16. Interview Questions
1. **Why shouldn't each WebSocket connection open its own Redis `SUBSCRIBE` connection?**
<details>
<summary>Answer</summary>
Opening a Redis connection per user socket scales `O(users)` connections to Redis, exhausting Redis `maxclients` and TCP file descriptors while duplicating network traffic for shared rooms. Instead, each gateway multiplexes all local sockets onto one shared Redis subscriber connection using a local `Map<channelId, Set<Socket>>` with reference-counted `SUBSCRIBE`/`UNSUBSCRIBE`.
</details>

2. **What happens in Redis Cluster with standard `PUBLISH` vs Redis 7 `SPUBLISH`?**
<details>
<summary>Answer</summary>
Standard `PUBLISH` in a Redis Cluster broadcasts every message to every node in the cluster over the cluster bus, creating an `O(N)` bottleneck as you add shards. Redis 7+ Sharded Pub/Sub (`SPUBLISH` / `SSUBSCRIBE`) hashes the channel name to a single slot and routes messages only to that shard's node and its subscribed gateways.
</details>

3. **If Redis Pub/Sub is at-most-once, how do you guarantee chat messages aren't permanently lost during a gateway restart?**
<details>
<summary>Answer</summary>
Redis Pub/Sub is only used as a low-latency notification/fan-out layer *after* the message is durably committed to PostgreSQL (or Redis Streams). When a client's socket drops and reconnects, it sends its `lastSeenSeq` so the server replays any missed messages from the durable store.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Prevent the async join/leave race condition</summary>
```pseudo
// Track pending channel state or re-check sockets.size after await
FUNCTION leave(channelId, socket)
    sockets = channels.get(channelId)
    IF sockets IS NULL THEN RETURN
    sockets.delete(socket)
    IF sockets.size == 0 THEN
        // Re-check after async unsubscribe in case a new socket joined concurrently
        channels.delete(channelId)
        AWAIT pubsub.unsubscribe("channel:" + channelId)
        IF channels.has(channelId) THEN
            AWAIT pubsub.subscribe("channel:" + channelId, ...)
        END IF
    END IF
END FUNCTION
```
</details>

## 18. Summary
- **Never store sockets only in process memory** once you run 2+ gateway instances—fan out via a shared Redis Pub/Sub backplane (`channel:<id>`).
- **Multiplex & reference-count:** Maintain one Redis subscriber per gateway, calling `SUBSCRIBE` on the first local socket and `UNSUBSCRIBE` on the last.
- **Commit before publishing** and guard every local socket write with a `bufferedAmount` slow-consumer limit.

## 19. Further Reading
- [Redis Docs: Pub/Sub and Sharded Pub/Sub](https://redis.io/docs/latest/develop/interact/pubsub/)
- [Slack Engineering: Scaling Real-Time Messaging](https://slack.engineering/)

---

**Navigation:** [Previous: Polling, SSE, or WebSocket Decision](./00-polling-sse-or-websocket-decision.md) | [Section Index](./README.md) | [Next: Presence and Typing Indicators](./02-presence-and-typing-indicators.md)

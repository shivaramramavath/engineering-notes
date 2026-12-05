# Presence and Typing Indicators

> **Intent:** Store ephemeral online presence and typing indicators exclusively in Redis with short TTL leases (`SET presence:<userId> online EX 45` refreshed every 15–20s) so crashes self-heal automatically and PostgreSQL is never hammered by heartbeat writes.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both |
| **Prerequisites** | [Fan-Out and Pub/Sub](./01-fan-out-and-pubsub.md), [Queue vs Cache vs Database Decision](../00-foundations/02-queue-vs-cache-vs-database-decision.md) |
| **Datastores** | Redis (primary), Client State |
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
Users expect instant visual cues in collaborative apps: a green dot next to teammates who are currently online, and a transient `"Alice is typing..."` banner when someone is composing a reply.

At 50,000 concurrent users, a 15-second heartbeat produces **3,333 status updates per second**, and active typing across channels produces thousands more. Unlike chat messages or billing records, presence and typing state has **zero long-term value**—if a server restarts, nobody cares who was typing 10 seconds ago. Yet if you persist it in your primary relational database or rely on explicit `disconnect` events to mark users offline, both your database and your UI accuracy collapse.

## 2. The Naive Approach (and Why It Fails)
```sql
-- Naive: writing ephemeral presence to PostgreSQL on every heartbeat
UPDATE users
SET is_online = true, last_seen_at = NOW()
WHERE id = $1;
```
Why this fails:
- **Database write amplification:** 3,333 `UPDATE users` statements per second generate massive WAL volume, B-tree index churn, and MVCC dead tuples requiring aggressive autovacuum—competing directly with critical transactional writes.
- **Ghost "online" users on crash:** Mobile apps lose signal, laptops sleep, and browser tabs are killed without firing `ws.onclose`. Without TTL expiry, `is_online = true` stays stuck forever.
- **Broadcast storms:** Broadcasting `"User X is online"` to a 10,000-member workspace whenever one person opens their laptop creates `O(N^2)` fan-out traffic at 9:00 AM.

## 3. Forces and Constraints
- **High Write Throughput, Zero Durability Requirement:** Presence writes are orders of magnitude hotter than message writes and do not need ACID durability.
- **Self-Healing Expiry:** State must automatically expire if a client silently vanishes (battery dies, tunnel drop, tab crash).
- **Multi-Device / Multi-Tab:** Closing one browser tab should not mark a user offline if they still have the mobile app or another tab open.
- **Throttled Typing Events:** Sending a WebSocket frame on every `keydown` wastes bandwidth; typing indicators should be throttled client-side and auto-expire server-side in 4–5 seconds.
- **Fan-Out Restraint:** Query presence lazily (`MGET` for visible roster) or scope broadcasts to small rooms instead of global workspace blasts.

## 4. The Pattern
Keep ephemeral presence and typing **exclusively in Redis** using short TTL leases:
1. **Presence Lease:** Client sends a lightweight heartbeat every **15–20 seconds**; the gateway runs `SET presence:<userId> online EX 45` (45s TTL tolerates 1–2 missed heartbeats over flaky mobile networks).
2. **Typing Lease:** Client throttles keystrokes to emit `typing.start` at most once every **2–3 seconds**. Server sets `SET typing:<channelId>:<userId> 1 EX 5` and publishes a `typing` event to `channel:<id>`. When the user sends the message (or stops typing for 5s), the key is deleted or expires.
3. **Never touch PostgreSQL:** Only persist a coarse `last_active_at` timestamp to SQL lazily (e.g., once every 15 minutes or on login) if your product truly needs a historical "Last seen 2 hours ago" label.

```mermaid
flowchart LR
    Client["Client\n(Heartbeat 15-20s\nTyping throttle 2-3s)"] -->|WS / HTTP| GW["Gateway"]
    GW -->|SET presence:u1 online EX 45| Redis["Redis\n(Ephemeral TTL Store)"]
    GW -->|SET typing:c42:u1 1 EX 5| Redis
    GW -->|PUBLISH channel:42| PubSub["Redis Pub/Sub"]
    SQL["PostgreSQL\n(Messages & Users)"] -. "NEVER write live\npresence/typing here" .- GW
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
INTERFACE PresenceStorePort
    FUNCTION setWithTtl(key, value, ttlSeconds)
    FUNCTION getMany(keys)
    FUNCTION deleteKey(key)
END INTERFACE

FUNCTION recordHeartbeat(store, userId)
    store.setWithTtl("presence:" + userId, "online", 45)
END FUNCTION

FUNCTION getUsersPresence(store, userIds)
    keys = MAP(userIds, id => "presence:" + id)
    values = store.getMany(keys)
    RETURN MAP_PAIR(userIds, values, v => v != NULL ? v : "offline")
END FUNCTION

FUNCTION recordTyping(store, pubsub, channelId, userId)
    store.setWithTtl("typing:" + channelId + ":" + userId, "1", 5)
    pubsub.publish("channel:" + channelId, { type: "typing", userId: userId, active: true })
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free Ports & Adapters Presence & Typing Service (ES2024+)

export class PresenceService {
  #store;
  #pubsub;
  #presenceTtlSec;
  #typingTtlSec;

  constructor(storePort, pubsubPort, { presenceTtlSec = 45, typingTtlSec = 5 } = {}) {
    this.#store = storePort;
    this.#pubsub = pubsubPort;
    this.#presenceTtlSec = presenceTtlSec;
    this.#typingTtlSec = typingTtlSec;
  }

  async heartbeat(userId, status = "online") {
    const key = `presence:${userId}`;
    await this.#store.set(key, status, { ex: this.#presenceTtlSec });
  }

  async getBulkPresence(userIds) {
    if (userIds.length === 0) return {};
    const keys = userIds.map((id) => `presence:${id}`);
    const values = await this.#store.mget(keys);

    const result = {};
    for (let i = 0; i < userIds.length; i++) {
      result[userIds[i]] = values[i] ?? "offline";
    }
    return result;
  }

  async startTyping(channelId, userId) {
    const key = `typing:${channelId}:${userId}`;
    await this.#store.set(key, "1", { ex: this.#typingTtlSec });
    await this.#pubsub.publish(
      `channel:${channelId}`,
      JSON.stringify({ type: "typing.start", channelId, userId, ttlSec: this.#typingTtlSec })
    );
  }

  async stopTyping(channelId, userId) {
    const key = `typing:${channelId}:${userId}`;
    await this.#store.del(key);
    await this.#pubsub.publish(
      `channel:${channelId}`,
      JSON.stringify({ type: "typing.stop", channelId, userId })
    );
  }
}

// Client-side helper: throttle typing frames to at most once every 2.5s
export function createTypingEmitter(sendTypingStart, { throttleMs = 2500 } = {}) {
  let lastSentAt = 0;
  return function onKeystroke() {
    const now = Date.now();
    if (now - lastSentAt >= throttleMs) {
      lastSentAt = now;
      sendTypingStart();
    }
  };
}
```

### Step-by-Step Explanation
1. **`heartbeat(userId, status)`:** Executes `SET presence:<userId> online EX 45`. Calling this every 15–20s resets the 45-second countdown in `O(1)` time with zero disk I/O.
2. **`getBulkPresence(userIds)`:** Uses a single `MGET` round trip for the visible member list instead of issuing N individual `GET` calls, returning `"offline"` whenever a key has expired (`null`).
3. **`startTyping(channelId, userId)`:** Stores a 5-second ephemeral lease in Redis and publishes a `typing.start` frame to `channel:<id>`. Clients display `"typing..."` and auto-hide it after `ttlSec` (5s) even if `typing.stop` never arrives.
4. **`stopTyping(channelId, userId)`:** Called immediately when the user submits the message so the typing banner disappears without waiting 5 seconds.
5. **`createTypingEmitter`:** Prevents keystroke floods on the client by throttling outgoing `typing.start` frames to once every 2.5 seconds.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant Alice as Alice (Client)
    participant GW as Gateway
    participant Redis as Redis
    participant Bob as Bob (Client)

    loop Every 15–20s
        Alice->>GW: heartbeat
        GW->>Redis: SET presence:alice online EX 45
    end

    Alice->>GW: typing.start (throttled 2.5s)
    GW->>Redis: SET typing:42:alice 1 EX 5
    GW->>Redis: PUBLISH channel:42 (typing.start)
    Redis-->>Bob: typing.start (alice, ttl=5s)

    Note over Alice,Redis: Alice's laptop loses Wi-Fi
    Note over Redis: 5s later: typing:42:alice expires
    Note over Redis: 45s later: presence:alice expires -> offline
```

## 7. Data Model & Constraints Required
No SQL tables are used for live presence or typing. All keys live in Redis with mandatory `EX` TTLs:
```redis
# Global user presence (45s TTL, refreshed every 15-20s)
SET presence:user-123 "online" EX 45

# Batch lookup for visible channel roster
MGET presence:user-123 presence:user-456 presence:user-789

# Ephemeral typing indicator (5s TTL)
SET typing:chan-42:user-123 "1" EX 5

# Optional: Room-scoped online roster using a Sorted Set (score = expiresAtEpochMs)
ZADD presence:room:chan-42 1733410045000 "user-123"
ZREMRANGEBYSCORE presence:room:chan-42 -inf 1733410000000
ZRANGE presence:room:chan-42 0 100
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (PostgreSQL `UPDATE` + explicit disconnect):**
| Time | Event | DB / Store Action | Result |
| :--- | :--- | :--- | :--- |
| 0s | Alice connects | `UPDATE users SET is_online=true` | Row lock + WAL write |
| 15s | Alice heartbeat | `UPDATE users SET last_seen=NOW()` | Row lock + WAL write + dead tuple |
| 22s | Alice's battery dies | No disconnect frame sent | **Stuck `is_online=true` forever** |

**Fixed (Redis TTL lease + 15–20s heartbeat):**
| Time | Event | Redis Action | Result |
| :--- | :--- | :--- | :--- |
| 0s | Alice connects | `SET presence:alice online EX 45` | TTL = 45s |
| 18s | Alice heartbeat | `SET presence:alice online EX 45` | TTL reset to 45s |
| 22s | Alice's battery dies | No further heartbeats | Still online for 45s grace window |
| 63s | TTL reaches 0 | Redis auto-evicts `presence:alice` | `MGET` returns `null` → **offline** |

## 9. Round Trips, Locks & Consistency Level
- **Heartbeat:** 1 Redis `SET ... EX` round trip (`O(1)`), zero locks, zero SQL writes.
- **Roster lookup:** 1 Redis `MGET` round trip for up to hundreds of visible users (`O(N)` where `N` = requested IDs).
- **Consistency:** Eventually consistent within the TTL window (up to 45s lag on sudden disconnect, 5s lag on silent typing stop). Acceptable and expected for ephemeral UI indicators.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Multi-device conflict** | User closes Tab A (which sends `offline`) while Tab B is still open | **Never** delete `presence:<userId>` on single-tab disconnect if multi-device is common; or store per-session keys `presence:<userId>:<sessionId>` with `EX 45` |
| **Redis eviction / restart** | Presence keys vanish on failover | Clients naturally re-establish their keys on the next 15–20s heartbeat |
| **Heartbeat stampede** | All 50k clients reconnect at once and sync heartbeats to the exact same second | Add ±20% random jitter to the 15–20s client heartbeat interval |
| **Typing indicator stuck on UI** | `typing.stop` packet dropped on network blip | Client UI auto-clears `"is typing..."` after `ttlSec` (5s) using a local timer |
| **Large workspace roster** | Calling `MGET` for 10,000 users on every page load | Only query presence for the currently visible viewport/sidebar (e.g., 50–100 users) |

## 11. Security & Privacy Notes
- **User-controlled invisibility / privacy:** Check user privacy settings (`allow_presence_sharing`) before returning `"online"` in `getBulkPresence`—respect `"invisible"` mode server-side.
- **Channel authorization for typing:** Verify `userId` is an active member of `channelId` before accepting `typing.start` so an attacker cannot spoof typing indicators in private rooms.
- **No PII in Redis keys/values:** Store opaque `userId` UUIDs and status strings (`"online"`, `"away"`), never emails or names.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **Redis / Valkey** | `SET presence:<userId> online EX 45` + `MGET` | Ideal fit: native per-key TTL, sub-millisecond `O(1)` writes, zero disk churn |
| **Redis Sorted Set** | `ZADD presence:room:<id> <expiryMs> <userId>` | Useful for listing *who* is online in a room; requires periodic `ZREMRANGEBYSCORE` cleanup |
| **PostgreSQL / MySQL / SQLite** | **Anti-pattern for live presence** | High heartbeat `UPDATE` rate causes WAL bloat, lock contention, and vacuum pressure |
| **DynamoDB** | TTL attribute (`expires_at`) | DynamoDB TTL background deletion can lag up to 48 hours—too slow for 45s presence without filtering on `expires_at > now` |
| **Client State** | `Map<userId, timeoutId>` for typing UI; jittered `setInterval` for heartbeat | Always clear typing timers on `message.created` from that `userId` |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Heartbeat refresh | Call `heartbeat("u1")` at `t=0` and `t=18s` | `presence:u1` remains `"online"` past `t=45s` |
| Silent disconnect expiry | Call `heartbeat("u1")` once, advance clock 46s | `getBulkPresence(["u1"])` returns `{ u1: "offline" }` |
| Typing auto-expiry | Call `startTyping("c1", "u1")`, advance clock 6s | `typing:c1:u1` expires automatically |
| Typing cleared on send | Call `startTyping`, then `stopTyping` | Key deleted and `typing.stop` published immediately |
| Client keystroke throttle | Trigger 20 keystrokes in 1 second | `sendTypingStart` invoked only once |

## 14. When NOT to Use It
- **Audit / Compliance activity logs:** If you need a durable, queryable history of login/logout timestamps for security audits, write discrete login events to an append-only SQL audit table—not Redis TTL keys.
- **Very small apps (< 100 users) with no Redis:** If you have no Redis instance and tiny traffic, an in-memory `Map` on a single Node.js server is sufficient until you scale to 2+ nodes.

## 15. Related Patterns
- [Fan-Out and Pub/Sub](./01-fan-out-and-pubsub.md)
- [Delivery Acknowledgement and Ordering](./03-delivery-acknowledgement-and-ordering.md)
- [Cache as Source of Truth (Anti-Pattern)](../../anti-patterns-and-decisions/09-cache-as-source-of-truth.md)
- [Queue vs Cache vs Database Decision](../00-foundations/02-queue-vs-cache-vs-database-decision.md)

## 16. Interview Questions
1. **Why should live online/typing status never be written to PostgreSQL?**
<details>
<summary>Answer</summary>
Heartbeat updates every 15–20 seconds across tens of thousands of users create thousands of `UPDATE` queries per second. In PostgreSQL, every `UPDATE` writes a new row version (MVCC), generating heavy WAL traffic, index updates, and autovacuum overhead for ephemeral data that has zero durability value. Redis `SET ... EX 45` handles this in memory in microseconds and expires stale entries automatically.
</details>

2. **Why set the presence TTL to 45 seconds when the client heartbeat is 15–20 seconds?**
<details>
<summary>Answer</summary>
Setting the TTL to ~2.5× the heartbeat interval (45s vs 15–20s) prevents false "offline" flickers when a single heartbeat packet is delayed by transient mobile network jitter or browser background-tab throttling, while still marking truly disconnected users offline within under a minute.
</details>

3. **How do you handle a user who has both a desktop browser tab and a mobile app open?**
<details>
<summary>Answer</summary>
Avoid deleting `presence:<userId>` on a single WebSocket `close` event, because the other device is still active. Either let the 45s TTL expire naturally when all devices stop heartbeating, or track per-session keys (`presence:<userId>:<sessionId>` with `EX 45`) and consider the user online while at least one session key exists.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Multi-device safe presence using a Redis Hash or Set</summary>
```pseudo
// Track active sessions per user without losing online status when 1 tab closes
FUNCTION heartbeatSession(redis, userId, sessionId, nowMs)
    key = "presence:sessions:" + userId
    redis.zadd(key, nowMs + 45000, sessionId)
    redis.zremrangebyscore(key, 0, nowMs)
    redis.expire(key, 60)
END FUNCTION

FUNCTION isUserOnline(redis, userId, nowMs)
    key = "presence:sessions:" + userId
    redis.zremrangebyscore(key, 0, nowMs)
    RETURN redis.zcard(key) > 0
END FUNCTION
```
</details>

## 18. Summary
- **Ephemeral state belongs only in Redis** with short TTLs (`SET presence:<userId> online EX 45`)—never write live online or typing status to PostgreSQL.
- **Heartbeat every 15–20s with jitter** so healthy clients stay online across minor packet loss while crashed clients self-heal in 45s.
- **Throttle typing client-side (2–3s)**, back it with a 5s Redis TTL, and clear it immediately when the message is sent.

## 19. Further Reading
- [Redis Docs: `SET` with `EX` expiration](https://redis.io/docs/latest/commands/set/)
- [Redis Docs: `MGET` batch reads](https://redis.io/docs/latest/commands/mget/)

---

**Navigation:** [Previous: Fan-Out and Pub/Sub](./01-fan-out-and-pubsub.md) | [Section Index](./README.md) | [Next: Delivery Acknowledgement and Ordering](./03-delivery-acknowledgement-and-ordering.md)

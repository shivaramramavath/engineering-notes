# Per-User and Per-IP Limits

> **Intent:** Choose spoof-resistant, NAT-safe rate-limit keys by combining trusted `X-Forwarded-For` rightmost-untrusted-hop IP extraction (with `/64` IPv6 subnetting) + normalized email for unauthenticated routes, and `userId`/`tenantId`/`apiKeyId` for authenticated routes.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Consistency & Concurrency — Limits and Quotas |
| **Prerequisites** | [Rate-Limiting Algorithms](./00-rate-limiting-algorithms.md) |
| **Datastores** | Redis, Reverse Proxy / Edge WAF |
| **Estimated Time** | 25–30 minutes |
| **Status** | Complete |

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

A rate-limiting algorithm is only as effective as the **key** it partitions by. Choosing the wrong key causes two opposite failures:

1. **Over-blocking (Collateral Damage):** Keying authenticated APIs by IP address throttles an entire corporate office, university campus, or mobile carrier CGNAT when one teammate runs a batch script.
2. **Under-blocking (Trivial Bypass):**
   - Reading the leftmost `X-Forwarded-For` value lets an attacker spoof `X-Forwarded-For: 1.2.3.4` on every request.
   - Keying IPv6 traffic by full `/128` address lets an attacker rotate across $2^{64}$ addresses in their assigned `/64` prefix.
   - Keying `/login` only by IP lets a botnet spray `alice@example.com` from 5,000 residential proxies; keying only by raw `email` lets `Alice@example.com` and `alice@example.com` bypass the limit.

---

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE: Trusts leftmost X-Forwarded-For, uses raw /128 IPv6, and keys auth routes by IP
function naiveRateLimitKey(req) {
  const xff = req.headers['x-forwarded-for'];
  const clientIp = xff ? xff.split(',')[0].trim() : req.socket.remoteAddress;

  if (req.path === '/login') {
    return `rl:login:${clientIp}:${req.body.email}`;
  }
  return `rl:api:${clientIp}`;
}
```

### Why It Fails

1. **Spoofable Leftmost `X-Forwarded-For`:** Clients can inject `X-Forwarded-For: <random-ip>` before the request reaches your CDN/load balancer. Your proxy appends the real client IP to the *right*, so `split(',')[0]` reads the attacker's forged header.
2. **IPv6 `/128` Rotation:** Residential ISPs assign `/64` (or `/56`) IPv6 blocks. Hashing the full `/128` string gives an attacker $1.8 \times 10^{19}$ fresh buckets.
3. **Unnormalized Email Bypass:** `alice@example.com`, ` ALICE@example.com `, and `alice@EXAMPLE.com` hash to different buckets.
4. **NAT Collateral Damage on Authenticated Routes:** An office of 200 engineers behind one NAT IP shares `rl:api:203.0.113.10`, so one heavy user triggers `429` for everyone.

---

## 3. Forces and Constraints

- **Unauthenticated Endpoints (`/login`, `/signup`, `/password-reset`):**
  - Must limit by **IP + normalized email** (and **subnet `/64` for IPv6**) using trusted reverse-proxy `X-Forwarded-For` parsing (**rightmost untrusted hop**).
  - Often enforce *two* independent buckets: a tight `(ip_subnet, normalized_email)` or `normalized_email` bucket to stop distributed credential stuffing, plus a broader `ip_subnet` bucket to stop single-source enumeration.
- **Authenticated Endpoints:**
  - Must key by **`userId` / `tenantId` / `apiKeyId`** (extracted from verified JWT/session/API key) so shared office NAT IPs never throttle legitimate teammates.
- **Zero PII in Redis Keys:** Normalized emails must be HMAC-hashed before becoming Redis keys.

---

## 4. The Pattern

```mermaid
flowchart TD
    A["Incoming HTTP Request"] --> B{"Authenticated?\n(Verified userId/tenantId/apiKeyId)"}
    B -- Yes --> C["Key = rl:auth:{tenantId}:{userId or apiKeyId}"]
    B -- No --> D["Parse X-Forwarded-For from RIGHT to LEFT"]
    D --> E["Select rightmost IP NOT in trustedProxies"]
    E --> F{"IPv6 address?"}
    F -- Yes --> G["Mask to /64 prefix"]
    F -- No --> H["Use IPv4 /32"]
    G --> I["Normalize email (trim + lowercase) & HMAC-hash"]
    H --> I
    I --> J["Check dual keys:\n1) rl:anon:ip:{ipKey}\n2) rl:anon:acct:{emailHash}"]
    C --> K["Execute Token Bucket / Sliding Window"]
    J --> K
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION extractClientIp(remoteAddr, xffHeader, trustedProxySet):
  IF remoteAddr NOT IN trustedProxySet:
    RETURN remoteAddr   // Direct connection; ignore client-supplied XFF completely

  hops = SPLIT(xffHeader, ",")
  // Append remoteAddr or walk hops from rightmost to leftmost
  FOR i FROM LENGTH(hops) - 1 DOWNTO 0:
    candidate = TRIM(hops[i])
    IF candidate IS VALID_IP AND candidate NOT IN trustedProxySet:
      RETURN candidate
  RETURN remoteAddr

FUNCTION buildRateLimitKeys(request, trustedProxySet, hmacSecret):
  IF request.authContext IS PRESENT:
    RETURN ["rl:auth:tenant:" + request.authContext.tenantId + ":actor:" + request.authContext.actorId]

  clientIp = extractClientIp(request.remoteAddr, request.headers["x-forwarded-for"], trustedProxySet)
  ipBucket = IS_IPV6(clientIp) ? maskIpv6To64(clientIp) : clientIp
  keys = ["rl:anon:ip:" + ipBucket]

  IF request.body.email IS PRESENT:
    normEmail = LOWERCASE(TRIM(request.body.email))
    emailHash = HMAC_SHA256(hmacSecret, normEmail)
    keys.APPEND("rl:anon:ip_email:" + ipBucket + ":" + emailHash)
    keys.APPEND("rl:anon:email:" + emailHash)

  RETURN keys
```

### Clean JavaScript Implementation

```js
import crypto from 'node:crypto';
import net from 'node:net';

/**
 * Expand an IPv6 address (including :: compression) into 8 16-bit hex groups,
 * then return the /64 network prefix (first 4 groups).
 */
export function normalizeIpForRateLimit(rawIp) {
  const ip = rawIp.startsWith('::ffff:') ? rawIp.slice(7) : rawIp;
  if (net.isIPv4(ip)) {
    return ip;
  }
  if (!net.isIPv6(ip)) {
    return 'invalid-ip';
  }

  const [head, tail = ''] = ip.toLowerCase().split('::');
  const headParts = head ? head.split(':') : [];
  const tailParts = tail ? tail.split(':') : [];
  const missing = 8 - (headParts.length + tailParts.length);
  const full = [
    ...headParts,
    ...Array(Math.max(0, missing)).fill('0'),
    ...tailParts,
  ].map((g) => g.padStart(4, '0'));

  return `${full.slice(0, 4).join(':')}::/64`;
}

/**
 * Parse X-Forwarded-For from right to left, returning the rightmost untrusted hop.
 * Ignores X-Forwarded-For completely if the immediate TCP peer is not a trusted proxy.
 */
export function extractClientIp(remoteAddr, xffHeader, isTrustedProxy) {
  const peer = (remoteAddr || '').trim();
  if (!isTrustedProxy(peer)) {
    return peer;
  }

  if (!xffHeader || typeof xffHeader !== 'string') {
    return peer;
  }

  const hops = xffHeader.split(',').map((h) => h.trim()).filter(Boolean);
  for (let i = hops.length - 1; i >= 0; i -= 1) {
    const hop = hops[i];
    if (net.isIP(hop) && !isTrustedProxy(hop)) {
      return hop;
    }
  }

  return peer;
}

export function normalizeEmail(email) {
  if (typeof email !== 'string') return '';
  return email.trim().toLowerCase();
}

export function hashIdentifier(secret, value) {
  return crypto.createHmac('sha256', secret).update(value).digest('hex').slice(0, 32);
}

/**
 * Build rate-limit descriptors for authenticated vs unauthenticated endpoints.
 */
export function buildRateLimitDescriptors(req, { isTrustedProxy, hmacSecret }) {
  // Authenticated endpoints: key by userId / tenantId / apiKeyId (never by IP)
  if (req.auth && (req.auth.userId || req.auth.apiKeyId)) {
    const actor = req.auth.apiKeyId ? `key:${req.auth.apiKeyId}` : `user:${req.auth.userId}`;
    const tenant = req.auth.tenantId || 'default';
    return [
      { key: `rl:auth:${tenant}:${actor}`, capacity: 120, refillRatePerSec: 20 },
    ];
  }

  // Unauthenticated endpoints (/login, /signup): IP (/64 for IPv6) + normalized email
  const clientIp = extractClientIp(
    req.socket?.remoteAddress || req.ip,
    req.headers['x-forwarded-for'],
    isTrustedProxy
  );
  const ipKey = normalizeIpForRateLimit(clientIp);
  const descriptors = [
    { key: `rl:anon:ip:${ipKey}`, capacity: 30, refillRatePerSec: 0.5 },
  ];

  const email = normalizeEmail(req.body?.email);
  if (email) {
    const emailHash = hashIdentifier(hmacSecret, email);
    descriptors.push({
      key: `rl:anon:ip_email:${ipKey}:${emailHash}`,
      capacity: 5,
      refillRatePerSec: 0.05, // 3 attempts per minute per (IP/subnet, email)
    });
    descriptors.push({
      key: `rl:anon:email:${emailHash}`,
      capacity: 15,
      refillRatePerSec: 0.1, // Distributed credential-stuffing guard per email
    });
  }

  return descriptors;
}
```

### Step-by-Step Explanation

1. **Immediate Peer Trust Gate (`isTrustedProxy(peer)`):** If the direct TCP socket peer is not your load balancer or CDN, `X-Forwarded-For` is ignored outright so direct-to-origin attackers cannot spoof headers.
2. **Rightmost Untrusted Hop:** Walking `X-Forwarded-For` from right to left skips your own CDN/ALB/Nginx hops and stops at the first IP not in `trustedProxies` — the real client IP, immune to forged leftmost entries.
3. **IPv6 `/64` Normalization (`normalizeIpForRateLimit`):** Expands `::` shorthand and keeps only the first 64 bits (`xxxx:xxxx:xxxx:xxxx::/64`), neutralizing `/128` address-rotation attacks while stripping `::ffff:` IPv4-mapped prefixes.
4. **Normalized Email + HMAC (`hashIdentifier`):** Trimming and lowercasing stops case-variation bypasses, and HMAC-SHA256 prevents raw email addresses from appearing in Redis keys or logs.
5. **Authenticated vs Unauthenticated Separation:** Authenticated traffic keys on `tenantId` + `userId`/`apiKeyId`, keeping office NAT teammates isolated from one another.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant Attacker as Attacker (Spoofing XFF)
    participant CDN as Trusted CDN (198.51.100.1)
    participant ALB as Trusted ALB (10.0.1.5)
    participant API as Auth API (/login)
    participant R as Redis

    Attacker->>CDN: POST /login (email=" Alice@Ex.com ", X-Forwarded-For: 9.9.9.9)
    CDN->>ALB: Forward (XFF: 9.9.9.9, 203.0.113.77)
    ALB->>API: Forward (peer=10.0.1.5, XFF: 9.9.9.9, 203.0.113.77, 198.51.100.1)
    Note over API: Walk XFF right-to-left:\n198.51.100.1 (trusted) -> skip\n203.0.113.77 (untrusted) -> REAL IP!
    Note over API: Normalize email -> "alice@ex.com" -> HMAC
    API->>R: Check rl:anon:ip:203.0.113.77 & rl:anon:ip_email:...
    R-->>API: Denied (exceeded 5 attempts)
    API-->>Attacker: 429 Too Many Requests (Retry-After: 20)
```

---

## 7. Data Model & Constraints Required

### Trusted Proxy Configuration (App / Gateway)

```js
// Exact IPs or CIDR ranges of your CDN (Cloudflare/CloudFront) and internal ALB/Nginx
const TRUSTED_PROXY_CIDRS = [
  '127.0.0.1/32',
  '10.0.0.0/8',
  '172.16.0.0/12',
  '198.51.100.0/24',
];
```

### Redis Key Namespace Convention

```redis
# Unauthenticated IP / IPv6-/64 bucket
rl:anon:ip:2001:0db8:85a3:0000::/64

# Unauthenticated composite IP + HMAC(normalized_email) bucket
rl:anon:ip_email:203.0.113.77:9f86d081884c7d659a2feaa0c55ad015

# Authenticated tenant + user / API key bucket
rl:auth:tenant_91:user:usr_42
rl:auth:tenant_91:key:ak_live_88
```

---

## 8. Trace Tables (Naive vs Fixed)

Scenario: Attacker at `203.0.113.77` sends 6 `/login` requests for `alice@example.com` while spoofing `X-Forwarded-For: 1.1.1.1`, `1.1.1.2`, ..., `1.1.1.6` and varying case (`Alice@example.com`, `ALICE@example.com`).

### Naive Keying (`XFF[0]` + raw email)

| Req # | Spoofed `XFF[0]` | Raw Email | Naive Key | Bucket Count | Result |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `1.1.1.1` | `alice@example.com` | `rl:login:1.1.1.1:alice@example.com` | `1` | Allowed |
| 2 | `1.1.1.2` | `Alice@example.com` | `rl:login:1.1.1.2:Alice@example.com` | `1` | Allowed |
| 6 | `1.1.1.6` | `ALICE@example.com` | `rl:login:1.1.1.6:ALICE@example.com` | `1` | **Allowed (Bypassed!)** |

### Fixed Keying (Rightmost untrusted hop + normalized email HMAC)

| Req # | Parsed IP | Normalized Email | Composite Key (`ip_email`) | Bucket Count | Result |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `203.0.113.77` | `alice@example.com` | `rl:anon:ip_email:203.0.113.77:a1b2...` | `1` | Allowed |
| 5 | `203.0.113.77` | `alice@example.com` | `rl:anon:ip_email:203.0.113.77:a1b2...` | `5` | Allowed |
| 6 | `203.0.113.77` | `alice@example.com` | `rl:anon:ip_email:203.0.113.77:a1b2...` | `5` (empty) | **`429 Too Many Requests`** |

---

## 9. Round Trips, Locks & Consistency Level

- **Round Trips:** **1** Redis pipeline (or single multi-key Lua script using hash tags if checking 2–3 dimensions together) per request.
- **Locks:** None; atomic per-key evaluation in Redis.
- **Consistency Level:** Eventual across multi-region edge POPs if Redis is regional; linearizable within a single region.

---

## 10. Failure Modes & Edge Cases

1. **Misconfigured `trustedProxies` List:** If you forget to add a new ALB/CDN CIDR, `extractClientIp` treats the ALB itself as the untrusted client IP — causing *all* users to share the ALB's private IP and trip the rate limit globally.
2. **Corporate/University IPv6 `/48` or CGNAT IPv4:** `/64` is per-household/per-device-prefix; avoid masking IPv6 to `/32` or IPv4 to `/24` on `/login` unless under active attack, as it can block entire ISPs.
3. **Auth Middleware Ordering:** If rate limiting runs *before* JWT/API-key verification, `req.auth` is undefined and authenticated users get bucketed by IP. Run cheap IP pre-filtering at the edge, then run per-`userId`/`tenantId` limiting *after* auth verification.
4. **Account Lockout DoS:** A tight global `rl:anon:email:{hash}` bucket lets an attacker intentionally lock out a victim's email from anywhere. Keep the global email bucket looser (or pair with CAPTCHA/step-up MFA) and keep `(ip, email)` tight.

---

## 11. Security & Privacy Notes

- **GDPR / PII Compliance:** Raw IP addresses and emails are personal data under GDPR. Using `HMAC-SHA256(secret, value)` for Redis keys ensures Redis memory snapshots do not expose user emails or IPs in plaintext.
- **No Account Enumeration via Rate-Limit Responses:** Return the exact same `429` error body whether the normalized email exists in your database or not.
- **Separate Spoofed Header Stripping:** Configure your ingress proxy (Nginx `real_ip_recursive on`, Cloudflare `CF-Connecting-IP`) to sanitize headers at the boundary as defense-in-depth.

---

## 12. Datastore Variants

| Datastore / Layer | Keying Strategy | Notes |
| :--- | :--- | :--- |
| **Redis** | Hash-tagged or pipelined `rl:anon:ip:...`, `rl:auth:tenant:...` | Primary choice for sub-ms multi-dimension checks |
| **PostgreSQL** | `PRIMARY KEY (dimension, key_hash)` in `rate_limit_buckets` | Only for low-QPS admin/auth endpoints without Redis |
| **MySQL** | `VARCHAR(128) PRIMARY KEY` with composite `dimension:key_hash` | Same as PostgreSQL; watch hot-row contention |
| **SQLite** | Local auth-gateway bucket table keyed by `ip_subnet` / `user_id` | Single-node deployments only |
| **MongoDB / DynamoDB** | Partition key = `dimension#keyHash` with TTL attribute | Good for serverless API gateways |
| **Client State** | Per-user SDK retry-after backoff honoring server `429` | UX optimization only; never trusted by server |

---

## 13. Test Checklist

- [ ] **Leftmost XFF Spoofing:** Send `X-Forwarded-For: 1.2.3.4` from an untrusted peer and from a trusted proxy; verify `extractClientIp` ignores `1.2.3.4` in both cases.
- [ ] **IPv6 `/64` Normalization:** Send requests from `2001:db8:1:2::1` and `2001:db8:1:2:ffff::99`; verify both resolve to `2001:0db8:0001:0002::/64`.
- [ ] **Email Case/Whitespace Normalization:** Verify `Alice@Example.com` and ` alice@example.com ` map to the exact same HMAC key.
- [ ] **Shared Office NAT Isolation:** Authenticate two users (`user_1`, `user_2`) from the same IP; exhaust `user_1`'s quota and verify `user_2` still gets `200 OK`.
- [ ] **Missing Proxy CIDR Guard:** Test `extractClientIp` when `remoteAddr` is not in `trustedProxies` and verify `X-Forwarded-For` is ignored.

---

## 14. When NOT to Use It

- **Public Static Assets / CDN Cache Hits:** Rate-limiting static JS/CSS/images per user adds Redis overhead for zero benefit; let the CDN cache absorb them.
- **Webhook Ingestion from Fixed Vendor IPs:** Webhooks from Stripe/GitHub arrive from a small set of vendor IPs; key by `tenantId` or signature/endpoint, never by IP, or you will drop legitimate tenant events.

---

## 15. Related Patterns

- [Rate-Limiting Algorithms](./00-rate-limiting-algorithms.md) — Token Bucket and Sliding Window mechanics used with these keys.
- [Quota and Credit Systems](./02-quota-and-credit-systems.md) — Enforcing hard monthly/daily tenant usage caps in SQL.
- [Idempotent Webhooks](../01-idempotency/04-idempotent-webhooks.md) — Handling high-volume vendor webhooks without IP throttling.

---

## 16. Interview Questions

1. **Why must you parse `X-Forwarded-For` from right to left (rightmost untrusted hop) instead of taking the first element?**
   <details><summary>Answer</summary>
   Each proxy appends the connecting peer's IP to the right of `X-Forwarded-For`. An attacker can send a forged `X-Forwarded-For: 1.2.3.4` header on the initial request, making `1.2.3.4` the leftmost element. Walking from right to left and skipping only your known trusted proxy IPs stops at the actual client IP that connected to your edge.
   </details>

2. **Why do we normalize IPv6 addresses to `/64` for rate limiting, and why shouldn't we key authenticated endpoints by IP at all?**
   <details><summary>Answer</summary>
   ISPs assign residential users a `/64` IPv6 prefix containing $2^{64}$ addresses; keying by `/128` lets an attacker rotate IPs on every request. Conversely, authenticated endpoints should key by `userId`, `tenantId`, or `apiKeyId` because multiple legitimate users often share a single corporate NAT or mobile CGNAT IPv4 address.
   </details>

3. **How do you prevent credential stuffing on `/login` without letting an attacker lock out a legitimate user's account?**
   <details><summary>Answer</summary>
   Use a tight rate limit on the composite key `(ip_subnet, normalized_email)` (e.g., 5 attempts/min) and a looser limit on `normalized_email` alone (or trigger step-up CAPTCHA/MFA rather than a hard block on the global email key), so a distributed botnet is slowed down without enabling trivial account-lockout DoS.
   </details>

---

## 17. Exercises

1. **Implement CIDR Matching:** Replace `isTrustedProxy` with a real IPv4/IPv6 CIDR matcher and verify it handles `10.0.0.0/8` and `2606:4700::/32`.
2. **Dual-Bucket Middleware:** Combine `buildRateLimitDescriptors` with `checkTokenBucket` from [Rate-Limiting Algorithms](./00-rate-limiting-algorithms.md) so a request is rejected if *any* descriptor's bucket is empty, returning the maximum `Retry-After` across denied buckets.

---

## 18. Summary

- **Unauthenticated routes (`/login`, `/signup`):** Key by **rightmost untrusted `X-Forwarded-For` IP** (masked to **`/64`** for IPv6) **+ HMAC of normalized email**.
- **Authenticated routes:** Key by **`userId` / `tenantId` / `apiKeyId`** to avoid throttling shared NAT IPs.
- Never trust `X-Forwarded-For` if the direct TCP peer is not a trusted proxy.

---

## 19. Further Reading

- MDN Web Docs: *`X-Forwarded-For` Header Security Considerations*
- Adam Pritchard: *The Perils of the "Real" Client IP* (Rightmost untrusted hop algorithm)
- OWASP Cheat Sheet: *Credential Stuffing Prevention*

---
**Navigation:** [Previous: Rate-Limiting Algorithms](./00-rate-limiting-algorithms.md) | [Section Index](./README.md) | [Next: Quota and Credit Systems](./02-quota-and-credit-systems.md)

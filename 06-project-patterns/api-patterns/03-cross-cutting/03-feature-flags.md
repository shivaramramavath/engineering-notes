# Feature Flags

> **Intent:** Inject a `FeatureFlags` interface (`isEnabled(flagKey, context)`), keep evaluation at **1 decision point**, and remove temporary release flags once 100% rolled out.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend / Delivery & Architecture |
| **Prerequisites** | [Module Overview](./README.md), [Request Context & Correlation IDs](./04-request-context-and-correlation-ids.md) |
| **Datastores** | In-Memory Config / Redis / Flag Provider SDK |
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
Feature flags let teams deploy dark code and roll out changes gradually, but poorly structured flags quickly turn a codebase into an untestable maze. When `if (process.env.ENABLE_V2_BILLING === 'true')` is scattered across controllers, services, and repositories, a single request can evaluate the same flag multiple times—producing inconsistent behavior mid-request if a dynamic flag updates—and temporary release flags linger for years as dead-code branches.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Scattered global env/SDK checks at multiple layers
export async function checkoutNaive(req, order) {
  if (process.env.NEW_TAX_ENGINE === 'true') { // Decision point 1
    order.tax = await calculateNewTax(order);
  } else {
    order.tax = await calculateOldTax(order);
  }

  // Elsewhere in another file during the same request:
  if (await flagSdk.get('new-tax-engine', req.user.id)) { // Decision point 2 (can disagree!)
    await saveNewTaxBreakdown(order);
  }
}
```
**Why the naive approach breaks:**
- **Split-brain evaluation:** Evaluating the same flag in two places (or mixing `env` and a dynamic SDK) can return `true` for tax calculation and `false` for persistence if a rollout percentage changes mid-request.
- **Untestable global coupling:** Reading `process.env` or a global singleton SDK directly inside domain functions forces tests to mutate global state.
- **Flag debt:** Without explicit ownership and cleanup, 50% of `if/else` branches in production become permanent, untested dead paths.

## 3. Forces and Constraints
- **Dependency Injection:** Domain services accept a `FeatureFlags` port (`isEnabled(flagKey, context)`), never importing a vendor SDK or reading `process.env` directly.
- **Single Decision Point:** Evaluate a flag **once** at the entry/orchestration boundary of a use case and select the strategy/implementation there, rather than sprinkling `if (flag)` inside nested helpers.
- **Deterministic Bucketing:** Percentage rollouts must hash `(flagKey + tenantId/userId)` deterministically so a user does not flip between old and new behavior on every refresh.
- **Safe Fallback:** If the flag store/provider is unreachable, `isEnabled` must fail closed to a safe default (`false`) without crashing the request.
- **Lifecycle Hygiene:** Temporary release flags have an expiration/cleanup ticket; long-lived operational kill switches are explicitly categorized as such.

## 4. The Pattern
Inject a `FeatureFlags` interface into the service/router factory. Evaluate `flags.isEnabled(flagKey, ctx)` at **one decision point** to choose the execution path or strategy, and delete the flag + old branch once 100% rolled out.

```mermaid
flowchart TD
    Req["Request + Context (tenantId, actorId)"] --> Entry["Single Decision Point (Service / Router)"]
    Entry -->|"flags.isEnabled('new_tax_engine', ctx)"| Check{"Enabled?"}
    Check -->|true| V2["Strategy V2 (New Tax Engine)"]
    Check -->|false / fallback| V1["Strategy V1 (Legacy Tax Engine)"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
interface FeatureFlags:
  isEnabled(flagKey, context) -> boolean

function createCheckoutService(flags, oldTaxEngine, newTaxEngine, repo):
  function processCheckout(ctx, order):
    // 1 decision point for the entire checkout flow
    useNewEngine = flags.isEnabled("new_tax_engine", {
      tenantId: ctx.tenantId,
      actorId: ctx.actorId
    })
    taxEngine = useNewEngine ? newTaxEngine : oldTaxEngine
    taxResult = taxEngine.calculate(order)
    return repo.saveOrderWithTax(ctx.tenantId, order, taxResult)
```

### Clean JavaScript Implementation
```js
import crypto from 'node:crypto';

/**
 * Deterministic percentage bucketing (0..99) for consistent rollouts.
 */
function bucketFor(flagKey, subjectId) {
  const digest = crypto
    .createHash('sha256')
    .update(`${flagKey}:${subjectId}`)
    .digest();
  return digest.readUInt32BE(0) % 100;
}

/**
 * In-memory / Redis-backed FeatureFlags adapter implementing the port:
 * { isEnabled(flagKey, context): Promise<boolean> | boolean }
 */
export function createFeatureFlags(flagDefinitions = {}) {
  return {
    isEnabled(flagKey, context = {}) {
      const rule = flagDefinitions[flagKey];
      if (!rule || rule.enabled === false) return false;

      // Explicit tenant allowlist
      if (Array.isArray(rule.allowTenants) && rule.allowTenants.includes(context.tenantId)) {
        return true;
      }

      // Percentage rollout scoped by tenantId (fallback to actorId)
      if (typeof rule.rolloutPercent === 'number') {
        const subject = context.tenantId ?? context.actorId;
        if (!subject) return false;
        return bucketFor(flagKey, subject) < rule.rolloutPercent;
      }

      return Boolean(rule.enabled);
    },
  };
}

/**
 * Service evaluates the flag at ONE decision point and delegates cleanly.
 */
export function createCheckoutService({ flags, legacyTaxEngine, v2TaxEngine, orderRepo }) {
  return {
    async processCheckout(ctx, order) {
      const useV2 = await Promise.resolve(
        flags.isEnabled('checkout_v2_tax', {
          tenantId: ctx.tenantId,
          actorId: ctx.actorId,
        })
      );

      // Single decision point: selected engine handles calculation + breakdown format
      const taxEngine = useV2 ? v2TaxEngine : legacyTaxEngine;
      const taxBreakdown = await taxEngine.calculate(ctx, order);

      return orderRepo.saveWithTax(ctx.tenantId, order, taxBreakdown);
    },
  };
}
```

### Step-by-Step Explanation
1. **Consistent Bucketing (`bucketFor`):** Uses a SHA-256 hash of `flagKey:subjectId` modulo 100 so a given tenant stays consistently in or out of a 25% rollout across all servers and requests.
2. **Clean Port (`FeatureFlags`):** The service depends only on `flags.isEnabled(flagKey, context)`. In tests, you pass `{ isEnabled: () => true }` or `{ isEnabled: () => false }` with zero environment mutation.
3. **One Decision Point:** `processCheckout` evaluates `checkout_v2_tax` once and picks `v2TaxEngine` or `legacyTaxEngine`. Both engines return the same `taxBreakdown` contract, so downstream persistence code has zero `if (flag)` branches.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Svc as CheckoutService
    participant Flags as FeatureFlags Port
    participant V2 as V2TaxEngine
    participant Repo as OrderRepo

    Client->>Svc: POST /checkout
    Svc->>Flags: isEnabled("checkout_v2_tax", { tenantId, actorId })
    Flags-->>Svc: true (deterministic bucket < rolloutPercent)
    Svc->>V2: calculate(ctx, order)
    V2-->>Svc: taxBreakdown
    Svc->>Repo: saveWithTax(tenantId, order, taxBreakdown)
    Repo-->>Client: 201 Created
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE feature_flags (
  flag_key        TEXT PRIMARY KEY,
  enabled         BOOLEAN NOT NULL DEFAULT FALSE,
  rollout_percent SMALLINT NOT NULL DEFAULT 0 CHECK (rollout_percent BETWEEN 0 AND 100),
  allow_tenants   JSONB NOT NULL DEFAULT '[]'::jsonb,
  flag_type       TEXT NOT NULL CHECK (flag_type IN ('release', 'ops_kill_switch', 'experiment')),
  owner           TEXT NOT NULL,
  remove_after    DATE NULL,
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## 8. Trace Tables (Naive vs Fixed)

| Step | Naive (Scattered Checks) | Fixed (1 Decision Point + Port) |
| :--- | :--- | :--- |
| 1 | `checkoutNaive` reads `process.env.NEW_TAX_ENGINE` -> `true`. | `processCheckout` calls `flags.isEnabled('checkout_v2_tax', ctx)` -> `true`. |
| 2 | Tax calculated with V2 engine. | `v2TaxEngine` selected; calculates `taxBreakdown`. |
| 3 | Dynamic flag flipped to `false` mid-request; helper calls `flagSdk.get()` -> `false`. | Downstream `orderRepo.saveWithTax` does not re-evaluate flag; persists `taxBreakdown`. |
| 4 | **Result:** V2 tax saved without V2 breakdown (corrupt state). | **Result:** Entire request uses one consistent strategy. |

## 9. Round Trips, Locks & Consistency Level
- **Round Trips:** Flag evaluation should be **0 network round trips** per request—read from an in-memory cache refreshed in the background (or pushed via Redis Pub/Sub / SSE).
- **Locks:** None; flag reads are lock-free memory lookups.
- **Consistency Level:** Eventual consistency (1–30 seconds propagation) is acceptable for rollouts; within a single request, evaluating once guarantees request-local consistency.

## 10. Failure Modes & Edge Cases
- **Flag Provider Outage:** If Redis or a third-party flag service is down, `isEnabled` must catch the error, log a warning, and return the safe default (`false`).
- **Stale Flag Accumulation:** Set `remove_after` on every `release` flag and run a monthly cleanup check to delete the flag and old code branch once at 100%.
- **Flag Combinatorial Explosion:** Avoid nesting Flag A inside Flag B; if two features interact, compose them behind one strategy interface.

## 11. Security & Privacy Notes
- **Never Expose Internal Flags Blindly:** Do not dump all server-side feature flags (e.g., `allow_tenants` UUIDs or unreleased security features) to the browser. Send only the evaluated boolean map for the authenticated user.
- **Server-Side Enforcement:** If a flag gates a paid or privileged capability, always evaluate it on the server; never trust a client-sent `?feature_x=true` query param in production.

## 12. Datastore Variants
- **PostgreSQL / MySQL / SQLite:** Store authoritative flag rules in `feature_flags` for admin UIs, and sync to app memory every few seconds.
- **Redis:** Store flag JSON in `flags:{flagKey}` with Pub/Sub invalidation so all API nodes update within milliseconds without hitting SQL on every request.
- **MongoDB / DynamoDB:** Single configuration document/item cached in-process with a short TTL.
- **Client State:** Receive a pre-evaluated `{ "checkout_v2_tax": true }` dictionary in `/me` or bootstrap payload; re-evaluate on session refresh.

## 13. Test Checklist
- [ ] Test both `isEnabled() === true` and `isEnabled() === false` paths for `processCheckout`.
- [ ] Verify `bucketFor` returns the same bucket for the same `(flagKey, tenantId)` across repeated calls.
- [ ] Verify `allowTenants` overrides `rolloutPercent: 0` for beta tenants.
- [ ] Verify `isEnabled` returns `false` (fail-closed) when `flagKey` is unknown or `enabled` is `false`.

## 14. When NOT to Use It
- **Permanent tenant plan entitlements** (e.g., "Pro plan gets 100 seats") — model those as billing/entitlements in the domain, not temporary feature flags.
- **Static startup configuration** (DB URLs, port numbers) — use [Config and Secrets Boundaries](./05-config-and-secrets-boundaries.md).

## 15. Related Patterns
- [Request Context and Correlation IDs](./04-request-context-and-correlation-ids.md)
- [Config and Secrets Boundaries](./05-config-and-secrets-boundaries.md)
- [Authorisation Enforcement Points](./02-authorisation-enforcement-points.md)

## 16. Interview Questions
1. **Why should a feature flag be evaluated at a single decision point per request?**
   <details><summary>Answer</summary>Evaluating the same flag in multiple places risks split-brain behavior if the flag changes mid-request, and scatters conditional branches throughout the codebase, making testing and eventual flag removal much harder.</details>
2. **How do you ensure a 10% rollout gives a user a consistent experience across multiple stateless API servers?**
   <details><summary>Answer</summary>Use deterministic hashing (`hash(flagKey + ":" + tenantId) % 100 < rolloutPercent`) instead of `Math.random()`. Every server computes the exact same bucket for that tenant.</details>
3. **What is the difference between a release flag and an ops kill switch?**
   <details><summary>Answer</summary>A release flag is temporary and must be deleted once the feature is 100% rolled out; an ops kill switch is long-lived to shed non-critical load (e.g., disabling expensive recommendations during an incident).</details>

## 17. Exercises
1. Refactor a function with 3 scattered `if (flags.isEnabled('dark_mode_v2'))` checks into a strategy pattern with 1 decision point.
2. Add a `RedisFeatureFlags` adapter that reads from an in-memory `Map` refreshed via Redis Pub/Sub and falls back to `false` on error.

## 18. Summary
- Inject a `FeatureFlags` interface (`isEnabled(flagKey, context)`) instead of reading global `env` or SDK singletons.
- Evaluate each flag at **1 decision point** using deterministic hashing for percentage rollouts.
- Treat release flags as temporary debt—delete the flag and legacy branch once 100% rolled out.

## 19. Further Reading
- [Martin Fowler — Feature Toggles (Managing Technical Debt)](https://martinfowler.com/articles/feature-toggles.html)
- [OpenFeature Specification](https://openfeature.dev/docs/reference/intro/)

---
**Navigation:** [Previous: Authorisation Enforcement Points](./02-authorisation-enforcement-points.md) | [Section Index](./README.md) | [Next: Request Context and Correlation IDs](./04-request-context-and-correlation-ids.md)

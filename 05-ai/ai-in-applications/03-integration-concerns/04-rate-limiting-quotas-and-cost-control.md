# Rate Limiting, Quotas & Cost Control (AI Integration Pattern)

> Enforcing per-tenant RPM limits, daily token/dollar budgets, `max_tokens` caps, and pre-flight/post-flight token accounting using Redis (`Cache` port) and `LLMClient` usage metadata.

| Metadata | Value |
| :--- | :--- |
| **Category** | Integration Concern |
| **Level** | Intermediate |
| **Tools Involved** | FastAPI + Express / NestJS + Redis (`Cache`) + `LLMClient` + `Tracer` |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`./02-caching-layers.md`](./02-caching-layers.md) |
| **Time to Implement** | 25–35 minutes |
| **Status** | Complete (offline verified with `InMemoryCache`; live Redis unverified — requires external service) |

---

## Table of Contents
1. [When to Use (and When NOT to Use)](#1-when-to-use-and-when-not-to-use)
2. [Component-Choice & Role Table](#2-component-choice--role-table)
3. [Architecture & Data Flow](#3-architecture--data-flow)
4. [Interfaces Used (Ports)](#4-interfaces-used-ports)
5. [Python Implementation (FastAPI / Service Layer)](#5-python-implementation-fastapi--service-layer)
6. [TypeScript Implementation (NestJS / Express / Next.js)](#6-typescript-implementation-nestjs--express--nextjs)
7. [Python vs TypeScript Differences & Language Bridging](#7-python-vs-typescript-differences--language-bridging)
8. [Failure Modes, Retries & Guardrails](#8-failure-modes-retries--guardrails)
9. [Test Plan & Contract Verification](#9-test-plan--contract-verification)
10. [Observability, Caching & Cost Control](#10-observability-caching--cost-control)
11. [Interview Questions](#11-interview-questions)
12. [Further Reading](#12-further-reading)

---

## 1. When to Use (and When NOT to Use)
- **Use When:** Exposing multi-tenant AI endpoints where one noisy or abusive tenant can exhaust shared upstream LLM TPM/RPM quotas or run up unbounded token bills.
- **Avoid / Simplify When:** Running an internal single-team prototype with a fixed-cost local ML model (`Predictor`) and no external token billing.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **Redis `Cache`** | Per-tenant RPM counter + daily token/budget ledger | Sub-ms atomic counters (`INCR`/`INCRBY` + `EXPIRE` in live Redis) | `Cache` |
| **Pre-flight Estimator** | Reserves `input_tokens + max_tokens` before calling LLM | Prevents concurrent requests from overshooting budget | — |
| **Post-flight Reconciler** | Adjusts ledger with actual `usage.input_tokens + output_tokens` | Charges exact consumed tokens after response/stream ends | `LLMClient` |
| **Model Router** | Downgrades or blocks when soft quota is reached | Preserves service continuity via cheaper model or `429`/`402` | `Predictor` / `LLMClient` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Req["Request (tenant_id, prompt, max_tokens)"] --> RPM["Check rl:tenant:rpm"]
    RPM -->|"> limit"| R429["429 Too Many Requests"]
    RPM -->|"OK"| Budget["Reserve budget:tenant:daily_tokens"]
    Budget -->|"> quota"| R402["429 / 402 Quota Exceeded"]
    Budget -->|"OK"| LLM["LLMClient.generate / stream"]
    LLM --> Reconcile["Reconcile actual usage tokens"]
    Reconcile --> Out["200 Response + X-RateLimit-* Headers"]
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Cache` (`rl:{tenant_id}:rpm`, `budget:{tenant_id}:daily_tokens`)
- `LLMClient` (`Usage.input_tokens`, `Usage.output_tokens`)
- `Tracer` (records `gen_ai.usage.*` and `quota.remaining`)

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`. In production Redis, use atomic Lua scripts or `INCRBY` + `EXPIRE` instead of `get` + `set`.

```python
from ports import Cache


class QuotaExceededError(Exception):
    pass


async def enforce_rpm_and_budget(
    cache: Cache,
    tenant_id: str,
    *,
    rpm_limit: int,
    token_budget: int,
    estimated_tokens: int,
) -> None:
    rpm_key = f"rl:{tenant_id}:rpm"
    current_rpm = int((await cache.get(rpm_key)) or "0")
    if current_rpm >= rpm_limit:
        raise QuotaExceededError("RPM limit exceeded")
    await cache.set(rpm_key, str(current_rpm + 1), ttl_seconds=60)

    budget_key = f"budget:{tenant_id}:daily_tokens"
    used_tokens = int((await cache.get(budget_key)) or "0")
    if used_tokens + estimated_tokens > token_budget:
        raise QuotaExceededError("Daily token budget exceeded")
    await cache.set(
        budget_key, str(used_tokens + estimated_tokens), ttl_seconds=86400
    )
```

**Observed Output (scratch-verified):**
```text
test_03_00_to_05.py::test_04_rate_limiting_and_budget PASSED             [ 83%]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
import type { Cache } from "./ports.js";

export async function enforceQuota(
  cache: Cache,
  tenantId: string,
  rpmLimit: number,
  tokenBudget: number,
  estimatedTokens: number,
): Promise<void> {
  const rpmKey = `rl:${tenantId}:rpm`;
  const curRpm = Number((await cache.get(rpmKey)) ?? "0");
  if (curRpm >= rpmLimit) {
    throw new Error("RPM limit exceeded");
  }
  await cache.set(rpmKey, String(curRpm + 1), 60);

  const budgetKey = `budget:${tenantId}:daily_tokens`;
  const used = Number((await cache.get(budgetKey)) ?? "0");
  if (used + estimatedTokens > tokenBudget) {
    throw new Error("Daily token budget exceeded");
  }
  await cache.set(budgetKey, String(used + estimatedTokens), 86400);
}
```

**Observed Output (scratch-verified):**
```text
✓ 04: enforces per-tenant RPM and daily token budget 0ms
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Atomic Redis Increments:** Both FastAPI (`redis.asyncio`) and NestJS/Express (`ioredis` / `node-redis`) should use atomic `INCRBY` + `EXPIRE` (or a sliding-window Lua script) in production so concurrent requests never lose counts.
- **Standard Response Headers:** Return `Retry-After`, `X-RateLimit-Remaining`, and `X-Token-Budget-Remaining` consistently from both Python and TypeScript gateways.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| RPM-only limiting without token caps | One `100k`-token prompt exhausts upstream TPM | Enforce **both** RPM and `estimated_tokens` + `max_tokens` caps |
| Non-atomic `get` + `set` under concurrency | Race condition allows quota overshoot | Use Redis `INCRBY` / Lua script in production |
| Streaming response aborts before final `usage` chunk | Unaccounted token spend | Reserve `input + max_tokens` pre-flight; reconcile actuals on stream completion |
| Missing `max_tokens` on `LLMRequest` | Runaway output generation | Always set a server-side default `max_tokens` cap per tier |

---

## 9. Test Plan & Contract Verification
- **Unit Tests:** Assert `QuotaExceededError` / `Error` is raised on the 3rd request when `rpm_limit=2` and when `used + estimated_tokens > token_budget`.
- **Live Redis:** `unverified (requires external service)`.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Emit `tenant.id`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, and `quota.blocked` on `Tracer` spans; alert when any tenant hits 80% of daily budget.
- **Cost Control:** Combine per-tenant quotas with [`./02-caching-layers.md`](./02-caching-layers.md) and [`../02-combination-patterns/03-ml-classifier-as-router-and-guardrail-in-front-of-an-llm.md`](../02-combination-patterns/03-ml-classifier-as-router-and-guardrail-in-front-of-an-llm.md) (routing simple queries to cheaper models).

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why is RPM (requests per minute) alone insufficient for LLM rate limiting?</summary>

- **Concise Answer:** A single LLM request can contain 500 tokens or 100,000 tokens. Upstream providers enforce TPM (tokens per minute) and bill per token, so RPM alone lets one large prompt starve other tenants.
- **Go Deeper:** Enforce RPM, TPM (estimated input + `max_tokens`), and a daily/monthly dollar or token budget.
- **Common Trap:** Counting tokens *only* after the LLM responds, which allows parallel bursts to overshoot the budget before the counter updates.
</details>

<details>
<summary>2. [Advanced] How do you account for tokens accurately during SSE streaming?</summary>

- **Concise Answer:** Reserve `estimated_input_tokens + max_tokens` in Redis *before* opening the stream, then reconcile the difference (`reserved - actual_total`) when the final `StreamChunk` with `usage` arrives (or estimate from emitted chunks if the client disconnects early).
- **Go Deeper:** In OpenAI-compatible APIs, set `stream_options={"include_usage": True}` so the final chunk carries exact token counts.
- **Common Trap:** Forgetting `include_usage`, leaving streaming requests unbilled in your tenant ledger.
</details>

---

## 12. Further Reading
- [`./02-caching-layers.md`](./02-caching-layers.md)
- [`../02-combination-patterns/03-ml-classifier-as-router-and-guardrail-in-front-of-an-llm.md`](../02-combination-patterns/03-ml-classifier-as-router-and-guardrail-in-front-of-an-llm.md)
- [`../02-combination-patterns/13-multi-tenant-ai-backend.md`](../02-combination-patterns/13-multi-tenant-ai-backend.md)

---

**Navigation:** [Prev: Idempotency, Retries & Timeouts](./03-idempotency-retries-and-timeouts.md) | [Module Index](./README.md) | [Next: Observability](./05-observability.md)

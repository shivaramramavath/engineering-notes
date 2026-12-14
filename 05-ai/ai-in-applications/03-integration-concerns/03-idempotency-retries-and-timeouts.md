# Idempotency, Retries & Timeouts (AI Integration Pattern)

> Protecting AI endpoints and workers from duplicate token spend, hung upstream LLM sockets, and transient `429`/`503` failures using `Idempotency-Key` replay (`Cache`), bounded timeouts, and jittered exponential backoff.

| Metadata | Value |
| :--- | :--- |
| **Category** | Integration Concern |
| **Level** | Intermediate |
| **Tools Involved** | FastAPI + Express / NestJS + Redis (`Cache`, `Queue`) + `LLMClient` / `Predictor` |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../../../06-project-patterns/README.md`](../../../06-project-patterns/README.md) |
| **Time to Implement** | 25–35 minutes |
| **Status** | Complete (offline verified; live Redis unverified — requires external service) |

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
- **Use When:** Calling external LLM providers (which exhibit `429` rate limits, `503` spikes, and occasional hung streams) or exposing `POST` endpoints that mutate state or trigger expensive inference.
- **Avoid / Simplify When:** Retrying **non-idempotent** side effects (e.g., sending an email or charging a card inside a `Tool`) without an `Idempotency-Key`, or retrying `400 Bad Request` / schema validation errors that will never succeed.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **Redis `Cache`** | Stores `idem:{tenant}:{key}` response | Fast atomic replay on client retry without re-invoking LLM | `Cache` |
| **Bounded Timeout** | `asyncio.wait_for` (Py) / `AbortController` + `Promise.race` (TS) | Prevents hung provider sockets from exhausting worker pools | — |
| **Jittered Backoff** | Retries transient `429`/`503`/timeout | Spreads retry bursts; avoids thundering herd | — |
| **Fallback Adapter** | Secondary model/provider on exhausted retries | Preserves availability when primary provider is degraded | `LLMClient` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client -->|"POST + Idempotency-Key"| API["API Handler"]
    API -->|"1. Check idem:tenant:key"| Cache["Redis Cache"]
    Cache -->|"Hit"| Replay["Return Stored Response (replayed=true)"]
    Cache -->|"Miss"| Retry["Retry Loop (bounded timeout + backoff)"]
    Retry -->|"429 / 503 / Timeout"| Retry
    Retry -->|"Success"| Store["Cache.set(idem:tenant:key, resp, ttl)"]
    Store --> Out["Return Response (replayed=false)"]
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Cache` (`idem:{tenant_id}:{idempotency_key}`)
- `LLMClient` / `Predictor`
- `Tracer` (records retry attempt count & timeout errors)

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
import asyncio
import json
import os
from typing import Any

from fastapi import FastAPI, Header
from ports import Cache, LLMClient, LLMRequest, Message

MODEL_NAME = os.getenv("MODEL_NAME", "fake-llm-v1")


class TransientUpstreamError(RuntimeError):
    pass


async def call_with_retry_and_timeout(
    fn: Any, *, timeout_s: float = 0.2, max_attempts: int = 3
) -> Any:
    last_exc: BaseException | None = None
    for attempt in range(1, max_attempts + 1):
        try:
            return await asyncio.wait_for(fn(), timeout=timeout_s)
        except (TransientUpstreamError, TimeoutError) as exc:
            last_exc = exc
            if attempt == max_attempts:
                break
            await asyncio.sleep(0.01 * (2 ** (attempt - 1)))
    assert last_exc is not None
    raise last_exc


def build_idempotent_app(cache: Cache, llm: LLMClient) -> FastAPI:
    app = FastAPI()

    @app.post("/v1/generate")
    async def generate_idempotent(
        body: dict[str, Any],
        idempotency_key: str | None = Header(default=None, alias="Idempotency-Key"),
    ) -> dict[str, Any]:
        tenant_id = str(body.get("tenant_id", "default"))
        if idempotency_key:
            store_key = f"idem:{tenant_id}:{idempotency_key}"
            existing = await cache.get(store_key)
            if existing is not None:
                return {**json.loads(existing), "replayed": True}

        resp = await call_with_retry_and_timeout(
            lambda: llm.generate(
                LLMRequest(
                    messages=[Message(role="user", content=str(body["prompt"]))],
                    model=MODEL_NAME,
                )
            )
        )
        payload = {"content": resp.content, "replayed": False}
        if idempotency_key:
            await cache.set(
                f"idem:{tenant_id}:{idempotency_key}",
                json.dumps(payload),
                ttl_seconds=3600,
            )
        return payload

    return app
```

**Observed Output (scratch-verified):**
```text
test_03_00_to_05.py::test_03_idempotency_retries_and_timeout PASSED      [ 66%]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
import express from "express";
import type { Cache, LLMClient } from "./ports.js";

const MODEL_NAME = process.env.MODEL_NAME ?? "fake-llm-v1";

export async function withRetryAndTimeout<T>(
  fn: () => Promise<T>,
  timeoutMs = 200,
  maxAttempts = 3,
): Promise<T> {
  let lastErr: unknown;
  for (let attempt = 1; attempt <= maxAttempts; attempt += 1) {
    try {
      return await Promise.race([
        fn(),
        new Promise<never>((_, reject) =>
          setTimeout(() => reject(new Error("UpstreamTimeout")), timeoutMs),
        ),
      ]);
    } catch (err) {
      lastErr = err;
      if (attempt === maxAttempts) break;
      await new Promise((r) => setTimeout(r, 5 * 2 ** (attempt - 1)));
    }
  }
  throw lastErr;
}

export function buildIdempotentApp(cache: Cache, llm: LLMClient) {
  const app = express();
  app.use(express.json());

  app.post("/v1/generate", async (req, res) => {
    const idemKey = req.header("Idempotency-Key");
    const tenantId = String(req.body.tenantId ?? "default");
    if (idemKey) {
      const existing = await cache.get(`idem:${tenantId}:${idemKey}`);
      if (existing !== null) {
        return res.json({ ...JSON.parse(existing), replayed: true });
      }
    }
    const resp = await withRetryAndTimeout(() =>
      llm.generate({
        messages: [{ role: "user", content: String(req.body.prompt) }],
        model: MODEL_NAME,
      }),
    );
    const payload = { content: resp.content, replayed: false };
    if (idemKey) {
      await cache.set(
        `idem:${tenantId}:${idemKey}`,
        JSON.stringify(payload),
        3600,
      );
    }
    return res.json(payload);
  });

  return app;
}
```

**Observed Output (scratch-verified):**
```text
✓ 03: retries transient errors, enforces timeout, and replays idempotent responses 46ms
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Cancellation Semantics:** `asyncio.wait_for` cancels the awaited Python coroutine on timeout; in TypeScript, `Promise.race` rejects the caller immediately, so you should also pass an `AbortController.signal` to `fetch`/SDK calls to actually abort the underlying HTTP socket.
- **Retry Budgets:** Keep retry budgets small (`max_attempts <= 3`) at the API layer; delegate longer retry schedules to Redis `Queue` workers.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Retrying non-transient `400`/`401`/`422` | Wasted latency; never succeeds | Retry **only** `429`, `500`/`502`/`503`/`504`, and network/timeout errors |
| Concurrent duplicate requests race | Both miss `Cache` and call LLM twice | Acquire a short `SET NX` lock (`idem_lock:{tenant}:{key}`) or return `409 Conflict` while in-flight |
| Retry storm during provider outage | Amplifies `429`s across all workers | Add full jitter (`random(0, base * 2^attempt)`) + circuit breaker |
| Unbounded per-attempt timeout | Total request latency = `attempts * timeout` | Enforce an outer **total deadline** across all retry attempts |

---

## 9. Test Plan & Contract Verification
- **Unit Tests:** Mock flaky upstream failing twice with `TransientUpstreamError` / `429` and succeeding on attempt 3; mock slow upstream exceeding timeout and assert `TimeoutError` / `UpstreamTimeout`.
- **HTTP Idempotency Tests:** Send two `POST /v1/generate` requests with identical `Idempotency-Key` and assert `replayed=false` then `replayed=true` with `len(llm.calls) == 1`.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Emit `retry.attempt` and `idempotency.replayed` attributes on the `Tracer` span so spikes in upstream `429`s or client retries are visible.
- **Cost Control:** Idempotency replay prevents double-billing tokens when mobile/browser clients auto-retry flaky connections.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Which errors should you retry on an LLM API call, and which should you fail fast?</summary>

- **Concise Answer:** Retry `429 Too Many Requests` (respecting `Retry-After`), `5xx` server errors, and socket timeouts. Fail fast on `400` (bad prompt/schema), `401`/`403` (auth), and `422` (validation).
- **Go Deeper:** For structured output (`with_structured_output`), schema validation failures can be retried once with the validation error fed back to the model, which is a *repair* loop rather than a transport retry.
- **Common Trap:** Wrapping the entire `LLMClient` call in a blind `except Exception: retry()` loop.
</details>

<details>
<summary>2. [Advanced] What happens if two identical requests with the same `Idempotency-Key` arrive at the exact same millisecond?</summary>

- **Concise Answer:** Both will see a `cache.get` miss unless you use an atomic `SET key "IN_PROGRESS" NX EX 30` lock in Redis; the second request should either wait briefly or return `409 Conflict` (`Retry-After: 1`).
- **Go Deeper:** Also hash the request body into the idempotency record so reusing the same `Idempotency-Key` with a *different* payload returns `422 Unprocessable Entity` instead of silently replaying a mismatched response.
- **Common Trap:** Using `get` followed by `set` without `NX` and calling it atomic.
</details>

---

## 12. Further Reading
- [`../../../06-project-patterns/README.md`](../../../06-project-patterns/README.md)
- [`./01-queue-architecture-with-redis.md`](./01-queue-architecture-with-redis.md)
- [`./04-rate-limiting-quotas-and-cost-control.md`](./04-rate-limiting-quotas-and-cost-control.md)

---

**Navigation:** [Prev: Caching Layers](./02-caching-layers.md) | [Module Index](./README.md) | [Next: Rate Limiting, Quotas & Cost Control](./04-rate-limiting-quotas-and-cost-control.md)

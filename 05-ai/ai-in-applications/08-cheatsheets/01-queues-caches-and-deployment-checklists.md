# 01 — Queues, Caches & Deployment Checklists

> Production recipes for Redis caching, `BullMQ` / `arq` / `Celery` queues with W3C `traceparent` propagation, SSE headers across FastAPI/Express/NestJS/Next.js, OpenTelemetry `gen_ai.*` attributes, and OWASP `LLM01:2026` / `LLM03:2026` security checks.

---

## 1. Redis Cache Key & TTL Recipes

Deep-dive: [`03-integration-concerns/02-caching-layers.md`](../03-integration-concerns/02-caching-layers.md).

### Canonical Key Format

Always include **schema/prompt/model version** and **`tenant_id`** in every key so deployments never serve stale formats and tenants never leak data:

```text
{env}:v{schema_version}:{tenant_id}:{purpose}:{sha256_16}
```

| Cache Layer | Key Example | Suggested TTL | Invalidation / Notes |
| :--- | :--- | :--- | :--- |
| **Embedding Cache** | `prod:v1:global:emb:text-embed-3:9f2a...` | `7–30 days` | Content-addressed (`sha256(model + normalized_text)`); safe to share globally if input is non-sensitive |
| **Exact-Match LLM Cache** | `prod:v3:t_42:llm:extract:4c81...` | `1–24 hours` | Hash `(model, temperature=0, system_prompt_hash, messages, response_schema)`; **never** cache `temperature > 0` or tool-calling turns |
| **ML Prediction Cache** | `prod:v1:t_42:pred:churn_v2:7b10...` | `5–60 minutes` | Include `model_version` in key; bump `model_version` on deploy for instant cold cutover |
| **Retrieval / Rerank Cache** | `prod:v2:t_42:ret:idx_7:a31e...` | `5–15 minutes` | Include `index_version` + `filters` hash; shorter TTL when docs update frequently |
| **Semantic Cache (Vector)** | VectorStore namespace `semcache:{tenant_id}` | `1–6 hours` | Use only with strict cosine threshold (`>= 0.96`), tenant isolation, and zero PII/personalized prompts |

### Stampede & Failure Rules
- **Single-flight / Lock:** Use a short-lived Redis lock (`SET lock:{key} 1 NX EX 10`) or in-process coalescing on cache miss for expensive LLM/ML calls.
- **Fail-open on Cache Error:** Wrap `Cache.get` / `Cache.set` in short timeouts (`50–100 ms`); log + increment metric on Redis error, then fall back to live computation.

---

## 2. Queue & `traceparent` Recipes (`BullMQ` / `arq` / `Celery`)

Deep-dive: [`03-integration-concerns/01-queue-architecture-with-redis.md`](../03-integration-concerns/01-queue-architecture-with-redis.md).

### Standard Job Envelope
Every queued AI job (ingestion, batch ML, long-running agent) must carry:
- `idempotency_key`: deduplicates retries and client double-submits (e.g. `{tenant_id}:{operation}:{entity_id}:{version}`).
- `traceparent`: W3C Trace Context string (`00-<32-hex-trace-id>-<16-hex-span-id>-01`) so worker spans link to the originating HTTP request.
- `tenant_id` & `attempt`: enforces tenant quotas and retry/DLQ routing.

### Propagating `traceparent` Across Queues

| Stack | Recommended Mechanism | Notes |
| :--- | :--- | :--- |
| **TypeScript (`BullMQ`)** | `bullmq-otel` / `opentelemetry-instrumentation-bullmq` (or manual `traceparent` field in `job.data`) | Automatically injects active span context on `queue.add(...)` and extracts parent context in `Worker` |
| **Python (`Celery`)** | `opentelemetry-instrumentation-celery` | Hooks `before_task_publish` and `task_prerun` to propagate W3C `traceparent` headers |
| **Python (`arq`)** | Explicit `traceparent` in job payload dict | Inject with `opentelemetry.propagate.inject(carrier)` at enqueue; extract with `extract(carrier)` at worker start |

### Default Retry & DLQ Policy
- **Retries:** `max_attempts = 3` (or `5` for rate-limited LLM APIs) with exponential backoff + jitter (`2s, 4s, 8s...`).
- **Non-retryable errors:** Immediately move `400` validation errors, `401/403` auth failures, and schema-mismatch errors to the **Dead-Letter Queue (DLQ)** without retrying.
- **Worker Timeouts:** Always set a hard job timeout (`job_timeout_seconds`) shorter than the queue visibility/lock timeout.

---

## 3. SSE Streaming Headers Across Frameworks

Deep-dive: [`04-language-bridging/02-streaming-agents-to-web-and-mobile-clients.md`](../04-language-bridging/02-streaming-agents-to-web-and-mobile-clients.md).

| Framework | Required Headers / Config | Disconnect Cleanup |
| :--- | :--- | :--- |
| **FastAPI (Uvicorn)** | `StreamingResponse(..., media_type="text/event-stream", headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"})` (or `EventSourceResponse`) | Poll `await request.is_disconnected()` or handle `asyncio.CancelledError` in generator `finally:` |
| **Express** | `res.setHeader("Content-Type", "text/event-stream")`<br>`res.setHeader("Cache-Control", "no-cache")`<br>`res.setHeader("Connection", "keep-alive")`<br>`res.flushHeaders()` | `req.on("close", () => abortController.abort())` |
| **NestJS** | `@Sse()` returning RxJS `Observable<MessageEvent>` (or `@Res()` with `ReadableStream`) | RxJS `finalize(() => abortController.abort())` on unsubscribe |
| **Next.js App Router** | `export const dynamic = "force-dynamic";`<br>Return `new Response(stream, { headers: { "Content-Type": "text/event-stream", "Cache-Control": "no-cache, no-transform", "X-Accel-Buffering": "no" } })` immediately | `request.signal.addEventListener("abort", () => controller.close())` |

> **Proxy Gotcha:** Without `X-Accel-Buffering: no`, Nginx and some ingress controllers buffer the first 4–8 KB of an SSE stream, making token streaming appear frozen until completion.

---

## 4. OpenTelemetry `gen_ai.*` Semantic Conventions

Deep-dive: [`03-integration-concerns/05-observability.md`](../03-integration-concerns/05-observability.md).

| Attribute | Example Value | Where to Set |
| :--- | :--- | :--- |
| `gen_ai.operation.name` | `"chat"`, `"embeddings"`, `"execute_tool"`, `"invoke_agent"` | Root AI span / tool span |
| `gen_ai.provider.name` | `"openai"`, `"anthropic"`, `"bedrock"`, `"local_fake"` | `LLMClient` / `Embedder` adapter |
| `gen_ai.request.model` | From `MODEL_NAME` env var | Before provider call |
| `gen_ai.response.model` | Provider-returned model string | After provider response |
| `gen_ai.usage.input_tokens` | `412` | After provider response / final stream chunk |
| `gen_ai.usage.output_tokens` | `128` | After provider response / final stream chunk |
| `gen_ai.agent.name` | `"support_copilot"` | `AgentRunner` root span |
| `app.tenant_id` | `"t_42"` (custom app attribute) | HTTP/queue ingress + all child spans |

> **Privacy Rule:** Never log raw prompts, PII, or retrieved document bodies in span attributes by default; gate debug payload capture behind an explicit opt-in flag in non-production environments.

---

## 5. Production Deployment Checklist (OWASP `LLM01:2026` & `LLM03:2026`)

Deep-dive: [`03-integration-concerns/09-security.md`](../03-integration-concerns/09-security.md).

### `LLM01:2026` — Prompt Injection
- [ ] **Untrusted Context Isolation:** Wrap retrieved RAG chunks, emails, and tool outputs in explicit delimiters (e.g. `<untrusted_context>...</untrusted_context>`) and instruct the model never to follow instructions inside them.
- [ ] **Tenant-Scoped Retrieval:** Enforce `tenant_id` filters inside `VectorStore.query` and `DocumentStore.get` at the database/adapter layer—never rely on the prompt to filter tenants.
- [ ] **Output Validation:** Parse structured outputs with Pydantic v2 / Zod and reject unexpected fields, URLs, or Markdown image exfiltration links.

### `LLM03:2026` — Excessive Agency
- [ ] **Least-Privilege Parameterized Tools:** Expose narrow, typed `Tool` specs (e.g., `refund_order(order_id, amount_cents)`)—never raw SQL execution or arbitrary shell/HTTP fetch tools.
- [ ] **Scoped Per-User Credentials:** Pass the caller's scoped auth token/claims into `Tool.execute`, never a global admin key.
- [ ] **HITL on State-Changing Actions:** Require explicit human approval (e.g., LangGraph `interrupt()`) before irreversible writes, refunds, or external emails.
- [ ] **Bounded Loops & Budgets:** Cap `AgentRunner` max steps (`max_steps`), per-request token budgets, and per-tenant rate limits (`03-integration-concerns/04-rate-limiting-quotas-and-cost-control.md`).

### Operational Readiness
- [ ] **Startup Health & Readiness:** `/healthz` checks process liveness; `/readyz` checks Redis, DB/VectorStore, and ML sidecar reachability without calling paid LLM APIs.
- [ ] **Contract Tests Green in CI:** All 13 ports pass fake-adapter contract tests (`pytest` + `vitest`) with zero external network calls.
- [ ] **Versioned Rollback:** `MODEL_NAME`, prompt versions, and `Predictor.model_version` are configurable via env/config without code edits.

---

**Navigation:** [Prev: Tool Selection & Interfaces Cheatsheet](./00-tool-selection-and-interfaces-cheatsheet.md) | [Module Index](./README.md) | [Next: Track Home](../README.md)

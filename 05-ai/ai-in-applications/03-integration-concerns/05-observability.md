# Observability (AI Integration Pattern)

> End-to-end distributed tracing, token/cost telemetry, and PII-safe logging across FastAPI, Express/NestJS, and Redis queues using OpenTelemetry GenAI semantic conventions (`gen_ai.*`), W3C `traceparent` propagation, and the `Tracer` port.

| Metadata | Value |
| :--- | :--- |
| **Category** | Integration Concern |
| **Level** | Intermediate |
| **Tools Involved** | OpenTelemetry (`gen_ai.*`) + FastAPI + Express / NestJS + Redis (`BullMQ` / `arq` / Celery) + LangSmith / Langfuse / Arize Phoenix |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`./01-queue-architecture-with-redis.md`](./01-queue-architecture-with-redis.md) |
| **Time to Implement** | 25–35 minutes |
| **Status** | Complete (offline verified with `InMemoryTracer`; live OTLP collector unverified — requires external service) |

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
- **Use When:** Running any production AI service where you need to correlate HTTP requests, retrieval steps, ML predictions, LLM token usage, and async Redis worker jobs—and debug latency/quality regressions without leaking PII.
- **Avoid / Simplify When:** Logging full unredacted user prompts/documents in `INFO` logs or high-cardinality user IDs as metric labels (use trace span attributes with PII redaction instead).

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **OpenTelemetry (`gen_ai.*`)** | Vendor-neutral spans & metrics | Standardizes `gen_ai.operation.name`, `gen_ai.request.model`, `gen_ai.usage.*` across Python & TS | `Tracer` |
| **W3C `traceparent`** | Cross-process context propagation | Links HTTP API -> Redis `Queue` -> Worker -> Python ML service | `Queue` (`traceparent`) |
| **LangSmith / Langfuse / Phoenix** | LLM-specific trace viewer & evals | Adds prompt/completion diffing and online eval scoring on top of OTel/OTLP | — |
| **PII Redactor** | Scrubs emails/keys before span export | Prevents sensitive user data from landing in telemetry backends | — |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    API["API Span (trace_id)"] -->|"gen_ai.* + redacted preview"| Ret["Retriever / Predictor Span"]
    API -->|"inject traceparent"| Q["Redis Queue (BullMQ / arq / Celery)"]
    Q -->|"extract traceparent"| Worker["Worker Span (same trace_id)"]
    Worker -->|"gen_ai.usage.*"| LLM["LLMClient Span"]
    API --> OTLP["OTLP Collector (Langfuse / Phoenix / Grafana)"]
    Worker --> OTLP
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Tracer` (`start_span` -> `SpanHandle` with `set_attribute`, `record_exception`, `end`)
- `Queue` (`traceparent` field on `Job`)
- `LLMClient` (`Usage` metadata)

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
import os
import re

from ports import LLMClient, LLMRequest, Message, Tracer

MODEL_NAME = os.getenv("MODEL_NAME", "fake-llm-v1")
EMAIL_RE = re.compile(r"[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}")


def redact_pii(text: str) -> str:
    return EMAIL_RE.sub("[REDACTED_EMAIL]", text)


async def traced_chat(
    tracer: Tracer, llm: LLMClient, tenant_id: str, prompt: str
) -> str:
    with tracer.start_span(
        "chat",
        {
            "gen_ai.operation.name": "chat",
            "gen_ai.provider.name": "fake",
            "gen_ai.request.model": MODEL_NAME,
            "tenant.id": tenant_id,
            "prompt.preview": redact_pii(prompt),
        },
    ) as span:
        resp = await llm.generate(
            LLMRequest(messages=[Message(role="user", content=prompt)], model=MODEL_NAME)
        )
        span.set_attribute("gen_ai.response.model", resp.model)
        span.set_attribute("gen_ai.usage.input_tokens", resp.usage.input_tokens)
        span.set_attribute("gen_ai.usage.output_tokens", resp.usage.output_tokens)
        return resp.content
```

**Observed Output (scratch-verified with `InMemoryTracer`):**
```text
test_03_00_to_05.py::test_05_observability_genai_spans PASSED            [100%]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
import type { LLMClient, Tracer } from "./ports.js";

const MODEL_NAME = process.env.MODEL_NAME ?? "fake-llm-v1";

function redactPii(text: string): string {
  return text.replace(
    /[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}/g,
    "[REDACTED_EMAIL]",
  );
}

export async function tracedChat(
  tracer: Tracer,
  llm: LLMClient,
  tenantId: string,
  prompt: string,
): Promise<string> {
  const span = tracer.startSpan("chat", {
    "gen_ai.operation.name": "chat",
    "gen_ai.provider.name": "fake",
    "gen_ai.request.model": MODEL_NAME,
    "tenant.id": tenantId,
    "prompt.preview": redactPii(prompt),
  });
  try {
    const resp = await llm.generate({
      messages: [{ role: "user", content: prompt }],
      model: MODEL_NAME,
    });
    span.setAttribute("gen_ai.response.model", resp.model);
    span.setAttribute("gen_ai.usage.input_tokens", resp.usage.inputTokens);
    span.setAttribute("gen_ai.usage.output_tokens", resp.usage.outputTokens);
    return resp.content;
  } catch (err) {
    span.recordException(err);
    throw err;
  } finally {
    span.end();
  }
}
```

**Observed Output (scratch-verified with `InMemoryTracer`):**
```text
✓ 05: records OTel gen_ai.* attributes and redacts PII 3ms
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Span Lifecycle:** Python `SpanHandle` supports `with tracer.start_span(...) as span:` context management (automatically calling `record_exception` and `end`); TypeScript uses `try { ... } catch (err) { span.recordException(err); throw err; } finally { span.end(); }`.
- **Cross-Language Traces:** Both Python (`opentelemetry-sdk`) and TypeScript (`@opentelemetry/sdk-node`) export OTLP to the same collector and propagate W3C `traceparent` headers over HTTP, gRPC, and Redis queues (`bullmq-otel` / `opentelemetry-instrumentation-celery` / `arq` payload).

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Unredacted PII in span attributes | Compliance / privacy breach in OTLP backend | Redact emails/tokens/secrets *before* calling `set_attribute`, or disable prompt capture in prod |
| High-cardinality metric labels (`user_id`, `prompt`) | Prometheus / OTel collector OOM | Put `tenant.id` / `request_id` on **traces** (logs), never as unbounded Prometheus metric labels |
| Broken trace across Redis queue | Orphaned worker spans | Propagate `traceparent` via `Queue.enqueue` (`bullmq-otel` / Celery OTel / explicit field) |
| Synchronous OTLP export blocks API | Added tail latency | Use `BatchSpanProcessor` with bounded queue and async export |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Verify `InMemoryTracer` records `span.ended == True`, `gen_ai.operation.name`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, and `exceptions` on failure.
- **PII Redaction Tests:** Pass an email address in the prompt and assert the recorded span attribute contains `[REDACTED_EMAIL]` and not the raw email.
- **Live OTLP Collector / LangSmith / Langfuse:** `unverified (requires external service)`.

---

## 10. Observability, Caching & Cost Control
- **GenAI Semantic Conventions:** Standardize on `gen_ai.operation.name` (`chat`, `embeddings`, `execute_tool`), `gen_ai.provider.name`, `gen_ai.request.model`, `gen_ai.response.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, and `gen_ai.agent.name`.
- **Cost Attribution:** Aggregate `gen_ai.usage.*` grouped by `tenant.id` and `gen_ai.request.model` in your telemetry backend to reconcile against provider invoices.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why use OpenTelemetry `gen_ai.*` conventions instead of a proprietary tracing SDK only?</summary>

- **Concise Answer:** OTel `gen_ai.*` attributes are vendor-neutral, work across both Python and TypeScript services, and can be exported via OTLP to Langfuse, Arize Phoenix, Datadog, or Grafana without rewriting application code.
- **Go Deeper:** Behind the `Tracer` port, you can swap or dual-export to LangSmith for prompt-eval workflows while keeping infrastructure traces in your existing APM.
- **Common Trap:** Coupling service business logic directly to a single vendor's tracing decorator.
</details>

<details>
<summary>2. [Advanced] How do you preserve a single distributed trace when a TypeScript API enqueues a job to a Python worker via Redis?</summary>

- **Concise Answer:** Extract the active W3C `traceparent` (`00-{trace_id}-{span_id}-{flags}`) in the TypeScript API, store it on the Redis job payload (automatically via `bullmq-otel` or explicitly via `Queue.enqueue(..., { traceparent })`), and restore it as the parent context in the Python worker before starting the worker span.
- **Go Deeper:** On SSE or async jobs, also return `trace_id` in the API response/headers so support engineers can look up the exact trace from a user bug report.
- **Common Trap:** Starting a fresh root trace in the worker, which makes it impossible to tie slow worker executions back to the originating HTTP request.
</details>

---

## 12. Further Reading
- [OpenTelemetry GenAI Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [`./01-queue-architecture-with-redis.md`](./01-queue-architecture-with-redis.md)
- [`./06-testing-strategy.md`](./06-testing-strategy.md)

---

**Navigation:** [Prev: Rate Limiting, Quotas & Cost Control](./04-rate-limiting-quotas-and-cost-control.md) | [Module Index](./README.md) | [Next: Testing Strategy](./06-testing-strategy.md)

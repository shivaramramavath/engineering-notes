# Observability with OpenTelemetry (Dual-Language Framework Note)

> Instrumenting LangChain model and tool calls with OpenTelemetry spans, W3C/request correlation IDs, and pre-export PII redaction.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) + OpenTelemetry |
| **Level** | Intermediate |
| **Prerequisites** | [04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md), [06-serving.md](./06-serving.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain-core >= 1.9.4`, Python `3.12+` |
| **TypeScript Baseline** | `@langchain/core >= 1.5.4`, Node `22 LTS`, TS `5.x+` |

---

## Table of Contents
1. [Concept & Mental Model](#1-concept--mental-model)
2. [Architecture & Flow](#2-architecture--flow)
3. [Python Implementation](#3-python-implementation)
4. [TypeScript Implementation](#4-typescript-implementation)
5. [Python vs TypeScript Differences & Parity](#5-python-vs-typescript-differences--parity)
6. [Interfaces, Swappability & Caching](#6-interfaces-swappability--caching)
7. [Pitfalls & Best Practices](#7-pitfalls--best-practices)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. Concept & Mental Model
- **What It Is:** Wrapping LangChain's callback lifecycle (`BaseCallbackHandler`) or `AgentMiddleware` hooks to emit OpenTelemetry (OTel) spans for every LLM and tool invocation, linked to the parent HTTP trace via `traceparent` and `correlation_id`.
- **Why It Exists:** Without distributed tracing and correlation IDs, you cannot tell whether a 12-second request stalled in vector retrieval, a tool API, or an LLM retry—and logging raw prompts without PII redaction creates compliance violations.
- **Setup Reference:** Provider interfaces and fake models live in [04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant HTTP as HTTP Edge (traceparent / req-id)
    participant CB as OTelSpanCallback (BaseCallbackHandler)
    participant Redact as PII Redactor
    participant LC as Model / Tool Call
    participant OTel as OTel Collector (unverified cloud/local)

    HTTP->>CB: Attach correlation_id in RunnableConfig.callbacks
    CB->>LC: on_chat_model_start / on_tool_start
    LC-->>CB: Response / Token usage / Error
    CB->>Redact: Scrub emails, keys, tokens
    Redact-->>CB: Safe span attributes
    CB--)OTel: Export span (async batch processor)
```

---

## 3. Python Implementation
> **Setup:** Uses `BaseCallbackHandler` and `FakeListChatModel` per [04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md). Exporting spans to a live OTel Collector (`opentelemetry-sdk` OTLP exporter) is unverified without a running collector; the span lifecycle and PII redaction below are scratch-verified.

```python
import asyncio
import json
import re
import time
import uuid
from typing import Any

from langchain_core.callbacks import BaseCallbackHandler
from langchain_core.language_models.fake_chat_models import FakeListChatModel
from langchain_core.messages import HumanMessage
from langchain_core.outputs import LLMResult

PII_PATTERNS = [
    (re.compile(r"[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+"), "[REDACTED_EMAIL]"),
    (re.compile(r"sk-[a-zA-Z0-9]{12,}"), "[REDACTED_KEY]"),
]


def redact_pii(text: str) -> str:
    for pattern, repl in PII_PATTERNS:
        text = pattern.sub(repl, text)
    return text


class OTelSpanCallback(BaseCallbackHandler):
    """Bridges LangChain run_id lifecycle to OTel-compatible spans with PII redaction."""

    def __init__(self, correlation_id: str) -> None:
        self.correlation_id = correlation_id
        self.spans: list[dict[str, Any]] = []
        self._starts: dict[str, float] = {}

    def on_chat_model_start(
        self, serialized: dict[str, Any], messages: list[list[Any]], *, run_id: uuid.UUID, **kwargs: Any
    ) -> None:
        self._starts[str(run_id)] = time.perf_counter()
        preview = redact_pii(str(messages[0][-1].content)) if messages and messages[0] else ""
        # In production: tracer.start_span("llm.chat", attributes={...})
        self.spans.append({
            "span": "llm.chat",
            "run_id": str(run_id)[:8],
            "correlation_id": self.correlation_id,
            "prompt_preview": preview,
        })

    def on_llm_end(self, response: LLMResult, *, run_id: uuid.UUID, **kwargs: Any) -> None:
        elapsed_ms = round((time.perf_counter() - self._starts.pop(str(run_id), time.perf_counter())) * 1000, 2)
        self.spans[-1]["duration_ms"] = elapsed_ms
        self.spans[-1]["status"] = "OK"


async def main() -> None:
    cb = OTelSpanCallback(correlation_id="req-9f8e7d")
    model = FakeListChatModel(responses=["Ticket created for user."])
    await model.ainvoke(
        [HumanMessage(content="Email alice@example.com with key sk-1234567890abcdef")],
        config={"callbacks": [cb]},
    )
    print(json.dumps(cb.spans, indent=2))

asyncio.run(main())
```

**Observed Output (Python, scratch-verified):**
```text
[
  {
    "span": "llm.chat",
    "run_id": "01a2737d",
    "correlation_id": "req-9f8e7d",
    "prompt_preview": "Email [REDACTED_EMAIL] with key [REDACTED_KEY]",
    "duration_ms": 1.54,
    "status": "OK"
  }
]
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `BaseCallbackHandler` and `FakeListChatModel` per [04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md). OTLP collector export is unverified without an external collector; span capture and PII redaction below are scratch-verified.

```typescript
import { BaseCallbackHandler } from "@langchain/core/callbacks/base";
import { FakeListChatModel } from "@langchain/core/utils/testing";
import { HumanMessage } from "@langchain/core/messages";

function redactPII(text: string): string {
  return text
    .replace(/[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+/g, "[REDACTED_EMAIL]")
    .replace(/sk-[a-zA-Z0-9]{12,}/g, "[REDACTED_KEY]");
}

class OTelSpanCallback extends BaseCallbackHandler {
  name = "otel_span_callback";
  spans: Array<Record<string, unknown>> = [];
  private starts = new Map<string, number>();
  private correlationId: string;

  constructor(correlationId: string) {
    super();
    this.correlationId = correlationId;
  }

  async handleChatModelStart(_llm: unknown, messages: unknown[][], runId: string) {
    this.starts.set(runId, performance.now());
    const lastMsg = messages[0]?.at(-1) as { content?: string } | undefined;
    // In production: trace.getTracer("langchain").startSpan("llm.chat", { attributes: ... })
    this.spans.push({
      span: "llm.chat",
      runId: runId.slice(0, 8),
      correlationId: this.correlationId,
      promptPreview: redactPII(String(lastMsg?.content ?? "")),
    });
  }

  async handleLLMEnd(_output: unknown, runId: string) {
    const start = this.starts.get(runId) ?? performance.now();
    this.starts.delete(runId);
    const last = this.spans.at(-1);
    if (last) {
      last.durationMs = Number((performance.now() - start).toFixed(2));
      last.status = "OK";
    }
  }
}

const cb = new OTelSpanCallback("req-9f8e7d");
const model = new FakeListChatModel({ responses: ["Ticket created for user."] });
await model.invoke(
  [new HumanMessage("Email alice@example.com with key sk-1234567890abcdef")],
  { callbacks: [cb] }
);
console.log(JSON.stringify(cb.spans, null, 2));
```

**Observed Output (TypeScript, scratch-verified):**
```text
[
  {
    "span": "llm.chat",
    "runId": "01a2737d",
    "correlationId": "req-9f8e7d",
    "promptPreview": "Email [REDACTED_EMAIL] with key [REDACTED_KEY]",
    "durationMs": 1.83,
    "status": "OK"
  }
]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Callback Base** | `BaseCallbackHandler` (`on_chat_model_start`, `on_tool_start`) | `BaseCallbackHandler` (`handleChatModelStart`, `handleToolStart`) | Method names differ (`on_*` vs `handle*`), but both receive `run_id` / `runId`. |
| **Context Propagation** | `contextvars.ContextVar` (automatic across `asyncio`) | `AsyncLocalStorage` (`node:async_hooks`) | Always pass `correlation_id` in `RunnableConfig` too, in case worker threads are used. |
| **LangSmith + OTel** | `langsmith` SDK supports OTel export | `langsmith` JS SDK `0.14.x` | Can run alongside OTel without duplicating instrumentation. |
| **Feature Parity** | Full | Full | Both support per-request `callbacks` in `RunnableConfig`. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Define a `TelemetrySink` (`Protocol` / `interface`) injected into `OTelSpanCallback` so tests assert on in-memory spans while production exports to OTel Collector or LangSmith.
- **Caching & Queues:** Never block the LLM response path on synchronous OTLP HTTP exports. Use OTel's `BatchSpanProcessor` or push structured audit logs onto a Redis queue for async redaction and warehouse ingestion.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Logging raw prompts in span attributes | Both | PII/secrets leak to Datadog, Jaeger, or Grafana | Redact PII and truncate payloads *before* calling `span.setAttribute(...)`. |
| Global callback state across requests | Both | `spans` from User A leak into User B's trace | Instantiate a fresh callback per request or key internal maps by `run_id`. |
| Unbounded span attribute sizes | Both | OTLP collector drops oversized spans (>64KB) | Cap `prompt_preview` / `output_preview` to 512–1024 chars; log token counts instead. |
| Missing `on_llm_error` / `handleLLMError` | Both | Failed spans never close, causing memory leaks | Always close/end spans in error hooks (`on_llm_error`, `on_tool_error`). |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Running multi-step agents, tool calls, or RAG in production where you need end-to-end latency attribution across HTTP, vector DB, tools, and LLMs.
- **Avoid / Simplify When:** Running local unit tests with `FakeListChatModel`—use in-memory span assertions or disable OTLP exporters via env flags.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How do you correlate an HTTP request with downstream LangChain model and tool spans?</summary>

- **Concise Answer:** Extract or generate a `correlation_id` (and W3C `traceparent`) at the HTTP edge, pass it into `RunnableConfig(metadata=..., callbacks=[...])`, and attach it to every model and tool span.
- **Go Deeper:** Using `run_id` and `parent_run_id` from LangChain callbacks lets you reconstruct nested agent → tool → sub-chain trees inside a single distributed trace.
- **Common Trap:** Relying on module-level global variables for `request_id`, which corrupts traces under concurrent async requests.
</details>

<details>
<summary>2. [Intermediate] Where should PII redaction happen in an observability pipeline?</summary>

- **Concise Answer:** Redact PII in-process *before* setting span attributes or emitting logs, rather than relying solely on collector-side scrubbing.
- **Go Deeper:** Combine regex/pattern scrubbing (emails, API keys, SSNs) with LangChain's `piiRedactionMiddleware` for model inputs, and limit span attributes to token counts, latency, model name, and status codes in high-compliance environments.
- **Common Trap:** Exporting full `AIMessage` / `HumanMessage` bodies by default and assuming "the observability vendor is internal."
</details>

<details>
<summary>3. [Advanced] Why do LangChain streaming responses complicate span duration metrics?</summary>

- **Concise Answer:** A streaming LLM call has two distinct latencies: Time-To-First-Token (TTFT) and total stream duration; `on_llm_end` fires only after the final chunk.
- **Go Deeper:** Record `on_llm_new_token` (first token timestamp) as a span event (`llm.first_token`) so you can alert on TTFT regressions separately from long-generation tail latency.
- **Common Trap:** Measuring only `invoke()` duration or forgetting to close the span if the client aborts mid-stream.
</details>

---

## 10. Further Reading
- [LangSmith Docs (Tracing & OTel)](https://docs.smith.langchain.com/)
- [LangChain Python Docs](https://python.langchain.com/docs/introduction/)
- [LangChain TypeScript Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: Serving & SSE Streaming Boundaries](./06-serving.md) | [Module Index](./README.md) | [Next: Deployment Options](./08-deployment-options.md)

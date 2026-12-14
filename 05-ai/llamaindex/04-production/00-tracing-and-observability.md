# Tracing and Observability (Dual-Language Framework Note)

> Export structured span trees, latency timings, and lifecycle events from LlamaIndex pipelines using `llama_index.core.instrumentation` in Python and `CallbackManager` + a `SpanExporter` port in TypeScript.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md), [`01-core/07-callbacks-and-instrumentation.md`](../01-core/07-callbacks-and-instrumentation.md) |
| **Time to Read** | 25 minutes |
| **Status** | Complete |
| **Python Baseline** | `llama-index-core >= 0.14.0` (`0.14.26` verified), Python `3.12+` |
| **TypeScript Baseline** | `llamaindex >= 0.12.1` (`@llamaindex/core >= 0.6.22`), Node `22 LTS` / `24` |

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
- **What It Is:** Production observability turns internal LlamaIndex operations (chunking, embedding, retrieval, reranking, synthesis, LLM calls) into structured **spans** (nested parent-child intervals with `trace_id`, `span_id`, `parent_id`, `duration_ms`, and `status`) and **events** (discrete milestones like `RetrievalEndEvent` or `LLMCompletionEndEvent`) exported to an external backend (OpenTelemetry, Arize Phoenix, Langfuse, or structured JSON logs).
- **Why It Exists:** In production, "the RAG answer was wrong or took 4.2 seconds" is unactionable without knowing whether 3.8s was spent in embedding, vector search, reranking, or LLM generation—and which exact `source_nodes` were retrieved.
- **Setup Reference:** `Settings`, `MockLLM`/`FakeLLM`, and `MockEmbedding`/`FakeEmbedding` live once in [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md). Core `Dispatcher` mechanics live in [`01-core/07-callbacks-and-instrumentation.md`](../01-core/07-callbacks-and-instrumentation.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant App as Query / Workflow
    participant Disp as Dispatcher / CallbackManager
    participant Handler as SpanHandler (In-Process)
    participant Port as SpanExporter (Port)
    participant Queue as Redis Queue / OTel Collector

    App->>Disp: Query -> Retrieve -> Synthesize -> LLM
    Disp->>Handler: new_span / prepare_to_exit_span / event
    Handler->>Handler: Buffer ExportedSpan (non-blocking)
    Handler->>Port: flush(batch)
    Port-->>Queue: Async export (OTLP / Phoenix / Langfuse)
```

---

## 3. Python Implementation
> **Setup:** Uses `Settings`, `MockLLM`, and `MockEmbedding` from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```python
import time
from dataclasses import dataclass
from typing import Any, Protocol

from llama_index.core import Document, Settings, VectorStoreIndex
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.instrumentation import get_dispatcher
from llama_index.core.instrumentation.event_handlers import BaseEventHandler
from llama_index.core.instrumentation.events import BaseEvent
from llama_index.core.instrumentation.span import BaseSpan
from llama_index.core.instrumentation.span_handlers import BaseSpanHandler
from llama_index.core.llms import MockLLM


@dataclass
class ExportedSpan:
    trace_id: str
    span_id: str
    parent_id: str | None
    name: str
    duration_ms: float
    status: str


class SpanExporter(Protocol):
    def export(self, spans: list[ExportedSpan]) -> None: ...


class InMemorySpanExporter:
    def __init__(self) -> None:
        self.exported: list[ExportedSpan] = []

    def export(self, spans: list[ExportedSpan]) -> None:
        self.exported.extend(spans)


class TimedSpan(BaseSpan):
    name: str
    start_ns: int


class ProductionSpanHandler(BaseSpanHandler[TimedSpan]):
    def __init__(self, exporter: SpanExporter) -> None:
        super().__init__()
        self._exporter = exporter
        self._buffer: list[ExportedSpan] = []

    def new_span(
        self, id_: str, bound_args: Any, instance: Any | None = None,
        parent_span_id: str | None = None, tags: dict[str, Any] | None = None, **kwargs: Any
    ) -> TimedSpan:
        name = type(instance).__name__ if instance is not None else id_.split("-")[0]
        return TimedSpan(
            id_=id_, parent_id=parent_span_id, tags=tags or {},
            name=name, start_ns=time.perf_counter_ns(),
        )

    def prepare_to_exit_span(
        self, id_: str, bound_args: Any, instance: Any | None = None,
        result: Any | None = None, **kwargs: Any
    ) -> TimedSpan | None:
        span = self.open_spans.get(id_)
        if span is None:
            return None
        elapsed_ms = (time.perf_counter_ns() - span.start_ns) / 1_000_000
        self._buffer.append(
            ExportedSpan(
                trace_id="trace-prod-001", span_id=span.id_[:8],
                parent_id=span.parent_id[:8] if span.parent_id else None,
                name=span.name, duration_ms=round(elapsed_ms, 3), status="OK",
            )
        )
        return span

    def prepare_to_drop_span(
        self, id_: str, bound_args: Any, instance: Any | None = None,
        err: BaseException | None = None, **kwargs: Any
    ) -> TimedSpan | None:
        span = self.open_spans.get(id_)
        if span is None:
            return None
        elapsed_ms = (time.perf_counter_ns() - span.start_ns) / 1_000_000
        self._buffer.append(
            ExportedSpan(
                trace_id="trace-prod-001", span_id=span.id_[:8],
                parent_id=span.parent_id[:8] if span.parent_id else None,
                name=span.name, duration_ms=round(elapsed_ms, 3),
                status=f"ERROR:{type(err).__name__}" if err else "DROPPED",
            )
        )
        return span

    def flush(self) -> None:
        if self._buffer:
            self._exporter.export(self._buffer)
            self._buffer.clear()


class AuditEventHandler(BaseEventHandler):
    events: list[str] = []

    @classmethod
    def class_name(cls) -> str:
        return "AuditEventHandler"

    def handle(self, event: BaseEvent, **kwargs: Any) -> None:
        self.events.append(type(event).__name__)


Settings.llm = MockLLM(max_tokens=16)
Settings.embed_model = MockEmbedding(embed_dim=8)

exporter = InMemorySpanExporter()
span_handler = ProductionSpanHandler(exporter)
event_handler = AuditEventHandler()

dispatcher = get_dispatcher()
dispatcher.add_span_handler(span_handler)
dispatcher.add_event_handler(event_handler)

index = VectorStoreIndex.from_documents([
    Document(text="LlamaIndex instrumentation emits hierarchical spans and typed events.")
])
response = index.as_query_engine(similarity_top_k=1).query("What does instrumentation emit?")
span_handler.flush()

print(f"Answer tokens: {len(str(response).split())}")
print(f"Exported spans: {len(exporter.exported)}")
for s in exporter.exported[:4]:
    print(f"  span={s.span_id} parent={s.parent_id} name={s.name} status={s.status} ms={s.duration_ms}")
print(f"Captured event types: {sorted(set(event_handler.events))[:5]}")
```

**Observed Output (Python, scratch-verified):**
```text
Answer tokens: 16
Exported spans: 19
  span=Sentence parent=Sentence name=SentenceSplitter status=OK ms=0.319
  span=Sentence parent=Sentence name=SentenceSplitter status=OK ms=0.486
  span=Sentence parent=None name=SentenceSplitter status=OK ms=0.722
  span=MockEmbe parent=MockEmbe name=MockEmbedding status=OK ms=0.014
Captured event types: ['EmbeddingEndEvent', 'EmbeddingStartEvent', 'GetResponseEndEvent', 'GetResponseStartEvent', 'LLMCompletionEndEvent']
```

---

## 4. TypeScript Implementation
> **Setup:** Imports `FakeLLM` and `FakeEmbedding` from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```typescript
import { Document, Settings, VectorStoreIndex } from "llamaindex";
import { FakeEmbedding, FakeLLM } from "./fake_providers.mts";

export interface ExportedSpan {
  traceId: string;
  spanName: string;
  durationMs: number;
  status: "OK" | "ERROR";
}

export interface SpanExporter {
  export(spans: ExportedSpan[]): Promise<void>;
}

class InMemorySpanExporter implements SpanExporter {
  readonly exported: ExportedSpan[] = [];
  async export(spans: ExportedSpan[]): Promise<void> {
    this.exported.push(...spans);
  }
}

Settings.llm = new FakeLLM("mock-llm");
Settings.embedModel = new FakeEmbedding(8);

const exporter = new InMemorySpanExporter();
const starts = new Map<string, number>();
const pending: ExportedSpan[] = [];

Settings.callbackManager.on("retrieve-start", () => {
  starts.set("retrieve", performance.now());
});
Settings.callbackManager.on("retrieve-end", () => {
  const start = starts.get("retrieve") ?? performance.now();
  pending.push({
    traceId: "trace-ts-001",
    spanName: "retrieve",
    durationMs: Number((performance.now() - start).toFixed(3)),
    status: "OK",
  });
});

const index = await VectorStoreIndex.fromDocuments([
  new Document({ text: "LlamaIndexTS emits callback events for retrieval and LLM calls." }),
]);
const res = await index.asQueryEngine({ similarityTopK: 1 }).query({
  query: "What events does LlamaIndexTS emit?",
});

await exporter.export(pending);
console.log("Response length:", res.response.length);
console.log("Exported spans:", exporter.exported.length);
for (const s of exporter.exported) {
  console.log(`  trace=${s.traceId} span=${s.spanName} status=${s.status} ms=${s.durationMs}`);
}
```

**Observed Output (TypeScript, scratch-verified):**
```text
Response length: 272
Exported spans: 1
  trace=trace-ts-001 span=retrieve status=OK ms=0.589
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Package / Import** | `llama_index.core.instrumentation` (`get_dispatcher`, `BaseSpanHandler`, `BaseEventHandler`) | `Settings.callbackManager` (`@llamaindex/core/global`) | Python has a dedicated hierarchical span/event engine; TS relies on `CallbackManager` hooks. |
| **Span Tree & Parent IDs** | Native `parent_span_id` tracking across `SentenceSplitter`, `Embedding`, `Retriever`, `QueryEngine`, `LLM` | Manual start/end correlation via `Map` or OpenTelemetry `AsyncLocalStorage` | In TS, wrap query handlers with OTel `tracer.startActiveSpan()` for nested trees. |
| **Event Coverage** | Full (`EmbeddingStartEvent`, `RetrievalEndEvent`, `LLMCompletionEndEvent`, etc.) | Partial (`retrieve-start`/`retrieve-end` fire on query; custom `FakeLLM` does not emit `llm-start` unless wired) | Always verify which events your LLM adapter emits in TS. |
| **Feature Parity** | **Full** (OpenTelemetry / Phoenix / Langfuse integrations) | **Partial** (`LlamaIndexTS` `0.12.x` archived upstream) | For deep RAG tracing in TS apps, export spans via `SpanExporter` or run LlamaIndex Python behind FastAPI. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep telemetry destinations behind `SpanExporter` (`Protocol` in Python, `interface` in TypeScript). Swap `InMemorySpanExporter` (tests) for `OtlpSpanExporter` / `LangfuseSpanExporter` (production) without touching RAG code.
- **Async Queue Offloading:** Never block user-facing query latency on HTTP trace uploads. Buffer spans in memory and flush in batches, or push serialized span batches to a **Redis list/stream** for a background worker to export.
- **Live OTel / Phoenix / Langfuse Export:** `unverified (requires external service)` in offline scratch; verify the exact `SpanExporter` contract offline using `InMemorySpanExporter`.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Using legacy `LlamaDebugHandler` / `CallbackManager` | Python | Missing `Dispatcher` spans from `Workflow` and modern retrievers | Use `llama_index.core.instrumentation` (`BaseSpanHandler` + `BaseEventHandler`). |
| Synchronous HTTP export inside `prepare_to_exit_span` | Both | Tail latency (`p99`) spikes when telemetry backend slows down | Buffer spans and flush asynchronously or via Redis queue. |
| Logging raw prompts/documents without redaction | Both | PII / API secrets leak into observability dashboards | Redact PII/secrets in `SpanExporter.export()` before shipping. |
| Registering duplicate handlers on every request | Both | `N` duplicate spans per request and memory leaks | Register handlers once at app startup (singleton `Dispatcher` / `callbackManager`). |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Running multi-step RAG, `Workflow`, or `AgentWorkflow` pipelines in staging/production where you need latency breakdowns, token/cost attribution, and retrieved-node auditing.
- **Avoid / Simplify When:** Making a single direct LLM SDK call in a script—a structured log line with `duration_ms` and `usage` is simpler.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between a Span and an Event in LlamaIndex instrumentation?</summary>

- **Concise Answer:** A **Span** represents a timed interval with a start, end (or drop on error), and `parent_id` forming a call tree; an **Event** represents a discrete point-in-time milestone (e.g., `RetrievalEndEvent` carrying retrieved nodes).
- **Go Deeper:** `BaseSpanHandler` tracks `new_span`, `prepare_to_exit_span`, and `prepare_to_drop_span` so exceptions still close spans cleanly.
- **Common Trap:** Confusing legacy `CallbackManager` (replaced in Python `0.10+`) with `llama_index.core.instrumentation.get_dispatcher()`.
</details>

<details>
<summary>2. [Intermediate] How do you prevent observability from degrading RAG p99 latency?</summary>

- **Concise Answer:** Decouple span collection from network I/O by buffering spans in-process behind a `SpanExporter` port and flushing asynchronously in batches (or via a Redis queue).
- **Go Deeper:** Add a bounded ring buffer + drop-oldest policy so a telemetry outage never causes OOM in the API server.
- **Common Trap:** Calling `requests.post(...)` synchronously inside `BaseEventHandler.handle()`.
</details>

<details>
<summary>3. [Advanced] How do you trace a TypeScript/Next.js edge calling a Python LlamaIndex FastAPI service?</summary>

- **Concise Answer:** Propagate W3C `traceparent` HTTP headers from the TS edge to FastAPI, attach `trace_id` / `parent_span_id` to Python's `Dispatcher` spans, and export both to the same OTel collector.
- **Go Deeper:** This unifies edge auth/streaming latency and Python retrieval/rerank spans into a single flamegraph.
- **Common Trap:** Generating disconnected trace IDs in TS and Python, making cross-service debugging impossible.
</details>

---

## 10. Further Reading
- [LlamaIndex Python Instrumentation Docs](https://docs.llamaindex.ai/en/stable/module_guides/observability/instrumentation/)
- [LlamaIndex.TS Callbacks & Observability (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: 01 - Testing with Mock LLMs](./01-testing-with-mock-llms.md)

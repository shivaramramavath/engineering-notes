# Callbacks and Instrumentation: Spans, Events, and Hooks (Dual-Language Framework Note)

> Observing retrieval, embedding, synthesis, and LLM calls with `llama_index.core.instrumentation` (spans & events) in Python and `CallbackManager` event hooks in TypeScript.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md), [`00-setup/06-settings-and-global-configuration.md`](../00-setup/06-settings-and-global-configuration.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `llama-index-core >= 0.14.0` (`0.14.26` verified), Python 3.12+ |
| **TypeScript Baseline** | `llamaindex >= 0.12.1` (`@llamaindex/core >= 0.6.22`), Node 22+ LTS, TS 5.x |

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
- **What It Is:**
  - **Python (`llama_index.core.instrumentation`):** The modern observability system built around a hierarchical **`Dispatcher`**, **Events** (`BaseEventHandler` for discrete lifecycle milestones like `QueryStartEvent`, `RetrievalEndEvent`, `SynthesizeStartEvent`), and **Spans** (`BaseSpanHandler` / `SimpleSpanHandler` for nested parent-child timing trees). It replaces legacy `CallbackManager` / `LlamaDebugHandler`.
  - **TypeScript (`CallbackManager` / `EventCaller`):** `LlamaIndexTS` (`0.12.x`) uses `Settings.callbackManager` (`callbackManager.on("query-start", ...)`) and `@llamaindex/core/global`'s `EventCaller` / `withEventCaller` for scoped event hooks.
- **Why It Exists:** Without structured spans and events, debugging why a RAG query was slow or returned empty context requires `print()` statements inside framework internals. Instrumentation gives you OpenTelemetry-compatible trace trees, token/latency accounting, and retrieved-node auditing without changing query logic.
- **Setup Reference:** Fake LLM/embedder and `Settings` live once in [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    App["QueryEngine / Workflow"] -->|emits events & enters spans| Disp["Python: Dispatcher / TS: CallbackManager"]
    Disp --> EH["Event Handler (QueryStart, RetrievalEnd, ...)"]
    Disp --> SH["Span Handler (Parent -> Child Timing Tree)"]
    EH --> Sink["TelemetryPort (OTel / Prometheus / Redis Queue)"]
    SH --> Sink
```

---

## 3. Python Implementation
> **Setup:** Uses `MockLLM` and `MockEmbedding` conventions from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md). Registers both a `BaseEventHandler` and `SimpleSpanHandler` on `get_dispatcher()`.

```python
from llama_index.core import Document, Settings, VectorStoreIndex
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.instrumentation import get_dispatcher
from llama_index.core.instrumentation.event_handlers import BaseEventHandler
from llama_index.core.instrumentation.span_handlers import SimpleSpanHandler
from llama_index.core.llms import MockLLM


class PrintEventHandler(BaseEventHandler):
    events: list[str] = []

    @classmethod
    def class_name(cls) -> str:
        return "PrintEventHandler"

    def handle(self, event, **kwargs) -> None:
        self.events.append(type(event).__name__)


dispatcher = get_dispatcher()
event_handler = PrintEventHandler()
span_handler = SimpleSpanHandler()
dispatcher.add_event_handler(event_handler)
dispatcher.add_span_handler(span_handler)

Settings.llm = MockLLM(max_tokens=16)
Settings.embed_model = MockEmbedding(embed_dim=8)

index = VectorStoreIndex.from_documents([Document(text="Instrumentation tracks spans and events.")])
qe = index.as_query_engine()
_ = qe.query("What does instrumentation track?")

print("Captured event types:", event_handler.events[:8], f"(total={len(event_handler.events)})")
print("Completed spans:", len(span_handler.completed_spans))
print("Sample span ids:", [s.id_ for s in span_handler.completed_spans[:2]])
```

**Observed Output (Python, scratch-verified):**
```text
Captured event types: ['EmbeddingStartEvent', 'EmbeddingEndEvent', 'QueryStartEvent', 'RetrievalStartEvent', 'EmbeddingStartEvent', 'EmbeddingEndEvent', 'RetrievalEndEvent', 'SynthesizeStartEvent'] (total=16)
Completed spans: 19
Sample span ids: ['SentenceSplitter.split_text_metadata_aware-9e2dff0e-5e20-4225-a473-e67344a7e4c1', 'SentenceSplitter._parse_nodes-939f4fa1-2258-4d3c-a32d-9d02e5c609f8']
```

---

## 4. TypeScript Implementation
> **Setup:** Uses the `BaseLLM` / `BaseEmbedding` fake pattern from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md). Registers listeners on `Settings.callbackManager`.

```typescript
import {
  BaseEmbedding,
  BaseLLM,
  CallbackManager,
  Document,
  Settings,
  VectorStoreIndex,
  type ChatResponse,
  type ChatResponseChunk,
  type CompletionResponse,
  type LLMChatParamsNonStreaming,
  type LLMChatParamsStreaming,
  type LLMCompletionParamsNonStreaming,
  type LLMCompletionParamsStreaming,
  type LLMMetadata,
} from "llamaindex";

class FakeLLM extends BaseLLM {
  get metadata(): LLMMetadata {
    return { model: "mock-llm", temperature: 0, topP: 1, contextWindow: 4096, tokenizer: undefined };
  }
  chat(params: LLMChatParamsStreaming): Promise<AsyncIterable<ChatResponseChunk>>;
  chat(params: LLMChatParamsNonStreaming): Promise<ChatResponse>;
  async chat(_p: LLMChatParamsNonStreaming | LLMChatParamsStreaming): Promise<ChatResponse | AsyncIterable<ChatResponseChunk>> {
    return { message: { role: "assistant", content: "Instrumentation tracks events." }, raw: {} };
  }
  complete(params: LLMCompletionParamsStreaming): Promise<AsyncIterable<CompletionResponse>>;
  complete(params: LLMCompletionParamsNonStreaming): Promise<CompletionResponse>;
  async complete(_p: LLMCompletionParamsNonStreaming | LLMCompletionParamsStreaming): Promise<CompletionResponse | AsyncIterable<CompletionResponse>> {
    return { text: "Instrumentation tracks events.", raw: {} };
  }
}

class FakeEmbed extends BaseEmbedding {
  async getTextEmbedding(text: string): Promise<number[]> {
    const v = [0, 0, 0, 0, 0, 0, 0, 0];
    for (let i = 0; i < text.length; i++) v[i % 8] += text.charCodeAt(i) / 1000;
    return v;
  }
}

const capturedEvents: string[] = [];
const callbackManager = new CallbackManager();
callbackManager.on("query-start", (ev) => capturedEvents.push(`query-start:${ev.detail.query}`));
callbackManager.on("retrieve-start", () => capturedEvents.push("retrieve-start"));
callbackManager.on("retrieve-end", (ev) => capturedEvents.push(`retrieve-end:nodes=${ev.detail.nodes.length}`));
callbackManager.on("query-end", () => capturedEvents.push("query-end"));

Settings.llm = new FakeLLM();
Settings.embedModel = new FakeEmbed();
Settings.callbackManager = callbackManager;

const index = await VectorStoreIndex.fromDocuments([
  new Document({ text: "Instrumentation tracks spans and events." }),
]);
const qe = index.asQueryEngine();
await qe.query({ query: "What does instrumentation track?" });

console.log("Captured TS events:", capturedEvents);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Captured TS events: [
  'query-start:What does instrumentation track?',
  'retrieve-start',
  'retrieve-end:nodes=1',
  'query-end'
]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python (`llama-index-core`) | TypeScript (`llamaindex@0.12.x`) | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Core Mechanism** | `llama_index.core.instrumentation` (`Dispatcher`, `BaseEventHandler`, `BaseSpanHandler`) | `CallbackManager` (`Settings.callbackManager.on(...)`) + `withEventCaller` | Python separates spans (duration/hierarchy) from events; TS uses event hooks |
| **Legacy API** | Legacy `llama_index.core.callbacks.CallbackManager` is superseded by `instrumentation` | `CallbackManager` is still the primary hook API in `0.12.x` | Do not mix legacy `LlamaDebugHandler` with `instrumentation` in Python |
| **Custom LLM Events** | `@dispatcher.span` and `LLMChatStartEvent` / `EndEvent` | Custom `BaseLLM` subclasses do not emit `llm-start`/`llm-end` unless dispatched | Built-in provider adapters emit `llm-*`; minimal `BaseLLM` mocks only trigger engine-level events |
| **Feature Parity** | Full (reference, OpenTelemetry-ready spans) | Partial (archived upstream; no built-in `SpanHandler` tree) | Wrap TS calls in OpenTelemetry `tracer.startActiveSpan(...)` or export via `TelemetryPort` |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Route captured events/spans into a `TelemetryPort` (`Protocol` in Python, `interface` in TS) so your application can swap between console logging, OpenTelemetry (OTLP), Langfuse, or Arize Phoenix without touching query code.
- **Async Export via Redis Queues:** Never block the user's RAG response on synchronous HTTP trace/evaluation exports. Buffer completed span summaries or trace payloads in a **Redis-backed queue** (or OTel Collector batch processor) for out-of-band export and evaluation.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Mixing legacy `CallbackManager` with `instrumentation` | Python | Duplicate or missing events across handlers | Standardize on `llama_index.core.instrumentation` (`get_dispatcher()`) |
| Registering handlers inside a request loop | Both | Memory leak and duplicate log lines per request (`N` handlers after `N` requests) | Register global handlers once at startup, or use scoped `withEventCaller` (TS) / `ContextVar` (Python) |
| Blocking `handle()` with slow network I/O | Both | Every retrieval/LLM step stalls waiting on telemetry HTTP calls | Push events to an in-memory ring buffer or Redis queue and flush asynchronously |
| Assuming custom `BaseLLM` emits `llm-start` | TypeScript | `llm-start` listener never fires in unit tests | Dispatch `llm-start`/`llm-end` in your adapter or assert on `query-*` / `retrieve-*` events |

---

## 8. When to Use (and When NOT to Use)
- **Use `instrumentation` / `CallbackManager` When:** You need per-stage latency breakdowns (embed vs retrieve vs synthesize), token/cost tracking, or RAG retrieval auditing in production.
- **Use `SimpleSpanHandler` When:** Writing local integration tests or debugging span hierarchies without running an external OTel collector.
- **Avoid Custom Handlers When:** You only need HTTP-level request/response timing—standard FastAPI/Express middleware + OpenTelemetry auto-instrumentation is simpler.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between a Span and an Event in `llama_index.core.instrumentation`?</summary>

- **Concise Answer:** An **Event** is a point-in-time notification (`QueryStartEvent`, `RetrievalEndEvent`) carrying a payload at a specific moment. A **Span** represents a timed execution interval (`span_enter` -> `span_exit` / `span_drop`) with `parent_id` links forming a call tree.
- **Go Deeper:** Spans give you exact duration and nesting (e.g., `Query -> Retrieve -> Embed`), while events expose rich domain payloads like retrieved `NodeWithScore` lists.
- **Common Trap:** Trying to compute stage latency solely by subtracting `StartEvent` and `EndEvent` timestamps—concurrent async tasks can interleave events without span IDs.
</details>

<details>
<summary>2. [Intermediate] Why did LlamaIndex Python replace legacy `CallbackManager` with `llama_index.core.instrumentation`?</summary>

- **Concise Answer:** Legacy `CallbackManager` required manually threading `callback_manager` objects through constructors and struggled with nested async/streaming contexts. The `Dispatcher` model uses hierarchical named dispatchers and `ContextVar`-backed span propagation, decoupling instrumentation from business logic.
- **Go Deeper:** `get_dispatcher(__name__)` lets libraries emit spans/events without importing or configuring global callback singletons.
- **Common Trap:** Passing `CallbackManager([LlamaDebugHandler()])` to `Settings` in new Python projects—`instrumentation` is the supported path in `0.11+`–`0.14+`.
</details>

<details>
<summary>3. [Advanced] How do you isolate per-request telemetry (like `tenant_id` or `trace_id`) in a shared `Dispatcher`?</summary>

- **Concise Answer:** Store `tenant_id` and `trace_id` in Python `contextvars.ContextVar` (or `AsyncLocalStorage` in Node.js) at the HTTP/API boundary, and read them inside your `BaseEventHandler` / `BaseSpanHandler` rather than registering a new handler per request.
- **Go Deeper:** Combining `ContextVar` / `AsyncLocalStorage` with a single startup-registered handler prevents handler leaks and preserves async concurrency safety.
- **Common Trap:** Calling `dispatcher.add_event_handler(...)` inside a FastAPI route handler—every request permanently appends another handler to the global list.
</details>

---

## 10. Further Reading
- [LlamaIndex Python Docs — Instrumentation](https://docs.llamaindex.ai/)
- [LlamaIndex.TS Docs (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: Memory](./06-memory.md) | [Module Index](./README.md) | [Next: RAG Module](../02-rag/README.md)

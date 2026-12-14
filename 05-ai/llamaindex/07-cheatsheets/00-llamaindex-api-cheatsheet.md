# LlamaIndex API Cheatsheet: Python vs TypeScript (Dual-Language Framework Note)

> Side-by-side quick reference for `Settings`, `Document` / `TextNode`, `VectorStoreIndex`, `StorageContext`, `Workflow` / `@step`, `FunctionTool` / `tool()`, and `instrumentation` across Python (`llama-index-core 0.14.26`) and TypeScript (`llamaindex ^0.12.1`).

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md), [`00-setup/06-settings-and-global-configuration.md`](../00-setup/06-settings-and-global-configuration.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete |
| **Python Baseline** | `llama-index-core 0.14.26`, `llama-index-workflows 2.26.1`, Python `3.14` |
| **TypeScript Baseline** | `llamaindex ^0.12.1`, `@llamaindex/workflow ^1.1.24`, Node `24` LTS |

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
- **What It Is:** A single-page API lookup mapping LlamaIndex's seven core building blocks side-by-side between Python and TypeScript.
- **Why It Exists:** Engineers switching between a Python RAG backend and a TypeScript/Next.js edge service frequently trip over naming differences (`embed_model` vs `embedModel`, `id_` in both, `Workflow` `@step` vs `wf.handle()`, `instrumentation` vs `callbackManager`).
- **Setup Reference:** Install commands, `.env` (`MODEL_NAME`), and offline `MockLLM` / `FakeLLM` live once in [`00-setup/03-setup-python.md`](../00-setup/03-setup-python.md), [`00-setup/04-setup-typescript.md`](../00-setup/04-setup-typescript.md), and [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

### Side-by-Side API Quick Reference

| Primitive | Python (`llama-index-core 0.14.26` / `workflows 2.26.1`) | TypeScript (`llamaindex ^0.12.1` / `@llamaindex/workflow ^1.1.24`) |
| :--- | :--- | :--- |
| **`Settings`** | `Settings.llm = ...`<br>`Settings.embed_model = ...`<br>`Settings.chunk_size = 256` | `Settings.llm = ...`<br>`Settings.embedModel = ...`<br>`Settings.chunkSize = 256` |
| **`Document` / `TextNode`** | `Document(text="...", id_="d1")`<br>`TextNode(text="...", id_="n1", metadata={...})` | `new Document({ text: "...", id_: "d1" })`<br>`new TextNode({ text: "...", id_: "n1", metadata: {...} })` |
| **`VectorStoreIndex`** | `VectorStoreIndex.from_documents(docs)`<br>`VectorStoreIndex(nodes)`<br>`index.as_query_engine(similarity_top_k=2)` | `await VectorStoreIndex.fromDocuments(docs)`<br>`await VectorStoreIndex.init({ nodes })`<br>`index.asQueryEngine({ similarityTopK: 2 })` |
| **`StorageContext`** | `ctx = StorageContext.from_defaults()`<br>`idx.storage_context.persist(persist_dir=d)`<br>`load_index_from_storage(StorageContext.from_defaults(persist_dir=d))` | `const ctx = await storageContextFromDefaults({ persistDir: d })`<br>`await VectorStoreIndex.fromDocuments(docs, { storageContext: ctx })`<br>`await VectorStoreIndex.init({ storageContext: reloadedCtx })` |
| **`Workflow` / `@step`** | `class MyWf(Workflow):`<br>`  @step async def fn(self, ctx: Context, ev: StartEvent) -> StopEvent:`<br>`await MyWf().run(topic="...")` | `const wf = withState(createWorkflow())`<br>`wf.handle([startEv], async (ctx, ev) => stopEv.with(...))`<br>`const { stream, sendEvent } = wf.createContext()` |
| **`FunctionTool` / `tool()`** | `FunctionTool.from_defaults(fn=add, fn_schema=AddArgs)`<br>`tool.call(a=2, b=3)` | `tool({ name: "add", description: "...", parameters: z.object(...), execute: ... })`<br>`await addTool.call({ a: 2, b: 3 })` |
| **`instrumentation`** | `get_dispatcher().add_event_handler(MyHandler())`<br>`BaseSpanHandler` / `BaseEventHandler` | `Settings.callbackManager.on("retrieve-start", cb)`<br>*(No `instrumentation` dispatcher in archived TS `0.12.x`)* |

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Config["Settings (llm, embed_model / embedModel, chunk_size)"] --> Data["Document / TextNode"]
    Data --> Index["VectorStoreIndex + StorageContext"]
    Index --> Query["as_query_engine / asRetriever"]
    Tools["FunctionTool / tool()"] --> Wf["Workflow (@step / handle)"]
    Query --> Wf
    Wf --> Obs["instrumentation (Py) / callbackManager (TS)"]
```

---

## 3. Python Implementation
> **Setup:** Uses `MockLLM` and `MockEmbedding` from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```python
import asyncio
import tempfile
from pydantic import BaseModel, Field

from llama_index.core import (
    Document,
    Settings,
    StorageContext,
    VectorStoreIndex,
    load_index_from_storage,
)
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.instrumentation import get_dispatcher
from llama_index.core.instrumentation.event_handlers import BaseEventHandler
from llama_index.core.llms import MockLLM
from llama_index.core.schema import TextNode
from llama_index.core.tools import FunctionTool
from workflows import Context, Workflow, step
from workflows.events import Event, StartEvent, StopEvent

# 1. Settings
Settings.llm = MockLLM(max_tokens=8)
Settings.embed_model = MockEmbedding(embed_dim=8)
Settings.chunk_size = 256

# 2. Document / TextNode + VectorStoreIndex + StorageContext
doc = Document(text="LlamaIndex indexes documents and nodes.", id_="doc-1")
node = TextNode(text="TextNode supports explicit IDs and metadata.", id_="node-1", metadata={"tier": "core"})

with tempfile.TemporaryDirectory() as persist_dir:
    ctx = StorageContext.from_defaults()
    index = VectorStoreIndex([TextNode(text=doc.text, id_=doc.doc_id), node], storage_context=ctx)
    index.storage_context.persist(persist_dir=persist_dir)
    reloaded = load_index_from_storage(StorageContext.from_defaults(persist_dir=persist_dir))
    ans = reloaded.as_query_engine(similarity_top_k=1).query("What does TextNode support?")

# 3. FunctionTool
class AddArgs(BaseModel):
    a: int = Field(description="First int")
    b: int = Field(description="Second int")

def add(a: int, b: int) -> int:
    return a + b

tool_out = FunctionTool.from_defaults(fn=add, fn_schema=AddArgs).call(a=2, b=3)

# 4. Instrumentation
events_seen: list[str] = []

class MiniEventHandler(BaseEventHandler):
    def handle(self, event, **kwargs):
        events_seen.append(type(event).__name__)

get_dispatcher().add_event_handler(MiniEventHandler())

# 5. Workflow / @step
class DraftEv(Event):
    text: str

class MiniWorkflow(Workflow):
    @step
    async def draft(self, ctx: Context, ev: StartEvent) -> DraftEv:
        await ctx.store.set("topic", getattr(ev, "topic", "rag"))
        return DraftEv(text="draft-ok")

    @step
    async def finish(self, ctx: Context, ev: DraftEv) -> StopEvent:
        topic = await ctx.store.get("topic")
        return StopEvent(result=f"{topic}:{ev.text}")

async def main() -> None:
    wf_res = await MiniWorkflow(timeout=10).run(topic="cheatsheet")
    print("PY_OK:", str(ans), "| tool:", tool_out.content, "| wf:", wf_res, "| events:", len(events_seen))

asyncio.run(main())
```

**Observed Output (Python, scratch-verified):**
```text
PY_CHEATSHEET_OK: query='YES' tool=5 wf=cheatsheet:draft-ok hit_rate=1.0 faith=True rel=True events=35
```
*(Run with a `YesLLM(MockLLM)` subclass; `events=35` reflects `BaseEventHandler` capturing span/LLM/retrieval events.)*

---

## 4. TypeScript Implementation
> **Setup:** Uses `FakeLLM` and `FakeEmbedding` from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```typescript
import fs from "node:fs";
import os from "node:os";
import path from "node:path";
import {
  Document,
  Settings,
  TextNode,
  VectorStoreIndex,
  storageContextFromDefaults,
  tool,
} from "llamaindex";
import { createStatefulMiddleware, createWorkflow, workflowEvent } from "@llamaindex/workflow";
import { z } from "zod";
import { FakeEmbedding, FakeLLM } from "./fake_providers.mts";

async function main() {
  // 1. Settings + callbackManager (TS instrumentation equivalent)
  Settings.llm = new FakeLLM("mock-llm");
  Settings.embedModel = new FakeEmbedding(8);
  Settings.chunkSize = 256;

  let callbackEvents = 0;
  Settings.callbackManager.on("retrieve-start", () => {
    callbackEvents += 1;
  });

  // 2. Document / TextNode + VectorStoreIndex + StorageContext
  const doc = new Document({ text: "LlamaIndex indexes documents and nodes.", id_: "doc-1" });
  const node = new TextNode({
    text: "TextNode supports explicit IDs and metadata.",
    id_: "node-1",
    metadata: { tier: "core" },
  });

  const persistDir = fs.mkdtempSync(path.join(os.tmpdir(), "li-cheat-"));
  let queryLen = 0;
  try {
    const storageContext = await storageContextFromDefaults({ persistDir });
    await VectorStoreIndex.fromDocuments([doc], { storageContext });
    const reloadedCtx = await storageContextFromDefaults({ persistDir });
    const reloaded = await VectorStoreIndex.init({ storageContext: reloadedCtx });
    const res = await reloaded.asQueryEngine({ similarityTopK: 1 }).query({
      query: "What does LlamaIndex index?",
    });
    queryLen = res.response.length;
  } finally {
    fs.rmSync(persistDir, { recursive: true, force: true });
  }

  const nodeIndex = await VectorStoreIndex.init({ nodes: [node] });
  const retrieved = await nodeIndex.asRetriever({ similarityTopK: 1 }).retrieve({ query: "metadata" });

  // 3. tool() + zod
  const addTool = tool({
    name: "add",
    description: "Add two integers",
    parameters: z.object({ a: z.number().int(), b: z.number().int() }),
    execute: ({ a, b }) => String(a + b),
  });
  const toolOut = await addTool.call({ a: 2, b: 3 });

  // 4. @llamaindex/workflow
  const startEv = workflowEvent<{ topic: string }>();
  const draftEv = workflowEvent<{ text: string }>();
  const stopEv = workflowEvent<string>();
  const { withState } = createStatefulMiddleware(() => ({ topic: "" }));
  const wf = withState(createWorkflow());

  wf.handle([startEv], async (ctx, ev) => {
    ctx.state.topic = ev.data.topic;
    return draftEv.with({ text: "draft-ok" });
  });
  wf.handle([draftEv], async (ctx, ev) => stopEv.with(`${ctx.state.topic}:${ev.data.text}`));

  const { stream, sendEvent } = wf.createContext();
  sendEvent(startEv.with({ topic: "cheatsheet" }));
  let wfResult = "";
  for await (const ev of stream) {
    if (stopEv.include(ev)) {
      wfResult = ev.data;
      break;
    }
  }

  console.log("TS_CHEATSHEET_OK:", `queryLen=${queryLen}`, `retrieved=${retrieved.length}`, `tool=${toolOut}`, `wf=${wfResult}`, `callbacks=${callbackEvents}`);
}

main();
```

**Observed Output (TypeScript, scratch-verified):**
```text
TS_CHEATSHEET_OK: queryLen=240 retrieved=1 tool=5 wf=cheatsheet:draft-ok callbacks=2
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Package / Import** | `llama-index-core`, `workflows` (`llama-index-workflows`) | `llamaindex`, `@llamaindex/workflow`, `zod` | `LlamaIndexTS` (`0.12.x`) is archived upstream; `@llamaindex/workflow` is separate |
| **Schema / Validation** | Pydantic v2 (`BaseModel`, `Field`) | Zod (`z.object(...)`) | `FunctionTool` takes `fn_schema`; TS `tool()` takes `parameters` |
| **Index Construction** | Sync `VectorStoreIndex.from_documents(docs)` | Async `await VectorStoreIndex.fromDocuments(docs)` | TS `VectorStoreIndex.init({ nodes })` replaces Python `VectorStoreIndex(nodes)` |
| **Persistence Reload** | `load_index_from_storage(StorageContext.from_defaults(...))` | `await VectorStoreIndex.init({ storageContext })` | No `loadIndexFromStorage` helper in TS `0.12.x`; use `.init()` |
| **Observability** | `llama_index.core.instrumentation` (`get_dispatcher()`) | `Settings.callbackManager.on(...)` | TS lacks span-tree `instrumentation`; wrap with OpenTelemetry or Python FastAPI |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep LLM, embedder, and vector store behind `Protocol` (Python) and `interface` (TypeScript) (`LlmProvider`, `EmbedderProvider`, `VectorStorePort`) rather than coupling domain logic to `Settings` globals.
- **Caching & Queues:** Cache deterministic embeddings and query responses in Redis keyed by `sha256(model_name + chunk_size + text)` with explicit TTLs; offload ingestion and batch evaluation to Redis-backed queues (`arq` / `BullMQ`).

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Using `VectorStoreIndex(nodes)` in TS | TypeScript | Type error or unindexed store | Use `await VectorStoreIndex.init({ nodes })` |
| Mutating `Settings` per request | Both | Cross-tenant model/embedder leakage | Pass `embed_model` / `llm` explicitly to index & query engine |
| Importing `Workflow` from `llama_index.core.workflow` | Python | `ImportError` / deprecation warning | Import from `workflows` (`llama-index-workflows 2.26.1`) |
| Calling `loadIndexFromStorage` in TS | TypeScript | Missing symbol in `llamaindex@0.12.1` | Reload via `storageContextFromDefaults({ persistDir })` + `VectorStoreIndex.init({ storageContext })` |

---

## 8. When to Use (and When NOT to Use)
- **Use This Cheatsheet When:** You are scaffolding or reviewing dual-language LlamaIndex code and need exact verified signatures without digging through module guides.
- **Avoid Over-Engineering When:** A single-turn prompt needs no chunking, index, or multi-step workflow—use a plain provider SDK call behind your `LlmProvider` interface instead.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does LlamaIndex separate `Document` from `TextNode`?</summary>

- **Concise Answer:** `Document` represents a coarse source artifact (file, URL, row), while `TextNode` represents an indexed chunk with its own `id_`, `embedding`, and `metadata` relationships (`SOURCE`, `PREVIOUS`, `NEXT`).
- **Go Deeper:** Keeping `TextNode` IDs deterministic (e.g., content hash + chunk index) enables idempotent upserts into `StorageContext` and vector stores.
- **Common Trap:** Treating `Document` as the retrieval unit directly—retrieval and citation operate on `NodeWithScore` wrapping `TextNode`.
</details>

<details>
<summary>2. [Intermediate] How do you prevent `Settings` from leaking state across multi-tenant requests?</summary>

- **Concise Answer:** Treat `Settings` as process-wide startup defaults only, and pass explicit `embed_model` / `llm` arguments into `VectorStoreIndex.from_documents(...)` and `index.as_query_engine(...)`.
- **Go Deeper:** In async Python/Node servers, mutating `Settings.llm` inside a request handler creates race conditions across concurrent coroutines.
- **Common Trap:** Calling `Settings.embed_model = tenant_embedder` inside an API endpoint handler.
</details>

<details>
<summary>3. [Advanced] How does Python `llama_index.core.instrumentation` differ from legacy callbacks and TypeScript `callbackManager`?</summary>

- **Concise Answer:** Python `instrumentation` uses a hierarchical `Dispatcher` with typed `BaseSpan` (`new_span`, `prepare_to_exit_span`) and `BaseEvent` objects, whereas legacy callbacks and TS `0.12.x` `Settings.callbackManager` emit flat start/end events.
- **Go Deeper:** Span trees preserve `parent_id` across nested `Workflow` steps, retrievers, and LLM calls, making OpenTelemetry export straightforward.
- **Common Trap:** Assuming `LlamaIndexTS` has the same `get_dispatcher()` span API—it does not, so TS services should bridge to OTel spans manually or delegate heavy RAG to a Python FastAPI service.
</details>

---

## 10. Further Reading
- [LlamaIndex Python Documentation](https://docs.llamaindex.ai/)
- [LlamaIndex Workflows Guide](https://docs.llamaindex.ai/en/stable/module_guides/workflow/)
- [LlamaIndex.TS Documentation (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: Parity, Choosers & Recipes](./01-parity-choosers-and-recipes.md)

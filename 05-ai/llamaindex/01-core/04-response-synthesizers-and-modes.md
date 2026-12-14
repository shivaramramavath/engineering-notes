# Response Synthesizers and Modes (Dual-Language Framework Note)

> How LlamaIndex turns retrieved `NodeWithScore` chunks into a final answer across `compact`, `refine`, `tree_summarize`, `simple_summarize`, and `no_text` modes in Python and TypeScript.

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
- **What It Is:** A **Response Synthesizer** (`BaseSynthesizer`) is the generation stage of a LlamaIndex query pipeline. Given a user query and a list of retrieved `NodeWithScore` objects, it decides how to pack those chunks into prompt(s), how many LLM calls to make, and how to merge intermediate answers.
- **Why It Exists:** Retrievers routinely return `5–20` chunks that may exceed a single prompt budget or benefit from hierarchical summarization. Instead of hand-rolling chunk loops and refine prompts, `get_response_synthesizer` / `getResponseSynthesizer` lets you swap synthesis strategies with a single `response_mode` parameter.
- **Core Modes Compared:**
  - `compact` *(default)*: Concatenates as many chunks as fit into each prompt window, then refines across the resulting batches (fewest LLM calls when chunks fit).
  - `refine`: Makes `1` LLM call per chunk, sequentially passing the previous answer + next chunk to refine the response (`N` chunks = `N` calls).
  - `tree_summarize`: Recursively summarizes batches of chunks bottom-up like a tree until one root answer remains (ideal for multi-document summarization).
  - `simple_summarize` *(Python)*: Truncates all chunks to fit a single prompt and makes exactly `1` LLM call (lowest latency, risks dropping tail context).
  - `no_text` *(Python)*: Skips LLM synthesis (`0` calls) and returns `source_nodes` only (useful for retrieval-only debugging, search UIs, or custom downstream formatting).
- **Setup Reference:** Provider interfaces, `MockLLM` / fake embedder, and `Settings` live once in [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md) and [`00-setup/06-settings-and-global-configuration.md`](../00-setup/06-settings-and-global-configuration.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    Q["Query + Retrieved NodeWithScore[]"] --> S["get_response_synthesizer(mode)"]
    S -->|compact| C["Pack chunks per context window -> Refine batches"]
    S -->|refine| R["Call LLM sequentially per chunk (N calls)"]
    S -->|tree_summarize| T["Summarize batches bottom-up in tree"]
    S -->|simple_summarize| SS["Truncate to 1 prompt -> 1 LLM call"]
    S -->|no_text| NT["Skip LLM (0 calls) -> Return source_nodes"]
    C --> Out["Response (text + source_nodes)"]
    R --> Out
    T --> Out
    SS --> Out
    NT --> Out
```

---

## 3. Python Implementation
> **Setup:** Uses `Settings` and `MockLLM` conventions from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```python
from llama_index.core import Settings
from llama_index.core.llms import MockLLM
from llama_index.core.response_synthesizers import ResponseMode, get_response_synthesizer
from llama_index.core.schema import NodeWithScore, TextNode


class CountingMockLLM(MockLLM):
    calls: int = 0

    def predict(self, prompt, **prompt_args):
        self.calls += 1
        return f"[call #{self.calls}] Answer based on {len(prompt_args)} prompt args"


llm = CountingMockLLM(max_tokens=64)
Settings.llm = llm

nodes = [
    NodeWithScore(node=TextNode(text="LlamaIndex connects LLMs to external data via indexes."), score=0.9),
    NodeWithScore(node=TextNode(text="Response synthesizers combine retrieved nodes into an answer."), score=0.8),
    NodeWithScore(node=TextNode(text="Compact mode stuffs chunks into fewer LLM calls than refine."), score=0.7),
]

modes = [
    ResponseMode.COMPACT,
    ResponseMode.REFINE,
    ResponseMode.TREE_SUMMARIZE,
    ResponseMode.SIMPLE_SUMMARIZE,
    ResponseMode.NO_TEXT,
]

for mode in modes:
    llm.calls = 0
    synth = get_response_synthesizer(llm=llm, response_mode=mode)
    resp = synth.synthesize("How do response synthesizers work?", nodes=nodes)
    print(f"mode={mode.value:16s} | llm_calls={llm.calls} | sources={len(resp.source_nodes)} | response={str(resp.response)}")
```

**Observed Output (Python, scratch-verified):**
```text
mode=compact          | llm_calls=1 | sources=3 | response=[call #1] Answer based on 1 prompt args
mode=refine           | llm_calls=3 | sources=3 | response=[call #3] Answer based on 1 prompt args
mode=tree_summarize   | llm_calls=1 | sources=3 | response=[call #1] Answer based on 1 prompt args
mode=simple_summarize | llm_calls=1 | sources=3 | response=[call #1] Answer based on 1 prompt args
mode=no_text          | llm_calls=0 | sources=3 | response=
```

---

## 4. TypeScript Implementation
> **Setup:** Uses the `BaseLLM` fake pattern from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md). Notice `llamaindex@0.12.1` supports `compact`, `refine`, `tree_summarize`, and `multi_modal` natively; `no_text` and `simple_summarize` are implemented cleanly behind a `SynthesizerPort` interface below.

```typescript
import {
  BaseLLM,
  Settings,
  TextNode,
  getResponseSynthesizer,
  type ChatResponse,
  type ChatResponseChunk,
  type CompletionResponse,
  type LLMChatParamsNonStreaming,
  type LLMChatParamsStreaming,
  type LLMCompletionParamsNonStreaming,
  type LLMCompletionParamsStreaming,
  type LLMMetadata,
  type NodeWithScore,
} from "llamaindex";

class CountingMockLLM extends BaseLLM {
  calls = 0;
  get metadata(): LLMMetadata {
    return { model: "mock-llm", temperature: 0, topP: 1, contextWindow: 4096, tokenizer: undefined };
  }
  chat(params: LLMChatParamsStreaming): Promise<AsyncIterable<ChatResponseChunk>>;
  chat(params: LLMChatParamsNonStreaming): Promise<ChatResponse>;
  async chat(_p: LLMChatParamsNonStreaming | LLMChatParamsStreaming): Promise<ChatResponse | AsyncIterable<ChatResponseChunk>> {
    this.calls += 1;
    return { message: { role: "assistant", content: `[call #${this.calls}] Synthesized answer` }, raw: {} };
  }
  complete(params: LLMCompletionParamsStreaming): Promise<AsyncIterable<CompletionResponse>>;
  complete(params: LLMCompletionParamsNonStreaming): Promise<CompletionResponse>;
  async complete(_p: LLMCompletionParamsNonStreaming | LLMCompletionParamsStreaming): Promise<CompletionResponse | AsyncIterable<CompletionResponse>> {
    this.calls += 1;
    return { text: `[call #${this.calls}] Synthesized answer`, raw: {} };
  }
}

const llm = new CountingMockLLM();
Settings.llm = llm;

const nodes: NodeWithScore[] = [
  { node: new TextNode({ text: "LlamaIndex connects LLMs to external data." }), score: 0.9 },
  { node: new TextNode({ text: "Response synthesizers combine retrieved nodes." }), score: 0.8 },
  { node: new TextNode({ text: "Compact mode packs chunks into fewer LLM calls." }), score: 0.7 },
];

for (const mode of ["compact", "refine", "tree_summarize"] as const) {
  llm.calls = 0;
  const synth = getResponseSynthesizer(mode);
  const resp = await synth.synthesize({ query: "How do response synthesizers work?", nodes });
  console.log(
    `mode=${mode.padEnd(14)} | llm_calls=${llm.calls} | sources=${resp.sourceNodes?.length ?? 0} | response=${resp.message.content}`
  );
}

// Clean interface-backed adapter for no_text (not built into TS responseModeSchema)
interface SynthesizerPort {
  synthesize(query: string, nodes: NodeWithScore[]): Promise<{ text: string; sourceNodes: NodeWithScore[] }>;
}

const noTextSynthesizer: SynthesizerPort = {
  async synthesize(_query, retrieved) {
    return { text: "", sourceNodes: retrieved };
  },
};
```

**Observed Output (TypeScript, scratch-verified):**
```text
mode=compact        | llm_calls=1 | sources=3 | response=[call #1] Synthesized answer
mode=refine         | llm_calls=3 | sources=3 | response=[call #3] Synthesized answer
mode=tree_summarize | llm_calls=1 | sources=3 | response=[call #1] Synthesized answer
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python (`llama-index-core`) | TypeScript (`llamaindex@0.12.x`) | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Factory Function** | `get_response_synthesizer(response_mode=...)` | `getResponseSynthesizer(mode)` | TS reads `Settings.llm` implicitly; Python accepts explicit `llm=` kwarg |
| **Supported Modes** | `refine`, `compact`, `tree_summarize`, `simple_summarize`, `no_text`, `generation`, `context_only`, `accumulate`, `compact_accumulate` | `refine`, `compact`, `tree_summarize`, `multi_modal` | `simple_summarize`, `no_text`, and `accumulate` are missing in archived `LlamaIndexTS` |
| **Return Object** | `Response(response=str, source_nodes=...)` | `EngineResponse` (`resp.message.content`, `resp.sourceNodes`) | Property names differ (`response` vs `message.content`) |
| **Feature Parity** | Full (reference) | Partial (archived upstream) | Wrap missing modes (`no_text`, `simple_summarize`) behind `SynthesizerPort` or delegate to Python FastAPI |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Define a `ResponseSynthesizerPort` (`Protocol` in Python, `interface` in TypeScript) taking `(query: str, nodes: list[NodeWithScore])` and returning `(answer, source_nodes)`. Application services depend on the port, not `CompactAndRefine` or `TreeSummarize` directly.
- **Caching & Queues:**
  - Cache synthesized answers in **Redis** keyed by `sha256(mode + query + sorted(node_ids))` when serving repeated FAQ/analytics queries.
  - Offload heavy `refine` / `tree_summarize` batch jobs (e.g., summarizing 100+ document chunks) to a **Redis-backed queue** (Celery/ARQ in Python, BullMQ in TS) instead of blocking an HTTP request.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Using `refine` on large `top_k` (`k=20`) | Both | `20` sequential LLM calls, high latency and cost | Default to `compact` or `tree_summarize` (async parallelizable) |
| Calling `getResponseSynthesizer` without `Settings.llm` | TypeScript | Runtime error: `Cannot find LLM, please set Settings.llm` | Initialize `Settings.llm` at app startup before creating synthesizers |
| Passing `simple_summarize` or `no_text` in TS | TypeScript | Type error / Zod `responseModeSchema` validation failure | Use `SynthesizerPort` adapter in TS or Python backend for those modes |
| Ignoring `source_nodes` in `no_text` mode | Python | Empty string `resp.response == ""` looks like a failure | Read `resp.source_nodes` explicitly; `no_text` is retrieval-only by design |

---

## 8. When to Use (and When NOT to Use)
- **Use `compact` When:** You want the default balance of quality and cost for standard Q&A (`top_k <= 10`).
- **Use `tree_summarize` When:** You need a holistic summary across many chunks (`top_k >= 10`) and want parallelizable bottom-up merging.
- **Use `refine` When:** Order matters and each chunk must incrementally update a structured answer (and latency budget allows `N` sequential calls).
- **Use `simple_summarize` / `no_text` When:** You need strictly `1` LLM call with hard truncation (`simple_summarize`), or `0` LLM calls to inspect/return retrieved nodes (`no_text`).
- **Avoid Synthesizers When:** You already have a single short context string—a direct `llm.chat(...)` call is simpler and has zero prompt-template overhead.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between `compact` and `refine` response modes?</summary>

- **Concise Answer:** `refine` makes one sequential LLM call per retrieved node, passing the running answer forward. `compact` first packs as many nodes as fit into each context-window-sized prompt and only refines across those packed batches—resulting in far fewer LLM calls.
- **Go Deeper:** With `3` small nodes that fit in one prompt, `compact` makes `1` LLM call while `refine` makes `3`.
- **Common Trap:** Assuming `compact` drops chunks—it does not; it batches them to maximize context-window utilization before refining.
</details>

<details>
<summary>2. [Intermediate] When would you choose `tree_summarize` over `compact`, and what is its latency profile?</summary>

- **Concise Answer:** Choose `tree_summarize` for broad summarization across many chunks. Instead of a sequential chain (where step `k` waits for step `k-1`), `tree_summarize` summarizes groups of chunks in parallel at each tree level, reducing sequential depth from `O(N)` to `O(log N)`.
- **Go Deeper:** In async mode (`use_async=True` in Python), leaf summaries execute concurrently, making it much faster than `refine` for large `top_k`.
- **Common Trap:** Using `tree_summarize` for needle-in-a-haystack factual lookup—intermediate summarization can wash out exact identifiers or numbers.
</details>

<details>
<summary>3. [Advanced] How do you handle `no_text` or `simple_summarize` in a TypeScript service using `LlamaIndexTS`?</summary>

- **Concise Answer:** `LlamaIndexTS` (`0.12.x`) only supports `compact`, `refine`, `tree_summarize`, and `multi_modal` in `responseModeSchema`. Define a `SynthesizerPort` interface in TS and implement `no_text` (returning `sourceNodes` directly) or `simple_summarize` (single truncated prompt) as lightweight adapters, or call a Python FastAPI service for full parity.
- **Go Deeper:** Keeping `SynthesizerPort` decoupled also makes it trivial to swap `LlamaIndexTS` out later since upstream `LlamaIndexTS` is archived.
- **Common Trap:** Casting `"no_text" as any` into `getResponseSynthesizer(...)`—it throws at runtime when Zod validates `responseModeSchema`.
</details>

---

## 10. Further Reading
- [LlamaIndex Python Docs — Response Synthesizers](https://docs.llamaindex.ai/)
- [LlamaIndex.TS Docs (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: Storage Contexts and Persistence](./03-storage-contexts-and-persistence.md) | [Module Index](./README.md) | [Next: Query Engines vs Chat Engines](./05-query-engines-vs-chat-engines.md)

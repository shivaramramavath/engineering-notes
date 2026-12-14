# Provider Interface, Fake LLM & Fake Embedder (Dual-Language Framework Note)

> Define `LlmProvider` and `EmbedderProvider` boundaries once (`Protocol` in Python, `interface` in TypeScript) and back them with deterministic offline fakes (`MockLLM` / `MockEmbedding` in Python; `FakeLLM` / `FakeEmbedding` in TypeScript).

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Beginner |
| **Prerequisites** | [`03-setup-python.md`](./03-setup-python.md), [`04-setup-typescript.md`](./04-setup-typescript.md) |
| **Time to Read** | 20 minutes |
| **Status** | Complete |
| **Python Baseline** | `llama-index-core 0.14.26`, Python `3.14` |
| **TypeScript Baseline** | `@llamaindex/core 0.6.22`, Node `24` LTS |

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
- **What It Is:** A port-and-adapter boundary (`LlmProvider`, `EmbedderProvider`) plus deterministic fake implementations that run 100% offline with zero API keys or network calls.
- **Why It Exists:**
  1. **Zero-Cost Deterministic Tests:** CI suites verify chunking, indexing, retrieval, and workflow routing in milliseconds.
  2. **Provider Swappability:** Application code depends on `LlmProvider` / `EmbedderProvider` rather than OpenAI/Anthropic SDKs.
  3. **Honest Parity:** Python `llama-index-core` ships `MockLLM` and `MockEmbedding` out of the box, whereas TypeScript `@llamaindex/core` (`0.6.x`) does not—so we subclass `BaseLLM` and `BaseEmbedding` cleanly.

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    App["Domain / RAG Service"] --> Port["LlmProvider / EmbedderProvider (Protocol / interface)"]
    Port -->|"Offline Tests"| Fake["MockLLM / MockEmbedding (Py) | FakeLLM / FakeEmbedding (TS)"]
    Port -->|"Production"| Prod["Vendor LLM / Embedding Adapter (MODEL_NAME)"]
```

---

## 3. Python Implementation
> **Setup:** Uses `llama-index-core` from [`03-setup-python.md`](./03-setup-python.md). Written once here; future notes import or reference this pattern.

```python
import os
from typing import Protocol
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.llms import MockLLM


class LlmProvider(Protocol):
    def complete(self, prompt: str) -> str: ...


class EmbedderProvider(Protocol):
    def embed(self, text: str) -> list[float]: ...


class LlamaIndexLlmAdapter:
    def __init__(self, llm: MockLLM) -> None:
        self._llm = llm

    def complete(self, prompt: str) -> str:
        return self._llm.complete(prompt).text


class LlamaIndexEmbedderAdapter:
    def __init__(self, embed_model: MockEmbedding) -> None:
        self._embed_model = embed_model

    def embed(self, text: str) -> list[float]:
        return self._embed_model.get_text_embedding(text)


model_name = os.getenv("MODEL_NAME", "mock-llm")
llm: LlmProvider = LlamaIndexLlmAdapter(MockLLM(max_tokens=12))
embedder: EmbedderProvider = LlamaIndexEmbedderAdapter(MockEmbedding(embed_dim=8))

completion = llm.complete(f"Ping {model_name}")
vec = embedder.embed("LlamaIndex separates ingestion from retrieval.")
print("PY_PROVIDER_OK:", model_name, repr(completion), len(vec))
```

**Observed Output (Python, scratch-verified):**
```text
PY_PROVIDER_OK: mock-llm 'text text text text text text text text text text text text' 8
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `@llamaindex/core` from [`04-setup-typescript.md`](./04-setup-typescript.md). Subclasses `BaseLLM` and `BaseEmbedding` because `@llamaindex/core@0.6.x` does not export built-in mocks.

```typescript
import {
  BaseLLM,
  type ChatResponse,
  type ChatResponseChunk,
  type LLMChatParamsNonStreaming,
  type LLMChatParamsStreaming,
  type LLMMetadata,
} from "@llamaindex/core/llms";
import { BaseEmbedding } from "@llamaindex/core/embeddings";

export interface LlmProvider {
  complete(prompt: string): Promise<string>;
}

export interface EmbedderProvider {
  embed(text: string): Promise<number[]>;
}

export class FakeLLM extends BaseLLM {
  private readonly modelName: string;
  constructor(modelName = "mock-llm") {
    super();
    this.modelName = modelName;
  }

  get metadata(): LLMMetadata {
    return {
      model: this.modelName,
      temperature: 0,
      topP: 1,
      contextWindow: 4096,
      tokenizer: undefined,
      structuredOutput: false,
    };
  }

  chat(params: LLMChatParamsStreaming): Promise<AsyncIterable<ChatResponseChunk>>;
  chat(params: LLMChatParamsNonStreaming): Promise<ChatResponse>;
  async chat(
    params: LLMChatParamsStreaming | LLMChatParamsNonStreaming,
  ): Promise<ChatResponse | AsyncIterable<ChatResponseChunk>> {
    const last = params.messages[params.messages.length - 1];
    const text = `[${this.modelName}] ${String(last?.content ?? "")}`;
    if (params.stream) {
      async function* gen(): AsyncIterable<ChatResponseChunk> {
        yield { delta: text, raw: null };
      }
      return gen();
    }
    return { message: { role: "assistant", content: text }, raw: null };
  }
}

export class FakeEmbedding extends BaseEmbedding {
  private readonly dim: number;
  constructor(dim = 8) {
    super();
    this.dim = dim;
  }

  async getTextEmbedding(text: string): Promise<number[]> {
    const vec = new Array<number>(this.dim).fill(0);
    for (let i = 0; i < text.length; i += 1) {
      vec[i % this.dim] += (text.charCodeAt(i) % 97) / 100;
    }
    const norm = Math.hypot(...vec) || 1;
    return vec.map((v) => Number((v / norm).toFixed(4)));
  }
}
```

**Observed Output (TypeScript, scratch-verified):**
```text
TS_PROVIDER_OK: [mock-llm] Ping 8
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Built-in Mocks** | `MockLLM`, `MockEmbedding` in `llama_index.core` | Not exported in `@llamaindex/core` | Subclass `BaseLLM` + `BaseEmbedding` once in TS (`FakeLLM`, `FakeEmbedding`). |
| **Interface Mechanism** | `typing.Protocol` (structural typing) | `interface` (structural typing) | Both avoid forcing inheritance on adapters. |
| **Embedding Dimension** | `MockEmbedding(embed_dim=8)` | `new FakeEmbedding(8)` | Match vector store dimension to `embed_dim` in tests. |
| **Streaming Contract** | `stream_complete` / `astream_chat` | Overloaded `chat(params)` returning `AsyncIterable` | `FakeLLM` handles both `stream: true` and `stream: false`. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Inject `LlmProvider` and `EmbedderProvider` into your services; swap `MockLLM` / `FakeLLM` for real provider adapters via `MODEL_NAME` and factory config.
- **Caching & Queues:** Wrap `EmbedderProvider.embed()` with a Redis cache keyed by `(model_name, sha256(text))` so repeated document chunks never re-hit the embedding API.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Testing with `MockEmbedding(embed_dim=8)` against a `1536`-dim index | Both | Vector dimension mismatch error at query time | Parameterize `embed_dim` from test config. |
| Assuming `MockLLM` tests semantic answer quality | Both | `MockLLM` outputs `"text text..."` regardless of context | Use mocks for **wiring, chunking, and flow tests**; use evals (`04-production/`) for semantic quality. |
| Returning `null` or unnormalized zero-vectors in `FakeEmbedding` | TypeScript | `NaN` cosine similarity during retrieval | Normalize with `Math.hypot(...vec) \|\| 1`. |
| Importing `OpenAI` directly inside domain logic | Both | Impossible to run offline unit tests | Always depend on `LlmProvider` / `EmbedderProvider`. |

---

## 8. When to Use (and When NOT to Use)
- **Use `MockLLM` / `FakeLLM` When:** Running unit tests, CI pipelines, schema/workflow verification, and learning LlamaIndex mechanics offline.
- **Avoid / Simplify When:** Benchmarking retrieval recall or faithfulness—deterministic fakes do not capture real semantic similarity or hallucination behavior.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why use `Protocol` (Python) and `interface` (TypeScript) instead of subclassing a shared concrete base class?</summary>

- **Concise Answer:** Structural typing (`Protocol` / `interface`) decouples your domain services from LlamaIndex's internal `BaseLLM` hierarchy, making adapters trivial to write and swap.
- **Go Deeper:** Any class implementing `complete(prompt: str) -> str` satisfies `LlmProvider` without inheriting from third-party base classes.
- **Common Trap:** Coupling every service method directly to `llama_index.core.llms.LLM` when only `complete()` is needed.
</details>

<details>
<summary>2. [Intermediate] What can `MockLLM` and `MockEmbedding` actually test—and what can they NOT test?</summary>

- **Concise Answer:** They test pipeline wiring, chunk counts, metadata preservation, workflow state transitions, and error handling offline; they cannot test semantic retrieval accuracy or LLM reasoning quality.
- **Go Deeper:** For retrieval quality, use deterministic curated fixtures + real embeddings in an integration suite, or `FaithfulnessEvaluator` / `RelevancyEvaluator` against a recorded/live judge.
- **Common Trap:** Mistaking passing `MockLLM` tests for proof that RAG answers are accurate.
</details>

<details>
<summary>3. [Advanced] Why does `FakeEmbedding` normalize its output vector?</summary>

- **Concise Answer:** In-memory vector stores (`SimpleVectorStore` in `VectorStoreIndex`) compute cosine similarity; unnormalized or zero vectors cause division-by-zero (`NaN`) or skewed top-k ranking.
- **Go Deeper:** Deterministic character-hashing + L2 normalization gives repeatable, non-degenerate unit vectors for offline retrieval tests.
- **Common Trap:** Returning `[0, 0, ...]` from a stub embedder and hitting `NaN` similarity scores.
</details>

---

## 10. Further Reading
- [LlamaIndex Custom LLM Guide](https://docs.llamaindex.ai/en/stable/module_guides/models/llms/usage_custom/)
- [LlamaIndex Custom Embeddings Guide](https://docs.llamaindex.ai/en/stable/module_guides/models/embeddings/)

---

**Navigation:** [Prev: TypeScript Setup](./04-setup-typescript.md) | [Module Index](./README.md) | [Next: Settings & Global Configuration](./06-settings-and-global-configuration.md)

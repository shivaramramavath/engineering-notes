# Testing with Mock LLMs (Dual-Language Framework Note)

> Write fast, 100% deterministic offline unit and integration tests for LlamaIndex pipelines using `pytest` + `MockLLM`/`MockEmbedding` in Python and `vitest` + `FakeLLM`/`FakeEmbedding` in TypeScript.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Beginner |
| **Prerequisites** | [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md) |
| **Time to Read** | 20 minutes |
| **Status** | Complete |
| **Python Baseline** | `llama-index-core >= 0.14.0` (`0.14.26` verified), `pytest >= 9.0`, Python `3.12+` |
| **TypeScript Baseline** | `llamaindex >= 0.12.1` (`@llamaindex/core >= 0.6.22`), `vitest >= 5.0`, Node `22 LTS` / `24` |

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
- **What It Is:** Testing LlamaIndex chunking, indexing, retrieval, prompt formatting, and workflow routing **without** calling external LLM or embedding APIs—by injecting `MockLLM`/`MockEmbedding` (Python) or `FakeLLM`/`FakeEmbedding` (TypeScript) and asserting on retrieved `source_nodes` and captured prompts.
- **Why It Exists:** Live LLM calls are slow, non-deterministic, rate-limited, and cost money on every `git push`. Deterministic fakes let `pytest` and `vitest` suites run in milliseconds on every commit.
- **Setup Reference:** Base `MockLLM` / `FakeLLM` and `MockEmbedding` / `FakeEmbedding` implementations live once in [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant Test as pytest / vitest
    participant Settings as Settings (Test Fixture)
    participant Index as VectorStoreIndex
    participant Spy as SpyMockLLM / SpyFakeLLM

    Test->>Settings: Inject SpyFakeLLM + MockEmbedding
    Test->>Index: query("What is the refund window?")
    Index->>Index: Retrieve top-k matching nodes
    Index->>Spy: complete(formatted_prompt)
    Spy-->>Spy: Record prompt in captured_prompts[]
    Spy-->>Index: Deterministic mock response
    Index-->>Test: Assert source_nodes + captured_prompts
```

---

## 3. Python Implementation
> **Setup:** Uses `Settings`, `MockLLM`, and `MockEmbedding` from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```python
import pytest
from llama_index.core import Document, Settings, VectorStoreIndex
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.llms import MockLLM


class SpyMockLLM(MockLLM):
    """MockLLM subclass that records prompts for assertion in unit tests."""

    captured_prompts: list[str] = []

    def complete(self, prompt: str, formatted: bool = False, **kwargs):
        self.captured_prompts.append(prompt)
        return super().complete(prompt, formatted=formatted, **kwargs)


@pytest.fixture()
def rag_query_engine():
    spy_llm = SpyMockLLM(max_tokens=10)
    Settings.llm = spy_llm
    Settings.embed_model = MockEmbedding(embed_dim=8)
    docs = [
        Document(text="Refunds are processed within 5 business days.", doc_id="policy-1"),
        Document(text="Enterprise SLA guarantees 99.9% uptime.", doc_id="sla-1"),
    ]
    index = VectorStoreIndex.from_documents(docs)
    return index.as_query_engine(similarity_top_k=1), spy_llm


def test_retrieval_and_prompt_grounding(rag_query_engine) -> None:
    engine, spy_llm = rag_query_engine
    response = engine.query("What is the refund window?")

    assert len(response.source_nodes) == 1
    assert len(spy_llm.captured_prompts) == 1
    assert "What is the refund window?" in spy_llm.captured_prompts[0]
    assert len(str(response).strip()) > 0
```

**Observed Output (Python, scratch-verified via `pytest`):**
```text
============================= test session starts =============================
platform win32 -- Python 3.14.0, pytest-9.2.0, pluggy-1.7.0 -- E:\Learning\LI-scratch\py\.venv\Scripts\python.exe
collected 1 item

..\LI-scratch\py\test_prod_01_mock_llms.py::test_retrieval_and_prompt_grounding PASSED [100%]

============================== 1 passed in 2.43s ==============================
```

---

## 4. TypeScript Implementation
> **Setup:** Imports `FakeLLM` and `FakeEmbedding` from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```typescript
import { describe, expect, it } from "vitest";
import { Document, Settings, VectorStoreIndex } from "llamaindex";
import type { ChatResponse, LLMChatParamsNonStreaming } from "@llamaindex/core/llms";
import { FakeEmbedding, FakeLLM } from "./fake_providers.mts";

class SpyFakeLLM extends FakeLLM {
  readonly capturedPrompts: string[] = [];

  override async chat(params: LLMChatParamsNonStreaming): Promise<ChatResponse> {
    const last = params.messages[params.messages.length - 1];
    this.capturedPrompts.push(String(last?.content ?? ""));
    return super.chat(params);
  }
}

describe("Production RAG unit tests with FakeLLM", () => {
  it("retrieves matching source node and grounds prompt", async () => {
    const spyLlm = new SpyFakeLLM("mock-llm");
    Settings.llm = spyLlm;
    Settings.embedModel = new FakeEmbedding(8);

    const index = await VectorStoreIndex.fromDocuments([
      new Document({ text: "Refunds are processed within 5 business days.", id_: "policy-1" }),
      new Document({ text: "Enterprise SLA guarantees 99.9% uptime.", id_: "sla-1" }),
    ]);

    const res = await index.asQueryEngine({ similarityTopK: 1 }).query({
      query: "What is the refund window?",
    });

    expect(res.sourceNodes?.length).toBe(1);
    expect(spyLlm.capturedPrompts.length).toBe(1);
    expect(spyLlm.capturedPrompts[0]).toContain("What is the refund window?");
    expect(res.response.trim().length).toBeGreaterThan(0);
  });
});
```

**Observed Output (TypeScript, scratch-verified via `vitest`):**
```text
 RUN  v5.1.2 E:/Learning/LI-scratch/ts

 ✓ prod_01_mock_llms.test.mts (1 test) 13ms

 Test Files  1 passed (1)
      Tests  1 passed (1)
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Test Runner** | `pytest` (`pytest-asyncio` / `anyio` for async tests) | `vitest` (native async/ESM support) | Both run completely offline in milliseconds–seconds. |
| **Built-in Fakes** | `MockLLM` & `MockEmbedding` ship in `llama_index.core` | Must subclass `BaseLLM` & `BaseEmbedding` (`FakeLLM` / `FakeEmbedding`) | `LlamaIndexTS` (`0.12.x` archived) lacks built-in mocks; keep `FakeLLM` in a shared test helper. |
| **Prompt Interception** | Override `complete()` / `chat()` on `MockLLM` subclass | Override `chat()` on `FakeLLM` subclass | Note: Python `VectorStoreIndex` calls `complete()`, while TS calls `chat()`. |
| **Feature Parity** | **Full** | **Full** (for core RAG unit tests) | Both support deterministic fixture-based unit testing. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Application code should accept `LlmProvider` / `EmbedderProvider` (or `Settings` configured in a `pytest` / `vitest` fixture) so tests swap real providers for `SpyMockLLM` / `SpyFakeLLM` with zero production code changes.
- **Test Isolation:** Reset `Settings.llm` and `Settings.embed_model` (or pass `llm=` / `embed_model=` explicitly) between tests so mock state never leaks across test files.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Asserting on exact `MockLLM` generated prose | Both | Brittle tests that only test mock text instead of RAG logic | Assert on `source_nodes`, `captured_prompts`, metadata filters, and structured schema parsing. |
| Sharing a mutable `SpyMockLLM` across tests | Python | `captured_prompts` grows across unrelated tests | Instantiate a fresh `SpyMockLLM()` inside a function-scoped `@pytest.fixture()`. |
| Calling `MockEmbedding` and expecting semantic similarity | Both | `MockEmbedding` hashes/repeats vectors, not real semantics | Use `MockEmbedding` for pipeline wiring tests; use real/local embeddings or golden IDs for retrieval quality tests. |
| Missing `Settings` reset in parallel `vitest` workers | TypeScript | Race conditions on global `Settings.llm` | Pass `llm` / `embedModel` explicitly or isolate per test file. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Testing ingestion, chunking, metadata filtering, prompt templates, tool-call routing, and error handling on every PR.
- **Avoid / Simplify When:** Measuring semantic answer quality or real embedding recall—pair mock unit tests with [`02-evaluation-in-ci.md`](./02-evaluation-in-ci.md).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What should you assert when testing a RAG pipeline with MockLLM?</summary>

- **Concise Answer:** Assert on **retrieval** (`source_nodes` count, `doc_id`, metadata filters), **prompt construction** (captured prompt contains retrieved context and user query), and **post-processing/routing**—not the mock's dummy text.
- **Go Deeper:** For structured outputs, configure the mock to return valid and invalid JSON strings to test Pydantic/Zod retry and validation paths.
- **Common Trap:** Treating `MockLLM` as proof that the real prompt will elicit accurate answers from a production model.
</details>

<details>
<summary>2. [Intermediate] Why does SpyMockLLM override `complete()` in Python while SpyFakeLLM overrides `chat()` in TypeScript?</summary>

- **Concise Answer:** LlamaIndex Python's default `ResponseSynthesizer` calls `llm.complete()` for non-chat synthesis, whereas `@llamaindex/core` in TypeScript routes synthesis through `llm.chat()` with a message array.
- **Go Deeper:** Overriding both `complete()` and `chat()` in Python (or `achat()`/`acomplete()` for async) ensures you capture prompts regardless of whether a query engine or chat engine is used.
- **Common Trap:** Overriding only `complete()` in TypeScript and wondering why `capturedPrompts` is empty.
</details>

<details>
<summary>3. [Advanced] How do you test streaming and timeout/retry behavior deterministically?</summary>

- **Concise Answer:** Build a `FakeLLM` variant that yields chunked tokens with `asyncio.sleep(0)` / `setTimeout`, or raises a transient error on attempt 1 and succeeds on attempt 2, then verify retry counts and SSE chunk ordering.
- **Go Deeper:** This catches off-by-one chunking bugs and verifies circuit breakers without waiting for real API outages.
- **Common Trap:** Using `time.sleep(5)` in unit tests, which slows down CI pipelines unnecessarily.
</details>

---

## 10. Further Reading
- [LlamaIndex Python MockLLM API](https://docs.llamaindex.ai/en/stable/api_reference/llms/mock/)
- [Vitest Documentation](https://vitest.dev/)

---

**Navigation:** [Prev: 00 - Tracing and Observability](./00-tracing-and-observability.md) | [Module Index](./README.md) | [Next: 02 - Evaluation in CI](./02-evaluation-in-ci.md)

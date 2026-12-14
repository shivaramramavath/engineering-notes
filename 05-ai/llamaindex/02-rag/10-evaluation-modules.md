# Evaluation Modules (Dual-Language Framework Note)

> Measure RAG faithfulness, relevancy, correctness, and retrieval ranking (`MRR`, `Hit Rate`) using LlamaIndex evaluators in Python and TypeScript, backed by deterministic offline judges in CI.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [`05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md), [`06-settings-and-global-configuration.md`](../00-setup/06-settings-and-global-configuration.md) |
| **Time to Read** | 25 minutes |
| **Status** | Complete |
| **Python Baseline** | `llama-index-core >= 0.14.26`, Python `3.12+` |
| **TypeScript Baseline** | `llamaindex >= 0.12.1`, `@llamaindex/core >= 0.6.22`, Node `22 LTS` / `24` |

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
- **What It Is:** A suite of automated RAG quality evaluators split into two families:
  1. **Response Evaluators (LLM-as-a-Judge):**
     - `FaithfulnessEvaluator`: Checks whether the generated answer is grounded in retrieved `source_nodes` (hallucination detection).
     - `RelevancyEvaluator`: Checks whether the retrieved context and generated answer actually address the user query.
     - `CorrectnessEvaluator`: Scores the generated answer (`1.0–5.0`) against a known `reference` ground-truth answer.
  2. **Retrieval Evaluators (Deterministic Ranking Metrics):**
     - `RetrieverEvaluator` (Python): Computes `mrr` (Mean Reciprocal Rank) and `hit_rate` against `expected_ids` without calling an LLM.
- **Why It Exists:** Prompt or chunking tweaks can silently degrade retrieval recall or introduce hallucinations. Running deterministic retrieval checks on every PR and LLM-as-a-judge checks on golden datasets catches regressions before deployment.
- **Setup Reference:** Provider interfaces, `MockLLM` / `FakeLLM`, `MockEmbedding` / `FakeEmbedding`, and `MODEL_NAME` configuration live once in [`05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md) and [`06-settings-and-global-configuration.md`](../00-setup/06-settings-and-global-configuration.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Q["Query + Golden Reference"] --> Ret["Retriever"]
    Ret -->|"retrieved node IDs"| RetEval["RetrieverEvaluator (MRR / Hit Rate)"]
    Ret -->|"source_nodes"| Synth["QueryEngine / LLM Synthesis"]
    Synth -->|"response + contexts"| Judge["Judge LLM Port (MockLLM / MODEL_NAME)"]
    Judge --> Faith["FaithfulnessEvaluator"]
    Judge --> Rel["RelevancyEvaluator"]
    Judge --> Corr["CorrectnessEvaluator"]
    RetEval --> Report["CI / Eval Score Report"]
    Faith --> Report
    Rel --> Report
    Corr --> Report
```

---

## 3. Python Implementation
> **Setup:** Uses `Settings` and offline `MockLLM` / `MockEmbedding` patterns from [`05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md). Live judge LLM calls against external providers are `unverified (requires API key / external service)`.

```python
import asyncio
from llama_index.core import Document, Settings, VectorStoreIndex
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.evaluation import (
    CorrectnessEvaluator,
    FaithfulnessEvaluator,
    RelevancyEvaluator,
    RetrieverEvaluator,
)
from llama_index.core.llms import MockLLM


class JudgeMockLLM(MockLLM):
    """Deterministic offline judge returning evaluator-compatible responses."""

    def complete(self, prompt: str, formatted: bool = False, **kwargs):
        text = prompt.lower()
        if "score" in text and "reference" in text:
            payload = "5.0\nThe response matches the reference answer accurately."
        else:
            payload = "YES\nSupported by the retrieved context."
        resp = super().complete(prompt, formatted=formatted, **kwargs)
        resp.text = payload
        return resp

    async def acomplete(self, prompt: str, formatted: bool = False, **kwargs):
        return self.complete(prompt, formatted=formatted, **kwargs)


Settings.llm = JudgeMockLLM(max_tokens=32)
Settings.embed_model = MockEmbedding(embed_dim=8)

docs = [
    Document(doc_id="doc-1", text="LlamaIndex Settings replaces ServiceContext in v0.10+."),
    Document(doc_id="doc-2", text="IngestionPipeline deduplicates documents using doc_id hashes."),
]
index = VectorStoreIndex.from_documents(docs)
query_engine = index.as_query_engine(similarity_top_k=1)
retriever = index.as_retriever(similarity_top_k=2)


async def main() -> None:
    response = query_engine.query("What replaced ServiceContext?")
    faith = FaithfulnessEvaluator(llm=Settings.llm)
    rel = RelevancyEvaluator(llm=Settings.llm)
    corr = CorrectnessEvaluator(llm=Settings.llm)

    faith_res = await faith.aevaluate_response(
        query="What replaced ServiceContext?", response=response
    )
    rel_res = await rel.aevaluate_response(
        query="What replaced ServiceContext?", response=response
    )
    corr_res = await corr.aevaluate(
        query="What replaced ServiceContext?",
        response=str(response),
        reference="Settings replaced ServiceContext.",
    )

    ret_eval = RetrieverEvaluator.from_metric_names(
        ["mrr", "hit_rate"], retriever=retriever
    )
    ret_res = await ret_eval.aevaluate(
        query="What replaced ServiceContext?",
        expected_ids=[node.node.node_id for node in retriever.retrieve("What replaced ServiceContext?")[:1]],
    )
    print(f"faithfulness={faith_res.passing} score={faith_res.score}")
    print(f"relevancy={rel_res.passing} score={rel_res.score}")
    print(f"correctness={corr_res.passing} score={corr_res.score}")
    print(f"retriever_metrics={ {k: round(v.score, 2) for k, v in ret_res.metric_dict.items()} }")


asyncio.run(main())
```

**Observed Output (Python, scratch-verified):**
```text
faithfulness=True score=1.0
relevancy=True score=1.0
correctness=True score=5.0
retriever_metrics={'mrr': 1.0, 'hit_rate': 1.0}
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `BaseLLM` / `BaseEmbedding` offline fakes from [`05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md). Note that `FaithfulnessEvaluator` internally constructs a `SummaryIndex`, so `Settings.embedModel` must be configured even when evaluating pre-supplied `contexts`.

```typescript
import {
  CorrectnessEvaluator,
  FaithfulnessEvaluator,
  RelevancyEvaluator,
  Settings,
} from "llamaindex";
import { BaseEmbedding } from "@llamaindex/core/embeddings";
import { BaseLLM, type ChatResponse, type LLMChatParamsNonStreaming } from "@llamaindex/core/llms";

class JudgeFakeLLM extends BaseLLM {
  get metadata() {
    return {
      model: "judge-fake-llm",
      temperature: 0,
      topP: 1,
      contextWindow: 4096,
      tokenizer: undefined,
    };
  }

  async chat(params: LLMChatParamsNonStreaming): Promise<ChatResponse> {
    const content = JSON.stringify(params.messages).toLowerCase();
    const reply =
      content.includes("score") && content.includes("reference")
        ? "5.0\nMatches reference answer."
        : "YES\nSupported by context.";
    return { message: { role: "assistant", content: reply }, raw: null };
  }
}

class FakeEmbedding extends BaseEmbedding {
  async getTextEmbedding(text: string): Promise<number[]> {
    return Array.from({ length: 8 }, (_, i) => ((text.length + i) % 10) / 10);
  }
}

Settings.llm = new JudgeFakeLLM();
Settings.embedModel = new FakeEmbedding();

async function main() {
  const faith = new FaithfulnessEvaluator({ llm: Settings.llm });
  const rel = new RelevancyEvaluator({ llm: Settings.llm });
  const corr = new CorrectnessEvaluator({ llm: Settings.llm });

  const faithRes = await faith.evaluate({
    query: "What replaced ServiceContext?",
    response: "Settings replaced ServiceContext.",
    contexts: ["LlamaIndex Settings replaces ServiceContext in v0.10+."],
  });
  const relRes = await rel.evaluate({
    query: "What replaced ServiceContext?",
    response: "Settings replaced ServiceContext.",
    contexts: ["LlamaIndex Settings replaces ServiceContext in v0.10+."],
  });
  const corrRes = await corr.evaluate({
    query: "What replaced ServiceContext?",
    response: "Settings replaced ServiceContext.",
    reference: "Settings replaced ServiceContext.",
  });

  console.log("faithfulness:", faithRes.passing, faithRes.score);
  console.log("relevancy:", relRes.passing, relRes.score);
  console.log("correctness:", corrRes.passing, corrRes.score);
}

main();
```

**Observed Output (TypeScript, scratch-verified):**
```text
faithfulness: true 1
relevancy: true 1
correctness: true 5
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Package / Import** | `llama_index.core.evaluation` | `llamaindex` (`@llamaindex/core/llms` for `BaseLLM`) | Both expose the three core LLM-judge evaluators. |
| **Response Evaluators** | `FaithfulnessEvaluator`, `RelevancyEvaluator`, `CorrectnessEvaluator` | `FaithfulnessEvaluator`, `RelevancyEvaluator`, `CorrectnessEvaluator` | Python accepts `aevaluate_response(query, response)` directly; TS uses `evaluate({ query, response, contexts })`. |
| **Retrieval Evaluator** | `RetrieverEvaluator.from_metric_names(["mrr", "hit_rate"], ...)` | **Missing** in `llamaindex@0.12.x` | In TS, compute MRR/Hit Rate in a small `RetrievalMetricsPort` helper or delegate to Python FastAPI. |
| **Advanced Evaluators** | `SemanticSimilarityEvaluator`, `PairwiseComparisonEvaluator`, `GuidelineEvaluator` | **Missing** / archived upstream | `LlamaIndexTS` is archived; keep complex evaluation suites in Python CI jobs. |
| **Offline Judge** | Subclass `MockLLM` (`complete` / `acomplete`) | Subclass `BaseLLM` (`chat`) + `Settings.embedModel` | TS `FaithfulnessEvaluator` builds a `SummaryIndex`, which throws if `Settings.embedModel` is unset. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Judge Boundary:** Wrap evaluation behind a `RagEvaluatorPort` (`Protocol` in Python, `interface` in TypeScript) so you can swap `JudgeMockLLM` in CI, a stronger `MODEL_NAME` judge in nightly runs, or an external Python FastAPI evaluation service from TypeScript.
- **Caching & Async Queues:**
  - Never block user-facing HTTP responses on LLM-as-a-judge calls. Push `(trace_id, query, response, contexts)` onto a Redis queue / background worker and evaluate asynchronously.
  - Cache judge verdicts in Redis keyed by `sha256(evaluator_name + query + response + contexts)` so identical regression cases are not re-billed.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| **Using the same weak model to generate and judge** | Both | Inflated `passing=True` scores; blind spots shared by generator | Use a stronger/different `MODEL_NAME` for the judge LLM than the RAG generator. |
| **Forgetting `Settings.embedModel` in TS `FaithfulnessEvaluator`** | TypeScript | `Error: Cannot find Embedding, please set Settings.embedModel` | Always configure `Settings.embedModel` (or `FakeEmbedding` in tests) before calling `faith.evaluate()`. |
| **Testing only LLM judges without `RetrieverEvaluator`** | Both | Cannot tell if failure came from bad retrieval or bad synthesis | Run `RetrieverEvaluator` (`mrr`, `hit_rate`) first to isolate retrieval recall from generation quality. |
| **Running live judge LLMs in unit tests** | Both | Flaky CI, slow builds, unexpected API spend | Use `JudgeMockLLM` / `JudgeFakeLLM` in unit tests; reserve live judges for scheduled golden-set runs. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - Tuning chunk sizes, `similarity_top_k`, rerankers, or prompt templates and needing objective regression gates.
  - Auditing groundedness (`FaithfulnessEvaluator`) in compliance-sensitive RAG pipelines.
- **Avoid / Simplify When:**
  - You only need deterministic retrieval recall (`MRR` / `Hit Rate`)—use `RetrieverEvaluator` alone without paying for LLM judge tokens.
  - You already have a full-featured TypeScript/Next.js stack and need `SemanticSimilarityEvaluator` or batch `RetrieverEvaluator`—run those in a Python evaluation worker rather than reimplementing them in archived `LlamaIndexTS`.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between FaithfulnessEvaluator and RelevancyEvaluator?</summary>

- **Concise Answer:** `FaithfulnessEvaluator` checks if the answer is strictly supported by the retrieved `contexts` (detecting hallucinations), whereas `RelevancyEvaluator` checks if the retrieved context and answer actually address the user's `query`.
- **Go Deeper:** An answer can be 100% faithful to retrieved chunks yet completely irrelevant if the retriever fetched the wrong document.
- **Common Trap:** Confusing faithfulness with correctness—`FaithfulnessEvaluator` does not require a ground-truth `reference` answer, whereas `CorrectnessEvaluator` does.
</details>

<details>
<summary>2. [Intermediate] Why should you run RetrieverEvaluator before LLM-as-a-judge evaluators?</summary>

- **Concise Answer:** `RetrieverEvaluator` (`MRR`, `Hit Rate`) is deterministic, zero-token-cost, and isolates whether the right chunks were retrieved before blaming the generator LLM.
- **Go Deeper:** In production RAG debugging, ~70% of quality issues stem from chunking/retrieval misses rather than LLM synthesis.
- **Common Trap:** Relying solely on `CorrectnessEvaluator` scores, which conflate retrieval failures and synthesis failures into a single number.
</details>

<details>
<summary>3. [Advanced] How do you design a dual-language (TS + Python) evaluation pipeline when LlamaIndexTS lacks RetrieverEvaluator?</summary>

- **Concise Answer:** Keep a `RagEvaluatorPort` `interface` in TypeScript; compute simple `Hit Rate` / `MRR` directly in TS for unit tests or delegate batch RAG evaluation to a Python FastAPI worker running `llama-index-core` evaluators asynchronously via a Redis queue.
- **Go Deeper:** Decoupling evaluation via a queue prevents judge latency from affecting user-facing p99 latency and lets Python own the richer evaluation ecosystem.
- **Common Trap:** Calling LLM judges synchronously inside the request/response path, doubling latency and token cost per user query.
</details>

---

## 10. Further Reading
- [LlamaIndex Python Evaluation Docs](https://docs.llamaindex.ai/en/stable/module_guides/evaluating/)
- [LlamaIndex.TS Archived Reference](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: Structured Retrieval & Text-to-SQL](./09-structured-retrieval-and-text-to-sql.md) | [Module Index](./README.md) | [Next: Graph & Property Graph Indexes](./11-graph-and-property-graph-indexes.md)

# Evaluation in CI (Dual-Language Framework Note)

> Enforce RAG quality regressions in CI/CD with deterministic retrieval gates (`Hit Rate`, `MRR`) on every PR and LLM-as-a-judge faithfulness thresholds (`FaithfulnessEvaluator` / `JudgePort`) before release.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [`02-rag/10-evaluation-modules.md`](../02-rag/10-evaluation-modules.md), [`01-testing-with-mock-llms.md`](./01-testing-with-mock-llms.md) |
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
- **What It Is:** Automated quality gates in CI that run a versioned **golden dataset** (`query`, `expected_doc_ids`, optional `reference_answer`) against your retriever and query engine, failing the build (exit code `1`) if `hit_rate`, `mrr`, or `faithfulness` drops below configured thresholds.
- **Why It Exists:** Changing `chunk_size`, `similarity_top_k`, or a system prompt can silently drop retrieval recall by 15% while all unit tests still pass. CI evaluation gates catch quality regressions before merge.
- **Two-Tier CI Strategy:**
  1. **PR Gate (Fast & Free):** Deterministic retrieval metrics (`Hit Rate`, `MRR`) + schema/contract checks using offline mocks.
  2. **Nightly / Release Gate (Live Judge):** `FaithfulnessEvaluator` & `CorrectnessEvaluator` using `MODEL_NAME` (live judge `unverified (requires API key)`).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    G["Golden Dataset (JSON/YAML)"] --> R["Retriever / QueryEngine"]
    R --> M1["Deterministic Metrics (Hit Rate, MRR)"]
    R --> M2["JudgePort (Faithfulness / Correctness)"]
    M1 --> Gate{"Score >= Threshold?"}
    M2 --> Gate
    Gate -- Yes --> Pass["Exit 0 (Merge Allowed)"]
    Gate -- No --> Fail["Exit 1 (Block CI)"]
```

---

## 3. Python Implementation
> **Setup:** Uses `Settings`, `MockLLM`, and `MockEmbedding` from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```python
import asyncio
from dataclasses import dataclass

from llama_index.core import Settings, VectorStoreIndex
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.evaluation import FaithfulnessEvaluator, RetrieverEvaluator
from llama_index.core.llms import MockLLM
from llama_index.core.schema import TextNode


class DeterministicYesLLM(MockLLM):
    def complete(self, prompt: str, formatted: bool = False, **kwargs):
        resp = super().complete(prompt, formatted=formatted, **kwargs)
        resp.text = "YES"
        return resp


@dataclass(frozen=True)
class GoldenCase:
    query: str
    expected_doc_ids: list[str]


async def run_ci_gate(min_hit_rate: float = 0.8, min_faithfulness: float = 0.8) -> int:
    Settings.llm = DeterministicYesLLM(max_tokens=4)
    Settings.embed_model = MockEmbedding(embed_dim=8)

    nodes = [
        TextNode(text="LlamaIndex workflows use @step and typed Event classes.", id_="doc-wf"),
        TextNode(text="Redis caches embeddings using versioned SHA-256 keys.", id_="doc-redis"),
    ]
    index = VectorStoreIndex(nodes)
    retriever = index.as_retriever(similarity_top_k=2)
    ret_eval = RetrieverEvaluator.from_metric_names(["hit_rate", "mrr"], retriever=retriever)

    golden = [
        GoldenCase(query="How do workflows route steps?", expected_doc_ids=["doc-wf"]),
        GoldenCase(query="How does Redis cache embeddings?", expected_doc_ids=["doc-redis"]),
    ]

    hit_rates, mrrs = [], []
    for case in golden:
        res = await ret_eval.aevaluate(case.query, expected_ids=case.expected_doc_ids)
        hit_rates.append(res.metric_vals_dict["hit_rate"])
        mrrs.append(res.metric_vals_dict["mrr"])

    avg_hit = sum(hit_rates) / len(hit_rates)
    avg_mrr = sum(mrrs) / len(mrrs)

    faith_eval = FaithfulnessEvaluator(llm=Settings.llm)
    response = index.as_query_engine(similarity_top_k=1).query(golden[0].query)
    faith_res = await faith_eval.aevaluate_response(query=golden[0].query, response=response)
    faith_score = 1.0 if faith_res.passing else 0.0

    print(f"CI Retrieval Gate -> hit_rate={avg_hit:.2f} (min={min_hit_rate:.2f}), mrr={avg_mrr:.2f}")
    print(f"CI Judge Gate     -> faithfulness={faith_score:.2f} (min={min_faithfulness:.2f})")

    if avg_hit < min_hit_rate or faith_score < min_faithfulness:
        print("GATE FAILED")
        return 1
    print("GATE PASSED")
    return 0


if __name__ == "__main__":
    raise SystemExit(asyncio.run(run_ci_gate()))
```

**Observed Output (Python, scratch-verified):**
```text
CI Retrieval Gate -> hit_rate=1.00 (min=0.80), mrr=0.75
CI Judge Gate     -> faithfulness=1.00 (min=0.80)
GATE PASSED
```

---

## 4. TypeScript Implementation
> **Setup:** Imports `FakeLLM` and `FakeEmbedding` from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```typescript
import { Settings, TextNode, VectorStoreIndex } from "llamaindex";
import { FakeEmbedding, FakeLLM } from "./fake_providers.mts";

export interface JudgePort {
  evaluateFaithfulness(query: string, answer: string, contexts: string[]): Promise<number>;
}

class DeterministicFaithfulnessJudge implements JudgePort {
  async evaluateFaithfulness(_query: string, answer: string, contexts: string[]): Promise<number> {
    return answer.length > 0 && contexts.length > 0 ? 1.0 : 0.0;
  }
}

function computeHitAndMrr(retrievedIds: string[], expectedIds: string[]): { hit: number; mrr: number } {
  for (let i = 0; i < retrievedIds.length; i += 1) {
    if (expectedIds.includes(retrievedIds[i])) {
      return { hit: 1, mrr: 1 / (i + 1) };
    }
  }
  return { hit: 0, mrr: 0 };
}

async function runCiGate(minHitRate = 0.8, minFaithfulness = 0.8): Promise<number> {
  Settings.llm = new FakeLLM("mock-llm");
  Settings.embedModel = new FakeEmbedding(8);

  const index = await VectorStoreIndex.init({
    nodes: [
      new TextNode({ text: "LlamaIndex workflows use @step and typed Event classes.", id_: "doc-wf" }),
      new TextNode({ text: "Redis caches embeddings using versioned SHA-256 keys.", id_: "doc-redis" }),
    ],
  });
  const retriever = index.asRetriever({ similarityTopK: 2 });
  const golden = [
    { query: "How do workflows route steps?", expectedIds: ["doc-wf"] },
    { query: "How does Redis cache embeddings?", expectedIds: ["doc-redis"] },
  ];

  let hitSum = 0;
  let mrrSum = 0;
  for (const item of golden) {
    const nodes = await retriever.retrieve({ query: item.query });
    const ids = nodes.map((n) => n.node.id_);
    const { hit, mrr } = computeHitAndMrr(ids, item.expectedIds);
    hitSum += hit;
    mrrSum += mrr;
  }

  const avgHit = hitSum / golden.length;
  const avgMrr = mrrSum / golden.length;

  const judge: JudgePort = new DeterministicFaithfulnessJudge();
  const res = await index.asQueryEngine({ similarityTopK: 1 }).query({ query: golden[0].query });
  const contexts = (res.sourceNodes ?? []).map((n) => n.node.getContent("NONE" as never));
  const faithScore = await judge.evaluateFaithfulness(golden[0].query, res.response, contexts);

  console.log(`CI Retrieval Gate -> hit_rate=${avgHit.toFixed(2)} (min=${minHitRate.toFixed(2)}), mrr=${avgMrr.toFixed(2)}`);
  console.log(`CI Judge Gate     -> faithfulness=${faithScore.toFixed(2)} (min=${minFaithfulness.toFixed(2)})`);

  if (avgHit < minHitRate || faithScore < minFaithfulness) {
    console.log("GATE FAILED");
    return 1;
  }
  console.log("GATE PASSED");
  return 0;
}

runCiGate().then((code) => {
  process.exitCode = code;
});
```

**Observed Output (TypeScript, scratch-verified):**
```text
CI Retrieval Gate -> hit_rate=1.00 (min=0.80), mrr=0.75
CI Judge Gate     -> faithfulness=1.00 (min=0.80)
GATE PASSED
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Retrieval Metrics** | `RetrieverEvaluator.from_metric_names(["hit_rate", "mrr"], ...)` | Custom `computeHitAndMrr()` helper | `LlamaIndexTS` (`0.12.x` archived) does not ship `RetrieverEvaluator`. |
| **Judge Evaluators** | `FaithfulnessEvaluator`, `RelevancyEvaluator`, `CorrectnessEvaluator` | Custom `JudgePort` `interface` | Use `JudgePort` in TS or call Python's evaluation service via FastAPI. |
| **Node ID Matching** | `TextNode(id_=...)` matches `expected_ids` | `new TextNode({ id_: ... })` matches `expectedIds` | `Document(doc_id=...)` generates new chunk UUIDs—use explicit `TextNode` IDs for golden retrieval tests. |
| **Feature Parity** | **Full** | **Partial** (port-based) | Python is the reference implementation for CI evaluation suites. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep LLM judges behind `JudgePort` (`Protocol` / `interface`) so PR CI runs `DeterministicFaithfulnessJudge` (zero cost) while nightly CI runs a live `MODEL_NAME` judge (`unverified (requires API key)`).
- **Eval Result Caching:** Cache golden-dataset embeddings and judge responses in **Redis** keyed by `(dataset_version, chunk_config_hash, model_name)` so unchanged documents don't re-incur embedding/judge costs on every CI run.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Using `Document(doc_id=...)` with `RetrieverEvaluator` | Both | `hit_rate=0.00` because chunked `TextNode` gets a new random UUID | Index explicit `TextNode(id_=...)` or match against `node.ref_doc_id`. |
| Running live LLM judges on every PR commit | Both | Flaky builds, rate limits, and high CI bills | Gate PRs with deterministic retrieval + `MockLLM`; run live judges nightly or on release tags. |
| Single binary pass/fail without tracking `MRR` | Both | Recall stays at `1.0` while the right doc drops from rank 1 to rank 5 | Track both `hit_rate` (recall) and `mrr` (ranking quality). |
| Unversioned golden datasets | Both | Historical CI trends become incomparable | Version golden datasets alongside code in Git (`evals/golden-v1.json`). |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Tuning chunking, embeddings, hybrid search weights, rerankers, or system prompts in a team repository.
- **Avoid / Simplify When:** Building a throwaway prototype without a stable corpus—start with 10–20 curated golden cases once retrieval stabilizes.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why separate deterministic retrieval gates from LLM-as-a-judge gates in CI?</summary>

- **Concise Answer:** Retrieval metrics (`Hit Rate`, `MRR`) are fast, free, and 100% deterministic, making them ideal for blocking every PR; LLM judges are slower, stochastic, and cost tokens, making them better suited for nightly or pre-release gates.
- **Go Deeper:** Most RAG failures are retrieval failures ("garbage in, garbage out"), so catching retrieval drops on PRs gives 80% of the value at near-zero cost.
- **Common Trap:** Relying solely on LLM judges and missing silent `top_k` or chunking regressions.
</details>

<details>
<summary>2. [Intermediate] What is the difference between Hit Rate and MRR?</summary>

- **Concise Answer:** **Hit Rate** measures whether *any* expected document appeared in the top-`k` results (`1` or `0`); **MRR (Mean Reciprocal Rank)** rewards *how high* the first expected document ranked (`1 / rank`).
- **Go Deeper:** If `top_k=5` and the right document moves from rank 1 to rank 4, Hit Rate stays `1.0` while MRR drops from `1.0` to `0.25`.
- **Common Trap:** Using Hit Rate alone with a large `top_k`, which hides ranking degradation.
</details>

<details>
<summary>3. [Advanced] How do you prevent LLM-as-a-judge flakiness from blocking valid PRs?</summary>

- **Concise Answer:** Set `temperature=0`, run multiple samples or average over >= 50 golden cases, compare against a rolling baseline with a tolerance band (e.g., `>= 0.85` or within `2%` of `main`), and quarantine flaky cases.
- **Go Deeper:** Also pin the judge `MODEL_NAME` version—provider model updates can shift judge strictness independently of your code.
- **Common Trap:** Gating a build on a single non-deterministic judge call on 3 examples.
</details>

---

## 10. Further Reading
- [LlamaIndex Evaluation Modules](https://docs.llamaindex.ai/en/stable/module_guides/evaluating/)
- [LlamaIndex RetrieverEvaluator](https://docs.llamaindex.ai/en/stable/module_guides/evaluating/usage_pattern_retrieval/)

---

**Navigation:** [Prev: 01 - Testing with Mock LLMs](./01-testing-with-mock-llms.md) | [Module Index](./README.md) | [Next: 03 - Cost, Latency, and Caching with Redis](./03-cost-latency-and-caching-with-redis.md)

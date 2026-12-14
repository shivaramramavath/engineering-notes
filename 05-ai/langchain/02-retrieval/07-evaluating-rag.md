# Evaluating RAG (Dual-Language Framework Note)

> Measuring retrieval and generation quality with the four core RAG metrics: **Context Precision**, **Context Recall**, **Faithfulness**, and **Groundedness**—both deterministically offline and with LLM-as-judge / LangSmith.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain / LangSmith (`langchain-core` / `@langchain/core` / `langsmith`) |
| **Level** | Intermediate |
| **Prerequisites** | [`06-citations-and-sources.md`](./06-citations-and-sources.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (offline metrics verified; LangSmith cloud dataset upload unverified without API key) |
| **Python Baseline** | `langchain-core 1.9.4`, `langsmith 0.16.12`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/core ^1.5.4`, `langsmith 0.14.x`, Node `v24.11.1` |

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
RAG can fail in two places: **retrieval** (wrong or missing chunks) or **generation** (hallucinating beyond the chunks). Evaluating both independently prevents tuning the wrong layer.

| Metric | Layer | Question Answered |
| :--- | :--- | :--- |
| **Context Precision** | Retrieval | Of the `k` retrieved chunks, what fraction are actually relevant? (Signal-to-noise) |
| **Context Recall** | Retrieval | Of all gold/required chunks, what fraction did the retriever find? |
| **Faithfulness** | Generation | Are all claims in the answer entailed by the retrieved context (no external hallucinations)? |
| **Groundedness** | Generation | Every factual statement maps to a specific retrieved chunk (`cited_ids` + entailment) |

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    DS["Eval Dataset (question, gold_ids, gold_answer)"] --> RAG["RAG Pipeline"]
    RAG -->|"retrieved_ids"| RetEval["Context Precision & Recall"]
    RAG -->|"context + answer"| GenEval["Faithfulness & Groundedness (Offline / LLM-as-Judge)"]
    RetEval --> Report["LangSmith / CI Gate"]
    GenEval --> Report
```

---

## 3. Python Implementation
> **Setup:** Offline deterministic metrics verified below. For live LLM-as-judge evaluations, inject `ChatProvider` (`MODEL_NAME`) and log runs to LangSmith (`unverified: needs LangSmith API key`).

```python
from __future__ import annotations

import re
from collections.abc import Sequence


def context_precision_at_k(retrieved_ids: Sequence[str], gold_ids: set[str]) -> float:
    if not retrieved_ids:
        return 0.0
    hits = sum(1 for did in retrieved_ids if did in gold_ids)
    return round(hits / len(retrieved_ids), 4)


def context_recall(retrieved_ids: Sequence[str], gold_ids: set[str]) -> float:
    if not gold_ids:
        return 1.0
    hits = sum(1 for did in set(retrieved_ids) if did in gold_ids)
    return round(hits / len(gold_ids), 4)


def faithfulness_overlap(answer: str, context: str) -> float:
    ans_tokens = set(re.findall(r"\w+", answer.lower())) - {"the", "a", "is", "by", "and", "with"}
    ctx_tokens = set(re.findall(r"\w+", context.lower()))
    if not ans_tokens:
        return 1.0
    return round(len(ans_tokens & ctx_tokens) / len(ans_tokens), 4)


retrieved_ids = ["d1", "d3"]
gold_ids = {"d1", "d4"}
context = "Redis caches embeddings by SHA-256 key. MMR balances relevance and diversity."
answer = "Redis caches embeddings by SHA-256 key."
print("[07] Context Precision@2:", context_precision_at_k(retrieved_ids, gold_ids))
print("[07] Context Recall:", context_recall(retrieved_ids, gold_ids))
print("[07] Faithfulness/Groundedness (token overlap):", faithfulness_overlap(answer, context))
```

**Observed Output (Python, scratch-verified with `python`, `mypy`, and `ruff`):**
```text
[07] Context Precision@2: 0.5
[07] Context Recall: 0.5
[07] Faithfulness/Groundedness (token overlap): 1.0
```

---

## 4. TypeScript Implementation
> **Setup:** Offline deterministic metrics verified below. For live LLM-as-judge evaluations, inject `ChatProvider` (`MODEL_NAME`) and log runs to LangSmith (`unverified: needs LangSmith API key`).

```typescript
function contextPrecisionAtK(retrievedIds: string[], goldIds: Set<string>): number {
  if (retrievedIds.length === 0) return 0;
  const hits = retrievedIds.filter((id) => goldIds.has(id)).length;
  return Number((hits / retrievedIds.length).toFixed(4));
}

function contextRecall(retrievedIds: string[], goldIds: Set<string>): number {
  if (goldIds.size === 0) return 1;
  const uniqueHits = new Set(retrievedIds.filter((id) => goldIds.has(id))).size;
  return Number((uniqueHits / goldIds.size).toFixed(4));
}

function faithfulnessOverlap(answer: string, context: string): number {
  const stop = new Set(["the", "a", "is", "by", "and", "with"]);
  const ansTokens = (answer.toLowerCase().match(/\w+/g) ?? []).filter((t) => !stop.has(t));
  const ctxTokens = new Set(context.toLowerCase().match(/\w+/g) ?? []);
  if (ansTokens.length === 0) return 1;
  const uniqueAns = new Set(ansTokens);
  const hits = [...uniqueAns].filter((t) => ctxTokens.has(t)).length;
  return Number((hits / uniqueAns.size).toFixed(4));
}

const retrievedIds = ["d1", "d3"];
const goldIds = new Set(["d1", "d4"]);
const context = "Redis caches embeddings by SHA-256 key. MMR balances relevance and diversity.";
const answer = "Redis caches embeddings by SHA-256 key.";
console.log("[07] Context Precision@2:", contextPrecisionAtK(retrievedIds, goldIds));
console.log("[07] Context Recall:", contextRecall(retrievedIds, goldIds));
console.log("[07] Faithfulness/Groundedness (token overlap):", faithfulnessOverlap(answer, context));
```

**Observed Output (TypeScript, scratch-verified on Node `v24.11.1` and `tsc`):**
```text
[07] Context Precision@2: 0.5
[07] Context Recall: 0.5
[07] Faithfulness/Groundedness (token overlap): 1
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Deterministic Metrics** | Pure Python + `pytest` | Pure TypeScript + `vitest` | Identical math; run in every PR CI check |
| **LangSmith Eval Runner** | `langsmith.evaluate(...)` | `evaluate(...)` (`langsmith/evaluation`) | Requires `LANGSMITH_API_KEY` (unverified offline) |
| **Feature Parity** | Full | Full | Share the same JSONL eval dataset across both |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Define a `RagEvaluator` `Protocol` / `interface` taking `(question, retrieved_docs, answer, gold)` so you can run fast token/ID checks on every PR and LLM-as-judge rubrics nightly.
- **Caching & Queues:** Offload async LLM-as-judge evaluations of production traffic to a Redis queue so user-facing latency is untouched. Cache judge scores by `sha256(context + answer + rubric_version)`.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Evaluating only end-to-end answer accuracy | Both | Cannot tell if failures come from retriever or prompt | Measure Context Precision/Recall separately from Faithfulness |
| Using the same LLM to generate and judge without calibration | Both | Self-preference bias inflates scores | Calibrate LLM-as-judge against 30–50 human-labeled examples |
| Relying solely on token overlap for paraphrased answers | Both | False-negative faithfulness on valid paraphrases | Use token overlap as a fast CI smoke check and LLM-as-judge/NLI for semantic entailment |
| Evaluating on <10 examples | Both | Noisy metrics that swing wildly on prompt tweaks | Maintain a versioned 50–200 example golden dataset covering edge cases and unanswerables |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Changing chunk size, embedding models, retriever strategies (MMR vs Hybrid), or system prompts—measure before and after.
- **Avoid / Simplify When:** Running expensive LLM-as-judge on every local keystroke; use deterministic precision/recall + citation checks locally and reserve LLM-as-judge for CI/nightly runs.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between Context Precision and Context Recall?</summary>

- **Concise Answer:** Context Precision measures how many retrieved chunks were actually relevant (noise control), while Context Recall measures how many of the *required* gold chunks were successfully retrieved (completeness).
- **Go Deeper:** Increasing `k` from 3 to 20 usually raises Context Recall while lowering Context Precision.
- **Common Trap:** Optimizing only for Recall by stuffing 20 chunks into the prompt, which degrades generation quality ("lost in the middle").
</details>

<details>
<summary>2. [Intermediate] How do Faithfulness and Groundedness differ from Answer Correctness?</summary>

- **Concise Answer:** Answer Correctness checks if the answer matches a ground-truth reference, whereas Faithfulness/Groundedness checks if every claim in the answer is strictly supported by the *retrieved context*—even if the model "knew" the right answer from pretraining.
- **Go Deeper:** High correctness with low faithfulness is dangerous in RAG because the model is ignoring your knowledge base and relying on stale parametric memory.
- **Common Trap:** Letting an LLM pass evals using pretraining knowledge when the retriever returned irrelevant chunks.
</details>

<details>
<summary>3. [Advanced] How do you test "unanswerable" queries in a RAG eval suite?</summary>

- **Concise Answer:** Include 15–20% negative/out-of-scope questions where `gold_ids = set()` and `gold_answer = "ABSTAIN"`. Measure abstention rate and ensure faithfulness stays 1.0 (zero fabricated claims).
- **Go Deeper:** Track false-abstention rate on answerable queries alongside false-answer rate on unanswerables.
- **Common Trap:** Only putting answerable questions in your golden dataset, which rewards a prompt that guesses confidently on everything.
</details>

---

## 10. Further Reading
- [LangSmith Docs](https://docs.smith.langchain.com/)
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: Citations and Sources](./06-citations-and-sources.md) | [Module Index](./README.md) | [Next Module: 03-agents](../03-agents-and-tools/README.md)

# 04. Top-K and Ranking Outputs

> When users or downstream systems only act on the top $k$ items (recommendations, search results, review queues), postprocessing converts score vectors into ordered index lists.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [00-predictions-to-outputs](./00-predictions-to-outputs.md) |
| **Time to Read** | 12 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, NumPy `2.4.6` |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions](#4-interfaces--abstractions)
5. [Minimal Verified Example](#5-minimal-verified-example)
6. [Edge Cases & Pitfalls](#6-edge-cases--pitfalls)
7. [Best Practices](#7-best-practices)
8. [When to Use & Comparison](#8-when-to-use--comparison)
9. [Production Notes (Caching, Queues & Observability)](#9-production-notes-caching-queues--observability)
10. [Interview Questions](#10-interview-questions)
11. [Practice Exercises](#11-practice-exercises)
12. [Summary & Cheat Sheet](#12-summary--cheat-sheet)
13. [Further Reading](#13-further-reading)

---

## 1. What & Why
- **Definition:** Top-$k$ postprocessing selects the indices of the $k$ highest-scoring candidates from a 1D (or 2D batch) score array in descending order.
- **Problem Statement:** Recommenders, multi-class classifiers ("top-3 predicted diagnoses"), and fraud review queues rarely need all $N$ scores—they need the top $k$ items, sorted highest-first, with predictable tie-breaking and bounded latency.
- **Real-World Relevance:** E-commerce carousels (`top-10` products), RAG rerankers (`top-5` chunks), and capacity-capped ops queues (`top-50` daily alerts).

---

## 2. Core Concepts
- **Full Sort (`np.argsort(scores)[::-1][:k]`):** $O(N \log N)$ time. Exact descending order; simple and fast for $N \le 10^5$.
- **Partial Sort (`np.argpartition`):** $O(N + k \log k)$ time. Finds the top-$k$ elements in $O(N)$ without sorting the remaining $N - k$ elements, then sorts only the $k$ winners.
- **Connection to Ranking Metrics:** Top-$k$ index lists are the direct input to **Precision@K**, **Recall@K**, **MRR** (Mean Reciprocal Rank), and **NDCG@K**.

---

## 3. How It Works Internally

```mermaid
flowchart LR
    A["scores: [0.12, 0.87, 0.45, 0.93, 0.31]"] -->|"np.argsort(scores)"| B["[0, 4, 2, 1, 3] (ascending)"]
    B -->|"[::-1][:k]"| C["[3, 1, 2] (top-3 descending)"]
```

In `top_k_indices(scores, k)`:
1. `np.argsort(scores)` returns indices that sort `scores` in ascending order.
2. `[::-1]` reverses to descending order.
3. `[:k]` slices the first $k$ indices.

---

## 4. Interfaces & Abstractions
- **Toolkit Helper:** `top_k_indices(scores: np.ndarray, k: int) -> np.ndarray` in [`ml_toolkit/postprocess.py`](./00-predictions-to-outputs.md#2-verified-toolkit-implementation).
- **2D Batch Extension:** For `predict_proba(X)` of shape `(n_samples, n_classes)`, `np.argsort(probs, axis=1)[:, ::-1][:, :k]` extracts top-$k$ class indices per row.

---

## 5. Minimal Verified Example
> **Setup:** Uses `top_k_indices` from [`ml_toolkit/postprocess.py`](./00-predictions-to-outputs.md#2-verified-toolkit-implementation).

```python
import numpy as np
from ml_toolkit.postprocess import top_k_indices

scores = np.array([0.12, 0.87, 0.45, 0.93, 0.31])
print(top_k_indices(scores, k=3).tolist())
```

**Observed Output (scratch-verified):**
```text
[3, 1, 2]
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **`NaN` in `scores`** | Missing feature or numerical overflow | `np.argsort` puts `NaN` at the *end*, so `[::-1]` puts `NaN` **first** in top-$k$! | Replace/drop `NaN`s (`np.nan_to_num(scores, nan=-np.inf)`) before sorting |
| **`k <= 0` or `k > len(scores)`** | Dynamic user parameter | `k=0` returns `[]`; `k=-1` slices all but last! | Clamp `k = max(0, min(k, len(scores)))` |
| **Unstable tie-breaking** | Equal scores (e.g., quantized tree leaves) | Non-deterministic item ordering across runs | Use `kind="stable"` or secondary tie-breaker key |
| **Full sort on millions of items** | `np.argsort` is $O(N \log N)$ | High p99 latency on large catalogs | Use `np.argpartition(scores, -k)[-k:]` + sort only the $k$ items |

---

## 7. Best Practices
- Sanitize `NaN` values to `-np.inf` before calling `top_k_indices`.
- Use `np.argpartition` when $N > 100{,}000$ and $k \ll N$.
- Pair top-$k$ ranking with business diversity/deduplication rules (e.g., MMR or category caps) when serving recommendations.

---

## 8. When to Use & Comparison

| Method | Time Complexity | Best For | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`top_k_indices` (`np.argsort`)** | $O(N \log N)$ | $N \le 10^5$, simple 1-liner | Sorts all $N$ items even when $k$ is small |
| **`np.argpartition` + sort top-$k$** | $O(N + k \log k)$ | Large catalogs ($N > 10^5$), small $k$ | Slightly more code; faster at scale |
| **ANN / Vector Index (FAISS, pgvector)** | $O(\log N)$ | Millions of embeddings | Approximate; requires separate index |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Cache top-$k$ item IDs per user/segment in Redis with short TTLs.
- **Observability:** Log the score gap `scores[top_k[0]] - scores[top_k[-1]]`; collapsing score gaps indicate model uncertainty or stale features.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What happens if `scores` contains a `NaN` when calling `np.argsort(scores)[::-1][:k]`?</summary>

- **Concise Answer:** NumPy's `argsort` places `NaN` values at the end of the ascending sort. Reversing with `[::-1]` moves `NaN`s to the very front, silently promoting broken predictions into the top-$k$ results.
- **Go Deeper:** Always sanitize with `np.where(np.isnan(scores), -np.inf, scores)` before ranking.
- **Common Trap:** Assuming `NaN`s are ignored or sorted to the bottom in descending order.
</details>

<details>
<summary>2. [Intermediate] How do you optimize top-$k$ selection from $O(N \log N)$ to $O(N)$ for large $N$?</summary>

- **Concise Answer:** Use `np.argpartition(scores, -k)[-k:]` (Quickselect) to find the top $k$ indices in $O(N)$ average time, then sort only those $k$ elements in $O(k \log k)$.
- **Go Deeper:** For $N = 10^6$ and $k = 10$, `argpartition` avoids ~20M comparisons.
- **Common Trap:** Forgetting that `argpartition` returns the top-$k$ items in *arbitrary* order, so you still need a final `argsort` over the $k$ items.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Safe `NaN`-Proof Top-K</summary>

- **Task:** Given `scores = np.array([0.4, np.nan, 0.9, 0.2])`, show what `top_k_indices(scores, 2)` returns vs. sanitizing `NaN` to `-np.inf`.
- **Solution:**
```text
Unsanitized: [1, 2] (index 1 is NaN!).
Sanitized (np.nan_to_num(scores, nan=-np.inf)): [2, 0] (0.9, 0.4).
```
</details>

---

## 12. Summary & Cheat Sheet
- `top_k_indices(scores, k)` = `np.argsort(scores)[::-1][:k]`.
- Always guard against `NaN` (`-np.inf`) and `k <= 0`.
- Switch to `np.argpartition` when $N \gg k$ and $N > 10^5$.

---

## 13. Further Reading
- [NumPy: `argsort`](https://numpy.org/doc/stable/reference/generated/numpy.argsort.html)
- [NumPy: `argpartition`](https://numpy.org/doc/stable/reference/generated/numpy.argpartition.html)

---

**Navigation:** [Prev: 03-threshold-selection](./03-threshold-selection.md) | [Module Index](./README.md) | [Next: 05-confidence-and-prediction-intervals](./05-confidence-and-prediction-intervals.md)

# Recommenders & Association Rules (`09-recommenders-and-association/`)

> **Scope:** Classical collaborative filtering (user-user and item-item neighborhood methods), latent-factor matrix factorisation (SVD / ALS), content-based filtering (TF-IDF & embedding similarity), and market-basket association rule mining (Apriori & FP-Growth).

---

## Contents

| # | Note | Core Inductive Bias | Best For |
| :-: | :--- | :--- | :--- |
| 00 | [`00-item-and-user-based-collaborative-filtering.md`](./00-item-and-user-based-collaborative-filtering.md) | Similar users like similar items (or similar items receive similar ratings from the same users) | Explainable neighborhood recommendations with stable item catalogs (item-item) |
| 01 | [`01-matrix-factorisation-and-als.md`](./01-matrix-factorisation-and-als.md) | User-item interactions are driven by a low-rank $k$-dimensional latent preference space | Large sparse interaction matrices ($10^5$–$10^8$ events), implicit feedback (ALS) |
| 02 | [`02-content-based-filtering.md`](./02-content-based-filtering.md) | A user's future preferences match the metadata/text attributes of items they liked | Cold-start items with rich text/metadata and zero interaction history |
| 03 | [`03-association-rules-apriori-fp-growth.md`](./03-association-rules-apriori-fp-growth.md) | Frequently co-occurring items in transactions reveal cross-sell / basket rules | Cart cross-sell ("frequently bought together"), session-less transaction logs |

---

## Quick Decision Guide

```mermaid
flowchart TD
    A[Recommendation / Basket Problem] --> B{Transaction Co-occurrence Only?}
    B -->|Yes - No User IDs| C[Association Rules: Apriori / FP-Growth]
    B -->|No - User-Item Interactions| D{New Item Cold-Start Dominant?}
    D -->|Yes - Rich Metadata/Text| E[Content-Based Filtering]
    D -->|No - Dense/Sparse Interaction Matrix| F{Catalog Size & Latency?}
    F -->|Small/Medium, Need Explainability| G[Item-Item Collaborative Filtering]
    F -->|Large Sparse Matrix, Implicit Feedback| H[Matrix Factorisation / ALS]
```

---

## Shared Toolkit Integration

- **Preprocessing:** [`../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md`](../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md) (`text_tfidf`, `build_preprocessor`)
- **Model Registry:** [`../03-model-registry/00-the-model-zoo-registry-and-defaults.md`](../03-model-registry/00-the-model-zoo-registry-and-defaults.md) (`truncated_svd`)
- **Ranking & Top-K Postprocessing:** [`../13-postprocessing-toolkit/04-top-k-and-ranking-outputs.md`](../13-postprocessing-toolkit/04-top-k-and-ranking-outputs.md) (`top_k_indices`)
- **Evaluation:** [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md)

---

**Navigation:** [Track Index](../README.md) | [Prev: Anomaly Detection](../08-anomaly-detection-models/README.md) | [Next: Item & User Collaborative Filtering](./00-item-and-user-based-collaborative-filtering.md)

# Simple Collaborative Filtering Recommender (Production Pattern Recipe)

> End-to-end latent-factor recommender using `ml_toolkit.get_model("truncated_svd")`, NumPy matrix reconstruction, already-seen masking, `top_k_indices` ranking, and artifact persistence.

| Metadata | Value |
| :--- | :--- |
| **Track** | machine-learning |
| **Level** | Beginner |
| **Prerequisites** | [03-model-registry](../03-model-registry/README.md), [09-recommenders-and-association](../09-recommenders-and-association/README.md), [13-postprocessing-toolkit](../13-postprocessing-toolkit/README.md) |
| **Time to Implement** | 10–15 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Problem & Goal](#1-problem--goal)
2. [Architecture Diagram](#2-architecture-diagram)
3. [Components & Interfaces Used](#3-components--interfaces-used)
4. [Step-by-Step Implementation](#4-step-by-step-implementation)
5. [Verification & Expected Output](#5-verification--expected-output)
6. [Failure Modes, Retries & Fallbacks](#6-failure-modes-retries--fallbacks)
7. [Performance, Cost & Caching](#7-performance-cost--caching)
8. [Related Recipes & Further Reading](#8-related-recipes--further-reading)

---

## 1. Problem & Goal
- **Scenario:** Recommend top-$K$ unseen items to a user from a sparse user-item rating matrix `R` using low-rank matrix factorization (`TruncatedSVD`).
- **Success Criteria:**
  - Latent factors extracted via `get_model("truncated_svd", n_components=2)`.
  - Previously rated items masked (`-inf`) before ranking unseen candidates with `top_k_indices`.
  - Fitted SVD model and explained variance persisted with `save_artifact`.

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    R["User-Item Matrix R"] --> SVD["get_model ('truncated_svd', k=2)"]
    SVD --> Recon["Reconstruct R_hat = U @ V^T"]
    Recon --> Mask["Mask R > 0 with -inf"]
    Mask --> TopK["top_k_indices (k=2)"]
    SVD --> Save["save_artifact (.joblib + .meta.json)"]
```

---

## 3. Components & Interfaces Used
- **Model Registry:** [`00-the-model-zoo-registry-and-api.md`](../03-model-registry/00-the-model-zoo-registry-and-defaults.md) (`get_model("truncated_svd")`)
- **Postprocessing:** [`04-top-k-and-ranking-outputs.md`](../13-postprocessing-toolkit/04-top-k-and-ranking-outputs.md) (`top_k_indices`)
- **Persistence:** [`00-saving-and-loading-safely.md`](../17-saving-serving-and-monitoring/00-saving-and-loading-safely.md) (`save_artifact`)

---

## 4. Step-by-Step Implementation

1. Construct the user-item rating matrix `R` (rows = users, columns = items, `0` = unseen).
2. Factorize `R` with `get_model("truncated_svd", n_components=2)` and reconstruct predicted scores `R_hat = user_factors @ svd.components_`.
3. Mask already-rated items (`R[target_user] > 0`) to `-np.inf` and rank top-2 unseen items with `top_k_indices`.
4. Persist the fitted `TruncatedSVD` model and explained variance metric with `save_artifact`.

```python
# workflows/05_simple_recommender.py
import numpy as np
from ml_toolkit import get_model, save_artifact, top_k_indices
R = np.array([
    [5, 4, 0, 1, 0, 0],
    [4, 5, 1, 0, 1, 0],
    [0, 1, 5, 4, 0, 1],
    [1, 0, 4, 5, 0, 0],
    [0, 0, 1, 0, 5, 4],
    [0, 1, 0, 0, 4, 5],
], dtype=float)
svd = get_model("truncated_svd", n_components=2)
user_factors = svd.fit_transform(R)
R_hat = user_factors @ svd.components_
target_user = 0
scores = np.where(R[target_user] > 0, -np.inf, R_hat[target_user])
recs = top_k_indices(scores, k=2)
path = save_artifact(svd, "artifacts_wf", model_name="svd_rec", version="v1", metrics={"explained_var": float(svd.explained_variance_ratio_.sum())})
print("explained_var=", round(float(svd.explained_variance_ratio_.sum()), 3), "top2_items_for_u0=", recs.tolist(), "scores=", np.round(R_hat[target_user, recs], 3).tolist(), "saved=", path.name)
```

---

## 5. Verification & Expected Output

Executed in `E:\Learning\ML-scratch\` against `ml_toolkit`:

```text
explained_var= 0.519 top2_items_for_u0= [2, 4] scores= [2.477, -0.067] saved= svd_rec-v1.joblib
```

*(Note: User 0 already rated items `[0, 1, 3]`, so `top_k_indices` recommends unseen item `2` first with predicted affinity `2.477`.)*

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| Cold-start user or item (all zeros) | Zero latent vector yields flat zero scores | Fall back to global item popularity ranking |
| Unseen items treated as true zeros | Implicit negative bias in dense `R` | Mean-center observed ratings per user or use `scipy.sparse.csr_matrix` |
| Matrix too large for dense `R_hat` | Memory blowup $O(U \times I)$ | Compute `user_factors[u] @ svd.components_` per user at request time |

---

## 7. Performance, Cost & Caching
- **Serving Optimization:** Never materialize full `R_hat` in production; store `svd.components_` (shape `k x n_items`) and compute `u @ V^T` on demand in $O(k \cdot I)$.
- **Caching:** Pre-compute top-$K$ lists in Redis for active users after each nightly SVD refresh.

---

## 8. Related Recipes & Further Reading
- [Recommenders & Association Rules](../09-recommenders-and-association/README.md)
- [Top-K & Ranking Outputs](../13-postprocessing-toolkit/04-top-k-and-ranking-outputs.md)

---

**Navigation:** [Prev: Demand Forecasting](./04-demand-forecasting.md) | [Module Index](./README.md) | [Next: Course Index](../README.md)

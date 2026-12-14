# Matrix Factorisation & ALS (Model Card)

> Low-rank latent-factor collaborative filtering whose core inductive bias is that user-item preferences lie in a shared $k$-dimensional latent space ($R \approx P Q^\top$), trained via Alternating Least Squares (ALS) or SGD.

| Metadata | Value |
| :--- | :--- |
| **Category** | Recommender Systems / Latent Factor Models |
| **Level** | Intermediate |
| **Prerequisites** | [`./00-item-and-user-based-collaborative-filtering.md`](./00-item-and-user-based-collaborative-filtering.md), [`../03-model-registry/00-the-model-zoo-registry-and-defaults.md`](../03-model-registry/00-the-model-zoo-registry-and-defaults.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (TruncatedSVD baseline in `model_zoo`; ALS/implicit marked conceptual/unverified locally) |
| **Library Baseline** | scikit-learn 1.9.1 (`TruncatedSVD`), Python 3.14.0 |

---

## Table of Contents
1. [What It Is](#1-what-it-is)
2. [When to Use (and When NOT to Use)](#2-when-to-use-and-when-not-to-use)
3. [Data It Needs (Inputs & Preprocessing)](#3-data-it-needs-inputs--preprocessing)
4. [How to Use It (Toolkit Call)](#4-how-to-use-it-toolkit-call)
5. [What It Produces (Outputs & Artifacts)](#5-what-it-produces-outputs--artifacts)
6. [Key Hyperparameters](#6-key-hyperparameters)
7. [Evaluation & Diagnostics](#7-evaluation--diagnostics)
8. [Pitfalls & Failure Modes](#8-pitfalls--failure-modes)
9. [Comparison with Nearest Alternatives](#9-comparison-with-nearest-alternatives)
10. [Interview Questions](#10-interview-questions)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is

- **Core Idea:** Instead of computing pairwise similarities in raw $|U|$ or $|I|$ space, Matrix Factorisation decomposes the sparse interaction matrix $R \in \mathbb{R}^{|U| \times |I|}$ into two low-rank dense matrices: user embeddings $P \in \mathbb{R}^{|U| \times k}$ and item embeddings $Q \in \mathbb{R}^{|I| \times k}$ ($k \ll \min(|U|, |I|)$) so that $\hat{r}_{ui} = \mu + b_u + b_i + \mathbf{p}_u^\top \mathbf{q}_i$.
- **Explicit vs. Implicit ALS:**
  - **Explicit MF (SGD / ALS):** Minimizes regularized squared error only over **observed** ratings $\Omega$:
    $$\min_{P, Q} \sum_{(u, i) \in \Omega} (r_{ui} - \mathbf{p}_u^\top \mathbf{q}_i)^2 + \lambda\left(\|\mathbf{p}_u\|_2^2 + \|\mathbf{q}_i\|_2^2\right)$$
  - **Implicit ALS (Hu, Koren, Volinsky 2008):** Treats unobserved interactions as weak negative signals ($p_{ui} = 1$ if $r_{ui} > 0$ else $0$) with confidence $c_{ui} = 1 + \alpha r_{ui}$:
    $$\min_{P, Q} \sum_{u, i} c_{ui}(p_{ui} - \mathbf{p}_u^\top \mathbf{q}_i)^2 + \lambda\left(\|P\|_F^2 + \|Q\|_F^2\right)$$
    Because fixing $Q$ makes the objective quadratic in $P$ (and vice versa), **ALS** alternates closed-form ridge solves: $\mathbf{p}_u = (Q^\top C^u Q + \lambda I)^{-1} Q^\top C^u \mathbf{p}(u)$. Using the $Q^\top Q$ trick avoids iterating over all zeros!
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    R[Sparse Matrix R] --> Init[Initialize P and Q]
    Init --> FixQ[Fix Q: Solve Ridge for each User p_u]
    FixQ --> FixP[Fix P: Solve Ridge for each Item q_i]
    FixP --> Conv{Converged?}
    Conv -->|No| FixQ
    Conv -->|Yes| Pred[Dot Product p_u . q_i]
```

- **Complexity:** Implicit ALS per iteration takes $O(|\Omega| k^2 + (|U| + |I|) k^3)$ (linear in observed non-zeros $|\Omega|$!); Inference takes $O(k)$ per pair or $O(|I| k)$ (or $O(\log |I|)$ with MIPS/FAISS) for top-$K$.

### Hand-Worked Numeric Example

Suppose we have $k = 2$ latent factors, $\lambda = 0.1$, and item matrix $Q$ is currently fixed for 2 items:
$$\mathbf{q}_1 = \begin{bmatrix} 1.0 \\ 0.0 \end{bmatrix}, \quad \mathbf{q}_2 = \begin{bmatrix} 0.0 \\ 1.0 \end{bmatrix}$$
User $u$ rated item 1 as $r_{u1} = 4.0$ and item 2 as $r_{u2} = 2.0$ (explicit ALS step). Solve $\mathbf{p}_u = (Q_{\Omega_u}^\top Q_{\Omega_u} + \lambda I)^{-1} Q_{\Omega_u}^\top \mathbf{r}_u$:
1. $Q_{\Omega_u}^\top Q_{\Omega_u} + \lambda I = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} + \begin{bmatrix} 0.1 & 0 \\ 0 & 0.1 \end{bmatrix} = \begin{bmatrix} 1.1 & 0 \\ 0 & 1.1 \end{bmatrix}$.
2. $Q_{\Omega_u}^\top \mathbf{r}_u = \begin{bmatrix} 4.0 \\ 2.0 \end{bmatrix}$.
3. $\mathbf{p}_u = \begin{bmatrix} 4.0 / 1.1 \\ 2.0 / 1.1 \end{bmatrix} \approx \begin{bmatrix} 3.636 \\ 1.818 \end{bmatrix}$.
Notice how $\lambda = 0.1$ shrinks the user vector toward zero, preventing overfitting when a user has only 1 or 2 ratings.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You have large, sparse **implicit feedback** datasets ($10^5$–$10^8$ clicks, streams, purchases) where neighborhood matrices are too large or sparse.
  - You want **fast, parallelizable training** (ALS solves each user/item independently) and **embedding vectors** suitable for Approximate Nearest Neighbor (MIPS/FAISS) retrieval.
  - Users and items have enough interactions ($\ge 5$) to learn meaningful latent factors.
- **Avoid When:**
  - You must recommend **brand-new items** with zero interactions (use [Content-Based Filtering](./02-content-based-filtering.md) or hybrid two-tower models).
  - You need rich contextual/sequential features (time of day, device, session order) directly inside scoring—use gradient-boosted rankers or sequential neural models.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Sparse interaction matrices should be stored as `scipy.sparse.csr_matrix`. `TruncatedSVD` in `ml_toolkit` provides a fast dense/sparse SVD baseline on `R`.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Collaborative filtering (implicit ranking via ALS, or low-rank reconstruction via `TruncatedSVD`) | `get_model("truncated_svd")` |
| **Feature Types** | `(user_id, item_id, weight)` triples as sparse matrix $R$ | `scipy.sparse.csr_matrix` |
| **Minimum Data Size + Reason** | $\ge 5$ interactions per user/item; fewer interactions collapse toward zero under L2 regularization | Filter cold users/items |
| **Feature Scaling** | Log-scale skewed implicit counts ($r_{ui} = \log(1 + c_{ui})$) or mean-center explicit ratings | `np.log1p` |
| **Native NaN Handling** | Missing entries are unobserved (ignored in explicit MF; treated as $p_{ui}=0, c_{ui}=1$ in implicit ALS) | Sparse CSR matrix |
| **Native Categoricals** | Map user/item IDs to contiguous `0..N-1` integers | `OrdinalEncoder` |
| **Outlier Sensitivity** | High for unclipped implicit counts (a bot with $10^5$ clicks dominates $c_{ui}$); clip or `log1p` | `np.clip` / `np.log1p` |
| **Class Imbalance Sensitivity** | Popularity bias pulls top-$k$ toward high-norm item vectors; normalize or use popularity-aware negative sampling | Item frequency weighting |
| **Multicollinearity Sensitivity** | Low; latent SVD/ALS factors naturally orthogonalize/compress redundant item signals | — |
| **High-Dimensional Behavior** | **Strong**; scales linearly with observed non-zeros $|\Omega|$ regardless of $|U| \times |I|$ | — |
| **Needs Labels** | Yes: historical user-item interactions | — |
| **Toolkit Recipe Name** | `truncated_svd` (`n_components=2` default; set `n_components=32..128` for CF) | `get_model("truncated_svd")` |
| **Common Data Mistakes** | Running standard `TruncatedSVD` on uncentered explicit ratings (treats missing as 0 = "hated") | Use ALS/FunkSVD for explicit |

---

## 4. How to Use It (Toolkit Call)
> **Rule:** At most one 5-line call. Uses `get_model("truncated_svd")` on a sparse user-item matrix `R` for fast latent-factor embeddings (`implicit.als.AlternatingLeastSquares` is the standard production ALS library, not installed locally).

1. Build a sparse user-item matrix `R` (log-scaled implicit counts or mean-centered explicit ratings).
2. Fit `get_model("truncated_svd", n_components=32)` on `R` to obtain user factors `U` and item factors `Q = svd.components_.T`.
3. Compute predicted preference scores for user `u` as `scores = U[u] @ Q.T`.
4. Mask previously interacted items and extract top-$K$ via `top_k_indices`.
5. For production implicit ALS (`c_ui = 1 + alpha * r_ui`), use `implicit.als.AlternatingLeastSquares` (unverified locally).

```python
from ml_toolkit import get_model, top_k_indices
svd = get_model("truncated_svd", n_components=32, random_state=42)
user_factors = svd.fit_transform(R_sparse)
scores = user_factors[user_idx] @ svd.components_
recs = top_k_indices(scores, k=10)
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** Continuous preference scores $\hat{r}_{ui} = \mathbf{p}_u^\top \mathbf{q}_i$ of shape `(n_items,)` for a user, ranked via `top_k_indices`.
- **Learned Artifacts:**
  - User latent matrix $P$ (`user_factors` of shape `(n_users, k)`)
  - Item latent matrix $Q$ (`components_.T` of shape `(n_items, k)`)
  - Optional bias terms $\mu, b_u, b_i$ (in biased MF).
- **Calibration / Uncertainty:** Dot-product scores are **unbounded** and not calibrated probabilities.

---

## 6. Key Hyperparameters

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `n_components` / `factors` ($k$) | Latent embedding dimension | `2` (`truncated_svd`), `64`–`128` (ALS) | `16`–`256` | Captures finer niche tastes; increases $O(k^3)$ ALS cost and overfitting risk | **High** |
| `regularization` ($\lambda$) | L2 penalty on $P$ and $Q$ | `0.01` (ALS typical) | `1e-3`–`10.0` | Shrinks embeddings for sparse users/items; prevents overfitting | **High** |
| `alpha` ($\alpha$) | Confidence scaling $c_{ui} = 1 + \alpha r_{ui}$ (implicit ALS) | `40.0` (Hu et al.) | `1.0`–`50.0` | Increases trust in positive clicks relative to unobserved zeros | **High** |
| `n_iter` / `iterations` | Number of alternating least-squares sweeps | `5` (`truncated_svd`), `15` (ALS) | `10`–`30` | Closer convergence; diminishing returns after ~15–20 iterations | **Medium** |
| `random_state` | PRNG seed for initialization / randomized SVD | `None` (toolkit: `42`) | Integer (`42`) | Reproducible latent axes | **Set always** |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** `NDCG@K`, `Recall@K`, `MAP@K` on a chronological or per-user holdout split.
- **Diagnostic Checks:**
  - Track validation `Recall@K` across ALS iterations (early stop if validation plateaus).
  - Inspect item vector norms $\|\mathbf{q}_i\|_2$: if norms correlate strongly with item popularity, tune `alpha` or apply popularity debiasing.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Plain SVD on explicit ratings** | Recommends only popular items; poor personalization | `TruncatedSVD` treats missing ratings as `0.0` | Use masked SGD/ALS over observed entries only |
| **Bot / power-user distortion** | A few heavy users dominate all latent factors | Raw click counts in $c_{ui} = 1 + \alpha r_{ui}$ explode | Apply `np.log1p(r_ui)` before ALS |
| **Cold-start collapse** | New users/items get zero vectors | No interaction history in $R$ | Fold-in new user ratings via 1 ridge step, or fall back to Content-Based |
| **Unbounded dot-product popularity** | High-norm popular items win every MIPS query | Dot product favors large $\|\mathbf{q}_i\|$ | Use cosine similarity or penalize item norms |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Matrix Factorisation / ALS | Item-Item CF | Content-Based Filtering | Two-Tower Neural CF |
| :--- | :--- | :--- | :--- | :--- |
| **Core Mechanism** | Low-rank $P Q^\top$ | Co-occurrence similarity | Metadata/text similarity | Deep encoders + dot product |
| **Implicit Feedback** | **Native** (confidence $c_{ui}$) | Needs BM25/IDF | Needs interaction weighting | **Native** (BPR / softmax loss) |
| **Cold-Start Items** | Poor | Poor | **Strong** | **Strong** (with item features) |
| **Training Complexity** | Linear in $|\Omega|$ | $O(|I|^2 \bar{u})$ | Fast (TF-IDF / encoder) | GPU-accelerated |
| **Side Features** | None (pure ID) | None | **Yes** | **Yes** |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why can't we just run standard SVD on a user-item rating matrix?</summary>

- **Concise Answer:** Standard SVD requires a complete matrix and treats missing entries as `0`, which conflates "unobserved" with "disliked" (0 stars) and destroys sparsity if mean-centered. Matrix factorisation (SGD/ALS) optimizes only over observed ratings (explicit) or weights zeros with low confidence (implicit).
- **Go Deeper:** Even for implicit data, `TruncatedSVD` on raw counts lacks the confidence-weighted $c_{ui} = 1 + \alpha r_{ui}$ formulation that distinguishes strong positives from unobserved negatives.
- **Common Trap:** Calling `TruncatedSVD` on 1–5 star ratings without masking missing entries.
</details>

<details>
<summary>2. [Intermediate] How does Implicit ALS avoid $O(|U| \cdot |I|)$ complexity when summing over all unobserved zeros?</summary>

- **Concise Answer:** For user $u$, $Q^\top C^u Q$ can be rewritten as $Q^\top Q + Q^\top (C^u - I) Q$. Since $C^u - I$ is zero for every unobserved item, $Q^\top Q$ is precomputed **once** per iteration for all users in $O(|I| k^2)$, and each user only sums over their observed items $\Omega_u$.
- **Go Deeper:** This algebraic trick reduces per-iteration complexity from $O(|U||I|k^2)$ (intractable) to $O(|\Omega|k^2 + (|U|+|I|)k^3)$.
- **Common Trap:** Thinking Implicit ALS samples negative items like BPR—it actually uses *all* unobserved entries as weak negatives via $Q^\top Q$.
</details>

<details>
<summary>3. [Intermediate] How do you serve recommendations for a brand-new session of an existing or new user without retraining ALS?</summary>

- **Concise Answer:** "Fold-in" the user by running a single closed-form ridge solve $\mathbf{p}_u = (Q^\top C^u Q + \lambda I)^{-1} Q^\top C^u \mathbf{p}(u)$ using the fixed item matrix $Q$ and the user's new clicks.
- **Go Deeper:** This takes microseconds for a single user and requires zero changes to $Q$.
- **Common Trap:** Believing ALS cannot update user preferences until the next nightly batch retrain.
</details>

<details>
<summary>4. [Advanced] Compare ALS vs. SGD (or BPR) for Matrix Factorisation.</summary>

- **Concise Answer:** ALS alternates exact closed-form ridge solves, making it embarrassingly parallel across users/items and ideal for implicit data with $Q^\top Q$. SGD/BPR updates factor vectors incrementally per interaction or pairwise `(pos, neg)` sample, which uses less memory for very large $k$ and directly optimizes ranking (AUC), though it requires tuning learning rates.
- **Go Deeper:** ALS has $O(k^3)$ per user/item solve, so for $k > 256$, SGD or conjugate-gradient ALS becomes faster.
- **Common Trap:** Using ALS with $k = 1024$ without realizing the $k \times k$ matrix inversion scales cubically.
</details>

<details>
<summary>5. [Advanced] Why do dot-product recommenders suffer from popularity bias, and how can you mitigate it?</summary>

- **Concise Answer:** Popular items appear in many positive terms of the loss, inflating their embedding norms $\|\mathbf{q}_i\|_2$, which gives them high dot products $\mathbf{p}_u^\top \mathbf{q}_i$ with almost every user. Mitigate by L2-normalizing embeddings at inference (cosine), using popularity-debiased negative sampling, or applying post-processing re-ranking.
- **Go Deeper:** In implicit ALS, increasing `alpha` amplifies popular items; scaling counts with `log1p` and item-frequency damping helps balance head and tail items.
- **Common Trap:** Measuring only `Recall@K` on random splits, which rewards popularity bias rather than personalization.
</details>

---

## 11. Further Reading
- Hu, Y., Koren, Y., & Volinsky, C. (2008). *Collaborative Filtering for Implicit Feedback Datasets*. IEEE ICDM.
- [scikit-learn `TruncatedSVD` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.TruncatedSVD.html)

---

**Navigation:** [Prev: Item & User Collaborative Filtering](./00-item-and-user-based-collaborative-filtering.md) | [Module Index](./README.md) | [Next: Content-Based Filtering](./02-content-based-filtering.md)

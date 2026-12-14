# Item-Based & User-Based Collaborative Filtering (Model Card)

> Memory-based neighborhood recommenders whose core inductive bias is **behavioral homophily**: users who agreed in the past will agree in the future (User-User), or items rated similarly by overlapping users will be liked by the same user (Item-Item).

| Metadata | Value |
| :--- | :--- |
| **Category** | Recommender Systems / Neighborhood Collaborative Filtering |
| **Level** | Beginner–Intermediate |
| **Prerequisites** | [`../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md`](../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md), [`../03-model-registry/00-the-model-zoo-registry-and-defaults.md`](../03-model-registry/00-the-model-zoo-registry-and-defaults.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (conceptual + scikit-learn cosine similarity baseline) |
| **Library Baseline** | scikit-learn 1.9.1 (`cosine_similarity` / `NearestNeighbors`), Python 3.14.0 |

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

- **Core Idea:** Given a sparse user-item interaction matrix $R \in \mathbb{R}^{|U| \times |I|}$ (explicit ratings like 1–5 stars, or implicit counts/binary clicks), neighborhood collaborative filtering predicts an unobserved entry $\hat{r}_{ui}$ as a similarity-weighted average over the $k$ most similar neighbors:
  - **User-Based CF (User-User):** Find the $k$ users $N_k(u; i)$ most similar to user $u$ who have rated item $i$, and aggregate their mean-centered ratings:
    $$\hat{r}_{ui} = \bar{r}_u + \frac{\sum_{v \in N_k(u; i)} \text{sim}(u, v)\,(r_{vi} - \bar{r}_v)}{\sum_{v \in N_k(u; i)} |\text{sim}(u, v)|}$$
  - **Item-Based CF (Item-Item):** Find the $k$ items $N_k(i; u)$ most similar to item $i$ that user $u$ has already rated, and aggregate:
    $$\hat{r}_{ui} = \frac{\sum_{j \in N_k(i; u)} \text{sim}(i, j)\,r_{uj}}{\sum_{j \in N_k(i; u)} |\text{sim}(i, j)|}$$
  - **Similarity Metrics:** **Cosine similarity** on raw or mean-centered vectors (**Adjusted Cosine** subtracts each user's mean $\bar{r}_u$ before computing item-item similarity, removing user rating-scale bias), or **Pearson correlation**.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    R[Sparse User-Item Matrix R] --> C[Mean-Center / Normalize Ratings]
    C --> S[Compute Item-Item or User-User Similarity]
    S --> K[Select Top-k Neighbors N_k]
    K --> P[Weighted Average Score r_hat_ui]
```

- **Complexity:** Precomputing item-item similarity takes $O(|I|^2 \cdot \bar{u})$ (where $\bar{u}$ is average raters per item, much faster on sparse matrices than dense $|I|^2 |U|$); Inference per user-item pair takes $O(k)$ via precomputed top-$k$ item neighbors; Memory $O(|I| \cdot k)$ when storing only top-$k$ neighbors per item.

### Hand-Worked Numeric Example

Suppose 3 users rated 3 items (1–5 stars; `-` = missing):

| User | Item A | Item B | Item C | User Mean $\bar{r}_u$ |
| :--- | :---: | :---: | :---: | :---: |
| $u_1$ | 5 | 4 | 1 | $10/3 \approx 3.33$ |
| $u_2$ | 4 | 5 | ? | $9/2 = 4.50$ |
| $u_3$ | 1 | 2 | 5 | $8/3 \approx 2.67$ |

Goal: Predict $\hat{r}_{u_2, C}$ using **Item-Item CF** with cosine similarity on raw ratings (overlap vectors only):
1. Similarity $\text{sim}(C, A)$ over users $\{u_1, u_3\}$ who rated both:
   $$\text{sim}(C, A) = \frac{1\cdot 5 + 5\cdot 1}{\sqrt{1^2+5^2}\sqrt{5^2+1^2}} = \frac{10}{26} \approx 0.385$$
2. Similarity $\text{sim}(C, B)$ over users $\{u_1, u_3\}$ who rated both:
   $$\text{sim}(C, B) = \frac{1\cdot 4 + 5\cdot 2}{\sqrt{1^2+5^2}\sqrt{4^2+2^2}} = \frac{14}{\sqrt{26}\sqrt{20}} \approx \frac{14}{22.80} \approx 0.614$$
3. Weighted prediction for $u_2$ on Item $C$ (using $k=2$ neighbors $A$ and $B$):
   $$\hat{r}_{u_2, C} = \frac{0.385 \cdot 4 + 0.614 \cdot 5}{0.385 + 0.614} = \frac{1.540 + 3.070}{0.999} \approx 4.61$$
Notice how raw cosine gave positive similarity even though $u_1$ and $u_3$ have opposite tastes on $C$ vs $A/B$—this illustrates why **mean-centering (Adjusted Cosine / Pearson)** is critical in practice!

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You want an **interpretable, debuggable baseline** ("recommended because you liked Item X and Item Y").
  - Item catalog size $|I|$ is moderate ($\le 10^5$) and more stable than the user base $|U|$ (**Item-Item CF** scales far better than User-User CF in e-commerce/media).
  - You need real-time score updates as soon as a user clicks/rates a new item (no full model retrain needed if item-item similarities are cached).
- **Avoid When:**
  - You have **cold-start items or users** with zero interactions (use [Content-Based Filtering](./02-content-based-filtering.md)).
  - Interaction sparsity is extreme ($> 99.9\%$) so user/item pairs rarely co-occur (use [Matrix Factorisation / ALS](./01-matrix-factorisation-and-als.md)).
  - Both $|U|$ and $|I|$ exceed $10^6$ and you cannot store/update an $O(|I| \cdot k)$ neighborhood index without approximate nearest neighbors.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Sparse interaction matrices should be stored as `scipy.sparse.csr_matrix` rather than dense arrays; see [`../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md`](../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md).

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Collaborative recommendation (explicit rating prediction or implicit top-$K$ ranking) | `cosine_similarity` / `NearestNeighbors` |
| **Feature Types** | `(user_id, item_id, rating_or_weight)` interaction triples converted to sparse matrix $R$ | `scipy.sparse.csr_matrix` |
| **Minimum Data Size + Reason** | $\ge 5$–$10$ interactions per active user/item so co-occurrence overlap is non-empty | Filter cold users/items |
| **Feature Scaling** | Mean-center per user (Adjusted Cosine) or TF-IDF/BM25 weight for implicit counts | Row-wise mean centering |
| **Native NaN Handling** | Missing entries represent **unobserved** (not zero!) in explicit ratings; treat as 0 only for implicit feedback | Sparse matrix omits unobserved |
| **Native Categoricals** | User/Item IDs must be mapped to contiguous integer indices `0..|U|-1`, `0..|I|-1` | `OrdinalEncoder` |
| **Outlier Sensitivity** | Moderate: power-users with $10^4$ clicks can dominate cosine norms unless L2-normalized or log-scaled | `np.log1p` on implicit counts |
| **Class Imbalance Sensitivity** | Popularity bias: blockbuster items have high co-occurrence; apply significance weighting or IDF item weighting | IDF / shrinkage $n_{ij}/(n_{ij}+\lambda)$ |
| **Multicollinearity Sensitivity** | Low; duplicate/near-identical items (e.g., hardcover vs paperback) reinforce each other's neighborhood | Deduplicate variants if needed |
| **High-Dimensional Behavior** | Very high $|U|$ or $|I|$ makes exact all-pairs similarity $O(|I|^2)$ slow; use truncated top-$k$ or ANN | `NearestNeighbors(metric="cosine")` |
| **Needs Labels** | Yes: historical user-item interactions (explicit ratings or implicit clicks/purchases) | — |
| **Toolkit Recipe Name** | Not in tabular `model_zoo`; use `sklearn.metrics.pairwise.cosine_similarity` + `top_k_indices` | `top_k_indices` |
| **Common Data Mistakes** | Filling missing explicit ratings with `0` before computing similarity (turns "unseen" into "hated"), or leaking future test interactions into similarity matrix | Chronological / per-user holdout split |

---

## 4. How to Use It (Toolkit Call)
> **Rule:** At most one 5-line call. Uses scikit-learn `cosine_similarity` and `ml_toolkit.postprocess.top_k_indices` (unverified as a standalone recommender script; `cosine_similarity` and `top_k_indices` are verified in local env).

1. Encode `user_id` and `item_id` to integer indices and build a sparse user-item matrix `R` (shape `n_users x n_items`).
2. Mean-center explicit ratings per user (or apply `log1p` + L2 normalization for implicit clicks).
3. Compute the item-item similarity matrix `S = cosine_similarity(R.T)` (zeroing the diagonal).
4. Score candidate items for user `u` via `scores = R[u] @ S` (masking already-interacted items).
5. Extract the top-$k$ recommendations using `top_k_indices(scores, k=10)`.

```python
from sklearn.metrics.pairwise import cosine_similarity
from ml_toolkit.postprocess import top_k_indices
S = cosine_similarity(R_centered.T)
scores = (R_centered[user_idx] @ S).ravel()
recs = top_k_indices(scores, k=10)
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:**
  - **Explicit rating prediction:** Continuous score $\hat{r}_{ui}$ on the original rating scale.
  - **Implicit top-$K$ ranking:** Unbounded relevance score vector of shape `(n_items,)` ranked via `top_k_indices` ([`../13-postprocessing-toolkit/04-top-k-and-ranking-outputs.md`](../13-postprocessing-toolkit/04-top-k-and-ranking-outputs.md)).
- **Learned Artifacts:** Item-item (or user-user) similarity matrix $S$ (sparse top-$k$ adjacency list per item) and per-user/per-item mean baselines $\bar{r}_u, \bar{r}_i$.
- **Calibration / Uncertainty:** Scores are **not calibrated probabilities**; they are similarity-weighted averages used for ranking.

---

## 6. Key Hyperparameters

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `k` (neighborhood size) | Number of top similar neighbors aggregated | `20`–`50` (conceptual) | `10`–`100` | Smoother, lower-variance predictions; dilutes sharp niche signals if too large | **High** |
| `similarity_metric` | Similarity function (`cosine`, `adjusted_cosine`, `pearson`) | `cosine` | `adjusted_cosine` / `pearson` | Adjusted cosine removes user rating-scale bias | **High** |
| `shrinkage` ($\lambda$) | Co-occurrence damping $\frac{n_{ij}}{n_{ij}+\lambda} \text{sim}(i,j)$ | `0` (none) | `10`–`100` | Penalizes pairs with only 1–2 co-raters; reduces noisy spurious similarities | **High** |
| `min_support` | Minimum shared raters/items required to keep a neighbor | `1` | `3`–`20` | Drops unreliable similarities; may reduce catalog coverage | **Medium** |
| `normalize_user` | Whether to subtract user mean $\bar{r}_u$ | `True` (explicit) | `True` / `False` | Prevents generous/harsh raters from skewing item similarity | **Medium** |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:**
  - **Ranking (Top-$K$):** `Recall@K`, `NDCG@K`, `MAP@K`, and **Catalog Coverage** (fraction of items ever recommended).
  - **Rating Prediction:** `RMSE` and `MAE` (only when explicit ratings are the business target).
- **Diagnostic Checks:**
  - Inspect **popularity bias**: check if top-10 recommendations are dominated by the top 1% most popular items.
  - Check **co-occurrence distribution**: if median overlap between item pairs is $< 3$, switch to [Matrix Factorisation / ALS](./01-matrix-factorisation-and-als.md).

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Spurious 1.0 similarity** | Niche items with 1–2 shared raters dominate top-$k$ | Unweighted cosine/Pearson gives 1.0 on any 1-point or collinear 2-point overlap | Apply shrinkage $\frac{n_{ij}}{n_{ij}+\lambda}$ or `min_support >= 5` |
| **Popularity bias** | Same 20 blockbusters recommended to everyone | High-degree items have large dot products | Use Adjusted Cosine / BM25 / IDF item weighting |
| **Treating missing as 0** | Unrated items pull similarity vectors toward zero | Dense `fillna(0)` before mean-centering | Mean-center **only** observed entries in sparse CSR format |
| **User-User latency explosion** | Similarity computation times out as users grow | $|U| \gg |I|$ and user profiles change every session | Use **Item-Item CF** (items are fewer and more static) |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Item-Item CF | User-User CF | Matrix Factorisation / ALS | Content-Based Filtering |
| :--- | :--- | :--- | :--- | :--- |
| **Core Signal** | Item co-occurrence | User co-occurrence | Low-rank latent factors | Item metadata / text |
| **Cold-Start Items** | Poor (needs interactions) | Poor | Poor | **Strong** |
| **Scalability** | Good ($|I|$ moderate) | Poor ($|U|$ large) | **Strong** (linear in interactions) | **Strong** |
| **Explainability** | **High** ("Because you liked X") | Moderate | Low (latent factors) | **High** (matching tags/words) |
| **Sparsity Tolerance** | Moderate | Low | **High** | **High** (with metadata) |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why is Item-Item CF preferred over User-User CF in most production systems?</summary>

- **Concise Answer:** In most platforms (e-commerce, streaming), the number of users $|U|$ is orders of magnitude larger than the number of items $|I|$, and item relationships are much more stable over time than individual user tastes. Item-Item similarity can be precomputed offline and served in $O(k)$ per user.
- **Go Deeper:** Item-Item CF also provides intuitive explanations ("Because you watched X") and handles users with few ratings better than User-User CF.
- **Common Trap:** Assuming Item-Item CF works when items churn every hour (e.g., breaking news)—for rapid item churn, use Content-Based or two-tower models.
</details>

<details>
<summary>2. [Basic] What is the difference between Cosine Similarity and Adjusted Cosine Similarity?</summary>

- **Concise Answer:** Standard Cosine computes the angle between raw item rating vectors, ignoring that some users systematically rate higher (e.g., 4–5 stars) than others (1–3 stars). Adjusted Cosine subtracts each user's mean rating $\bar{r}_u$ from their ratings before computing item-item cosine similarity.
- **Go Deeper:** Adjusted Cosine is distinct from Pearson correlation on items, which subtracts the *item* mean $\bar{r}_i$ instead of the *user* mean $\bar{r}_u$.
- **Common Trap:** Subtracting the user mean across *all* columns including zeros—only observed ratings should be centered.
</details>

<details>
<summary>3. [Intermediate] How do you prevent two items with only 2 shared raters from having similarity 1.0?</summary>

- **Concise Answer:** Multiply the raw similarity by a shrinkage factor $\frac{n_{ij}}{n_{ij} + \lambda}$ (e.g., $\lambda = 25$ or $50$), where $n_{ij}$ is the number of users who rated both items $i$ and $j$, and/or enforce a minimum overlap threshold `min_support`.
- **Go Deeper:** With $\lambda = 25$, a pair with $n_{ij} = 2$ and raw similarity $1.0$ shrinks to $2/27 \approx 0.074$, whereas a pair with $n_{ij} = 100$ keeps $100/125 = 0.80$.
- **Common Trap:** Filtering only by `min_support` with a hard cutoff can leave tail items with zero neighbors.
</details>

<details>
<summary>4. [Intermediate] Why are RMSE and MAE often misleading when evaluating collaborative filtering?</summary>

- **Concise Answer:** RMSE measures accuracy on *observed* ratings, which are not missing at random (users mostly rate items they expect to like). Production recommenders are judged on **top-$K$ ranking** (`NDCG@K`, `Recall@K`) over *unobserved* items.
- **Go Deeper:** A model that predicts exact ratings on popular items can have low RMSE while recommending terrible, irrelevant items at the top of the list.
- **Common Trap:** Splitting interactions randomly instead of chronologically or per-user holdout, which leaks future context into training.
</details>

<details>
<summary>5. [Advanced] How do you adapt Item-Item CF for implicit feedback (clicks, views, purchases) instead of 1–5 star ratings?</summary>

- **Concise Answer:** Convert raw counts $c_{ui}$ using log-scaling $\log(1 + c_{ui})$ or confidence weights, apply BM25/IDF weighting to downweight universally popular items, and L2-normalize vectors before computing cosine similarity.
- **Go Deeper:** Without IDF/BM25 weighting, every item's top neighbors become the site's top-10 bestsellers regardless of relevance.
- **Common Trap:** Mean-centering binary 0/1 implicit data turns unobserved items into negative values, destroying sparsity and distorting cosine similarity.
</details>

---

## 11. Further Reading
- Sarwar, B., Karypis, G., Konstan, J., & Riedl, J. (2001). *Item-Based Collaborative Filtering Recommendation Algorithms*. WWW.
- [scikit-learn `cosine_similarity` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.pairwise.cosine_similarity.html)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: Matrix Factorisation & ALS](./01-matrix-factorisation-and-als.md)

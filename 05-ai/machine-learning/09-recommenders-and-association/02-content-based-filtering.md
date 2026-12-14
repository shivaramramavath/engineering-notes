# Content-Based Filtering (Model Card)

> Attribute-driven recommender whose core inductive bias is **feature-space consistency**: a user will like items whose metadata, text descriptions, or embeddings are close to the profile of items they previously liked.

| Metadata | Value |
| :--- | :--- |
| **Category** | Recommender Systems / Content-Based & Hybrid Retrieval |
| **Level** | Beginner–Intermediate |
| **Prerequisites** | [`../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md`](../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md), [`./00-item-and-user-based-collaborative-filtering.md`](./00-item-and-user-based-collaborative-filtering.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (`text_tfidf` recipe in `ml_toolkit`; cosine scoring) |
| **Library Baseline** | scikit-learn 1.9.1 (`TfidfVectorizer`, `cosine_similarity`), Python 3.14.0 |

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

- **Core Idea:** Every item $i$ is represented by a feature vector $\mathbf{x}_i \in \mathbb{R}^d$ built from its content (TF-IDF over title/description, one-hot genres/tags, numeric price/duration, or pretrained dense embeddings). A user profile $\mathbf{u}$ is constructed by aggregating the feature vectors of items user $u$ liked (e.g., weighted average $\mathbf{u} = \frac{\sum_{j \in I_u^+} w_{uj} \mathbf{x}_j}{\|\sum_{j \in I_u^+} w_{uj} \mathbf{x}_j\|_2}$), or by training a per-user supervised classifier/regressor on $(\mathbf{x}_i, r_{ui})$. Candidate items are ranked by cosine similarity $\cos(\mathbf{u}, \mathbf{x}_i)$.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    Meta[Item Text & Metadata] --> Enc[TF-IDF / One-Hot / Embedding Vector x_i]
    Hist[User Liked Items] --> Prof[Aggregate User Profile Vector u]
    Enc --> Sim[Cosine Similarity u . x_i]
    Prof --> Sim
    Sim --> TopK[Top-K Ranked Recommendations]
```

- **Complexity:** Feature extraction $O(|I| \cdot \text{avg\_tokens})$; User profile build $O(|I_u^+| \cdot d)$; Inference $O(|I| \cdot d)$ exact or $O(\log |I|)$ with ANN index; Memory $O(|I| \cdot d)$.

### Hand-Worked Numeric Example

Suppose 3 articles are represented by L2-normalized 3D tag vectors `(ML, Systems, Finance)`:
- Article 1 (User liked, weight $w_1 = 1.0$): $\mathbf{x}_1 = [0.8, 0.6, 0.0]$
- Article 2 (User liked, weight $w_2 = 1.0$): $\mathbf{x}_2 = [1.0, 0.0, 0.0]$
- Candidate Article A: $\mathbf{x}_A = [0.6, 0.8, 0.0]$
- Candidate Article B: $\mathbf{x}_B = [0.0, 0.0, 1.0]$

1. Build unnormalized user profile: $\mathbf{u}_{\text{raw}} = \frac{1}{2}(\mathbf{x}_1 + \mathbf{x}_2) = [0.9, 0.3, 0.0]$.
2. L2-normalize: $\|\mathbf{u}_{\text{raw}}\|_2 = \sqrt{0.9^2 + 0.3^2} = \sqrt{0.90} \approx 0.9487$, so $\mathbf{u} \approx [0.9487, 0.3162, 0.0]$.
3. Score Candidate A: $\cos(\mathbf{u}, \mathbf{x}_A) = 0.9487(0.6) + 0.3162(0.8) = 0.5692 + 0.2530 = 0.8222$.
4. Score Candidate B: $\cos(\mathbf{u}, \mathbf{x}_B) = 0.0$.
Article A is recommended strongly because it matches the user's `ML` + `Systems` profile, even if **no other user has ever clicked Article A** (zero cold-start penalty!).

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - **Item cold-start is frequent** (news, job postings, newly listed products, YouTube uploads) where new items have zero interaction history.
  - Items have rich, descriptive text, tags, or dense embeddings (title, description, category, brand).
  - You need transparent feature-level explanations ("Recommended because it matches tags: `ML`, `Systems`").
- **Avoid When:**
  - Item metadata is missing, noisy, or non-predictive of taste (e.g., abstract art, jokes, or songs without audio/lyric embeddings).
  - You want **serendipity / cross-domain discovery**—pure content-based filtering traps users in a "filter bubble" of nearly identical items.
  - Collaborative signals are abundant and high-quality (prefer [Matrix Factorisation / ALS](./01-matrix-factorisation-and-als.md) or a hybrid).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Use `build_preprocessor("text_tfidf", roles)` or combine `TfidfVectorizer` + `OneHotEncoder` + `StandardScaler` in `ColumnTransformer`. See [`../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md`](../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md).

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Content-based top-$K$ retrieval or per-user preference scoring | `build_preprocessor("text_tfidf")` |
| **Feature Types** | Text (titles, descriptions), categorical tags, scaled numeric attributes, or dense embeddings | `TfidfVectorizer` / `ColumnTransformer` |
| **Minimum Data Size + Reason** | Works even with **1** liked item per user and **0** interactions on new items | — |
| **Feature Scaling** | **Required** when mixing TF-IDF (L2-normalized) with numeric features (e.g. price), otherwise large-scale numerics dominate cosine | `StandardScaler` + L2 norm |
| **Native NaN Handling** | Must impute missing numeric/categorical metadata and replace `NaN` text with `""` before TF-IDF | `SimpleImputer` / `fillna("")` |
| **Native Categoricals** | Encode with `OneHotEncoder(handle_unknown="ignore")` | `build_preprocessor("categorical_onehot")` |
| **Outlier Sensitivity** | Moderate: extreme numeric metadata (e.g. outlier price) distorts cosine unless clipped/log-scaled | `np.log1p` / `StandardScaler` |
| **Class Imbalance Sensitivity** | Low for cosine profile matching; for per-user classifiers, negative sampling balance matters | — |
| **Multicollinearity Sensitivity** | Moderate: repeated synonyms inflate TF-IDF weight along one topic unless SVD/embeddings are used | `TruncatedSVD` (LSA) |
| **High-Dimensional Behavior** | TF-IDF vocabularies ($10^4$–$10^5$ dims) work well with sparse cosine; optionally reduce with `TruncatedSVD` | `get_model("truncated_svd")` |
| **Needs Labels** | Needs item metadata for all items, plus at least 1 user interaction (or query item) to form a profile | — |
| **Toolkit Recipe Name** | `text_tfidf` (sets `TfidfVectorizer(max_features=500)`) | `build_preprocessor("text_tfidf", roles)` |
| **Common Data Mistakes** | Leaving HTML/boilerplate in text, mixing unscaled price with unit-norm TF-IDF, or recommending near-duplicate items | Clean text; deduplicate/MMR re-rank |

---

## 4. How to Use It (Toolkit Call)
> **Rule:** At most one 5-line call. Uses `build_preprocessor("text_tfidf", roles)` and `top_k_indices` from `ml_toolkit`.

1. Clean item text/metadata and define `ColumnRoles(text="description")`.
2. Transform item catalog with `build_preprocessor("text_tfidf", roles).fit_transform(items_df)`.
3. Build a user profile vector by averaging the vectors of items the user liked (`user_vec = item_vecs[liked_idx].mean(axis=0)`).
4. Score all catalog items via `cosine_similarity(user_vec, item_vecs).ravel()`.
5. Mask already-seen items and pick top-$K$ with `top_k_indices(scores, k=10)`.

```python
from sklearn.metrics.pairwise import cosine_similarity
from ml_toolkit import build_preprocessor, ColumnRoles, top_k_indices
item_vecs = build_preprocessor("text_tfidf", ColumnRoles(text="description")).fit_transform(items_df)
scores = cosine_similarity(item_vecs[liked_idx].mean(axis=0), item_vecs).ravel()
recs = top_k_indices(scores, k=10)
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** Continuous cosine similarity scores in `[-1, 1]` (or `[0, 1]` for non-negative TF-IDF) of shape `(n_items,)`, ranked via `top_k_indices`.
- **Learned Artifacts:** Fitted `ColumnTransformer` / `TfidfVectorizer` vocabulary, item feature matrix $X_{\text{items}}$, and user profile vectors $\mathbf{u}$.
- **Calibration / Uncertainty:** Similarity scores are **not probabilities**; they measure angular proximity in feature space.

---

## 6. Key Hyperparameters

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `max_features` | Maximum TF-IDF vocabulary size | `500` (`ml_toolkit`) | `1000`–`50000` | Retains rarer domain keywords; increases memory | **High** |
| `ngram_range` | Word n-gram range in `TfidfVectorizer` | `(1, 1)` | `(1, 1)`–`(1, 2)` | Captures phrases ("machine learning"); enlarges vocabulary | **Medium** |
| `min_df` / `max_df` | Min/max document frequency cutoffs | `1` / `1.0` | `min_df=2..5`, `max_df=0.8` | Drops typos and overly common corpus stopwords | **Medium** |
| `sublinear_tf` | Apply $1 + \log(\text{tf})$ term frequency scaling | `False` | `True` / `False` | Prevents long descriptions with repeated words from dominating | **Medium** |
| `diversity_lambda` (MMR) | Trade-off between relevance and diversity in re-ranking | `1.0` (pure relevance) | `0.5`–`0.9` | Reduces near-duplicate recommendations | **High** (UX) |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** `NDCG@K`, `Recall@K`, **Intra-List Diversity** (average pairwise dissimilarity of top-$K$), and **Novelty / Coverage**.
- **Diagnostic Checks:**
  - Inspect top-$K$ items manually for **over-specialization** (e.g., 10 sequels of the exact same book).
  - Verify feature block weights when combining TF-IDF + numeric + categorical columns so one block does not drown out the others.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Filter bubble / over-specialization** | User gets 10 near-identical items | Pure cosine similarity has no diversity penalty | Apply **Maximal Marginal Relevance (MMR)** or blend with CF |
| **Scale mismatch in mixed features** | Price or popularity count overrides all text tags | Unscaled numeric column has norm $\gg 1$ vs unit-norm TF-IDF | Standardize numerics and L2-normalize each feature block |
| **Keyword mismatch (vocabulary gap)** | "car" fails to match "automobile" | Sparse bag-of-words TF-IDF lacks semantic synonymy | Use `TruncatedSVD` (LSA) or dense sentence embeddings |
| **Negative feedback ignored** | Averaging all clicks treats accidental clicks as likes | Unweighted mean over all history | Weight by dwell time / rating, or subtract disliked item vectors (Rocchio) |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Content-Based Filtering | Item-Item CF | Matrix Factorisation / ALS | Association Rules |
| :--- | :--- | :--- | :--- | :--- |
| **Cold-Start Items** | **Strong** (uses metadata) | Poor | Poor | Poor |
| **Serendipity / Cross-Domain** | Low (filter bubble) | Moderate | **High** | Moderate |
| **Metadata Required?** | **Yes** | No | No | No |
| **User History Needed?** | $\ge 1$ item | $\ge 1$ item (shared with others) | $\ge 5$ items | None (current basket only) |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] How does Content-Based Filtering solve the item cold-start problem?</summary>

- **Concise Answer:** Because items are represented by their own metadata/text features (e.g., TF-IDF or embeddings) rather than past user interactions, a brand-new item can be scored and recommended immediately upon ingestion.
- **Go Deeper:** It still suffers from **user cold-start** if a new user has zero interactions and no onboarding preferences.
- **Common Trap:** Confusing *item* cold-start (solved by content-based) with *user* cold-start (requires onboarding, popularity priors, or contextual bandits).
</details>

<details>
<summary>2. [Basic] Why should you L2-normalize each feature block (text, categoricals, numerics) before concatenating them for cosine similarity?</summary>

- **Concise Answer:** A one-hot or TF-IDF vector has L2 norm $\approx 1$, whereas an unscaled or high-dimensional numeric block can have a much larger norm, causing cosine similarity to ignore text entirely.
- **Go Deeper:** Weighting each L2-normalized block by $\sqrt{w_b}$ lets you explicitly control the importance of text vs. category vs. price.
- **Common Trap:** Relying on `StandardScaler` alone without checking block norms—a 50-column one-hot block still has larger norm than a 2-column numeric block.
</details>

<details>
<summary>3. [Intermediate] What is the "filter bubble" problem and how does Maximal Marginal Relevance (MMR) fix it?</summary>

- **Concise Answer:** Pure content similarity often fills the top-$K$ list with near-duplicates of the user's last liked item. MMR greedily selects items maximizing $\lambda \cdot \text{sim}(\mathbf{u}, \mathbf{x}_i) - (1-\lambda)\max_{j \in S} \text{sim}(\mathbf{x}_i, \mathbf{x}_j)$, balancing relevance with diversity against already-selected items $S$.
- **Go Deeper:** Tuning $\lambda \in [0.6, 0.85]$ typically preserves relevance while eliminating redundant variants (e.g., same product in 5 colors).
- **Common Trap:** Maximizing diversity unconditionally, which injects irrelevant items into the top-5 slots.
</details>

<details>
<summary>4. [Intermediate] How can you incorporate negative feedback (e.g., "thumbs down") into a vector-space content profile?</summary>

- **Concise Answer:** Use the **Rocchio algorithm**: $\mathbf{u} = \alpha \mathbf{u}_0 + \beta \frac{1}{|I^+|}\sum_{i \in I^+} \mathbf{x}_i - \gamma \frac{1}{|I^-|}\sum_{j \in I^-} \mathbf{x}_j$, subtracting a fraction $\gamma$ of the mean disliked item vector.
- **Go Deeper:** Alternatively, train a regularized logistic regression or ridge model per user on $(\mathbf{x}_i, y_{ui})$ when the user has enough positive and negative labels.
- **Common Trap:** Setting $\gamma$ too large, which pushes the profile into negative coordinates that invert unrelated tags.
</details>

<details>
<summary>5. [Advanced] Why do production systems combine Content-Based and Collaborative Filtering in a Two-Tower or Hybrid architecture?</summary>

- **Concise Answer:** Collaborative filtering excels at capturing latent taste and serendipity for warm items, while content features handle cold-start items and sparse tails. A hybrid (e.g., Two-Tower neural model or GBDT ranker over CF + content similarity features) gets the best of both worlds.
- **Go Deeper:** In a Two-Tower model, the item tower encodes both `item_id` embedding and content metadata with dropout on `item_id`, so cold items seamlessly fall back to content representations.
- **Common Trap:** Averaging raw CF and content scores without calibrating their scales first.
</details>

---

## 11. Further Reading
- Lops, P., de Gemmis, M., & Semeraro, G. (2011). *Content-based Recommender Systems: State of the Art and Trends*.
- [scikit-learn `TfidfVectorizer` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html)

---

**Navigation:** [Prev: Matrix Factorisation & ALS](./01-matrix-factorisation-and-als.md) | [Module Index](./README.md) | [Next: Association Rules (Apriori & FP-Growth)](./03-association-rules-apriori-fp-growth.md)

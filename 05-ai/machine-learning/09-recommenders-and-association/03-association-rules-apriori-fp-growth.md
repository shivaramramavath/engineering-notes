# Association Rules: Apriori & FP-Growth (Model Card)

> Unsupervised market-basket mining algorithms whose core inductive bias is **downward closure (anti-monotonicity)**: every subset of a frequent itemset must also be frequent, enabling exact discovery of `If A -> then B` co-occurrence rules.

| Metadata | Value |
| :--- | :--- |
| **Category** | Unsupervised / Association Rule Mining |
| **Level** | Beginner |
| **Prerequisites** | [`../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md`](../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (`mlxtend` API unverified locally — not installed in scratch env) |
| **Library Baseline** | `mlxtend` (`apriori`, `fpgrowth`, `association_rules`) — unverified locally; Python 3.14.0 |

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

- **Core Idea:** Given $N$ transactions (baskets) over an item catalog $I$, find frequent itemsets $X \subseteq I$ whose **support** exceeds `min_support`, then generate directed rules $A \to B$ ($A \cap B = \emptyset$) that exceed `min_threshold` on **confidence** or **lift**:
  - **Support:** Fraction of transactions containing $A$: $\text{supp}(A) = \frac{\text{count}(A)}{N}$.
  - **Confidence:** Conditional probability of seeing $B$ given $A$: $\text{conf}(A \to B) = \frac{\text{supp}(A \cup B)}{\text{supp}(A)} = P(B \mid A)$.
  - **Lift:** Ratio of observed co-occurrence to independence: $\text{lift}(A \to B) = \frac{\text{supp}(A \cup B)}{\text{supp}(A)\,\text{supp}(B)} = \frac{\text{conf}(A \to B)}{\text{supp}(B)}$.
    - $\text{lift} > 1$: positive association; $\text{lift} = 1$: independent; $\text{lift} < 1$: negative association (substitutes).
- **Apriori vs. FP-Growth:**
  - **Apriori:** Level-wise breadth-first search; generates $k$-itemset candidates from $(k-1)$-itemsets and prunes any candidate with an infrequent subset (requires multiple full scans of the transaction table).
  - **FP-Growth:** Compresses transactions into a prefix tree (**FP-Tree**) in **2 scans** and mines frequent itemsets recursively via conditional pattern bases **without candidate generation** (much faster on large/dense baskets).
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    T[Transaction Baskets] --> M[Mine Frequent Itemsets >= min_support]
    M --> G[Generate Candidate Rules A -> B]
    G --> F[Filter by Confidence & Lift > 1]
    F --> R[Ranked Cross-Sell Rules]
```

- **Complexity:** Apriori worst-case $O(2^{|I|})$ candidate checks (pruned by `min_support`); FP-Growth builds FP-tree in $O(N \cdot \bar{L})$ where $\bar{L}$ is average basket length, avoiding candidate explosion.

### Hand-Worked Numeric Example (Support, Confidence, Lift)

Suppose a grocery store logs $N = 5$ transactions:
1. $T_1 = \{\text{Bread}, \text{Milk}, \text{Eggs}\}$
2. $T_2 = \{\text{Bread}, \text{Milk}\}$
3. $T_3 = \{\text{Bread}, \text{Diapers}, \text{Beer}\}$
4. $T_4 = \{\text{Milk}, \text{Cereal}\}$
5. $T_5 = \{\text{Bread}, \text{Milk}, \text{Cereal}\}$

Evaluate the rule $\{\text{Bread}\} \to \{\text{Milk}\}$:
- $\text{count}(\text{Bread}) = 4$ ($T_1, T_2, T_3, T_5$) $\implies \text{supp}(\text{Bread}) = \frac{4}{5} = 0.80$
- $\text{count}(\text{Milk}) = 4$ ($T_1, T_2, T_4, T_5$) $\implies \text{supp}(\text{Milk}) = \frac{4}{5} = 0.80$
- $\text{count}(\text{Bread} \cup \text{Milk}) = 3$ ($T_1, T_2, T_5$) $\implies \text{supp}(\text{Bread}, \text{Milk}) = \frac{3}{5} = 0.60$
- **Confidence:** $\text{conf}(\text{Bread} \to \text{Milk}) = \frac{0.60}{0.80} = 0.75$ (75% of Bread buyers also buy Milk).
- **Lift:** $\text{lift}(\text{Bread} \to \text{Milk}) = \frac{0.60}{0.80 \times 0.80} = \frac{0.60}{0.64} = 0.9375 < 1$.
Even though confidence is 75%, **Lift is $0.9375 < 1$** because Milk is already in 80% of *all* baskets! This is the classic trap of relying on confidence alone.

Now check $\{\text{Cereal}\} \to \{\text{Milk}\}$:
- $\text{supp}(\text{Cereal}) = 2/5 = 0.40$, $\text{supp}(\text{Cereal}, \text{Milk}) = 2/5 = 0.40$.
- **Confidence** $= 0.40 / 0.40 = 1.00$; **Lift** $= \frac{0.40}{0.40 \times 0.80} = 1.25 > 1$ (true positive lift!).

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You have **anonymous / session-only transaction baskets** (no persistent `user_id`) and want "Frequently Bought Together" cart recommendations or store-shelf placement rules.
  - You need **exact, auditable, human-readable rules** (`{Diapers} -> {Beer}`, lift = 2.4).
- **Avoid When:**
  - You have persistent user histories and want **personalized** long-term recommendations (use [Item-Item CF](./00-item-and-user-based-collaborative-filtering.md) or [ALS](./01-matrix-factorisation-and-als.md)).
  - Item catalog is huge ($> 10^5$ SKUs) and `min_support` must be tiny ($< 10^{-5}$)—combinatorial explosion will exhaust memory even with FP-Growth.
  - Sequence/order of clicks matters (e.g., A must happen *before* B)—use sequential pattern mining or Markov/RNN models.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Association mining expects a **boolean (one-hot) transaction-by-item matrix** (`True`/`False` or `0`/`1`).

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Unsupervised frequent itemset & association rule mining | `mlxtend` (`unverified locally`) |
| **Feature Types** | Binary presence/absence per `(transaction_id, item_id)` | `TransactionEncoder` / `crosstab > 0` |
| **Minimum Data Size + Reason** | $\ge 500$–$10{,}000$ transactions so rare pairs have statistically meaningful support counts | — |
| **Feature Scaling** | Not applicable (binary presence only; quantities are ignored) | Binarize counts `> 0` |
| **Native NaN Handling** | No NaNs allowed in boolean matrix; missing items in a basket are `False` | `fillna(False)` |
| **Native Categoricals** | Items are columns; group long-tail SKUs into categories if $|I| > 50{,}000$ | Category rollup |
| **Outlier Sensitivity** | Moderate: a single B2B bulk order with 500 distinct SKUs creates $O(500^2)$ pairs; cap max basket size | Filter `basket_len <= 100` |
| **Class Imbalance Sensitivity** | High: `min_support` is a global threshold, so rare niche items are pruned while staples dominate rules | Use `lift` + category-level `min_support` |
| **Multicollinearity Sensitivity** | Identical bundled items produce trivial `conf = 1.0` rules | Deduplicate bundles |
| **High-Dimensional Behavior** | Apriori slows rapidly as $|I|$ grows and `min_support` drops; prefer **FP-Growth** | `fpgrowth(..., use_colnames=True)` |
| **Needs Labels** | No (unsupervised transaction sets) | — |
| **Toolkit Recipe Name** | Not in `ml_toolkit` (`mlxtend.frequent_patterns` is not installed locally) | `mlxtend` (`unverified locally`) |
| **Common Data Mistakes** | Filtering rules only by `confidence` (flags popular staples with $\text{lift} \le 1$), or including shipping/tax pseudo-items in baskets | Filter non-product SKUs; require `lift > 1.2` |

---

## 4. How to Use It (Toolkit Call)
> **Rule:** At most one 5-line call (`mlxtend` is **unverified locally** — not installed in the scratch environment).

1. Pivot `(transaction_id, item_id)` logs into a boolean DataFrame `basket_bool` (`True`/`False`, removing shipping/fee items).
2. Mine frequent itemsets with `fpgrowth(basket_bool, min_support=0.01, use_colnames=True)` (prefer FP-Growth over Apriori for speed).
3. Generate rules with `association_rules(freq_sets, metric="lift", min_threshold=1.2)`.
4. Filter by minimum `confidence` and `support` count, and sort by `lift` descending.
5. Serve antecedent $\to$ consequent matches at checkout based on current cart contents.

```python
# unverified locally (mlxtend not installed in scratch env)
from mlxtend.frequent_patterns import fpgrowth, association_rules
freq = fpgrowth(basket_bool, min_support=0.01, use_colnames=True)
rules = association_rules(freq, metric="lift", min_threshold=1.2)
top_rules = rules.sort_values("lift", ascending=False).head(10)
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions / Outputs:** DataFrame of rules `antecedents -> consequents` with columns `antecedent support`, `consequent support`, `support`, `confidence`, `lift`, `leverage`, and `conviction`.
- **Learned Artifacts:** Frequent itemsets table (`support`, `itemsets`) and pruned rule lookup table indexed by `antecedents`.
- **Calibration / Uncertainty:** `confidence` is an empirical conditional probability $P(B \mid A)$ (unsmoothed; noisy when $\text{count}(A)$ is small).

---

## 6. Key Hyperparameters

| Parameter | Meaning | Default (`mlxtend`) | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `min_support` | Minimum fraction of baskets containing an itemset | `0.5` (`mlxtend` default; always lower!) | `0.001`–`0.05` | Prunes more itemsets; faster runtime, fewer niche rules | **High** |
| `max_len` | Maximum number of items in a frequent itemset | `None` | `2`–`4` | Caps rule complexity (e.g., `max_len=2` for pairs only) | **High** |
| `metric` | Rule filtering metric (`"confidence"`, `"lift"`, `"leverage"`) | `"confidence"` | `"lift"` / `"confidence"` | Determines which rules survive pruning | **High** |
| `min_threshold` | Minimum value of `metric` to keep a rule | `0.8` | `lift >= 1.2`, `conf >= 0.2` | Stricter, fewer, higher-quality rules | **High** |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** **Lift** ($> 1.2$), **Confidence**, **Support count** ($\ge 20$ baskets for statistical stability), and **Conviction** $\frac{1 - \text{supp}(B)}{1 - \text{conf}(A \to B)}$.
- **Diagnostic Checks:**
  - Check **rule count vs. `min_support`**: if $> 100{,}000$ rules are generated, raise `min_support` or set `max_len=2` / `3`.
  - Run a **chi-square or Fisher's exact test** (or check $z$-score of lift) to ensure high-lift rules on small counts are not random noise.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **High-confidence trap** | Every rule points to top-selling item (e.g., shopping bag, milk) | $\text{conf}(A \to B) = P(B \mid A)$ is high whenever $P(B)$ is high | Always require `lift > 1.2` (or `leverage > 0`) |
| **Combinatorial memory explosion** | `apriori` hangs or OOMs | `min_support` too low on wide catalog ($|I| > 10^4$) | Switch to `fpgrowth`, set `max_len=2`, or roll up to category level |
| **Simpson's paradox / store aggregation** | Rule holds globally only because two regions have different baselines | Pooling heterogeneous segments | Mine rules per segment/region |
| **Trivial / tautological rules** | `iPhone -> iPhone Case` works, `iPhone_Black -> iPhone_Black` doesn't | Duplicate variants or mandatory fees in baskets | Deduplicate variants and strip non-merchandise items |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Apriori | FP-Growth | Item-Item CF | Matrix Factorisation / ALS |
| :--- | :--- | :--- | :--- | :--- |
| **Algorithmic Approach** | Candidate generation + pruning | Prefix tree (FP-Tree), no candidates | Pairwise item cosine similarity | Latent factor decomposition |
| **Speed / Memory** | Slow on dense/large data | **Fast** (2 DB scans) | Moderate ($O(|I|^2 \bar{u})$) | **Fast** on sparse interactions |
| **Needs User IDs?** | No (basket-only) | No (basket-only) | Usually yes (or session matrix) | Yes |
| **Output Format** | Exact `A -> B` rules | Exact `A -> B` rules | Top-$K$ ranked items | Top-$K$ ranked items |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What is the Apriori property (downward closure), and why does it make mining tractable?</summary>

- **Concise Answer:** The Apriori property states that **all subsets of a frequent itemset must also be frequent** (equivalently, if an itemset is infrequent, all of its supersets are guaranteed to be infrequent). This lets the algorithm prune huge branches of the $2^{|I|}$ search space without counting them.
- **Go Deeper:** Support is anti-monotonic: $X \subseteq Y \implies \text{supp}(X) \ge \text{supp}(Y)$.
- **Common Trap:** Assuming *confidence* or *lift* is anti-monotonic—they are **not**! A superset rule can have higher or lower confidence/lift than its subset.
</details>

<details>
<summary>2. [Basic] Why can a rule have 90% confidence yet be completely useless for cross-selling?</summary>

- **Concise Answer:** If the consequent item $B$ already appears in 95% of all transactions ($\text{supp}(B) = 0.95$), then $\text{conf}(A \to B) = 0.90$ actually means buying $A$ **reduces** the probability of buying $B$ ($\text{lift} = 0.90 / 0.95 = 0.947 < 1$).
- **Go Deeper:** Always pair confidence with **Lift** ($\frac{\text{conf}(A \to B)}{\text{supp}(B)} > 1$) or **Leverage** ($\text{supp}(A \cup B) - \text{supp}(A)\text{supp}(B) > 0$).
- **Common Trap:** Sorting `association_rules` by `confidence` alone.
</details>

<details>
<summary>3. [Intermediate] Why is FP-Growth almost always faster than Apriori?</summary>

- **Concise Answer:** Apriori generates candidate itemsets level-by-level and scans the entire transaction dataset at every level $k$. FP-Growth scans the data only **twice** to build a compact prefix tree (FP-Tree) in memory and extracts frequent itemsets recursively without generating candidate sets.
- **Go Deeper:** In dense datasets with long frequent patterns, Apriori's candidate generation $C_k$ explodes combinatorially, whereas FP-Growth shares prefixes across transactions.
- **Common Trap:** Thinking Apriori and FP-Growth find different rules—given the same `min_support`, they produce the **exact same** set of frequent itemsets.
</details>

<details>
<summary>4. [Intermediate] What is the difference between Lift and Conviction?</summary>

- **Concise Answer:** Lift is symmetric ($\text{lift}(A \to B) = \text{lift}(B \to A)$) and measures how much more often $A$ and $B$ occur together than expected under independence. Conviction $\frac{1 - \text{supp}(B)}{1 - \text{conf}(A \to B)}$ is **directed** and measures how much more often $A$ occurs *without* $B$ than if they were independent (approaching $\infty$ when $\text{conf} = 1$).
- **Go Deeper:** Because Lift is symmetric, it cannot tell you whether $A \to B$ is stronger than $B \to A$; confidence and conviction preserve directionality.
- **Common Trap:** Using Lift alone to choose rule direction when one item is rare and the other is common.
</details>

<details>
<summary>5. [Advanced] How do you mine association rules when your catalog has 200,000 SKUs and a single `min_support` either explodes or returns zero rules?</summary>

- **Concise Answer:** Use **taxonomy/hierarchy rollup** (mine at subcategory level first, then drill down), cap `max_len=2`, or use **min-max / item-specific support** (e.g., Item-Item CF with BM25/PMI instead of global `min_support`).
- **Go Deeper:** Pointwise Mutual Information ($\text{PMI} = \log_2 \text{lift}$) with smoothing/shrinkage scales to $10^5+$ SKUs via sparse matrix multiplication $R^\top R$ in seconds.
- **Common Trap:** Lowering `min_support` to `0.00001` on raw SKUs in `apriori()`, causing immediate memory exhaustion.
</details>

---

## 11. Further Reading
- Agrawal, R., & Srikant, R. (1994). *Fast Algorithms for Mining Association Rules (Apriori)*. VLDB.
- Han, J., Pei, J., & Yin, Y. (2000). *Mining Frequent Patterns without Candidate Generation (FP-Growth)*. SIGMOD.
- [mlxtend `frequent_patterns` Documentation](https://rasbt.github.io/mlxtend/user_guide/frequent_patterns/fpgrowth/)

---

**Navigation:** [Prev: Content-Based Filtering](./02-content-based-filtering.md) | [Module Index](./README.md) | [Next: Time-Series Models](../10-time-series-models/README.md)

# 06. Cluster Profiling

> Clustering algorithms output arbitrary integer IDs (`0, 1, 2, -1`); profiling aggregates feature distributions per cluster so humans and downstream systems can name and act on segments.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [00-predictions-to-outputs](./00-predictions-to-outputs.md), [08-unsupervised-clustering](../08-unsupervised-clustering/README.md) |
| **Time to Read** | 12 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, pandas `3.0.3`, scikit-learn `1.9.1` |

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
- **Definition:** Cluster profiling summarizes each discovered cluster by its central tendency (mean/median), spread (std/IQR), size, and relative lift against the global population.
- **Problem Statement:** `KMeans.fit_predict(X)` returns `[0, 2, 1, 0, ...]`. Cluster `0` has no inherent meaning—and if you re-run k-Means with a different random seed, `0` and `2` may swap. Without profiling in original feature units, stakeholders cannot interpret or operationalize segments.
- **Real-World Relevance:** Customer segmentation ("High-Spend / Low-Frequency" vs. "Churn-Risk"), user persona discovery, and embedding topic labeling.

---

## 2. Core Concepts
- **Profile in Original Units:** Always cluster on **scaled** features (`StandardScaler`), but profile on the **unscaled** original `DataFrame` so means read as `$142.50` rather than `+1.34 SD`.
- **Relative Lift / Z-Score Indexing:** Comparing cluster mean $\mu_{c,j}$ to global mean $\mu_j$ (either ratio $\mu_{c,j}/\mu_j$ or z-score $(\mu_{c,j} - \mu_j)/\sigma_j$) immediately highlights which features *define* each cluster.
- **Noise Cluster (`-1`):** Density-based algorithms (DBSCAN, HDBSCAN) assign outliers to label `-1`. Always inspect `-1` separately rather than treating it as a cohesive persona.

---

## 3. How It Works Internally

```mermaid
flowchart LR
    A["Original Unscaled DataFrame df"] --> B["df.copy() + assign 'cluster'"]
    C["Cluster Labels [0, 1, 2, ...]"] --> B
    B -->|"groupby('cluster').mean(numeric_only=True)"| D["Cluster Profile Table"]
```

In `profile_clusters(df, labels)`:
1. Copies `df` to avoid mutating the caller's DataFrame.
2. Attaches `tagged["cluster"] = list(labels)`.
3. Groups by `"cluster"` and computes `.mean(numeric_only=True)`.

---

## 4. Interfaces & Abstractions
- **Toolkit Helper:** `profile_clusters(df: pd.DataFrame, labels: Sequence[int]) -> pd.DataFrame` in [`ml_toolkit/postprocess.py`](./00-predictions-to-outputs.md#2-verified-toolkit-implementation).

---

## 5. Minimal Verified Example
> **Setup:** Uses `profile_clusters` from [`ml_toolkit/postprocess.py`](./00-predictions-to-outputs.md#2-verified-toolkit-implementation).

```python
import pandas as pd
from sklearn.cluster import KMeans
from sklearn.datasets import make_blobs
from ml_toolkit.postprocess import profile_clusters

X, _ = make_blobs(n_samples=150, centers=3, n_features=3, random_state=42)
df = pd.DataFrame(X, columns=["spend", "frequency", "recency"])
labels = KMeans(n_clusters=3, n_init=10, random_state=42).fit_predict(X)

print(profile_clusters(df, labels).round(2))
```

**Observed Output (scratch-verified):**
```text
         spend  frequency  recency
cluster                           
0         2.03      -6.61    -6.74
1        -2.60       9.05     4.74
2        -8.86       7.46     2.22
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Profiling on scaled features** | Passing `X_scaled` to `profile_clusters` | Means are z-scores; stakeholders can't read units | Pass the original unscaled `df` to `profile_clusters` |
| **Heavy-tailed features distort means** | A few whales pull up cluster mean | Mean says `$5,000`, median is `$45` | Supplement with `.median()` and cluster `.size()` |
| **Ignoring categoricals** | `numeric_only=True` drops string columns | Missing key segment traits (e.g., `plan_tier`) | Aggregate categoricals separately with mode / value counts |
| **Label permutation across retrains** | k-Means cluster IDs are arbitrary | Cluster `0` becomes `"Budget"` after retrain | Assign semantic names based on profile rules (e.g., highest spend = `"VIP"`) |

---

## 7. Best Practices
- Always report **cluster size** (`count` and `% of total`) alongside feature means.
- Compute both **means** (for normally distributed features) and **medians** (for skewed features like spend or session duration).
- Stabilize cluster names in production via deterministic centroid-matching or rule-based naming rather than raw integer IDs.

---

## 8. When to Use & Comparison

| Technique | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`profile_clusters` (means)** | Fast numeric overview | Heavily skewed data without medians | Simple, 1-line pandas groupby |
| **Z-score / Lift Heatmap** | Spotting distinguishing features across many columns | Small 2–3 feature problems | Highlights relative differences immediately |
| **Decision Tree Surrogate** | Explaining non-linear cluster boundaries (DBSCAN/GMM) | Tiny clusters ($N < 20$) | Produces human-readable if-then rules |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Batch Execution:** Clustering and profiling typically run as scheduled batch jobs (daily/weekly) via worker queues, writing segment labels to a feature store or CRM.
- **Observability:** Track **cluster size distribution** over time; a sudden spike in cluster `-1` (noise) or collapse of a segment signals feature drift.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why do we scale features before clustering, but unscale (use original features) when profiling clusters?</summary>

- **Concise Answer:** Distance-based clustering (k-Means, DBSCAN) requires scaled features so large-magnitude columns (like income in dollars) don't dominate small-magnitude columns (like age or click rate). Profiling uses original unscaled features so human analysts can interpret segment means in real business units.
- **Go Deeper:** You can also report *both*: unscaled means for business readability and z-scores relative to the global mean to rank which features most differentiate each cluster.
- **Common Trap:** Feeding `X_scaled` into `profile_clusters` and presenting z-scores to non-technical stakeholders.
</details>

<details>
<summary>2. [Intermediate] How do you prevent cluster IDs (`0, 1, 2`) from flipping meaning when a clustering model is retrained?</summary>

- **Concise Answer:** Cluster IDs are permutation-invariant and arbitrary. Map integer IDs to stable semantic labels after profiling (e.g., sort clusters by mean `spend` descending, or match new centroids to previous centroids via Hungarian assignment).
- **Go Deeper:** Without centroid matching or semantic naming, downstream CRM campaigns targeting "cluster 0" will silently target the wrong audience after a retrain.
- **Common Trap:** Hardcoding `if cluster == 0: send_vip_offer()` in production code.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Compute Cluster Lift</summary>

- **Task:** Given `profile = profile_clusters(df, labels)` and `global_mean = df.mean(numeric_only=True)`, write the one-liner to compute relative lift per feature per cluster.
- **Solution:**
```text
lift = profile.div(global_mean, axis=1)
Values > 1.0 indicate above-average feature values for that cluster.
```
</details>

---

## 12. Summary & Cheat Sheet
- `profile_clusters(df, labels)` returns per-cluster numeric means without mutating `df`.
- Cluster on **scaled** data; profile on **unscaled** data.
- Always check cluster sizes, medians for skewed features, and noise cluster `-1`.

---

## 13. Further Reading
- [pandas: `GroupBy.mean`](https://pandas.pydata.org/docs/reference/api/pandas.core.groupby.DataFrameGroupBy.mean.html)
- [scikit-learn: Clustering Overview](https://scikit-learn.org/stable/modules/clustering.html)

---

**Navigation:** [Prev: 05-confidence-and-prediction-intervals](./05-confidence-and-prediction-intervals.md) | [Module Index](./README.md) | [Next: 07-anomaly-score-to-alert](./07-anomaly-score-to-alert.md)

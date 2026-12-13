# Hierarchical Clustering

> **Summary:** An unsupervised clustering family that builds a nested tree of clusters (a dendrogram) either bottom-up (agglomerative) or top-down (divisive) without requiring $k$ to be fixed before training.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Beginner |
| **Prerequisites** | [k-Means Clustering](./00-k-means.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 20–25 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
Hierarchical Clustering constructs a multi-level hierarchy of clusters represented by a **dendrogram**:
- **Agglomerative (Bottom-Up, most common):** Starts with each of the $n$ points as its own singleton cluster and greedily merges the two closest clusters until all points form one root cluster.
- **Divisive (Top-Down):** Starts with all points in one cluster and recursively splits them down to singletons.

Cutting the dendrogram horizontally at a chosen height yields any desired number of clusters $k$.

---

## 2. Why It Exists
k-Means forces you to pick $k$ upfront and gives no insight into how clusters relate at different granularities (e.g., species $\rightarrow$ genus $\rightarrow$ family). Hierarchical clustering reveals the full multi-scale structure in a single deterministic run and works with arbitrary pairwise distance matrices.

---

## 3. Intuition & Analogy
Building a **biological family tree** (phylogeny): you pair the two most genetically similar species first, then merge closely related pairs into genera, then families, and so on until all life connects at one root. Depending on where you slice the tree horizontally, you can inspect 100 fine-grained species or 5 broad kingdoms without re-running the algorithm.

---

## 4. How It Works

```mermaid
flowchart LR
    A["Compute n x n Pairwise Distance Matrix"] --> B["Start with n Singleton Clusters"]
    B --> C["Find Closest Pair of Clusters (per Linkage Criterion)"]
    C --> D["Merge Pair & Record Merge Height in Dendrogram"]
    D --> E{"Only 1 Cluster Left?"}
    E -- "No" --> C
    E -- "Yes" --> F["Cut Dendrogram at Chosen Height for k Clusters"]
```

### Linkage Criteria (Distance Between Clusters $A$ and $B$)
- **Single Linkage:** $\min_{a \in A, b \in B} d(a, b)$ — captures elongated shapes, but suffers from **chaining** (one noisy bridge merges two distinct clusters).
- **Complete Linkage:** $\max_{a \in A, b \in B} d(a, b)$ — produces compact, tight clusters; sensitive to outliers.
- **Average Linkage (UPGMA):** $\frac{1}{|A||B|}\sum_{a \in A, b \in B} d(a, b)$ — balanced compromise.
- **Ward's Linkage (Default in `scikit-learn`):** Merges the pair minimizing the increase in total **within-cluster variance (WCSS)**; produces balanced, spherical clusters (requires Euclidean distance).

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Dendrogram** | Tree diagram recording the sequence and distance/height of cluster merges. |
| **Agglomerative** | Bottom-up merging from $n$ singletons to $1$ cluster. |
| **Divisive** | Top-down splitting from $1$ cluster to $n$ singletons. |
| **Linkage Criterion** | Rule defining distance between two sets of points (Single, Complete, Average, Ward). |
| **Chaining Effect** | Single-linkage artifact where a trail of noisy points bridges two separate clusters. |

---

## 6. Worked Example / Numerical
Cluster 4 1D points $A=1, B=2, C=6, D=9$ using **Agglomerative Clustering** with **Single** vs. **Complete** linkage.

1. **Initial Pairwise Distances:**
   - $d(A,B) = 1$, $d(A,C) = 5$, $d(A,D) = 8$, $d(B,C) = 4$, $d(B,D) = 7$, $d(C,D) = 3$.

2. **Step 1 (Merge closest pair):**
   Minimum distance is $d(A, B) = 1$. Merge $\{A, B\}$ at height **$1$**.
   Remaining clusters: $\{A, B\}$, $\{C\}$, $\{D\}$.

3. **Step 2 (Compare $\{A, B\}$ to $\{C\}$ and $\{D\}$, vs. $d(C, D) = 3$):**
   - **Single Linkage:** $d(\{A,B\}, C) = \min(5, 4) = 4$; $d(C, D) = 3$ $\rightarrow$ Merge $\{C, D\}$ at height **$3$**.
   - **Complete Linkage:** $d(\{A,B\}, C) = \max(5, 4) = 5$; $d(C, D) = 3$ $\rightarrow$ Merge $\{C, D\}$ at height **$3$**.

4. **Step 3 (Final merge of $\{A, B\}$ and $\{C, D\}$):**
   - **Single Linkage:** $\min(d(A,C), d(A,D), d(B,C), d(B,D)) = \min(5, 8, 4, 7) = \mathbf{4}$ (merge height $= 4$).
   - **Complete Linkage:** $\max(5, 8, 4, 7) = \mathbf{8}$ (merge height $= 8$).

   *(Cutting at height $3.5$ gives 2 clusters $\{A, B\}$ and $\{C, D\}$ in both, but Complete linkage separates them by a much wider merge gap.)*

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Does not require choosing $k$ beforehand; dendrogram visualizes all scales at once.
  - Deterministic (unlike random k-Means).
  - Works with any custom distance matrix (except Ward's, which needs Euclidean).
- **Disadvantages:**
  - **Poor scaling:** Naive complexity is $O(n^3)$ time ($O(n^2 \log n)$ or $O(n^2)$ with priority queues/Lance-Williams) and $O(n^2)$ memory for the distance matrix—unusable for $n > 50{,}000$.
  - **Greedy merges are irreversible:** Early bad merges cannot be undone later.
  - Cannot easily assign new unseen test points (`predict` is not native; must fit on all data or assign to nearest centroid/medoid).

---

## 8. Comparison Table
| Linkage | Formula | Cluster Shape | Outlier Sensitivity | Chaining Risk |
| :--- | :--- | :--- | :---: | :---: |
| **Single** | $\min d(a, b)$ | Elongated / arbitrary | Low (isolates singletons) | **High** |
| **Complete** | $\max d(a, b)$ | Compact / spherical | **High** | Low |
| **Average** | $\text{mean } d(a, b)$ | Moderate | Moderate | Low |
| **Ward** | $\Delta \text{WCSS}$ | Balanced spherical | Moderate | Very low |

---

## 9. Real-World Usage
- **Bioinformatics & Genomics:** Phylogenetic trees and hierarchical gene-expression heatmaps.
- **Document & Taxonomy Discovery:** Organizing small-to-medium document collections into topic hierarchies.

---

## 10. Common Misconceptions
- **"You can call `.predict(X_new)` on Agglomerative Clustering like k-Means."** False. Standard `AgglomerativeClustering` is transductive (it builds merges on the given points and has no `.predict()` method for new points).
- **"Ward's linkage works with Cosine or Manhattan distance."** False. Ward's variance-minimization formula assumes Euclidean distance.

---

## 11. Quick Revision
- Builds a nested **dendrogram** bottom-up (Agglomerative) or top-down (Divisive).
- **No need to fix $k$ upfront**—cut the dendrogram at the largest vertical gap.
- **Linkages:** Single ($\min$, chaining risk), Complete ($\max$, compact), Average, Ward ($\min \Delta\text{WCSS}$, default).
- Complexity is $O(n^2)$ memory and $O(n^2)$–$O(n^3)$ time—does **not** scale to huge $n$.
- Greedy merges cannot be undone; deterministic output.
- **1-Minute Spoken Interview Answer:** "Hierarchical clustering builds a nested tree of clusters called a dendrogram, usually bottom-up via agglomerative clustering: starting with each point as its own cluster and repeatedly merging the two closest clusters according to a linkage rule like Single, Complete, Average, or Ward's minimum-variance linkage. Its main advantages are that it is deterministic, reveals multi-scale structure without fixing $k$ upfront, and works with arbitrary distance metrics. Its main drawbacks are $O(n^2)$ memory and $O(n^2)$ to $O(n^3)$ time complexity—limiting it to smaller datasets—plus greedy merges cannot be undone and there is no native `.predict()` for unseen points."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] How do you choose the number of clusters $k$ from a dendrogram?</summary>

- **Concise Answer (2–5 sentences):** Look for the **largest vertical distance** (longest unbroken vertical lines) in the dendrogram without crossing any horizontal merge bar, and draw a horizontal cut across it. The number of vertical lines intersected by your cut equals $k$.
- **Go Deeper:** A large vertical gap means the algorithm had to jump a huge distance to merge two very dissimilar clusters, indicating a natural boundary.
- **Likely Follow-Up:** Can you also use Silhouette Score? *Answer:* Yes, evaluate Silhouette Score across different cut heights ($k = 2, 3, \dots$).
- **Common Trap:** Confusing the x-axis (sample indices) with the y-axis (merge distance/height).
</details>

<details>
<summary>2. [Basic] Compare Single, Complete, Average, and Ward linkage.</summary>

- **Concise Answer (2–5 sentences):** Single linkage uses the minimum pairwise distance and can detect non-convex shapes, but suffers from chaining. Complete linkage uses the maximum distance, yielding tight clusters but sensitive to outliers. Average linkage averages all cross-cluster pairs, and Ward's linkage merges pairs that minimize the increase in WCSS, producing balanced spherical clusters.
- **Go Deeper:** Ward's linkage is the default in `scikit-learn` because it behaves most reliably on noisy tabular data.
- **Likely Follow-Up:** Which linkage is best for concentric rings or curved shapes? *Answer:* Single linkage (though DBSCAN is usually better).
- **Common Trap:** Using Ward linkage with non-Euclidean distances.
</details>

<details>
<summary>3. [Basic] Why doesn't Hierarchical Clustering scale to 1 million rows?</summary>

- **Concise Answer (2–5 sentences):** Agglomerative clustering requires computing and storing an $n \times n$ pairwise distance matrix, which takes $O(n^2)$ memory—for $n = 1{,}000{,}000$, that's $10^{12}$ floats ($\approx 4\text{–}8\text{ TB}$ of RAM)—and $O(n^2)$ to $O(n^3)$ time.
- **Go Deeper:** For large datasets, run **k-Means** first to reduce $n$ points to e.g. $k=1{,}000$ centroids, then run Hierarchical Clustering on those centroids (or use **BIRCH**).
- **Likely Follow-Up:** What is BIRCH? *Answer:* A tree-based clustering algorithm that summarizes dense regions into Clustering Features (CF-Tree) in $O(n)$ time before hierarchical merging.
- **Common Trap:** Thinking hierarchical clustering is $O(n \log n)$ like sorting.
</details>

<details>
<summary>4. [Intermediate] What is the "chaining" problem in Single Linkage?</summary>

- **Concise Answer (2–5 sentences):** Because Single Linkage only checks the single closest pair of points between two clusters, a thin bridge of noisy intermediate points can cause two otherwise well-separated clusters to merge prematurely into one elongated chain.
- **Go Deeper:** Complete and Ward linkages resist chaining because they consider the farthest points or cluster variance.
- **Likely Follow-Up:** How does DBSCAN avoid chaining better than Single Linkage? *Answer:* DBSCAN requires *core-point density* (`MinPts` within $\epsilon$), so a single sparse noisy point cannot bridge two dense clusters.
- **Common Trap:** Assuming chaining is a bug in all hierarchical linkages rather than specific to Single Linkage.
</details>

<details>
<summary>5. [Intermediate] Compare Agglomerative vs. Divisive hierarchical clustering.</summary>

- **Concise Answer (2–5 sentences):** Agglomerative is bottom-up ($n \to 1$): it makes locally optimal greedy merges using pairwise distances in $O(n^2)$–$O(n^3)$ time. Divisive is top-down ($1 \to n$): finding the optimal split of $n$ points has $2^{n-1}-1$ possibilities, so divisive methods (like DIANA or Bisecting k-Means) use heuristics. Divisive can be better when you only need a few large top-level clusters, as it uses global structure first.
- **Go Deeper:** Bisecting k-Means (repeatedly splitting the largest/highest-SSE cluster with 2-Means) is a fast $O(n \log k)$ divisive approximation.
- **Likely Follow-Up:** Why is Agglomerative far more common in libraries? *Answer:* Exact bottom-up merging is simpler and avoids the exponential split-search problem.
- **Common Trap:** Thinking Divisive clustering is exact and faster than Agglomerative.
</details>

<details>
<summary>6. [Intermediate] How would you assign a new unseen test point to clusters found by Hierarchical Clustering?</summary>

- **Concise Answer (2–5 sentences):** Since Agglomerative Clustering has no native `.predict()`, you compute the centroids (for Ward/Average) or medoids of the resulting $k$ clusters and assign the new point to the nearest centroid/medoid—or train a supervised classifier (like kNN) on the cluster labels.
- **Go Deeper:** Be aware that if Single Linkage produced non-spherical clusters, nearest-centroid assignment will fail; 1-NN to existing cluster members preserves arbitrary shapes better.
- **Likely Follow-Up:** Why does k-Means have `.predict()` natively? *Answer:* Because k-Means explicitly parameterizes clusters by $k$ centroids.
- **Common Trap:** Assuming `AgglomerativeClustering` in `scikit-learn` supports `.predict()`.
</details>

<details>
<summary>7. [Intermediate] Explain the Cophenetic Correlation Coefficient.</summary>

- **Concise Answer (2–5 sentences):** The Cophenetic Correlation Coefficient measures how faithfully a dendrogram preserves the original pairwise distances between points. It is the Pearson correlation between the original distance matrix $d(i, j)$ and the dendrogram merge heights $t(i, j)$ at which points $i$ and $j$ first join the same cluster; values near $1.0$ indicate an accurate hierarchical fit.
- **Go Deeper:** It lets you objectively compare Single vs. Average vs. Complete linkage on the same dataset.
- **Likely Follow-Up:** Which linkage typically maximizes Cophenetic Correlation? *Answer:* Average linkage (UPGMA) often achieves the highest cophenetic correlation.
- **Common Trap:** Confusing Cophenetic Correlation with Silhouette Score (which evaluates a flat cut at a specific $k$).
</details>

<details>
<summary>8. [Advanced] What is an "inversion" in a dendrogram, and which linkages can cause it?</summary>

- **Concise Answer (2–5 sentences):** An inversion occurs when a merge happens at a *lower* height than a preceding merge, violating monotonicity ($h_{t+1} < h_t$) and causing crossed branches in the dendrogram. Single, Complete, Average, and Ward linkages are guaranteed **monotonic** (no inversions), whereas **Centroid** and **Median** linkages can produce inversions.
- **Go Deeper:** Inversions happen in Centroid linkage when merging two clusters shifts the combined centroid *closer* to a third cluster than either original centroid was.
- **Likely Follow-Up:** Why are inversions undesirable? *Answer:* A horizontal cut at a given height no longer defines a clean, unambiguous partition.
- **Common Trap:** Thinking all linkage methods produce strictly non-decreasing merge heights.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Given 3 clusters $C_1 = \{0\}$, $C_2 = \{2\}$, $C_3 = \{7\}$ on a 1D line, compute Single and Complete linkage distances between $\{0, 2\}$ and $\{7\}$.
- **Solution:** Single: $\min(|0-7|, |2-7|) = 5$. Complete: $\max(|0-7|, |2-7|) = 7$.

**Problem 2:** If $n = 20{,}000$ samples and each float64 distance takes 8 bytes, how much RAM does the full $n \times n$ distance matrix require?
- **Solution:** $20{,}000^2 \times 8\text{ bytes} = 3.2 \times 10^9\text{ bytes} \approx \mathbf{3.2\text{ GB}}$ (or $\approx 1.6\text{ GB}$ storing only the upper triangle).

---

## 14. Further Reading
- [Scikit-Learn Hierarchical Clustering Documentation](https://scikit-learn.org/stable/modules/clustering.html#hierarchical-clustering)
- [SciPy `scipy.cluster.hierarchy` Reference](https://docs.scipy.org/doc/scipy/reference/cluster.hierarchy.html)

---
**Navigation:** [Previous: k-Means Clustering](./00-k-means.md) | [Module Index](./README.md) | [Next: DBSCAN](./02-dbscan.md)

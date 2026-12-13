# k-Means Clustering

> **Summary:** A centroid-based unsupervised clustering algorithm that partitions $n$ data points into $k$ spherical clusters by iteratively assigning points to their nearest centroid and updating centroids to the cluster mean to minimize Within-Cluster Sum of Squares (WCSS).

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Beginner |
| **Prerequisites** | [ML Foundations](../00-foundations/README.md) |
| **Interview Importance** | Editorial judgement: Core |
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
k-Means is a **hard-assignment** partitioning algorithm that groups unlabeled data into $k$ clusters $\{C_1, \dots, C_k\}$ by minimizing the **Within-Cluster Sum of Squares (WCSS / Inertia)**:

$$\min_{C_1, \dots, C_k} \sum_{j=1}^k \sum_{\mathbf{x}_i \in C_j} \|\mathbf{x}_i - \boldsymbol{\mu}_j\|_2^2$$

where $\boldsymbol{\mu}_j = \frac{1}{|C_j|}\sum_{\mathbf{x}_i \in C_j} \mathbf{x}_i$ is the centroid (mean) of cluster $j$.

---

## 2. Why It Exists
Unlabeled datasets often contain natural groupings (customer segments, image colors, document topics) without predefined labels. k-Means provides an $O(n \cdot k \cdot d \cdot \text{iters})$ scalable method to discover compact clusters and represent each group by a single prototype centroid.

---

## 3. Intuition & Analogy
Imagine placing $k$ post offices in a city so that every resident's squared walking distance to their nearest post office is minimized. First you drop $k$ pins on the map; each resident walks to the closest pin (assignment step), and then you move each post office to the exact center of gravity of the residents who chose it (update step). Repeating this until no resident switches post offices settles into a local optimum.

---

## 4. How It Works

```mermaid
flowchart LR
    A["Scale Features & Choose k"] --> B["Initialize k Centroids (k-Means++)"]
    B --> C["Assignment Step: Assign Each Point to Nearest Centroid"]
    C --> D["Update Step: Recompute Centroids as Cluster Means"]
    D --> E{"Centroids Converged or Max Iters?"}
    E -- "No" --> C
    E -- "Yes" --> F["Final k Clusters & Inertia"]
```

### Step-by-Step Mechanics (Lloyd's Algorithm)
1. **Scale Features:** Standardize features so large-magnitude columns don't dominate Euclidean distance.
2. **Initialize Centroids (k-Means++):** Pick the first centroid uniformly at random; pick each subsequent centroid with probability proportional to $D(\mathbf{x})^2$ (squared distance to the closest existing centroid), spreading initial centroids apart.
3. **Assignment Step:** Assign each point $\mathbf{x}_i$ to cluster $j^* = \arg\min_j \|\mathbf{x}_i - \boldsymbol{\mu}_j\|_2^2$.
4. **Update Step:** Recompute each centroid $\boldsymbol{\mu}_j = \frac{1}{|C_j|}\sum_{\mathbf{x}_i \in C_j} \mathbf{x}_i$.
5. **Repeat** Steps 3–4 until assignments stop changing (guaranteed to converge in finite steps because WCSS decreases monotonically, though only to a **local** minimum).
6. **Choosing $k$:** Use the **Elbow Method** (plot WCSS vs. $k$ and look for diminishing returns) and **Silhouette Score** ($\frac{b - a}{\max(a, b)} \in [-1, 1]$).

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Centroid ($\boldsymbol{\mu}_j$)** | Arithmetic mean vector of all points assigned to cluster $j$ (need not be an actual data point). |
| **WCSS / Inertia** | Sum of squared Euclidean distances from each point to its assigned centroid. |
| **k-Means++** | Smart initialization spreading centroids proportionally to $D(\mathbf{x})^2$ to avoid poor local minima. |
| **Elbow Method** | Heuristic plotting Inertia vs. $k$ to find the bend where adding clusters yields diminishing returns. |
| **Silhouette Score** | Cluster quality metric $\frac{b - a}{\max(a, b)}$ comparing intra-cluster distance $a$ to nearest-other-cluster distance $b$. |

---

## 6. Worked Example / Numerical
Cluster 4 points $A(1,1), B(2,1), C(4,3), D(5,4)$ into $k = 2$ clusters with initial centroids $\boldsymbol{\mu}_1 = (1,1)$ and $\boldsymbol{\mu}_2 = (5,4)$.

1. **Iteration 1 — Assignment Step (Squared Euclidean Distance):**
   - $A(1,1)$: $d^2(\boldsymbol{\mu}_1) = 0$, $d^2(\boldsymbol{\mu}_2) = 16 + 9 = 25 \rightarrow$ **Cluster 1**
   - $B(2,1)$: $d^2(\boldsymbol{\mu}_1) = 1$, $d^2(\boldsymbol{\mu}_2) = 9 + 9 = 18 \rightarrow$ **Cluster 1**
   - $C(4,3)$: $d^2(\boldsymbol{\mu}_1) = 9 + 4 = 13$, $d^2(\boldsymbol{\mu}_2) = 1 + 1 = 2 \rightarrow$ **Cluster 2**
   - $D(5,4)$: $d^2(\boldsymbol{\mu}_1) = 16 + 9 = 25$, $d^2(\boldsymbol{\mu}_2) = 0 \rightarrow$ **Cluster 2**

2. **Iteration 1 — Update Step (New Centroids):**
   - $\boldsymbol{\mu}_1' = \left(\frac{1+2}{2}, \frac{1+1}{2}\right) = \mathbf{(1.5, 1.0)}$
   - $\boldsymbol{\mu}_2' = \left(\frac{4+5}{2}, \frac{3+4}{2}\right) = \mathbf{(4.5, 3.5)}$

3. **Iteration 2 — Check Assignments & WCSS:**
   Assignments stay $\{A, B\}$ and $\{C, D\}$ (converged!).
   $$\text{WCSS} = \left[(0.5^2 + 0) + (0.5^2 + 0)\right] + \left[(0.5^2 + 0.5^2) + (0.5^2 + 0.5^2)\right] = 0.5 + 1.0 = \mathbf{1.5}$$

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Simple, fast, and scales linearly $O(nkdi)$ to large datasets (and even faster with Mini-Batch k-Means).
  - Guaranteed to converge.
- **Disadvantages:**
  - Must specify $k$ in advance.
  - Assumes **spherical, equal-sized, equal-density** clusters (fails on concentric rings, crescents, or elongated ellipses).
  - Sensitive to outliers (means get pulled) and initialization (mitigated by k-Means++ and `n_init`).
  - **Requires feature scaling.**

---

## 8. Comparison Table
| Aspect | k-Means | DBSCAN | GMM | Hierarchical |
| :--- | :--- | :--- | :--- | :--- |
| **Must Specify $k$?** | Yes | No ($\epsilon$, `MinPts`) | Yes ($K$) | Optional (cut tree) |
| **Cluster Shape** | Spherical (equal var) | Arbitrary (non-convex) | Elliptical (covariance) | Depends on linkage |
| **Handles Outliers/Noise?** | Poor (forces into cluster) | **Yes (marks as `-1`)** | Moderate (low prob) | Poor |
| **Assignment Type** | Hard | Hard + Noise | **Soft (probabilities)** | Hard (dendrogram) |
| **Time Complexity** | $O(nkdi)$ (fast) | $O(n \log n)$–$O(n^2)$ | $O(nKd^2 i)$ | $O(n^2)$–$O(n^3)$ |

---

## 9. Real-World Usage
- **Customer & User Segmentation:** Grouping users by RFM (Recency, Frequency, Monetary) behavior.
- **Vector Quantization & Color Compression:** Reducing 24-bit RGB images to $k$ palette colors.
- **Coarse Indexing in Vector Search (IVF):** Partitioning embedding space into $k$ Voronoi cells for fast ANN retrieval.

---

## 10. Common Misconceptions
- **"k-Means finds the global minimum of WCSS."** False. Finding the global optimum is NP-hard; Lloyd's algorithm converges to a **local** minimum, which is why k-Means++ and multiple random restarts (`n_init=10`) are used.
- **"Lower WCSS / Inertia always means a better $k$."** False. WCSS strictly decreases as $k$ increases, reaching $0$ at $k = n$ (one cluster per point).
- **"k-Means works with categorical data using one-hot encoding + Euclidean distance."** Poor practice for high-cardinality categories; use **k-Modes** or **k-Prototypes** instead.

---

## 11. Quick Revision
- Minimizes Within-Cluster Sum of Squares (WCSS) via alternating Assignment and Update steps.
- **Always scale features** before running k-Means.
- Use **k-Means++** initialization + multiple runs (`n_init`) to avoid bad local minima.
- Choose $k$ using **Elbow Method** (WCSS), **Silhouette Score**, or downstream business utility.
- Fails on non-spherical shapes, varying cluster sizes/densities, and heavy outliers (use DBSCAN or GMM instead).
- **1-Minute Spoken Interview Answer:** "k-Means is an iterative clustering algorithm that partitions $n$ points into $k$ clusters by minimizing the within-cluster sum of squared distances to each cluster's mean centroid. After scaling features and initializing centroids with k-Means++, Lloyd's algorithm alternates between assigning each point to its nearest centroid and recomputing centroids as the cluster means until convergence. It is fast and scales linearly to large datasets, but you must choose $k$ upfront using the Elbow method or Silhouette score, it only converges to a local optimum, and it assumes spherical, equal-variance clusters—making it sensitive to outliers and non-convex shapes."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Walk through Lloyd's algorithm for k-Means and explain why it is guaranteed to converge.</summary>

- **Concise Answer (2–5 sentences):** Lloyd's algorithm initializes $k$ centroids, then alternates between (1) assigning each point to its closest centroid and (2) updating each centroid to the mean of its assigned points. Both steps strictly decrease (or keep unchanged) the WCSS objective, and since there are only a finite number of possible partitions of $n$ points into $k$ clusters, the algorithm must converge in finite steps.
- **Go Deeper:** Convergence is to a **local** minimum, not necessarily the global minimum.
- **Likely Follow-Up:** Why does updating the centroid to the *mean* minimize WCSS? *Answer:* Setting $\frac{\partial}{\partial \boldsymbol{\mu}_j}\sum \|\mathbf{x}_i - \boldsymbol{\mu}_j\|^2 = 0$ gives $\boldsymbol{\mu}_j = \frac{1}{|C_j|}\sum \mathbf{x}_i$.
- **Common Trap:** Claiming k-Means converges to the *global* optimum.
</details>

<details>
<summary>2. [Basic] How does k-Means++ improve over random centroid initialization?</summary>

- **Concise Answer (2–5 sentences):** Random initialization can place two centroids close together in the same dense region, trapping k-Means in a poor local minimum. k-Means++ picks the first centroid randomly, then chooses each next centroid with probability proportional to $D(\mathbf{x})^2$ (its squared distance to the nearest already-chosen centroid), spreading initial centroids across the data.
- **Go Deeper:** k-Means++ guarantees an $O(\log k)$-competitive approximation to the optimal WCSS in expectation.
- **Likely Follow-Up:** Does k-Means++ make k-Means deterministic? *Answer:* No, it's still randomized, so we still run multiple restarts (`n_init`).
- **Common Trap:** Thinking k-Means++ deterministically picks the farthest point every time (it samples *probabilistically* proportional to $D^2$ to avoid picking isolated outliers).
</details>

<details>
<summary>3. [Basic] How do you choose the number of clusters $k$?</summary>

- **Concise Answer (2–5 sentences):** Use the **Elbow Method** (plot WCSS vs. $k$ and look for the inflection point where marginal improvement drops), **Silhouette Score** (maximize average $\frac{b-a}{\max(a,b)}$ across $k$), and **Gap Statistic**, alongside domain constraints (e.g., how many customer segments marketing can actually target).
- **Go Deeper:** Unlike WCSS, Silhouette Score penalizes over-splitting because splitting a tight cluster shrinks $b$ (distance to nearest neighbor cluster).
- **Likely Follow-Up:** Why can't you just pick the $k$ with the lowest WCSS? *Answer:* WCSS monotonically decreases to $0$ when $k = n$.
- **Common Trap:** Relying solely on the Elbow Method when the curve is smooth with no clear elbow.
</details>

<details>
<summary>4. [Intermediate] When does k-Means fail, and what alternatives would you use?</summary>

- **Concise Answer (2–5 sentences):** k-Means fails on **non-spherical shapes** (crescents, concentric rings), clusters of **widely varying sizes or densities**, **outliers** (which pull centroids), and **high-dimensional sparse data** (curse of dimensionality). Use **DBSCAN/HDBSCAN** for arbitrary shapes and noise, **GMM** for elliptical/overlapping clusters, or **Spherical k-Means / Cosine** for normalized text embeddings.
- **Go Deeper:** Because k-Means uses Euclidean distance to centroids, its decision boundaries are always piecewise linear **Voronoi cells**.
- **Likely Follow-Up:** What happens if one cluster has 1,000 points and another has 10 points nearby? *Answer:* k-Means tends to split the large cluster in half rather than isolating the small one.
- **Common Trap:** Thinking increasing `n_init` fixes non-spherical cluster failures.
</details>

<details>
<summary>5. [Intermediate] Compare k-Means vs. k-Medoids (PAM).</summary>

- **Concise Answer (2–5 sentences):** k-Means represents each cluster by its **mean** (centroid, which may not be a real data point) and minimizes squared $L_2$ distance, making it sensitive to outliers. k-Medoids represents each cluster by an actual data point (**medoid**) and can minimize *any* arbitrary distance/dissimilarity metric (e.g., $L_1$, Jaccard, edit distance), making it much more robust to outliers at the cost of $O(n^2)$ computation.
- **Go Deeper:** k-Medoids is ideal when cluster representatives must be real items (e.g., picking representative products or locations).
- **Likely Follow-Up:** Why can't k-Means simply use Manhattan ($L_1$) distance with means? *Answer:* The mean minimizes squared $L_2$ error; the **median** minimizes $L_1$ error (k-Medians).
- **Common Trap:** Using `k-Means` with custom non-Euclidean distances without realizing the mean update step no longer minimizes the objective.
</details>

<details>
<summary>6. [Intermediate] How does Mini-Batch k-Means scale to millions of rows?</summary>

- **Concise Answer (2–5 sentences):** Instead of scanning all $n$ points on every iteration, Mini-Batch k-Means samples a small random batch (e.g., 1,024 points) per step, assigns them to nearest centroids, and updates centroids using a decaying learning rate (moving average). This slashes memory and computation per step, converging orders of magnitude faster with only a tiny WCSS penalty.
- **Go Deeper:** It also enables streaming/online updates when data arrives continuously.
- **Likely Follow-Up:** Does Mini-Batch k-Means converge to the exact same centroids? *Answer:* Slightly noisier, usually within 1–3% WCSS of full-batch k-Means.
- **Common Trap:** Using full-batch Lloyd's algorithm on 50M rows when Mini-Batch k-Means is available.
</details>

<details>
<summary>7. [Intermediate] Why is feature scaling critical for k-Means, and can PCA help before k-Means?</summary>

- **Concise Answer (2–5 sentences):** k-Means uses isotropic Euclidean distance, so a feature with range $[0, 10^6]$ completely dominates one in $[0, 1]$, effectively clustering on only the large-scale feature. Standardizing features gives each equal weight. Applying **PCA** before k-Means reduces noise and dimensionality (mitigating the curse of dimensionality) while preserving top variance directions, often yielding cleaner, faster clusters.
- **Go Deeper:** Interestingly, Ding & He (2004) showed that the continuous relaxation of the k-Means objective is directly spanned by the top $k-1$ principal components.
- **Likely Follow-Up:** Should you apply k-Means on *unscaled* PCA components? *Answer:* Standardize *before* PCA; after PCA, keeping raw PC scores preserves variance weighting, whereas whitening equalizes variance across PCs.
- **Common Trap:** Running PCA on unscaled features before k-Means.
</details>

<details>
<summary>8. [Advanced] What is the relationship between k-Means and Expectation-Maximization (EM) for Gaussian Mixture Models?</summary>

- **Concise Answer (2–5 sentences):** k-Means is a special, limiting case of GMM-EM where (1) all mixture components share an isotropic covariance $\sigma^2 \mathbf{I}$, (2) equal mixing weights $\pi_j = 1/k$ are assumed, and (3) $\sigma^2 \to 0$. In that limit, soft E-step responsibilities $r_{ij}$ harden to $0/1$ indicator assignments (nearest centroid), and the M-step reduces to computing cluster means.
- **Go Deeper:** This explains why k-Means fails on elliptical or unequal-variance clusters—it implicitly assumes equal spherical covariances.
- **Likely Follow-Up:** What happens in GMM-EM if you don't let $\sigma^2 \to 0$? *Answer:* Points near boundaries get soft fractional responsibilities across multiple clusters.
- **Common Trap:** Treating k-Means and GMM as completely unrelated algorithms.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Given 1D points $\{2, 4, 10, 12\}$ and initial centroids $\mu_1 = 3, \mu_2 = 11$, run one iteration of k-Means and compute WCSS.
- **Solution:** Assignments: $\{2, 4\} \to C_1$, $\{10, 12\} \to C_2$. New centroids: $\mu_1 = 3$, $\mu_2 = 11$ (already converged!). $\text{WCSS} = (2-3)^2 + (4-3)^2 + (10-11)^2 + (12-11)^2 = 1 + 1 + 1 + 1 = 4$.

**Problem 2:** A point has intra-cluster average distance $a = 0.2$ and nearest-other-cluster average distance $b = 0.8$. Compute its Silhouette Score.
- **Solution:** $s = \frac{0.8 - 0.2}{\max(0.2, 0.8)} = \frac{0.6}{0.8} = 0.75$ (well-clustered).

---

## 14. Further Reading
- [Scikit-Learn KMeans Documentation](https://scikit-learn.org/stable/modules/clustering.html#k-means)
- [Arthur & Vassilvitskii (2007) — k-means++: The Advantages of Careful Seeding](https://theory.stanford.edu/~sergei/papers/kMeansPP-soda.pdf)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Hierarchical Clustering](./01-hierarchical-clustering.md)

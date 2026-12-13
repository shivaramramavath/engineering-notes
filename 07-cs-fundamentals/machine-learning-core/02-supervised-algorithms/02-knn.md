# k-Nearest Neighbors (kNN)

> **Summary:** A non-parametric, instance-based (lazy) supervised algorithm that predicts a query point's label or value from the majority vote or average of its $k$ closest training examples in feature space.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Beginner |
| **Prerequisites** | [Logistic Regression](./01-logistic-regression.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 15–20 min |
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
k-Nearest Neighbors (kNN) is a **non-parametric, lazy learning** algorithm used for both classification and regression. Instead of learning a global parameter vector $\mathbf{w}$ during training, kNN stores the entire training dataset and defers all computation until inference time, when it finds the $k$ nearest training points to a query $\mathbf{x}_q$ under a chosen distance metric.

---

## 2. Why It Exists
Many real-world decision boundaries are highly irregular, multi-modal, or non-linear, making global linear models underfit. kNN provides a simple, assumption-free way to capture arbitrarily complex local patterns whenever nearby points in feature space share similar labels.

---

## 3. Intuition & Analogy
"Tell me who your 5 closest friends are, and I'll tell you who you are." If you move into a new neighborhood and want to guess a house's price or a resident's favorite sports team, looking at the $k$ nearest houses on the block gives a strong local estimate without needing a city-wide formula.

---

## 4. How It Works

```mermaid
flowchart LR
    A["Store Training Data (X, y)"] --> B["Receive Query Point x_q"]
    B --> C["Compute Distance from x_q to All Training Points"]
    C --> D["Select Top-k Closest Neighbors"]
    D --> E{"Task Type?"}
    E -- "Classification" --> F["Majority Vote (or Distance-Weighted Vote)"]
    E -- "Regression" --> G["Mean (or Distance-Weighted Mean) of y"]
```

### Step-by-Step Mechanics
1. **Training ($O(1)$ or $O(n d)$ indexing):** Store the scaled training dataset $(\mathbf{X}, \mathbf{y})$ (optionally building a KD-Tree or Ball-Tree).
2. **Distance Calculation:** For query $\mathbf{x}_q$, compute distance $d(\mathbf{x}_q, \mathbf{x}_i)$ to training samples:
   - **Euclidean ($L_2$):** $\sqrt{\sum_{j=1}^d (x_{qj} - x_{ij})^2}$
   - **Manhattan ($L_1$):** $\sum_{j=1}^d |x_{qj} - x_{ij}|$
   - **Minkowski ($L_p$):** $\left(\sum_{j=1}^d |x_{qj} - x_{ij}|^p\right)^{1/p}$
3. **Neighbor Selection:** Pick the $k$ points with smallest distance.
4. **Aggregation:**
   - **Classification:** Majority vote (use odd $k$ for binary tasks to avoid ties, or weight votes by $1/d_i$).
   - **Regression:** Average (or distance-weighted average) of the $k$ neighbors' targets.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Lazy Learner** | Algorithm that does minimal work at training time and defers computation to prediction time. |
| **Non-Parametric** | Model with no fixed-size parameter vector; capacity grows with training data size $n$. |
| **Hyperparameter $k$** | Number of nearest neighbors consulted; controls the bias-variance trade-off. |
| **Curse of Dimensionality** | Phenomenon in high dimensions ($d \gg 1$) where distances between all points converge and neighborhoods become sparse. |
| **KD-Tree / Ball-Tree** | Spatial index structures that speed up exact nearest-neighbor search in low-to-moderate dimensions. |
| **Distance-Weighted kNN** | Variant weighting each neighbor's vote by $1 / (d_i + \epsilon)$ so closer neighbors matter more. |

---

## 6. Worked Example / Numerical
Classify query point $Q = (3, 4)$ using $k = 3$ and Euclidean distance on the following 5 points:

| Point | $(x_1, x_2)$ | Class | Distance to $Q(3, 4)$ |
| :--- | :---: | :---: | :--- |
| $A$ | $(1, 2)$ | Red | $\sqrt{(3-1)^2 + (4-2)^2} = \sqrt{8} \approx 2.83$ |
| $B$ | $(2, 5)$ | Blue | $\sqrt{(3-2)^2 + (4-5)^2} = \sqrt{2} \approx 1.41$ |
| $C$ | $(4, 4)$ | Blue | $\sqrt{(3-4)^2 + (4-4)^2} = \sqrt{1} = 1.00$ |
| $D$ | $(6, 5)$ | Red | $\sqrt{(3-6)^2 + (4-5)^2} = \sqrt{10} \approx 3.16$ |
| $E$ | $(3, 2)$ | Red | $\sqrt{(3-3)^2 + (4-2)^2} = \sqrt{4} = 2.00$ |

1. **Sort by Distance:** $C (1.00, \text{Blue})$, $B (1.41, \text{Blue})$, $E (2.00, \text{Red})$, $A (2.83, \text{Red})$, $D (3.16, \text{Red})$.
2. **Select $k = 3$ Nearest:** $\{C, B, E\}$.
3. **Majority Vote:** 2 Blue ($C, B$), 1 Red ($E$) $\rightarrow$ Predict **Blue**.
   *(Notice if $k = 5$, Red wins 3 to 2—showing how $k$ changes the prediction.)*

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Zero training time; trivially adapts to new training points.
  - Naturally handles multiclass problems and arbitrary non-linear boundaries.
  - Only two main hyperparameters: $k$ and the distance metric.
- **Disadvantages:**
  - Slow $O(nd)$ brute-force inference and high $O(nd)$ memory footprint.
  - **Mandatory feature scaling:** features with larger numeric ranges dominate Euclidean distance.
  - Degrades rapidly in high dimensions (Curse of Dimensionality) and with irrelevant/noisy features.
- **Trade-Offs (Choosing $k$):**
  - **Small $k$ (e.g., $k=1$):** Low bias, **high variance** (overfits noise, jagged boundary).
  - **Large $k$ (e.g., $k=n$):** **High bias**, low variance (underfits, approaches global majority class).

---

## 8. Comparison Table
| Aspect | kNN | Decision Tree | Logistic Regression |
| :--- | :--- | :--- | :--- |
| **Model Type** | Non-parametric, lazy | Non-parametric, eager | Parametric, eager |
| **Training Time** | $O(1)$ (or $O(nd \log n)$ tree) | $O(nd \log n)$ | $O(\text{epochs} \cdot nd)$ |
| **Inference Time** | $O(nd)$ brute-force | $O(\text{depth})$ | $O(d)$ |
| **Feature Scaling Needed?** | **Yes (critical)** | No | Yes (for GD/regularization) |
| **High-Dimensional Data** | Poor (Curse of Dim.) | Moderate | Good (with regularization) |

---

## 9. Real-World Usage
- **Similarity Search & Recommendations:** Finding similar items/users via Approximate Nearest Neighbors (ANN) like FAISS or HNSW in embedding spaces.
- **Missing Value Imputation:** `KNNImputer` fills missing tabular values using the $k$ most similar complete rows.
- **Small-Scale Anomaly/Pattern Recognition:** Low-dimensional sensor or geospatial classification.

---

## 10. Common Misconceptions
- **"kNN has no training phase, so it's always faster than parametric models."** False. Training is $O(1)$, but *prediction* is $O(nd)$, which is far too slow for real-time low-latency serving on large datasets without ANN indexing.
- **"KD-Trees always make kNN fast."** False. KD-Trees degrade back to $O(nd)$ brute-force scan when $d \gtrsim 20$ due to the curse of dimensionality.
- **"kNN doesn't overfit because it has no weights."** False. $k=1$ achieves 0% training error by memorizing every noisy point—classic overfitting (high variance).

---

## 11. Quick Revision
- Non-parametric, lazy learner: memorizes training data and computes distances at query time.
- **Always scale features** (StandardScaler or MinMaxScaler) before running kNN.
- Small $k$ $\rightarrow$ low bias, high variance (overfitting); large $k$ $\rightarrow$ high bias, low variance (underfitting).
- Select optimal $k$ via cross-validation; use odd $k$ in binary classification to avoid ties.
- Curse of dimensionality makes Euclidean distances between points nearly indistinguishable as $d$ grows; use PCA/feature selection or cosine similarity + ANN.
- **1-Minute Spoken Interview Answer:** "k-Nearest Neighbors is a non-parametric, lazy learning algorithm that classifies or predicts a query point based on the majority vote or average of its $k$ closest training points. It requires essentially no training time and can model arbitrary non-linear boundaries, but inference is $O(nd)$ and memory-heavy. Two critical gotchas are that features must be scaled so large-magnitude features don't dominate distances, and performance degrades in high dimensions due to the curse of dimensionality. Small $k$ gives high variance and overfits noise, while large $k$ gives high bias and smooths the boundary, so we tune $k$ via cross-validation."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is feature scaling mandatory for kNN?</summary>

- **Concise Answer (2–5 sentences):** kNN relies on geometric distances like Euclidean distance. If one feature ranges from $0$ to $100{,}000$ (e.g., salary) and another ranges from $0$ to $1$ (e.g., credit utilization), differences in salary will completely dominate the distance calculation, effectively ignoring the other feature.
- **Go Deeper:** Standardization (z-score) or Min-Max scaling puts all features on a comparable scale.
- **Likely Follow-Up:** When might you *not* want to scale features equally? *Answer:* When domain knowledge dictates certain features are more important, or when all features are already in identical units (e.g., pixel intensities $0$–$255$).
- **Common Trap:** Confusing kNN with Decision Trees, which are scale-invariant.
</details>

<details>
<summary>2. [Basic] How does $k$ affect the bias-variance trade-off in kNN?</summary>

- **Concise Answer (2–5 sentences):** A small $k$ (like $k=1$) creates complex, jagged decision boundaries that fit training noise—giving low bias and high variance (overfitting). Increasing $k$ averages over more neighbors, smoothing the boundary—reducing variance at the cost of higher bias (underfitting).
- **Go Deeper:** In the extreme $k=n$, the model always predicts the global majority class (maximum bias, minimum variance).
- **Likely Follow-Up:** How do you choose $k$ in practice? *Answer:* Sweep $k$ (e.g., $1$ to $\sqrt{n}$) using k-fold cross-validation and pick the $k$ with lowest validation error.
- **Common Trap:** Reversing bias and variance (thinking large $k$ overfits).
</details>

<details>
<summary>3. [Basic] What is the difference between Euclidean, Manhattan, and Cosine distance in kNN?</summary>

- **Concise Answer (2–5 sentences):** Euclidean ($L_2$) measures straight-line distance and is sensitive to large differences in any single coordinate. Manhattan ($L_1$) sums absolute differences along axes and is often more robust in higher dimensions or with outliers. Cosine distance ($1 - \cos\theta$) measures angle rather than magnitude, making it ideal for sparse text/TF-IDF vectors or embeddings.
- **Go Deeper:** On $L_2$-normalized vectors, ordering by Euclidean distance is mathematically identical to ordering by Cosine distance because $\|\mathbf{u}-\mathbf{v}\|_2^2 = 2(1 - \mathbf{u}^\top \mathbf{v})$.
- **Likely Follow-Up:** Why is $L_1$ preferred over $L_2$ in high dimensions? *Answer:* $L_2$ squares differences, exaggerating the ratio between nearest and farthest points less cleanly than $L_1$ (Aggarwal et al., 2001).
- **Common Trap:** Using Euclidean distance on unnormalized text/document vectors of varying lengths.
</details>

<details>
<summary>4. [Intermediate] How does the Curse of Dimensionality hurt kNN?</summary>

- **Concise Answer (2–5 sentences):** As dimensionality $d$ increases, the volume of space grows exponentially, so training points become sparse. The distance to the nearest neighbor approaches the distance to the farthest neighbor, making "nearest" neighbors no longer meaningfully local.
- **Go Deeper:** To maintain the same density of neighbors in $d$ dimensions, sample size $n$ must grow exponentially with $d$.
- **Likely Follow-Up:** How do you mitigate this? *Answer:* Apply dimensionality reduction (PCA, UMAP), feature selection, or switch to a parametric/tree-based model.
- **Common Trap:** Thinking adding more features always helps kNN find better neighbors.
</details>

<details>
<summary>5. [Intermediate] How can you speed up kNN inference in production?</summary>

- **Concise Answer (2–5 sentences):** For low-dimensional data ($d < 20$), use exact spatial trees like **KD-Trees** or **Ball-Trees** to achieve $O(d \log n)$ average query time. For high-dimensional embeddings, use **Approximate Nearest Neighbors (ANN)** algorithms like **HNSW**, **IVF-PQ** (FAISS), or **LSH**, which trade tiny recall loss for millisecond latency.
- **Go Deeper:** You can also reduce $n$ via prototype selection / condensed nearest neighbors, or reduce $d$ via PCA.
- **Likely Follow-Up:** Why do KD-Trees fail in 500 dimensions? *Answer:* Query hyperspheres intersect almost all axis-aligned bounding boxes, forcing backtracking across nearly the entire dataset.
- **Common Trap:** Claiming KD-Trees give $O(\log n)$ time regardless of $d$.
</details>

<details>
<summary>6. [Intermediate] How does kNN handle imbalanced datasets?</summary>

- **Concise Answer (2–5 sentences):** Standard majority-vote kNN is biased toward the majority class because majority points densely populate the space and outvote minority points. You can mitigate this using **distance-weighted voting** ($1/d_i$), lowering $k$, resampling (SMOTE/undersampling), or adjusting the vote threshold.
- **Go Deeper:** Distance weighting helps when a query is very close to a minority sample, preventing several slightly farther majority samples from outvoting it.
- **Likely Follow-Up:** Does oversampling (duplicating minority points) change $1$-NN? *Answer:* No, duplicating an existing point at the exact same location does not change the nearest neighbor for $k=1$, though it affects $k > 1$.
- **Common Trap:** Using large $k$ on imbalanced data without weighting, which wipes out minority-class predictions.
</details>

<details>
<summary>7. [Intermediate] How does kNN handle missing values or categorical features?</summary>

- **Concise Answer (2–5 sentences):** Standard Euclidean kNN cannot handle missing values or raw categorical strings directly. Categorical features must be encoded (one-hot for low cardinality, or Gower distance for mixed types), and missing values must be imputed beforehand (or handled via custom pairwise distances over non-missing dimensions).
- **Go Deeper:** One-hot encoding high-cardinality categoricals inflates $d$ and makes vectors sparse, worsening the curse of dimensionality.
- **Likely Follow-Up:** What is Gower distance? *Answer:* A metric that computes normalized $L_1$ for numeric features and exact match ($0$ or $1$) for categorical features, averaging across valid pairs.
- **Common Trap:** Label-encoding unordered categories ($0, 1, 2$) and feeding them into Euclidean kNN, which invents fake ordinal distances.
</details>

<details>
<summary>8. [Advanced] What is the asymptotic error guarantee of 1-NN compared to the Bayes Optimal Classifier?</summary>

- **Concise Answer (2–5 sentences):** Cover and Hart (1967) proved that as $n \to \infty$, the error rate of the $1$-NN classifier is bounded above by $2R^*(1 - R^*) \le 2R^*$, where $R^*$ is the Bayes optimal error rate. That means even the simplest $1$-NN rule has at most twice the error of the theoretical best possible classifier given infinite data.
- **Go Deeper:** For $k$-NN where $k \to \infty$ and $k/n \to 0$, the error rate converges to the Bayes optimal rate $R^*$ itself.
- **Likely Follow-Up:** Why doesn't this hold in practice? *Answer:* Real datasets are finite ($n$ is limited), especially in high dimensions where $k/n \to 0$ with local neighborhoods is unattainable.
- **Common Trap:** Thinking $1$-NN is always terrible because it has high variance on finite noisy data, forgetting its strong asymptotic bound.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Given points $A(0,0)$ [Class 0], $B(1,0)$ [Class 0], $C(0,3)$ [Class 1], $D(3,3)$ [Class 1], classify $Q(1,2)$ with $k=3$ using Manhattan distance.
- **Solution:**
  - $d_1(Q, A) = |1-0| + |2-0| = 3$ (Class 0)
  - $d_1(Q, B) = |1-1| + |2-0| = 2$ (Class 0)
  - $d_1(Q, C) = |1-0| + |2-3| = 2$ (Class 1)
  - $d_1(Q, D) = |1-3| + |2-3| = 3$ (Class 1)
  - Closest 2 are $B$ (0) and $C$ (1) at distance 2; $A$ (0) and $D$ (1) tie at distance 3! With $k=3$, there is a tie between $A$ and $D$, demonstrating why tie-breaking or distance weighting matters.

**Problem 2:** Using the same points and $Q(1,2)$, predict a regression target if $y_A=10, y_B=12, y_C=20, y_D=24$ with $k=2$ (closest are $B$ and $C$).
- **Solution:** Simple average $= \frac{12 + 20}{2} = 16$.

---

## 14. Further Reading
- [Scikit-Learn Nearest Neighbors Documentation](https://scikit-learn.org/stable/modules/neighbors.html)
- [FAISS — Billion-Scale Similarity Search (Meta AI)](https://github.com/facebookresearch/faiss)
- [Elements of Statistical Learning — Chapter 13: Prototype Methods & Nearest-Neighbors](https://hastie.su.domains/ElemStatLearn/)

---
**Navigation:** [Previous: Logistic Regression](./01-logistic-regression.md) | [Module Index](./README.md) | [Next: Naive Bayes](./03-naive-bayes.md)

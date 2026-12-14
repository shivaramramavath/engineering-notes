# k-Nearest Neighbors Classifier (Model Card)

> A non-parametric, instance-based classifier that assigns the majority (or distance-weighted) class among the $k$ closest training points in feature space.

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Classification — Instance-Based) |
| **Level** | Beginner |
| **Prerequisites** | [`../02-preprocessing-toolkit/05-scaling-and-transforms.md`](../02-preprocessing-toolkit/05-scaling-and-transforms.md) |
| **Time to Read** | 12–18 minutes |
| **Status** | Complete (verified against `scikit-learn 1.9.1`) |
| **Library Baseline** | `scikit-learn 1.9.1` (`sklearn.neighbors.KNeighborsClassifier`) |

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
- **Core Idea:** k-NN performs **lazy learning**: it stores the training set at fit time and makes predictions locally at query time by finding the $k$ nearest training samples under a distance metric $d(\mathbf{x}, \mathbf{x}_i)$ (default Euclidean, $p=2$) and taking a majority or inverse-distance-weighted vote:
  $$\hat{p}(y = c \mid \mathbf{x}) = \frac{\sum_{i \in \mathcal{N}_k(\mathbf{x})} w_i \mathbb{I}(y_i = c)}{\sum_{i \in \mathcal{N}_k(\mathbf{x})} w_i}, \quad w_i = 1 \text{ or } \frac{1}{d(\mathbf{x}, \mathbf{x}_i)}$$
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    Q["Query Point x"] --> D["Compute Distances to Training Set"]
    D --> K["Select k Nearest Neighbors"]
    K --> V["Uniform or Distance-Weighted Vote"]
    V --> Y["Predicted Class & Local Frequency"]
```

- **Hand-Worked Numeric Example:** Suppose $k=3$, Euclidean distance, and a query $\mathbf{x} = [2, 2]$ has 3 nearest neighbors:
  - $A = [2, 3]$, class `1`, distance $d_A = \sqrt{0^2 + 1^2} = 1.0$.
  - $B = [4, 2]$, class `0`, distance $d_B = \sqrt{2^2 + 0^2} = 2.0$.
  - $C = [2, 0]$, class `0`, distance $d_C = \sqrt{0^2 + 2^2} = 2.0$.
  - **Uniform (`weights='uniform'`):** Class `0` has $2/3 \approx 0.667$, class `1` has $1/3 \approx 0.333$ $\implies$ predicts `0`.
  - **Distance-weighted (`weights='distance'`):** $w_A = 1/1 = 1.0$, $w_B = 1/2 = 0.5$, $w_C = 1/2 = 0.5$. Total weight $= 2.0$. Class `1` gets $1.0/2.0 = 0.5$, class `0` gets $(0.5+0.5)/2.0 = 0.5$ (exact tie broken by class order; closer neighbors dominate!).
- **Complexity:** Training $O(1)$ (or $O(N \log N)$ to build KD-tree/Ball-tree for low $d$), Inference $O(N \cdot d)$ brute-force per query, Memory $O(N \cdot d)$ (stores entire dataset).

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Low-to-moderate dimensionality ($d \le 20$) with smooth, strongly non-linear local decision boundaries.
  - Small-to-medium datasets ($N < 50\text{k}$) where inference latency is not critical.
  - You want a non-parametric sanity-check benchmark alongside Logistic Regression.
- **Avoid When:**
  - High-dimensional data ($d \gg 50$) where the curse of dimensionality makes all pairwise distances nearly equal.
  - Large $N$ in latency-sensitive production APIs (prediction requires scanning/indexing all training points).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`../02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md).

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Binary & multiclass classification | `get_model("knn_classifier")` |
| **Feature Types** | Dense numeric (or low-cardinality one-hot) | `build_preprocessor(...)` |
| **Min Data Size + Reason** | Needs dense local coverage; grows exponentially with $d$ | — |
| **Scaling** | **Strictly required** — unscaled large-range features dominate distance | `numeric_scaled` |
| **Native NaN** | Not supported — must impute | `SimpleImputer` in recipe |
| **Native Categoricals** | Not supported — one-hot encode (avoid high-cardinality OHE) | `categorical_onehot` |
| **Outlier Sensitivity** | Low at moderate $k$, high at $k=1$ (noisy islands) | Increase `n_neighbors` |
| **Class Imbalance Sensitivity** | High — majority class dominates neighborhoods unless `weights='distance'` | `weights='distance'` / resampling |
| **Multicollinearity Sensitivity** | Moderate — redundant correlated features effectively double-weight that direction | PCA / feature selection |
| **High-Dim Behavior** | Degrades severely (curse of dimensionality) | Reduce dims first (`07-dimensionality-reduction-models/`) |
| **Needs Labels** | Yes | — |
| **Toolkit Recipe Name** | `numeric_scaled` or `categorical_onehot` | `build_preprocessor` |
| **Common Data Mistakes** | Forgetting `StandardScaler`; using `k=1` on noisy data; feeding 500+ sparse OHE cols | `numeric_scaled` |

---

## 4. How to Use It (Toolkit Call)

1. Always scale numeric features with `numeric_scaled` (or `categorical_onehot`, which scales numerics).
2. Build the training pipeline with `"knn_classifier"` and tune `n_neighbors` (odd values for binary) and `weights`.
3. Evaluate with `evaluate_classification` and check inference latency on validation data.

```python
from ml_toolkit import build_preprocessor, build_training_pipeline, evaluate_classification
prep = build_preprocessor("numeric_scaled", roles)
pipe = build_training_pipeline(prep, "knn_classifier", n_neighbors=11, weights="distance")
pipe.fit(X_train, y_train)
metrics = evaluate_classification(y_test, pipe.predict(X_test), pipe.predict_proba(X_test))
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** `predict(X)` returns `(N,)` class labels; `predict_proba(X)` returns `(N, K)` quantized local class proportions (e.g., multiples of $1/k$ for `uniform`).
- **Learned Artifacts:** Stores training data (`_fit_X`, `_y`, spatial index tree), `classes_`, `n_features_in_`. No learned weights or feature importances.
- **Calibration / Uncertainty:** `predict_proba` with small $k$ is coarse and poorly calibrated; increasing $k$ or applying calibration ([`../13-postprocessing-toolkit/02-probability-calibration.md`](../13-postprocessing-toolkit/02-probability-calibration.md)) smooths probabilities.

---

## 6. Key Hyperparameters
> Defaults verified from `scikit-learn 1.9.1` (`registry_params.json`).

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `n_neighbors` | Number of neighbors $k$ | `5` | `3`–`51` (odd for binary) | Smoother boundary, lower variance, higher bias | **Tune first** |
| `weights` | Neighbor voting scheme | `'uniform'` | `'uniform'`, `'distance'` | `'distance'` weights closer points higher, reducing boundary blur | **Tune first** |
| `metric` | Distance metric | `'minkowski'` | `'minkowski'`, `'cosine'`, `'manhattan'` | Changes geometry (cosine ignores vector magnitude) | Medium |
| `p` | Minkowski power ($1=$ L1, $2=$ L2) | `2` | `1` or `2` | $p=1$ (Manhattan) is slightly more robust to single-feature outliers | Low |
| `algorithm` | Neighbor search structure | `'auto'` | `'auto'`, `'kd_tree'`, `'ball_tree'`, `'brute'` | `'brute'` is fastest for high $d$ or sparse matrices | Low |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Accuracy/F1/ROC-AUC; see [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:** Validation curve over `n_neighbors` ($1 \dots 51$) to spot $k=1$ overfitting vs overly large $k$ underfitting; check `predict` wall-clock latency.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Unscaled features | Accuracy collapses to majority class | Feature with range $[0, 10^6]$ dominates distance | Use `numeric_scaled` |
| Curse of dimensionality | Poor test accuracy even after tuning $k$ | All points become equidistant in high $d$ | Select features or apply PCA |
| Slow inference in production | High API latency | Model scans $N$ stored points per request | Switch to parametric model (`logistic_regression`, `hist_gbc`) |
| Coarsely quantized probabilities | Step-function ROC curve | Small $k$ produces only $k+1$ probability levels | Increase $k$ or use `weights='distance'` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | k-NN Classifier | RBF SVM (`svc`) | Random Forest (`random_forest_classifier`) |
| :--- | :--- | :--- | :--- |
| **Training Cost** | $O(1)$ | $O(N^2 d)$ to $O(N^3 d)$ | $O(T \cdot N \log N \cdot d)$ |
| **Inference Cost** | $O(N \cdot d)$ (slow) | $O(N_{sv} \cdot d)$ | $O(T \cdot \text{depth})$ (fast) |
| **Scaling Needed** | Yes | Yes | No |
| **High-Dim Robustness** | Poor | Good (with C/gamma tuning) | Good |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does k-NN require feature scaling?</summary>

- **Concise Answer:** Because distance metrics sum squared differences across all coordinates; a feature measured in dollars ($0$–$100{,}000$) completely swamps a feature measured in years ($0$–$10$).
- **Go Deeper:** `StandardScaler` gives every feature mean $0$ and unit variance; `MinMaxScaler` bounds them to $[0, 1]$.
- **Common Trap:** Forgetting that tree models don't need scaling, so someone swaps `random_forest_classifier` for `knn_classifier` without changing the preprocessor.
</details>

<details>
<summary>2. [Basic] What is the bias-variance trade-off for $k$ in k-NN?</summary>

- **Concise Answer:** Small $k$ (e.g., $k=1$) has low bias and very high variance (memorizes noise); large $k$ has high bias and low variance (over-smooths local structure, approaching the global majority class as $k \to N$).
- **Go Deeper:** Optimal $k$ often scales roughly with $\sqrt{N}$ as a heuristic starting point, then is tuned via cross-validation.
- **Common Trap:** Evaluating $k=1$ on training data and thinking it has 100% accuracy — on training data, every point is its own nearest neighbor!
</details>

<details>
<summary>3. [Intermediate] Why does k-NN degrade in high dimensions (curse of dimensionality)?</summary>

- **Concise Answer:** As dimension $d$ grows, volume expands exponentially, data becomes sparse, and the ratio between the nearest and farthest neighbor distances approaches $1$, making "nearest" meaningless.
- **Go Deeper:** Distance concentration happens because summing $d$ independent feature differences averages out relative contrast.
- **Common Trap:** Assuming adding more features always helps a distance-based classifier.
</details>

<details>
<summary>4. [Intermediate] When is `metric='cosine'` preferred over Euclidean distance?</summary>

- **Concise Answer:** On normalized directional data such as text embeddings or TF-IDF vectors, where vector angle (topic similarity) matters more than document length (magnitude).
- **Go Deeper:** For L2-normalized vectors, cosine distance is proportional to squared Euclidean distance: $\|\mathbf{u}-\mathbf{v}\|_2^2 = 2(1 - \cos\theta)$.
- **Common Trap:** Using cosine distance when absolute feature magnitudes carry critical signal (e.g., sensor readings).
</details>

<details>
<summary>5. [Advanced] Why do KD-trees fail to speed up k-NN when $d > 20$?</summary>

- **Concise Answer:** In high dimensions, axis-aligned bounding boxes intersect most query hyperspheres, forcing the search to backtrack through nearly all branches—degrading to $O(N \cdot d)$ brute-force with extra tree overhead.
- **Go Deeper:** For large high-dimensional datasets, production systems use Approximate Nearest Neighbors (ANN) like HNSW or IVF instead of exact KD-trees.
- **Common Trap:** Hardcoding `algorithm='kd_tree'` expecting $O(\log N)$ lookup on 100-dimensional embeddings.
</details>

---

## 11. Further Reading
- [scikit-learn KNeighborsClassifier Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html)

---

**Navigation:** [Prev: 00 — Logistic Regression](./00-logistic-regression.md) | [Module Index](./README.md) | [Next: 02 — Naive Bayes](./02-naive-bayes.md)

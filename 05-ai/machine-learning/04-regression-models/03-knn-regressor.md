# K-Nearest Neighbors Regressor (`knn_regressor`) (Model Card)

> Non-parametric, instance-based regressor that predicts a target by averaging (uniformly or distance-weighted) the $k$ closest training samples in feature space.

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Regression) |
| **Level** | Beginner |
| **Prerequisites** | [Preprocessing Toolkit](../02-preprocessing-toolkit/README.md), [Scaling & Transforms](../02-preprocessing-toolkit/05-scaling-and-transforms.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (verified in `E:\Learning\ML-scratch`) |
| **Library Baseline** | `scikit-learn 1.9.1` (`KNeighborsRegressor`), Python `3.14.0` |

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
- **Core Idea:** KNN Regressor is a **lazy learner** — it stores the training set $(X_{\text{train}}, y_{\text{train}})$ and defers computation until prediction time. Given a query point $\mathbf{x}_q$, it finds the $k$ nearest training points $\mathcal{N}_k(\mathbf{x}_q)$ under distance metric $d(\cdot, \cdot)$ and outputs:
  $$\hat{y}(\mathbf{x}_q) = \frac{\sum_{i \in \mathcal{N}_k(\mathbf{x}_q)} w_i y_i}{\sum_{i \in \mathcal{N}_k(\mathbf{x}_q)} w_i}$$
  where $w_i = 1$ (`weights='uniform'`) or $w_i = \frac{1}{d(\mathbf{x}_q, \mathbf{x}_i) + \epsilon}$ (`weights='distance'`).
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X["Scaled Query Point x_q"] --> D["Compute Distances to X_train"]
    D --> K["Select k Nearest Neighbors"]
    K --> A["Uniform or 1/d Weighted Average"]
    A --> Y["Prediction y_hat"]
```

- **Complexity:** Training $O(1)$ (or $O(n p \log n)$ to build a KD-tree/Ball-tree); Inference $O(n p)$ brute-force per query (or $O(p \log n)$ in low dimensions $p \lesssim 20$); Memory $O(n p)$ because the entire training matrix must stay in RAM.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - The target surface is smooth and locally continuous in a low-dimensional feature space ($p \le 20$).
  - Dataset size is small-to-medium ($n \le 50{,}000$) and inference latency is not ultra-strict.
  - You want a non-parametric baseline with zero global functional assumptions (e.g., geospatial interpolation, collaborative-filtering style lookups).
- **Avoid When:**
  - Feature count is high ($p > 30$) or many noisy/irrelevant features exist — Euclidean distance concentrates and loses discrimination (**curse of dimensionality**).
  - Dataset is huge ($n > 100\text{k}$) and low-latency inference is required (every prediction scans training data).
  - You need to extrapolate beyond the training target range (KNN can only output convex combinations of training $y_i$).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`02-preprocessing-toolkit`](../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md) — do not duplicate boilerplate here.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Continuous regression ($y \in \mathbb{R}$) | `evaluate_regression` |
| **Feature Types** | Numeric (or low-cardinality one-hot; avoid high-cardinality one-hot) | `ColumnRoles` |
| **Minimum Data Size + Reason** | Needs dense local coverage; grows exponentially with dimension $p$ | `split_train_val_test` |
| **Feature Scaling** | **Strictly required** — unscaled features with large ranges completely dominate distance | `numeric_scaled` |
| **Native Missing Values (`NaN`)** | Not supported — must impute before fitting | `SimpleImputer` (in recipe) |
| **Native Categoricals** | Not supported — one-hot encode low-cardinality columns | `categorical_onehot` |
| **Outlier Sensitivity** | **Moderate** for $y$ outliers (especially when $k$ is small); **High** for $x$ feature outliers if unclipped | [Outliers](../02-preprocessing-toolkit/04-outliers.md) |
| **Class Imbalance Sensitivity** | N/A for classes; sparse regions of feature space force KNN to borrow distant, irrelevant neighbors | — |
| **Multicollinearity Sensitivity** | **Moderate** — duplicated/collinear features effectively double-weight that direction in Euclidean distance | [Feature Selection](../02-preprocessing-toolkit/08-feature-selection.md) |
| **High-Dimensional Behavior ($p \gg n$)** | **Poor** — distances between nearest and farthest neighbors converge as $p \to \infty$ | Use [Ridge](./01-ridge-lasso-elasticnet.md) or PCA first |
| **Needs Labels** | Yes (`y` continuous array) | — |
| **Toolkit Recipe Name** | `numeric_scaled` or `categorical_onehot` | `build_preprocessor` |
| **Common Data Mistakes** | Forgetting `StandardScaler`, keeping irrelevant ID/noise columns, using `k=1` on noisy targets | [Common Mistakes](../02-preprocessing-toolkit/15-common-preprocessing-mistakes.md) |

---

## 4. How to Use It (Toolkit Call)

1. Define `ColumnRoles` and split data into train/val/test sets.
2. Build `"numeric_scaled"` (distance-based models **must** scale numeric features).
3. Pass `"knn_regressor"` to `build_training_pipeline`, tuning `n_neighbors` and `weights`.
4. Evaluate with `evaluate_regression`.

```python
from ml_toolkit import build_preprocessor, build_training_pipeline, evaluate_regression
prep = build_preprocessor("numeric_scaled", roles)
pipe = build_training_pipeline(prep, "knn_regressor", n_neighbors=7).fit(X_train, y_train)
metrics = evaluate_regression(y_test, pipe.predict(X_test))
```

**Observed Output (scratch-verified on `load_diabetes`, $n=442, p=10$, 70/15/15 split, `seed=42`, `n_neighbors=7`):**

| Metric | Value |
| :--- | :---: |
| Test RMSE | `58.75` |
| Test MAE | `46.93` |
| Test $R^2$ | `0.368` |

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** Continuous 1D array `y_pred` of shape `(n_samples,)`, bounded within $[\min(y_{\text{train}}), \max(y_{\text{train}})]$.
- **Fitted Attributes:**
  - `_fit_X`, `_y`: stored training data / spatial index (`kd_tree` or `ball_tree`).
  - `effective_metric_`: resolved distance metric used at query time.
- **Uncertainty / Intervals:** You can inspect neighbor spread (`kneighbors(X)` returns distances & indices) or wrap residuals with [`conformal_residual_interval`](../13-postprocessing-toolkit/05-confidence-and-prediction-intervals.md).

---

## 6. Key Hyperparameters
> Defaults verified against `E:\Learning\ML-scratch\registry_params.json` (`scikit-learn 1.9.1`).

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `n_neighbors` ($k$) | Number of nearest neighbors averaged | `5` | `3` to `50` | Smoother predictions, lower variance, higher bias | **High** |
| `weights` | Neighbor weighting scheme | `'uniform'` | `'uniform'` or `'distance'` | `'distance'` gives closer neighbors higher weight (reduces bias near boundaries) | **High** |
| `p` | Minkowski power ($1=$ Manhattan, $2=$ Euclidean) | `2` | `1` or `2` | $p=1$ (Manhattan) is slightly more robust in higher dimensions | Medium |
| `metric` | Distance function | `'minkowski'` | `'minkowski'`, `'cosine'` | Changes neighborhood geometry | Low |
| `algorithm` | Neighbor search structure | `'auto'` | `'auto'`, `'kd_tree'`, `'ball_tree'`, `'brute'` | Affects query speed only, not predictions | Low |
| `leaf_size` | Leaf size for KD-tree / Ball-tree | `30` | `10` to `100` | Trades tree build time vs. query time | None |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** RMSE, MAE, $R^2$ ([`00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md)).
- **Diagnostic Checks:**
  - **Validation curve over `n_neighbors`:** At $k=1$, training error is $0.0$ (exact memorization) while validation error is high; as $k$ grows, training error rises and validation error forms a U-shape.

### Hand-Worked Numeric Example
Training points $(x_i, y_i)$: $(1, 10)$, $(2, 12)$, $(4, 20)$, $(8, 40)$. Predict at $x_q = 3$ with $k = 2$:
1. Distances to $x_q = 3$: $|1-3|=2$, $|2-3|=1$, $|4-3|=1$, $|8-3|=5$.
2. The $k=2$ nearest neighbors are $(2, 12)$ at $d=1$ and $(4, 20)$ at $d=1$.
3. **Uniform (`weights='uniform'`):** $\hat{y} = \frac{12 + 20}{2} = 16.0$.
4. **Distance (`weights='distance'`):** Suppose query is $x_q = 2.5$; nearest neighbors are $(2, 12)$ at $d=0.5$ ($w_1 = 1/0.5 = 2$) and $(4, 20)$ at $d=1.5$ ($w_2 = 1/1.5 = 0.667$).
   $$\hat{y} = \frac{2(12) + 0.667(20)}{2 + 0.667} = \frac{37.333}{2.667} = 14.0$$

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Unscaled Features** | Model ignores features with small numerical range (e.g., `0–1` vs `0–100000`) | Euclidean distance is dominated by largest-scale column | Always use `numeric_scaled` (`StandardScaler`) |
| **Curse of Dimensionality** | Poor $R^2$ even with tuned $k$ | In high $p$, all points become nearly equidistant | Drop noisy features, use PCA, or switch to [GBR](./06-gradient-boosting-regressors.md) |
| **Slow Inference in Production** | API latency spikes as training set grows | Brute-force or tree search scales with $n$ | Subsample training data, use ANN (FAISS/HNSW), or switch to parametric/tree model |
| **`weights='distance'` on Duplicate Points** | Overfits noisy label of an exact-match training point | Distance $d=0 \implies w = \infty$ copies that point's $y_i$ | Check for duplicates or use `'uniform'` with larger $k$ |

---

## 9. Comparison with Nearest Alternatives

| Dimension | KNN Regressor | Decision Tree Regressor | SVR (RBF Kernel) |
| :--- | :--- | :--- | :--- |
| **Training Cost** | Near zero ($O(1)$) | Fast ($O(n p \log n)$) | Slow ($O(n^2 p)$ to $O(n^3)$) |
| **Inference Cost** | Slow ($O(n p)$) | Very fast ($O(\text{depth})$) | Moderate ($O(n_{\text{SV}} p)$) |
| **Memory Footprint** | High (stores all $X_{\text{train}}$) | Tiny (tree nodes only) | Moderate (support vectors) |
| **Scaling Required** | **Yes** | No | **Yes** |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why is KNN called a "lazy learner", and what is its training vs. inference trade-off?</summary>

- **Concise Answer:** KNN does almost no optimization during `.fit()` (just stores data or builds a spatial index) and performs all distance computations at `.predict()` time. This makes training nearly instant, but inference slow and memory-heavy.
- **Go Deeper:** In production systems with strict latency SLAs, storing millions of training rows in memory is prohibitive compared to a compact parametric or tree model.
- **Common Trap:** Saying KNN has "zero" parameters — it has zero *parametric weights*, but $k$, `weights`, and `metric` are hyperparameters, and the training set itself acts as the model state.
</details>

<details>
<summary>2. [Basic] How does k control the bias-variance tradeoff in KNN?</summary>

- **Concise Answer:** Small $k$ (e.g., $k=1$) has low bias and high variance (memorizes noise, jagged predictions). Large $k$ averages over a wider neighborhood, reducing variance at the cost of higher bias (over-smoothing local structure).
- **Go Deeper:** In the limit $k = n$, uniform KNN predicts the global training mean $\bar{y}$ everywhere (maximum bias, minimum variance).
- **Common Trap:** Reporting training RMSE for $k=1$ — training RMSE is $0$ for $k=1$ (assuming unique $x_i$), which is pure memorization, not generalization.
</details>

<details>
<summary>3. [Intermediate] Explain the Curse of Dimensionality in KNN.</summary>

- **Concise Answer:** As feature dimension $p$ grows, the volume of a hypercube grows exponentially, so training points become sparse and the ratio between the nearest and farthest neighbor distances approaches $1$. Neighborhoods cease to be "local."
- **Go Deeper:** Even a few irrelevant noise features add random squared differences to Euclidean distance, drowning out the informative features.
- **Common Trap:** Thinking adding more features always helps KNN — in distance-based models, uninformative features actively degrade accuracy.
</details>

<details>
<summary>4. [Intermediate] When does KD-tree fail to speed up KNN?</summary>

- **Concise Answer:** KD-trees partition space along axis-aligned hyperplanes, which works well for $p \lesssim 20$. For $p > 20$, backtracking visits almost every branch, making KD-trees no faster (and sometimes slower) than brute-force matrix multiplication.
- **Go Deeper:** `scikit-learn` with `algorithm='auto'` automatically chooses among `kd_tree`, `ball_tree`, and `brute` based on $n$, $p$, and sparsity.
- **Common Trap:** Assuming `kd_tree` always gives $O(\log n)$ query time regardless of $p$.
</details>

<details>
<summary>5. [Advanced] Can KNN Regressor extrapolate outside the range of training y values?</summary>

- **Concise Answer:** No. Both `'uniform'` and `'distance'` averages compute convex combinations of training targets ($\sum w_i y_i$ with $w_i \ge 0, \sum w_i = 1$), so predictions are strictly bounded by $[\min(y_{\text{train}}), \max(y_{\text{train}})]$.
- **Go Deeper:** If your target has a strong upward trend over time (e.g., housing prices or revenue), KNN will systematically under-predict on future high values.
- **Common Trap:** Using KNN on time-series with a trend without detrending or differencing first.
</details>

---

## 11. Further Reading
- [scikit-learn KNeighborsRegressor Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsRegressor.html)
- [scikit-learn Nearest Neighbors User Guide](https://scikit-learn.org/stable/modules/neighbors.html)

---

**Navigation:** [Prev: Polynomial Regression](./02-polynomial-regression.md) | [Module Index](./README.md) | [Next: Decision Tree Regressor](./04-decision-tree-regressor.md)

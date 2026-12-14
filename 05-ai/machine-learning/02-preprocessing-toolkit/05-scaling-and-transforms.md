# 05 — Scaling & Transforms

> Align feature magnitudes and shapes using StandardScaler, MinMaxScaler, RobustScaler, PowerTransformer, and QuantileTransformer—and know which models actually need them.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [04 — Outliers](./04-outliers.md) |
| **Time to Read** | 14 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1` |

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
- **Definition:** Scaling adjusts feature ranges/variances (linearly), while distributional transforms (`log1p`, `PowerTransformer`, `QuantileTransformer`) reshape skewed distributions toward Gaussian or uniform shapes (non-linearly).
- **Problem Statement:** If `income` ranges from `20,000` to `500,000` and `age` ranges from `18` to `80`, distance-based models (k-NN, K-Means, RBF SVM) and regularized linear models (Ridge, Lasso, Logistic Regression) are dominated by `income` purely due to unit choice.
- **Real-World Relevance:** Proper scaling stabilizes gradient descent convergence in neural networks/GLMs and makes L1/L2 regularization penalties fair across features.

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **`StandardScaler`:** $z = (x - \mu) / \sigma$. Zero mean, unit variance. Default in `ml_toolkit` (`numeric_scaled`).
  - **`MinMaxScaler`:** $(x - x_{\min}) / (x_{\max} - x_{\min}) \in [0, 1]$. Preserves exact zero entries in sparse/positive data, but sensitive to outliers.
  - **`MaxAbsScaler`:** $x / \max(|x|) \in [-1, 1]$. Does **not** shift/center data, so it preserves sparsity (safe for TF-IDF / sparse matrices!).
  - **`RobustScaler`:** $(x - \text{median}) / \text{IQR}$. Resistant to outliers.
  - **`PowerTransformer`:** Box-Cox (strictly positive $x > 0$) or Yeo-Johnson (any real $x$) to reduce skewness and stabilize variance.
  - **`QuantileTransformer`:** Non-parametric rank mapping to `uniform` or `normal` output; flattens outliers but can distort linear spacing.

---

## 3. How It Works Internally
In `ml_toolkit/preprocess.py`, `numeric_scaled` chains `SimpleImputer(strategy="median")` before `StandardScaler()` so `StandardScaler` never sees `NaN`s, while `numeric_unscaled` omits the scaler for tree models.

```mermaid
flowchart LR
    A[Numeric Feature] --> B{Model Family?}
    B -->|Tree / RF / GBDT / XGB / LGBM| C[numeric_unscaled: No Scaling Needed]
    B -->|Linear / SVM / k-NN / MLP / PCA / K-Means| D{Outliers or Skew?}
    D -->|Normal-ish| E[StandardScaler]
    D -->|Heavy Outliers| F[RobustScaler]
    D -->|Right-Skewed| G[PowerTransformer or log1p]
    D -->|Sparse Matrix| H[MaxAbsScaler / with_mean=False]
```

---

## 4. Interfaces & Abstractions
- Toolkit recipe: `build_preprocessor("numeric_scaled", roles)` vs `build_preprocessor("numeric_unscaled", roles)` in [13 — Building Pipelines with ColumnTransformer](./13-building-pipelines-with-columntransformer.md).

---

## 5. Minimal Verified Example
> **Setup:** Uses `build_preprocessor("numeric_scaled", roles)` from `ml_toolkit/preprocess.py`.

```python
from ml_toolkit import ColumnRoles, build_preprocessor

prep = build_preprocessor("numeric_scaled", ColumnRoles(numeric=("n1", "n2")))
X_scaled = prep.fit_transform(df)
print(X_scaled.mean(axis=0).round(6), X_scaled.std(axis=0).round(6))
```

**Observed Output (scratch-verified):**
```text
[0. 0.] [1. 1.]
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Calling `StandardScaler().fit_transform(X_sparse)` | Default `with_mean=True` subtracts mean from zeros | `ValueError: Cannot center sparse matrices` or OOM | Use `StandardScaler(with_mean=False)` or `MaxAbsScaler()` |
| Zero-variance (constant) column in `StandardScaler` | $\sigma = 0$ in training split | Division by zero handled as `scale_ = 1.0` (outputs 0), but wastes capacity | Drop constant columns with `VarianceThreshold(0.0)` |
| Calling `Box-Cox` on zeros or negatives | Box-Cox requires $x > 0$ | `ValueError: Data must be positive` | Use Yeo-Johnson (`PowerTransformer(method="yeo-johnson")`) or `np.log1p` ($x \ge 0$) |
| Scaling already-scaled features or one-hot flags unnecessarily | Blanket `StandardScaler` on everything | Minor interpretability loss on binary indicators | Keep `OneHotEncoder` separate from numeric `StandardScaler` in `ColumnTransformer` |

---

## 7. Best Practices
- **Rule of thumb:** Scale for **distance, dot-product, gradient, or variance** models (Linear, Ridge/Lasso, Logistic, SVM, k-NN, MLP, PCA, K-Means, GMM). Skip scaling for **axis-aligned tree** models (Decision Trees, RF, GBDT, XGBoost, LightGBM).
- Always fit scalers inside `Pipeline` so `.fit()` runs only on training data and `.transform()` applies the *training* $\mu, \sigma$ to validation/test/production data.
- For skewed positive targets (prices, durations), transform the target with `np.log1p` during training and invert predictions with `inverse_log_transform` (`np.expm1`).

---

## 8. When to Use & Comparison

| Scaler / Transform | Output Range / Shape | Preserves Sparsity? | Outlier Robust? | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **`StandardScaler`** | $\mu=0, \sigma=1$ | Only if `with_mean=False` | No | Linear, Logistic, SVM, MLP, PCA, K-Means |
| **`MinMaxScaler`** | $[0, 1]$ | Yes (if `min=0`) | No | Bounded pixel/neural inputs without extreme outliers |
| **`MaxAbsScaler`** | $[-1, 1]$ | **Yes** | No | Sparse TF-IDF or zero-centered sparse data |
| **`RobustScaler`** | Centered at median, IQR=1 | No (`with_centering=True`) | **Yes** | Heavy-tailed numeric tabular features |
| **`PowerTransformer`** | Approx. Gaussian | No | Moderate | Skewed continuous features (Yeo-Johnson / Box-Cox) |
| **`QuantileTransformer`** | Uniform or Gaussian | No | **Yes** | Non-linear rank normalization on large $N$ |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Fitted scaler parameters (`mean_`, `scale_`) are lightweight arrays stored in the serialized `Pipeline` artifact.
- **Background Work:** `QuantileTransformer` stores up to `n_quantiles=1000` landmarks per feature—still fast, but `StandardScaler` is $O(1)$ arithmetic per element.
- **Telemetry:** Monitor feature means/variances in production (`ks_drift_check` / `population_stability_index` in `ml_toolkit/monitor.py`) because large shifts cause scaled inputs to land far outside $[-3, 3]$.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why don't tree-based models (Random Forest, XGBoost, LightGBM) need feature scaling?</summary>

- **Concise Answer:** Decision trees split each feature independently using monotonic threshold inequalities ($x_j \le t$). Any strictly monotonic scaling (like multiplying by 1,000 or applying `StandardScaler`) preserves the rank order of values, so the tree finds the exact same splits and predictions.
- **Go Deeper:** Exceptions exist if you add **L1/L2 regularization on leaf weights**? No—leaf weights depend on gradients/hessians of the loss, not feature scale. However, *distance-based* or *kernel* models (k-NN, SVM, PCA) depend directly on Euclidean distances or dot products, which change completely when feature units change.
- **Common Trap:** Spending compute tuning `StandardScaler` vs `MinMaxScaler` for a Random Forest—it has zero effect on tree splits.
</details>

<details>
<summary>2. [Intermediate] Why does Ridge/Lasso regression require feature scaling even though OLS linear regression gives the same predictions without it?</summary>

- **Concise Answer:** OLS has no penalty on coefficient size, so rescaling $x_j$ by $c$ simply divides $\beta_j$ by $c$ and leaves predictions identical. Ridge ($\lambda \sum \beta_j^2$) and Lasso ($\lambda \sum |\beta_j|$) penalize coefficient magnitudes equally—so unscaled features with small units (large $\beta_j$) get unfairly penalized compared to features with large units (small $\beta_j$).
- **Go Deeper:** Similarly, unscaled features make gradient descent ill-conditioned (elongated loss contours), slowing convergence for `SGDRegressor` or `MLPClassifier`.
- **Common Trap:** Interpreting raw Ridge/Lasso coefficients as feature importances without verifying that all features were scaled to unit variance first.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Pick the right scaler for a sparse TF-IDF matrix</summary>

- **Task:** You want to scale a sparse TF-IDF matrix before feeding it to `LogisticRegression` or `LinearSVC`. Why does `StandardScaler()` fail, and what are two valid fixes?
- **Solution:**
```text
StandardScaler() defaults to with_mean=True, which subtracts the column mean from every zero entry, turning a sparse matrix into a dense one (raising ValueError in sklearn).
Fix 1: Use MaxAbsScaler(), which divides by max(|x|) without centering and preserves sparsity.
Fix 2: Use StandardScaler(with_mean=False) (note: TfidfVectorizer outputs are already L2-normalized per row by default).
```
</details>

---

## 12. Summary & Cheat Sheet
- `StandardScaler` is the general default for linear, SVM, k-NN, MLP, PCA, and K-Means.
- `RobustScaler` protects against outliers; `MaxAbsScaler` preserves sparsity; `PowerTransformer` fixes skew.
- Tree ensembles (`numeric_unscaled`) are invariant to monotonic scaling.

---

## 13. Further Reading
- [scikit-learn Preprocessing & Scaling Guide](https://scikit-learn.org/stable/modules/preprocessing.html)

---

**Navigation:** [Prev: 04 — Outliers](./04-outliers.md) | [Module Index](./README.md) | [Next: 06 — Encoding Categoricals](./06-encoding-categoricals.md)

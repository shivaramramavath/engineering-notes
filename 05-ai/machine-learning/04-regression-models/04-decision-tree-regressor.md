# Decision Tree Regressor (`decision_tree_regressor`) (Model Card)

> Non-parametric CART regressor that recursively partitions feature space into axis-aligned rectangles and predicts the mean target value in each leaf.

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Regression) |
| **Level** | Beginner |
| **Prerequisites** | [Preprocessing Toolkit](../02-preprocessing-toolkit/README.md), [Model Registry](../03-model-registry/00-the-model-zoo-registry-and-defaults.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (verified in `E:\Learning\ML-scratch`) |
| **Library Baseline** | `scikit-learn 1.9.1` (`DecisionTreeRegressor`), Python `3.14.0` |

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
- **Core Idea:** A CART (Classification and Regression Tree) regressor greedily splits the data at each node by choosing the feature $j$ and threshold $t$ that minimize the weighted sum of child impurities (by default, MSE / variance):
  $$\mathcal{L}(j, t) = \frac{n_L}{n}\text{MSE}_L + \frac{n_R}{n}\text{MSE}_R$$
  where each leaf predicts the sample mean $\bar{y}_{\text{leaf}}$ of training points falling into that region.
- **How It Learns (Diagram):**

```mermaid
flowchart TD
    R["Root Node: All n samples"] --> S["Best Split (feature j <= threshold t)"]
    S --> L["Left Child (MSE_L)"]
    S --> R2["Right Child (MSE_R)"]
    L --> Leaf1["Leaf Prediction: mean(y_L)"]
    R2 --> Leaf2["Leaf Prediction: mean(y_R)"]
```

- **Complexity:** Training $O(n p \log n)$ (sorting/scanning features across depth); Inference $O(\text{depth})$ (often $O(\log n)$ for balanced trees); Memory $O(\text{nodes})$.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You need **exact, human-readable if/else rules** (e.g., clinical triage, credit policy rules, auditability).
  - Features have mixed scales and non-linear threshold interactions.
  - You are building a conceptual stepping stone before [Random Forest](./05-random-forest-regressor.md) or [Gradient Boosting](./06-gradient-boosting-regressors.md).
- **Avoid When:**
  - Predictive accuracy and stability matter most — a single tree has **high variance** (small data changes flip top splits) and piecewise-constant step predictions.
  - The true relationship is a smooth linear slope (a tree needs many staircase splits to approximate $y = x$).
  - You need extrapolation beyond the training target range.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`02-preprocessing-toolkit`](../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md) — do not duplicate boilerplate here.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Continuous regression ($y \in \mathbb{R}$) | `evaluate_regression` |
| **Feature Types** | Numeric (or ordinal/one-hot encoded categoricals) | `ColumnRoles` |
| **Minimum Data Size + Reason** | Needs enough samples per leaf (`min_samples_leaf >= 5–20`) to avoid noisy leaf averages | `split_train_val_test` |
| **Feature Scaling** | **Not required** — splits depend only on feature rank order (monotone-invariant) | `numeric_unscaled` |
| **Native Missing Values (`NaN`)** | Supported in `scikit-learn >= 1.3` for `splitter='best'`, though explicit imputation in toolkit pipelines keeps behavior consistent | `SimpleImputer` (in recipe) |
| **Native Categoricals** | Not supported in `DecisionTreeRegressor` — use ordinal or one-hot encoding | `categorical_ordinal` or `categorical_onehot` |
| **Outlier Sensitivity** | **Low** for feature $x$ outliers (rank-based splits); **High** for target $y$ outliers under `squared_error` (use `absolute_error` or `friedman_mse` / clip $y$) | [Outliers](../02-preprocessing-toolkit/04-outliers.md) |
| **Class Imbalance Sensitivity** | N/A for classes; rare extreme $y$ values can pull leaf means | — |
| **Multicollinearity Sensitivity** | **Low** for predictions; **High** for feature importance (splits pick one correlated feature arbitrarily) | — |
| **High-Dimensional Behavior ($p \gg n$)** | Moderate, but greedy splits easily overfit noise features without `max_depth` / `min_samples_leaf` | `max_features` |
| **Needs Labels** | Yes (`y` continuous array) | — |
| **Toolkit Recipe Name** | `numeric_unscaled` or `categorical_ordinal` | `build_preprocessor` |
| **Common Data Mistakes** | Leaving `max_depth=None` and `min_samples_leaf=1` (memorizes training set), trusting greedy `feature_importances_` on correlated features | [Common Mistakes](../02-preprocessing-toolkit/15-common-preprocessing-mistakes.md) |

---

## 4. How to Use It (Toolkit Call)

1. Define `ColumnRoles` and split into train/val/test sets.
2. Build `"numeric_unscaled"` (or `"categorical_ordinal"` for mixed data — no scaling needed).
3. Pass `"decision_tree_regressor"` with explicit regularization (`max_depth=4` or `min_samples_leaf=10`) to `build_training_pipeline`.
4. Evaluate with `evaluate_regression`.

```python
from ml_toolkit import build_preprocessor, build_training_pipeline, evaluate_regression
prep = build_preprocessor("numeric_unscaled", roles)
pipe = build_training_pipeline(prep, "decision_tree_regressor", max_depth=4, random_state=42).fit(X_train, y_train)
metrics = evaluate_regression(y_test, pipe.predict(X_test))
```

**Observed Output (scratch-verified on `load_diabetes`, $n=442, p=10$, 70/15/15 split, `seed=42`, `max_depth=4`):**

| Metric | Value |
| :--- | :---: |
| Test RMSE | `72.65` |
| Test MAE | `58.33` |
| Test $R^2$ | `0.034` |

*(Notice how a single shallow tree severely underperforms ensembles like `random_forest_regressor` ($R^2 = 0.415$) on `load_diabetes` because `load_diabetes` has smooth additive/linear signal rather than sharp axis-aligned steps.)*

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** Piecewise-constant 1D array `y_pred` of shape `(n_samples,)`, bounded by $[\min(y_{\text{train}}), \max(y_{\text{train}})]$.
- **Fitted Attributes:**
  - `tree_`: underlying `Tree` object storing split features, thresholds, node counts, and leaf values.
  - `feature_importances_`: normalized total variance reduction per feature (sums to `1.0`).
  - `get_depth()`, `get_n_leaves()`: tree complexity diagnostics.
- **Post-Processing:** Use `sklearn.tree.export_text` to inspect exact decision rules, or [`conformal_residual_interval`](../13-postprocessing-toolkit/05-confidence-and-prediction-intervals.md) for intervals.

---

## 6. Key Hyperparameters
> Defaults verified against `E:\Learning\ML-scratch\registry_params.json` (`scikit-learn 1.9.1`).

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `max_depth` | Maximum tree depth | `None` | `2` to `12` | Deeper tree, lower bias, much higher variance | **High** |
| `min_samples_leaf` | Minimum samples required in every leaf | `1` | `5` to `50` | Smoother leaf averages, prevents overfitting singletons | **High** |
| `min_samples_split` | Minimum samples required to split an internal node | `2` | `2` to `50` | Prevents splitting small nodes | Medium |
| `ccp_alpha` | Minimal cost-complexity pruning parameter | `0.0` | `0.0` to `0.1 * var(y)` | Prunes weak subtrees post-fit | Medium |
| `criterion` | Split quality metric | `'squared_error'` | `'squared_error'`, `'friedman_mse'`, `'absolute_error'` | `'absolute_error'` uses median leaves (outlier-robust, slower) | Low |
| `max_features` | Features considered per split | `None` | `None`, `'sqrt'`, `0.5–1.0` | Adds randomness, reduces variance slightly | Low |
| `monotonic_cst` | Monotonic constraints per feature (`-1, 0, +1`) | `None` | Array of `-1, 0, +1` | Enforces domain monotonicity | Domain-specific |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** RMSE, MAE, $R^2$ ([`00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md)).
- **Diagnostic Checks:**
  - Compare `train` vs. `val` RMSE: an unpruned tree (`max_depth=None, min_samples_leaf=1`) hits `train RMSE = 0.0` while `val RMSE` is terrible.
  - Plot `ccp_alpha` pruning path (`cost_complexity_pruning_path`) to pick the optimal subtree size.

### Hand-Worked Numeric Example
Suppose 4 points $(x_i, y_i)$: $(1, 10)$, $(2, 12)$, $(5, 30)$, $(6, 34)$.
1. **Root node:** Mean $\bar{y} = \frac{10+12+30+34}{4} = 21.5$. Total MSE $= \frac{11.5^2 + 9.5^2 + 8.5^2 + 12.5^2}{4} = 112.75$.
2. **Candidate split $x \le 3.5$:**
   - Left leaf $\{10, 12\}$: mean $= 11.0$, $\text{MSE}_L = \frac{(-1)^2 + 1^2}{2} = 1.0$.
   - Right leaf $\{30, 34\}$: mean $= 32.0$, $\text{MSE}_R = \frac{(-2)^2 + 2^2}{2} = 4.0$.
   - Weighted child MSE $= \frac{2}{4}(1.0) + \frac{2}{4}(4.0) = 2.5$.
3. **Variance reduction:** $112.75 - 2.5 = 110.25$ (massive 97.8% MSE drop!). Any query with $x \le 3.5$ predicts `11.0`, and $x > 3.5$ predicts `32.0`.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Unconstrained Overfitting** | Train $R^2 = 1.00$, Test $R^2 < 0$ | Default `max_depth=None, min_samples_leaf=1` creates 1-sample leaves | Set `max_depth=3–8` and `min_samples_leaf=5–20`, or use `ccp_alpha` |
| **High Structural Instability** | Removing 5% of rows completely changes root split | Greedy splitting is sensitive to small variance changes | Switch to [Random Forest](./05-random-forest-regressor.md) |
| **Staircase Approximation of Smooth Trends** | Stepwise jagged predictions on linear data | Axis-aligned splits are piecewise constant | Use [Linear/Ridge](./01-ridge-lasso-elasticnet.md) or [GBR](./06-gradient-boosting-regressors.md) |
| **No Extrapolation** | Flat predictions for $x > x_{\max}$ | Leaves predict constant $\bar{y}_{\text{leaf}}$ | Use linear/GLM models if trend extrapolation is needed |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Decision Tree Regressor | Random Forest Regressor | Linear / Ridge Regression |
| :--- | :--- | :--- | :--- |
| **Interpretability** | Very high (single rule set) | Low (100+ trees) | High (weights) |
| **Variance / Stability** | High variance (unstable) | Low variance (bagged) | Low variance |
| **Accuracy on Tabular Data** | Low–Moderate | High | Moderate (if linear) |
| **Extrapolation** | Flat (constant) | Flat (constant) | Linear |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] How does a Decision Tree Regressor choose each split?</summary>

- **Concise Answer:** It greedily tests candidate thresholds across features and picks the `(feature, threshold)` pair that minimizes the weighted average of the left and right child MSEs (equivalently, maximizes variance reduction).
- **Go Deeper:** Using `criterion='absolute_error'` minimizes L1 error instead, using the leaf median as the prediction, which is $O(n^2)$ slower in `scikit-learn` than `squared_error`.
- **Common Trap:** Saying regression trees use Gini impurity or entropy — Gini and entropy are for classification; regression trees use MSE (`squared_error`), Friedman MSE, MAE (`absolute_error`), or Poisson deviance.
</details>

<details>
<summary>2. [Basic] Why don't Decision Trees require feature scaling?</summary>

- **Concise Answer:** Splits only check inequalities $x_j \le t$. Multiplying $x_j$ by a positive constant or adding an offset shifts $t$ identically without changing which samples go left or right.
- **Go Deeper:** Any strictly monotone transformation (like $\log(x_j)$ for $x_j > 0$) preserves the exact same split partitions!
- **Common Trap:** Thinking you *cannot* scale features before a tree — scaling is harmless (unless it introduces tiny floating-point rounding), just unnecessary.
</details>

<details>
<summary>3. [Intermediate] What is cost-complexity pruning (ccp_alpha)?</summary>

- **Concise Answer:** Cost-complexity pruning minimizes $R_\alpha(T) = R(T) + \alpha |T|$, where $R(T)$ is total leaf MSE and $|T|$ is the number of terminal leaves. Increasing `ccp_alpha` prunes away branches whose variance reduction doesn't justify the extra leaves.
- **Go Deeper:** Unlike `max_depth` (pre-pruning), `ccp_alpha` (post-pruning) grows a full tree first and then prunes, so it can keep a useful split hidden behind a weak intermediate split.
- **Common Trap:** Forgetting that `ccp_alpha` is in the units of target variance ($\text{Var}(y)$), so a good value for $y \in [0, 1]$ is way too tiny for $y \in [0, 100000]$.
</details>

<details>
<summary>4. [Intermediate] Why are tree-based feature_importances_ biased?</summary>

- **Concise Answer:** Impurity-based (`MDI`) feature importances systematically inflate high-cardinality or continuous features because they offer more candidate split points to overfit noise on the training set.
- **Go Deeper:** Prefer `compute_permutation_importance` on a held-out validation set (see `ml_toolkit.explain`) for unbiased feature importance.
- **Common Trap:** Dropping a low-MDI categorical feature without checking validation permutation importance.
</details>

<details>
<summary>5. [Advanced] Why can't a Decision Tree Regressor extrapolate linear trends?</summary>

- **Concise Answer:** Every leaf outputs the constant mean $\bar{y}_{\text{leaf}}$ of training points in that box. Any test point outside the training feature bounding box falls into an edge leaf and receives that constant boundary average.
- **Go Deeper:** If you need tree-like non-linearities *and* linear extrapolation, use residual boosting (fit a linear trend first, then fit a tree on the residuals) or model trees (linear models in leaves).
- **Common Trap:** Deploying a tree regressor on a growing time-series metric like monthly active users without detrending.
</details>

---

## 11. Further Reading
- [scikit-learn DecisionTreeRegressor Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeRegressor.html)
- [scikit-learn Decision Trees User Guide](https://scikit-learn.org/stable/modules/tree.html)

---

**Navigation:** [Prev: KNN Regressor](./03-knn-regressor.md) | [Module Index](./README.md) | [Next: Random Forest Regressor](./05-random-forest-regressor.md)

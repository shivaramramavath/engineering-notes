# Random Forest Regressor (`random_forest_regressor`) (Model Card)

> Bagged ensemble of decorrelated decision trees trained on bootstrap samples with random feature subsampling at each split, averaging their predictions to slash variance.

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Ensemble / Regression) |
| **Level** | Beginner |
| **Prerequisites** | [Decision Tree Regressor](./04-decision-tree-regressor.md), [Preprocessing Toolkit](../02-preprocessing-toolkit/README.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (verified in `E:\Learning\ML-scratch`) |
| **Library Baseline** | `scikit-learn 1.9.1` (`RandomForestRegressor`), Python `3.14.0` |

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
- **Core Idea:** A single deep decision tree has low bias but huge variance. Random Forest reduces variance by training $B$ independent trees on bootstrap samples (sampling $n$ rows with replacement) and averaging their outputs:
  $$\hat{y}(\mathbf{x}) = \frac{1}{B} \sum_{b=1}^{B} T_b(\mathbf{x})$$
  To prevent all trees from picking the same dominant feature at the root, each split only considers a random subset of `max_features` features (note: in `scikit-learn` `RandomForestRegressor`, default `max_features=1.0`, though tuning `0.3–0.7` or `'sqrt'` often decorrelates trees further).
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    D["Training Data (X, y)"] --> B1["Bootstrap 1 + Feature Subset"] --> T1["Tree 1"]
    D --> B2["Bootstrap 2 + Feature Subset"] --> T2["Tree 2"]
    D --> BM["Bootstrap B + Feature Subset"] --> TB["Tree B"]
    T1 --> AVG["Mean Prediction (1/B) sum(T_b)"]
    T2 --> AVG
    TB --> AVG
```

- **Complexity:** Training $O(B \cdot n p_{\text{sub}} \log n)$ (trivially parallelizable across `n_jobs=-1`); Inference $O(B \cdot \text{depth})$; Memory $O(B \cdot \text{nodes})$.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You want a **strong, low-maintenance tabular baseline** that works well out-of-the-box without feature scaling.
  - Data has non-linear interactions, mixed feature types, or moderate noise.
  - You want built-in Out-of-Bag (`oob_score=True`) validation or natural ensemble variance estimates across trees.
- **Avoid When:**
  - You need peak tabular accuracy on large datasets ($n > 100\text{k}$) with lower memory footprint — [Gradient Boosting (`hist_gbr` / `lgbm_regressor` / `xgb_regressor`)](./06-gradient-boosting-regressors.md) is usually more accurate and faster at inference.
  - You need extrapolation outside the training target range (like any tree ensemble, predictions stay within $[\min(y_{\text{train}}), \max(y_{\text{train}})]$).
  - Ultra-low-latency / tiny-RAM edge deployment (100+ deep trees can take tens of MBs).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`02-preprocessing-toolkit`](../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md) — do not duplicate boilerplate here.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Continuous regression ($y \in \mathbb{R}$) | `evaluate_regression` |
| **Feature Types** | Numeric (or ordinal/one-hot encoded categoricals) | `ColumnRoles` |
| **Minimum Data Size + Reason** | Works from $n \ge 100$; more samples let trees grow deeper without noisy leaves | `split_train_val_test` |
| **Feature Scaling** | **Not required** (rank-order splits are scale-invariant) | `numeric_unscaled` |
| **Native Missing Values (`NaN`)** | Supported in `scikit-learn >= 1.4` for `RandomForestRegressor`, though explicit imputation in toolkit recipes is safer for portability | `SimpleImputer` (in recipe) |
| **Native Categoricals** | Not supported — use ordinal or one-hot encoding | `categorical_ordinal` or `categorical_onehot` |
| **Outlier Sensitivity** | **Low** for $x$ feature outliers; **Moderate** for extreme $y$ outliers (averaging dampens individual trees) | [Outliers](../02-preprocessing-toolkit/04-outliers.md) |
| **Class Imbalance Sensitivity** | N/A for classes; rare extreme $y$ values are smoothed toward the mean | — |
| **Multicollinearity Sensitivity** | **Low** for predictions; **High** for `feature_importances_` (credit is split across correlated features) | `compute_permutation_importance` |
| **High-Dimensional Behavior ($p \gg n$)** | Good if `max_features` is tuned down (`'sqrt'` or `0.3`), though very sparse text/one-hot matrices are slower than linear models | `max_features='sqrt'` |
| **Needs Labels** | Yes (`y` continuous array) | — |
| **Toolkit Recipe Name** | `numeric_unscaled` or `categorical_ordinal` | `build_preprocessor` |
| **Common Data Mistakes** | Leaving `n_jobs=None` (single-core slowness), trusting MDI `feature_importances_` over permutation importance, expecting extrapolation | [Common Mistakes](../02-preprocessing-toolkit/15-common-preprocessing-mistakes.md) |

---

## 4. How to Use It (Toolkit Call)

1. Define `ColumnRoles` and split into train/val/test sets.
2. Build `"numeric_unscaled"` (or `"categorical_ordinal"` for mixed data).
3. Pass `"random_forest_regressor"` to `build_training_pipeline` with `n_estimators=100` (or `200–500` for production) and `random_state=42`.
4. Evaluate with `evaluate_regression`.

```python
from ml_toolkit import build_preprocessor, build_training_pipeline, evaluate_regression
prep = build_preprocessor("numeric_unscaled", roles)
pipe = build_training_pipeline(prep, "random_forest_regressor", n_estimators=100, random_state=42).fit(X_train, y_train)
metrics = evaluate_regression(y_test, pipe.predict(X_test))
```

**Observed Output (scratch-verified on `load_diabetes`, $n=442, p=10$, 70/15/15 split, `seed=42`, `n_estimators=100`):**

| Metric | Value |
| :--- | :---: |
| Test RMSE | `56.51` |
| Test MAE | `45.46` |
| Test $R^2$ | `0.415` |

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** Continuous 1D array `y_pred` of shape `(n_samples,)`, bounded within $[\min(y_{\text{train}}), \max(y_{\text{train}})]$.
- **Fitted Attributes:**
  - `estimators_`: list of $B$ fitted `DecisionTreeRegressor` objects (you can compute per-tree predictions `[t.predict(X) for t in rf.estimators_]` to measure ensemble spread).
  - `feature_importances_`: mean impurity decrease across all trees.
  - `oob_score_`, `oob_prediction_`: out-of-bag $R^2$ and predictions when `oob_score=True` and `bootstrap=True`.
- **Post-Processing:** Wrap residuals with [`conformal_residual_interval`](../13-postprocessing-toolkit/05-confidence-and-prediction-intervals.md) for calibrated prediction intervals.

---

## 6. Key Hyperparameters
> Defaults verified against `E:\Learning\ML-scratch\registry_params.json` (`scikit-learn 1.9.1`).

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `n_estimators` | Number of trees in the forest | `100` | `100` to `500` | Lower variance, smoother predictions; linear compute cost (does not overfit) | **High** |
| `max_features` | Fraction/number of features tested per split | `1.0` | `0.3` to `1.0`, `'sqrt'` | Higher = lower bias per tree, higher correlation between trees | **High** |
| `max_depth` | Maximum depth of each tree | `None` | `None`, `6` to `20` | Deeper = lower bias, much larger model RAM | Medium |
| `min_samples_leaf` | Minimum samples in a leaf | `1` | `1` to `20` | Larger = smoother predictions, smaller trees, faster inference | Medium |
| `max_samples` | Fraction/count of rows per bootstrap sample | `None` (=$n$) | `0.5` to `1.0` | Smaller = faster training, more tree diversity | Low |
| `oob_score` | Compute out-of-bag $R^2$ using unused rows | `False` | `True` / `False` | Free internal validation estimate (~36.8% rows per tree) | Low |
| `n_jobs` | Parallel worker threads | `None` | `-1` (all cores) | Speeds up fit/predict linearly with CPU cores | Operational |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** RMSE, MAE, $R^2$ ([`00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md)).
- **Diagnostic Checks:**
  - Check **OOB $R^2$ vs. Validation $R^2$** as a sanity check against leakage.
  - Plot validation RMSE vs. `n_estimators` — verify the curve plateaus cleanly without rising.

### Hand-Worked Numeric Example
Suppose 3 bootstrap trees predict the target at query $\mathbf{x}$ as $\hat{y}_1 = 100$, $\hat{y}_2 = 120$, $\hat{y}_3 = 110$, while true $y = 112$.
1. **Individual tree squared errors:**
   - Tree 1: $(112 - 100)^2 = 144$
   - Tree 2: $(112 - 120)^2 = 64$
   - Tree 3: $(112 - 110)^2 = 4$
   - Average individual tree MSE $= \frac{144 + 64 + 4}{3} = 70.67$ ($\text{RMSE} = 8.41$).
2. **Random Forest ensemble prediction:**
   $$\hat{y}_{\text{RF}} = \frac{100 + 120 + 110}{3} = 110.0$$
3. **Ensemble error:** $(112 - 110)^2 = 4.0$ ($\text{RMSE} = 2.00$) — averaging uncorrelated errors slashes MSE!
4. **Variance formula:** If trees have variance $\sigma^2$ and pairwise correlation $\rho$, ensemble variance is $\rho\sigma^2 + \frac{1-\rho}{B}\sigma^2$.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Huge Pickled Model Size** | `.joblib` file is 500 MB+ | `max_depth=None, min_samples_leaf=1` on large $n$ grows millions of leaves | Set `min_samples_leaf=5–20` or `max_depth=12–16` |
| **Correlated Trees (`max_features=1.0`)** | Forest behaves almost like a single tree | In `RandomForestRegressor`, default `max_features=1.0` uses all features at every split (pure bagging) | Tune `max_features` to `0.3–0.7` or `'sqrt'` |
| **Biased Feature Importance** | High-cardinality numeric/ID columns rank #1 | Impurity-based MDI favors features with many split points | Use `compute_permutation_importance` on validation data |
| **Failure on Linear Trends** | Test error spikes on out-of-range future values | Tree leaves cannot extrapolate beyond training $\min/\max(y)$ | Detrend target or use linear/GLM models |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Random Forest Regressor | Decision Tree Regressor | Gradient Boosting (`hist_gbr` / `lgbm_regressor`) |
| :--- | :--- | :--- | :--- |
| **Ensemble Strategy** | Bagging (parallel, independent) | Single tree | Boosting (sequential, residual-fitting) |
| **Overfitting Risk with More Trees** | Does not overfit as $B \to \infty$ | N/A | Can overfit if `n_estimators` too high without early stopping |
| **Tuning Difficulty** | Very easy (good defaults) | Easy | Moderate (`learning_rate`, `max_depth`, `n_estimators`) |
| **Peak Accuracy on Tabular Data** | Strong | Weak | Usually strongest |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] How does Random Forest reduce variance compared to a single Decision Tree?</summary>

- **Concise Answer:** It averages $B$ trees trained on bootstrap samples with random feature subsets (`max_features`) at each split. Averaging reduces variance by $\rho\sigma^2 + \frac{1-\rho}{B}\sigma^2$, where `max_features` lowers the pairwise tree correlation $\rho$.
- **Go Deeper:** Note that in `scikit-learn`, `RandomForestRegressor` defaults to `max_features=1.0` (bagging all features), unlike `RandomForestClassifier` which defaults to `'sqrt'`.
- **Common Trap:** Saying Random Forest reduces *bias* — bagging leaves bias roughly equal to a single unpruned tree (or slightly higher due to bootstrap/subsampling) and primarily reduces variance.
</details>

<details>
<summary>2. [Basic] Does increasing n_estimators cause Random Forest to overfit?</summary>

- **Concise Answer:** No. As $B \to \infty$, the variance term $\frac{1-\rho}{B}\sigma^2 \to 0$ and the generalization error converges to a finite limit $\rho\sigma^2$ without increasing.
- **Go Deeper:** Overfitting in Random Forest comes from individual trees being too deep (`min_samples_leaf=1`) on noisy data, not from having too many trees.
- **Common Trap:** Confusing Random Forest with Gradient Boosting, where increasing `n_estimators` *can* overfit because each new tree actively fits remaining training residuals.
</details>

<details>
<summary>3. [Intermediate] What is Out-of-Bag (OOB) error and why is ~36.8% of data left out per tree?</summary>

- **Concise Answer:** Each bootstrap sample draws $n$ rows with replacement. The probability a specific row is never picked in $n$ draws is $(1 - 1/n)^n \to e^{-1} \approx 0.368$. Evaluating each row using only the ~36.8% of trees that didn't train on it gives a free validation score (`oob_score=True`).
- **Go Deeper:** OOB is great for quick checks, though for time-series or grouped data you still need `TimeSeriesSplit` or `GroupKFold` because row-level bootstrapping leaks temporal/group neighbors.
- **Common Trap:** Using `oob_score=True` when `bootstrap=False` (raises an error) or on time-series data.
</details>

<details>
<summary>4. [Intermediate] Why is Random Forest less sensitive to hyperparameters than Gradient Boosting?</summary>

- **Concise Answer:** Because trees are trained independently and averaged, bad splits in a few trees cancel out. In boosting, each tree corrects the previous ensemble's errors, so a too-high `learning_rate` or `max_depth` compounds errors sequentially.
- **Go Deeper:** Random Forest is also trivially parallelizable across trees, whereas boosting is sequential across trees (parallelized within each tree's split search).
- **Common Trap:** Assuming Random Forest therefore always beats boosting — well-tuned boosting (`xgb_regressor`, `lgbm_regressor`, `hist_gbr`) usually achieves lower RMSE on structured tabular datasets.
</details>

<details>
<summary>5. [Advanced] Compare Random Forest with ExtraTreesRegressor (Extremely Randomized Trees).</summary>

- **Concise Answer:** `RandomForestRegressor` searches for the *optimal* threshold for each candidate feature, whereas `ExtraTreesRegressor` picks a *random* threshold for each candidate feature and selects the best among those random cuts (often without bootstrapping).
- **Go Deeper:** ExtraTrees is faster to train and has lower variance (more decorrelated trees) at the cost of slightly higher bias, which can win on noisy high-dimensional data.
- **Common Trap:** Assuming ExtraTrees is always less accurate — on smooth or noisy continuous surfaces, random thresholds act as implicit smoothing and can beat standard Random Forest.
</details>

---

## 11. Further Reading
- [scikit-learn RandomForestRegressor Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestRegressor.html)
- [scikit-learn Ensemble Methods User Guide](https://scikit-learn.org/stable/modules/ensemble.html#forests-of-randomized-trees)

---

**Navigation:** [Prev: Decision Tree Regressor](./04-decision-tree-regressor.md) | [Module Index](./README.md) | [Next: Gradient Boosting Regressors](./06-gradient-boosting-regressors.md)

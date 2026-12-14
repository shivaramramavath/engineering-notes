# Gradient Boosting Regressors (`gbr`, `hist_gbr`, `xgb_regressor`, `lgbm_regressor`) (Model Card)

> Sequential tree ensembles that fit each new shallow tree to the negative gradient (pseudo-residuals) of the loss function, delivering state-of-the-art accuracy on tabular regression.

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Ensemble / Regression) |
| **Level** | Intermediate |
| **Prerequisites** | [Decision Tree Regressor](./04-decision-tree-regressor.md), [Random Forest Regressor](./05-random-forest-regressor.md) |
| **Time to Read** | 25 minutes |
| **Status** | Complete (`gbr`, `hist_gbr`, `xgb_regressor`, `lgbm_regressor` verified; CatBoost `1.2.10` unverified locally — not installed in scratch env) |
| **Library Baseline** | `scikit-learn 1.9.1`, `XGBoost 3.4.1`, `LightGBM 4.7.0`, Python `3.14.0` |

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
- **Core Idea:** Unlike Random Forest (independent deep trees averaged together), Gradient Boosting builds an **additive ensemble** of $M$ shallow trees sequentially:
  $$F_M(\mathbf{x}) = F_0(\mathbf{x}) + \eta \sum_{m=1}^{M} h_m(\mathbf{x})$$
  At step $m$, tree $h_m$ is fit to the negative gradient of the loss $r_{im} = -\left[\frac{\partial L(y_i, F(\mathbf{x}_i))}{\partial F(\mathbf{x}_i)}\right]_{F = F_{m-1}}$. For squared error $L = \frac{1}{2}(y - F)^2$, the negative gradient is simply the **residual** $y_i - F_{m-1}(\mathbf{x}_i)$.
- **Family Variants in `ml_toolkit`:**
  - `gbr` (`GradientBoostingRegressor`): exact greedy splits; slower for $n > 10\text{k}$.
  - `hist_gbr` (`HistGradientBoostingRegressor`): LightGBM-inspired histogram binning (`max_bins=255`), native `NaN` & categorical support, orders of magnitude faster than `gbr`.
  - `xgb_regressor` (`XGBRegressor`): second-order Taylor (gradient + Hessian) splits, $L_1$/$L_2$ leaf regularization, `enable_categorical=True`, GPU support.
  - `lgbm_regressor` (`LGBMRegressor`): leaf-wise (`num_leaves=31`) growth, histogram binning, very fast on large $n$ and $p$.
  - **CatBoost (`CatBoostRegressor` `1.2.10`):** symmetric (oblivious) trees + ordered target statistics for high-cardinality categoricals (*unverified (not installed in local scratch env)*).
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    F0["Initial Prediction F0 = mean(y)"] --> R["Compute Pseudo-Residuals r_m"]
    R --> T["Fit Shallow Tree h_m to r_m"]
    T --> U["Update F_m = F_{m-1} + lr * h_m"]
    U -->|"Repeat M times"| R
    U --> Y["Final Prediction F_M"]
```

- **Complexity:** Histogram variants (`hist_gbr`, `xgb_regressor`, `lgbm_regressor`): Training $O(M \cdot n_{\text{bins}} \cdot p \cdot \text{depth})$ (near-linear in $n$); Inference $O(M \cdot \text{depth})$.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You want **maximum predictive accuracy** on medium-to-large tabular datasets ($n \ge 1{,}000$).
  - Data has missing values, mixed numeric/categorical columns, and complex non-linear interactions.
  - You want built-in support for custom losses (squared, absolute/L1, Huber, quantile, Poisson).
- **Avoid When:**
  - Dataset is tiny ($n < 200$) — boosting can easily memorize noise unless heavily regularized (prefer [Ridge](./01-ridge-lasso-elasticnet.md) or [Random Forest](./05-random-forest-regressor.md)).
  - You need extrapolation of a linear trend beyond training bounds.
  - Unstructured raw images, audio, or long text (use neural networks / transformers).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`02-preprocessing-toolkit`](../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md) — do not duplicate boilerplate here.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Continuous, count, or quantile regression | `evaluate_regression` |
| **Feature Types** | Numeric + categorical (native categorical support in `hist_gbr`, `xgb_regressor`, `lgbm_regressor`) | `ColumnRoles` |
| **Minimum Data Size + Reason** | $n \ge 500$ recommended; default `min_samples_leaf=20` / `min_child_samples=20` prevents tiny leaves | `split_train_val_test` |
| **Feature Scaling** | **Not required** (tree splits are monotone-invariant) | `numeric_unscaled` |
| **Native Missing Values (`NaN`)** | **Supported natively** by `hist_gbr`, `xgb_regressor`, `lgbm_regressor` (learned default branch); `gbr` needs imputation | `SimpleImputer` (in recipe) |
| **Native Categoricals** | **Supported** in `hist_gbr` (`categorical_features='from_dtype'`), `xgb_regressor` (`enable_categorical=True`), `lgbm_regressor` (pandas `category` dtype) | `categorical_ordinal` |
| **Outlier Sensitivity** | **Low** for $x$; **High** for $y$ under `squared_error`, **Low** under `absolute_error` or `huber` | [Outliers](../02-preprocessing-toolkit/04-outliers.md) |
| **Class Imbalance Sensitivity** | N/A for classes; skewed $y$ benefits from `loss='absolute_error'`, `huber`, or log-transform | [Inverse Transforms](../13-postprocessing-toolkit/01-inverse-transforms.md) |
| **Multicollinearity Sensitivity** | **Low** for predictions; splits credit across correlated features in importance | `compute_permutation_importance` |
| **High-Dimensional Behavior ($p \gg n$)** | Good with `colsample_bytree < 1.0` and `reg_lambda`, though slower than linear models on 50k+ sparse TF-IDF cols | `colsample_bytree` |
| **Needs Labels** | Yes (`y` continuous array) | — |
| **Toolkit Recipe Name** | `numeric_unscaled` or `categorical_ordinal` | `build_preprocessor` |
| **Common Data Mistakes** | Using `gbr` instead of `hist_gbr` on 100k+ rows, forgetting early stopping with high `n_estimators`, one-hot encoding high-cardinality categoricals unnecessarily | [Common Mistakes](../02-preprocessing-toolkit/15-common-preprocessing-mistakes.md) |

---

## 4. How to Use It (Toolkit Call)

1. Define `ColumnRoles` and split into train/val/test sets.
2. Build `"numeric_unscaled"` (or `"categorical_ordinal"` for mixed features).
3. Choose `"hist_gbr"`, `"xgb_regressor"`, `"lgbm_regressor"`, or `"gbr"` in `build_training_pipeline` with `learning_rate <= 0.1` and early stopping on larger datasets.
4. Evaluate with `evaluate_regression`.

```python
from ml_toolkit import build_preprocessor, build_training_pipeline, evaluate_regression
prep = build_preprocessor("numeric_unscaled", roles)
pipe = build_training_pipeline(prep, "hist_gbr", max_iter=100, random_state=42).fit(X_train, y_train)
metrics = evaluate_regression(y_test, pipe.predict(X_test))
```

**Observed Output (scratch-verified on `load_diabetes`, $n=442, p=10$, 70/15/15 split, `seed=42`):**

| Registry Key (`params`) | Test RMSE | Test MAE | Test $R^2$ |
| :--- | :---: | :---: | :---: |
| `gbr` (`n_estimators=100`) | `56.36` | `44.79` | `0.419` |
| `hist_gbr` (`max_iter=100`) | `58.85` | `45.43` | `0.366` |
| `xgb_regressor` (`n_estimators=100`) | `60.39` | `48.67` | `0.332` |
| `lgbm_regressor` (`n_estimators=100`) | `59.07` | `45.98` | `0.361` |

*(On small $n=442$, `hist_gbr`/`lgbm_regressor` with default `min_samples_leaf=20` and `learning_rate=0.1`–`0.3` are slightly under-regularized or coarse compared to `gbr` `max_depth=3`; on $n \ge 5\text{k}$, histogram boosters pull far ahead.)*

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** Continuous 1D array `y_pred` of shape `(n_samples,)`.
- **Fitted Attributes:**
  - `feature_importances_` (`gbr`, `xgb_regressor`, `lgbm_regressor`; use `compute_permutation_importance` for `hist_gbr`).
  - `n_iter_` / `best_iteration` (when early stopping is enabled).
- **Post-Processing:** Pair with [`conformal_residual_interval`](../13-postprocessing-toolkit/05-confidence-and-prediction-intervals.md) or train with quantile loss (`loss='quantile'`) for intervals.

---

## 6. Key Hyperparameters
> Defaults verified against `E:\Learning\ML-scratch\registry_params.json` (`scikit-learn 1.9.1`, `XGBoost 3.4.1`, `LightGBM 4.7.0`).

| Parameter | Variants | Default | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `learning_rate` | All | `0.1` (`None` $\to 0.3$ in XGB) | `0.01` to `0.1` | Faster fit per tree, higher risk of overfitting | **High** |
| `n_estimators` / `max_iter` | `gbr`/`xgb`/`lgbm` / `hist_gbr` | `100` (`None` $\to 100$ in XGB) | `100` to `3000` (with early stopping) | Lower bias, higher variance if too large | **High** |
| `max_depth` / `max_leaf_nodes` / `num_leaves` | `gbr`/`xgb` / `hist_gbr` / `lgbm` | `3` / `31` / `31` (`None` $\to 6$ in XGB) | Depth `3–8`, Leaves `15–63` | Captures higher-order interactions, increases overfitting | **High** |
| `min_samples_leaf` / `min_child_samples` | `hist_gbr` / `lgbm` (`1` in `gbr`) | `20` (`1` in `gbr`) | `10` to `100` | Prevents tiny noisy leaves, strong regularizer | Medium |
| `subsample` / `colsample_bytree` | `gbr`, `xgb`, `lgbm` (`max_features` in `hist_gbr`) | `1.0` (`None` $\to 1.0$ in XGB) | `0.6` to `0.9` | Stochastic boosting; reduces variance and speeds training | Medium |
| `l2_regularization` / `reg_lambda` | `hist_gbr` / `xgb`, `lgbm` | `0.0` (`None` $\to 1.0$ in XGB) | `0.0` to `10.0` | Shrinks leaf weights, reduces overfitting | Medium |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** RMSE, MAE, $R^2$ ([`00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md)).
- **Diagnostic Checks:**
  - **Train vs. Validation Learning Curve by Iteration:** Stop at the minimum validation loss (`early_stopping=True` / `early_stopping_rounds`).

### Hand-Worked Numeric Example (2 Steps of Squared-Error Boosting)
Suppose 3 samples have true targets $y = [10, 20, 30]$ and learning rate $\eta = 0.5$.
1. **Step 0 (Initial constant):** $F_0 = \bar{y} = 20.0$. Residuals $r_1 = y - F_0 = [-10, 0, +10]$.
2. **Step 1 (Fit shallow stump $h_1$ to $r_1$):** Suppose $h_1$ splits sample 1 left and samples 2–3 right, predicting $h_1 = [-10, +5, +5]$.
3. **Update:** $F_1 = F_0 + 0.5 \cdot h_1 = [20 - 5,\; 20 + 2.5,\; 20 + 2.5] = [15.0,\; 22.5,\; 22.5]$.
4. **New residuals:** $r_2 = y - F_1 = [-5.0,\; -2.5,\; +7.5]$. Notice MSE dropped from $\frac{100+0+100}{3} = 66.7$ to $\frac{25+6.25+56.25}{3} = 29.2$ in one step!

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Overfitting Too Many Trees** | Train RMSE $\to 0$, Val RMSE rises after iter 200 | Boosting fits noise residuals when `n_estimators` is too large | Enable `early_stopping` on a validation split and lower `learning_rate` |
| **LightGBM Overfits Small Data** | `num_leaves=31` memorizes small $n$ | Leaf-wise growth creates deep asymmetric paths | Set `max_depth=4–6`, lower `num_leaves=15`, raise `min_child_samples=30` |
| **Slow `gbr` on Large $n$** | `GradientBoostingRegressor` takes minutes | Exact split finding without histogram binning | Switch to `hist_gbr`, `lgbm_regressor`, or `xgb_regressor` |
| **High-Cardinality One-Hot Slowdown** | Huge memory & poor splits | One-hot creates sparse binary columns that trees split poorly | Pass `category` dtype natively to `hist_gbr`/`lgbm`/`xgb` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | `hist_gbr` | `xgb_regressor` | `lgbm_regressor` | `CatBoostRegressor` (unverified locally) |
| :--- | :--- | :--- | :--- | :--- |
| **Tree Growth** | Leaf-wise (`max_leaf_nodes`) | Depth-wise (default) | Leaf-wise (`num_leaves`) | Symmetric (oblivious) |
| **Native Categoricals** | Yes (`from_dtype`) | Yes (`enable_categorical=True`) | Yes (`category` dtype) | Yes (ordered target stats) |
| **Speed on Large $n$** | Very fast | Very fast (GPU option) | Fastest CPU | Fast (GPU option) |
| **Install Footprint** | Built into `scikit-learn` | Separate package | Separate package | Separate package |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What is the core difference between Bagging (Random Forest) and Boosting (GBR)?</summary>

- **Concise Answer:** Bagging trains deep, independent trees in parallel on bootstrap samples to reduce **variance**. Boosting trains shallow, dependent trees sequentially, each fitting the previous ensemble's residuals/gradients to reduce **bias**.
- **Go Deeper:** Because boosting reduces bias sequentially, it can overfit if run for too many iterations without early stopping, whereas Random Forest does not overfit with more trees.
- **Common Trap:** Saying Random Forest and Gradient Boosting use the same tree depth — RF uses deep trees (`max_depth=None`), while GBR uses shallow weak learners (`max_depth=3–6`).
</details>

<details>
<summary>2. [Basic] Why do we use a small learning_rate (shrinkage) like 0.05–0.1?</summary>

- **Concise Answer:** Shrinking each tree's contribution by $\eta < 1$ prevents any single tree from over-correcting residuals, allowing later trees to refine different regions and consistently improving generalization when paired with more trees (`n_estimators`).
- **Go Deeper:** There is an inverse trade-off: halving `learning_rate` roughly requires doubling `n_estimators` (up to early stopping).
- **Common Trap:** Tuning `n_estimators` without lowering `learning_rate` from a high value like `0.3`.
</details>

<details>
<summary>3. [Intermediate] How does histogram binning (hist_gbr / LightGBM / XGBoost hist) speed up training?</summary>

- **Concise Answer:** Instead of sorting $n$ continuous values at every node ($O(n \log n)$), histogram methods bucket each feature into $B \le 255$ discrete bins once before training, reducing split search to $O(B)$ bin-gradient sums.
- **Go Deeper:** Binning also acts as mild regularization against exact threshold overfitting and cuts memory usage via `uint8` storage.
- **Common Trap:** Assuming histogram binning hurts accuracy — on datasets with $n \ge 5\text{k}$, 255 bins match exact splits while running $10\text{–}50\times$ faster.
</details>

<details>
<summary>4. [Intermediate] Explain second-order gradient boosting (XGBoost) vs. first-order (classic GBR).</summary>

- **Concise Answer:** Classic GBR uses only the first derivative (gradient $g_i$) to fit residuals and sometimes a line search for leaf values. XGBoost uses a second-order Taylor expansion (gradient $g_i$ and Hessian $h_i$) to compute closed-form regularized leaf weights $w_j^* = -\frac{\sum g_i}{\sum h_i + \lambda}$ and exact split gain.
- **Go Deeper:** Using both $g_i$ and $h_i$ acts like Newton's method in function space, converging faster on non-quadratic losses (log-loss, Poisson, Huber).
- **Common Trap:** Thinking Hessians change squared-error splits dramatically — for squared error $h_i = 1$ everywhere, so the main win is the built-in $L_2$ leaf penalty $\lambda$.
</details>

<details>
<summary>5. [Advanced] Why does LightGBM grow trees leaf-wise instead of depth-wise, and what is the risk?</summary>

- **Concise Answer:** Leaf-wise growth splits whichever single leaf yields the largest loss reduction, achieving lower training loss with fewer nodes than balanced depth-wise growth. The risk is creating deep, narrow branches that overfit small datasets unless `max_depth` and `min_child_samples` are constrained.
- **Go Deeper:** `num_leaves` should satisfy $\text{num\_leaves} < 2^{\text{max\_depth}}$ when both are set, to keep trees from becoming overly bushy.
- **Common Trap:** Leaving `max_depth=-1` and `num_leaves=31` on a small dataset ($n < 1{,}000$) and wondering why validation error spikes.
</details>

---

## 11. Further Reading
- [scikit-learn HistGradientBoostingRegressor Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.HistGradientBoostingRegressor.html)
- [XGBoost Python API Reference](https://xgboost.readthedocs.io/en/stable/python/python_api.html)
- [LightGBM LGBMRegressor Documentation](https://lightgbm.readthedocs.io/en/stable/pythonapi/lightgbm.LGBMRegressor.html)

---

**Navigation:** [Prev: Random Forest Regressor](./05-random-forest-regressor.md) | [Module Index](./README.md) | [Next: Support Vector Regression (SVR)](./07-svr.md)

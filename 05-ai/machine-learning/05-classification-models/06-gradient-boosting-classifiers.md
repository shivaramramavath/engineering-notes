# Gradient Boosting Classifiers (Model Card)

> Sequential tree ensembles (`gbc`, `hist_gbc`, `xgb_classifier`, `lgbm_classifier`, and CatBoost) that fit each new shallow tree to the negative gradient (pseudo-residuals) of log-loss, delivering state-of-the-art tabular classification accuracy.

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Classification — Boosted Tree Ensemble) |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [`04-decision-tree-classifier.md`](./04-decision-tree-classifier.md), [`05-random-forest-classifier.md`](./05-random-forest-classifier.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (`gbc`, `hist_gbc`, `xgb_classifier`, `lgbm_classifier` verified locally; CatBoost marked unverified locally) |
| **Library Baseline** | `scikit-learn 1.9.1`, `xgboost 3.4.1`, `lightgbm 4.7.0` (`catboost 1.2.10` upstream, not installed locally) |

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
- **Core Idea:** Gradient Boosting builds an additive model in **log-odds space**: $F_M(\mathbf{x}) = F_0(\mathbf{x}) + \eta \sum_{m=1}^M h_m(\mathbf{x})$, where $\hat{p} = \sigma(F_M(\mathbf{x}))$. At step $m$, tree $h_m$ is fit to the negative gradient of log-loss with respect to current log-odds:
  $$r_{i,m} = -\frac{\partial \mathcal{L}(y_i, F_{m-1}(\mathbf{x}_i))}{\partial F_{m-1}(\mathbf{x}_i)} = y_i - \hat{p}_{i,m-1}$$
  - `gbc` (`GradientBoostingClassifier`): Exact greedy splits; slower on $N > 50\text{k}$.
  - `hist_gbc` (`HistGradientBoostingClassifier`): LightGBM-inspired histogram binning (255 bins), fast, native `NaN` & categorical support.
  - `xgb_classifier` (`XGBClassifier`): Second-order Newton steps (gradients + Hessians $p(1-p)$), L1/L2 leaf regularization, native `NaN` & categoricals (`enable_categorical=True`).
  - `lgbm_classifier` (`LGBMClassifier`): Leaf-wise (`num_leaves`) growth + histogram binning; fastest on wide/large tabular data.
  - **CatBoost** (`CatBoostClassifier` — *unverified (not installed in local scratch env)*): Symmetric (oblivious) trees and ordered target statistics for categoricals.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    F0["Initial Log-Odds F_0"] --> P["Probabilities p = sigmoid(F)"]
    P --> R["Pseudo-Residuals r = y - p"]
    R --> T["Fit Shallow Tree h_m (with Newton/Hist splits)"]
    T --> U["Update F_m = F_{m-1} + lr * h_m"]
    U --> P
```

- **Hand-Worked Numeric Example (1 Boosting Step):** Suppose initial log-odds $F_0 = 0.0 \implies \hat{p}_0 = \sigma(0) = 0.5$ for two samples: Sample A ($y=1$) and Sample B ($y=0$).
  1. **Residuals:** $r_A = 1 - 0.5 = +0.5$, $r_B = 0 - 0.5 = -0.5$.
  2. **Tree 1** puts A in leaf 1 with Newton leaf value $\gamma_1 = \frac{\sum r_i}{\sum \hat{p}_i(1-\hat{p}_i)} = \frac{0.5}{0.25} = +2.0$, and B in leaf 2 with $\gamma_2 = \frac{-0.5}{0.25} = -2.0$.
  3. **Update with `learning_rate` $\eta = 0.1$:** $F_1(A) = 0 + 0.1(2.0) = +0.2 \implies \hat{p}_1(A) = \sigma(0.2) \approx 0.550$; $F_1(B) = -0.2 \implies \hat{p}_1(B) \approx 0.450$.
- **Complexity:** Histogram GBDTs (`hist_gbc`, `xgb_classifier`, `lgbm_classifier`) train in $O(M \cdot N \cdot d)$ with 255-bin histograms; Inference $O(M \cdot \text{depth})$.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Tabular classification ($N \ge 500$ to millions of rows) where maximum predictive accuracy is the goal.
  - Data has mixed feature types, missing values (`NaN`), and non-linear interactions.
- **Avoid When:**
  - Ultra-high-dimensional sparse text/bag-of-words ($d > 50\text{k}$ — use `logistic_regression`).
  - Tiny datasets ($N < 200$) where boosting easily memorizes noise (`logistic_regression` or `gaussian_nb` are safer).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`../02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md).

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Binary & multiclass classification | `get_model("hist_gbc")` / `"xgb_classifier"` / `"lgbm_classifier"` |
| **Feature Types** | Numeric and categoricals | `build_preprocessor(...)` |
| **Min Data Size + Reason** | Prefer $N \ge 500$ (needs validation split for early stopping) | — |
| **Scaling** | **Not required** | `numeric_unscaled` |
| **Native NaN** | **Supported** by `hist_gbc`, `xgb_classifier`, `lgbm_classifier`, CatBoost (not `gbc`) | — |
| **Native Categoricals** | **Supported** by `hist_gbc` (`from_dtype`), `xgb_classifier` (`enable_categorical=True`), `lgbm_classifier`, CatBoost | `categorical_ordinal` |
| **Outlier Sensitivity** | Low for feature outliers (rank/bin-based); Moderate for label noise | Tune `learning_rate` / `min_samples_leaf` |
| **Class Imbalance Sensitivity** | Moderate (handles well with `scale_pos_weight` in XGB or `class_weight` in HistGB/LGBM) | `class_weight` / threshold tuning |
| **Multicollinearity Sensitivity** | Low for predictions; splits importance across correlated features | SHAP / permutation importance |
| **High-Dim Behavior** | Good on dense tabular; slower on ultra-wide sparse text | — |
| **Needs Labels** | Yes | — |
| **Toolkit Recipe Name** | `numeric_unscaled` or `categorical_ordinal` | `build_preprocessor` |
| **Common Data Mistakes** | Using exact `gbc` on 500k rows; omitting early stopping; forgetting `learning_rate` + `n_estimators` trade-off | Use `hist_gbc` / `lgbm_classifier` |

---

## 4. How to Use It (Toolkit Call)

1. Use `numeric_unscaled` or `categorical_ordinal` via `build_preprocessor`.
2. Choose `"hist_gbc"` (zero extra dependencies), `"xgb_classifier"`, or `"lgbm_classifier"`.
3. Fit with early stopping (built into `hist_gbc` via `early_stopping='auto'`) and evaluate probabilities.

```python
from ml_toolkit import build_preprocessor, build_training_pipeline, evaluate_classification
prep = build_preprocessor("categorical_ordinal", roles)
pipe = build_training_pipeline(prep, "hist_gbc", learning_rate=0.05, max_iter=300)
pipe.fit(X_train, y_train)
metrics = evaluate_classification(y_test, pipe.predict(X_test), pipe.predict_proba(X_test))
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** `predict(X)` returns `(N,)` class labels; `predict_proba(X)` returns `(N, K)` probabilities via sigmoid/softmax over summed tree log-odds.
- **Learned Artifacts:** Additive tree ensemble, `feature_importances_` (XGB/LGBM/GBC), `n_iter_` (`hist_gbc`).
- **Calibration / Uncertainty:** Because GBDTs minimize log-loss directly, probabilities are often reasonably well-calibrated, though deep/overfit ensembles can become overconfident; verify with a reliability diagram ([`../13-postprocessing-toolkit/02-probability-calibration.md`](../13-postprocessing-toolkit/02-probability-calibration.md)).

---

## 6. Key Hyperparameters
> Defaults verified from `scikit-learn 1.9.1`, `xgboost 3.4.1`, `lightgbm 4.7.0` (`registry_params.json`).

| Model | Parameter | Default | Typical Range | Effect When Increased | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| All | `learning_rate` | `0.1` (`hist_gbc`/`lgbm`/`gbc`), `None` (`0.3` in XGB) | `0.01`–`0.2` | Faster convergence, higher overfitting risk if too large | **Tune first** |
| All | `n_estimators` / `max_iter` | `100` (`None` $\to 100$ in XGB) | `100`–`2000` (with early stopping) | Lower bias, higher variance & training time | **Tune first** |
| `hist_gbc` / `lgbm` | `max_leaf_nodes` / `num_leaves` | `31` | `15`–`127` | More complex per-tree interactions; watch overfitting | **Tune first** |
| `xgb` / `gbc` | `max_depth` | `3` (`gbc`), `None` (`6` in XGB) | `3`–`10` | Deeper interactions per tree; higher variance | **Tune first** |
| `hist_gbc` / `lgbm` | `min_samples_leaf` / `min_child_samples` | `20` | `10`–`100` | Stronger leaf regularization, smoother probabilities | Medium |
| `xgb` / `lgbm` | `subsample` & `colsample_bytree` | `1.0` (`None` $\to 1.0$ in XGB) | `0.6`–`0.9` | Adds stochasticity, reduces variance & speeds up training | Medium |
| `hist_gbc` / `xgb` / `lgbm` | `l2_regularization` / `reg_lambda` | `0.0` (`hist_gbc`/`lgbm`), `None` (`1.0` in XGB) | `0.0`–`10.0` | Shrinks leaf weights, prevents extreme log-odds | Medium |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Log-loss, ROC-AUC, PR-AUC; see [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:** Monitor train vs validation log-loss across boosting iterations to confirm early stopping triggers before overfitting; inspect SHAP values for feature behavior.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Overfitting on noisy data | Train log-loss $\to 0$, val log-loss rises | Too many trees + high `learning_rate` / `num_leaves` | Lower `learning_rate`, enable early stopping, increase `min_samples_leaf` |
| Slow `gbc` on large data | Minutes per fit | Exact split finding in `GradientBoostingClassifier` | Switch to `hist_gbc`, `lgbm_classifier`, or `xgb_classifier` |
| LightGBM overfitting small $N$ | Deep asymmetric trees memorize noise | Leaf-wise `num_leaves=31` without `max_depth` cap | Set `max_depth=4..6` and `min_child_samples=30..50` |
| CatBoost unverified locally | `ImportError: No module named 'catboost'` | `catboost` is not installed in local scratch env | Use `hist_gbc`, `xgb_classifier`, or `lgbm_classifier` locally |

---

## 9. Comparison with Nearest Alternatives

| Dimension | `hist_gbc` | `xgb_classifier` | `lgbm_classifier` | CatBoost *(unverified locally)* |
| :--- | :--- | :--- | :--- | :--- |
| **Tree Growth** | Leaf-wise (capped) | Depth-wise (default) | Leaf-wise (`num_leaves`) | Symmetric (oblivious) |
| **Native NaN & Categoricals** | Yes | Yes | Yes | Yes (ordered target stats) |
| **Speed on Large Tabular** | Very fast | Fast (`tree_method='hist'`) | Fastest | Moderate (fast on GPU) |
| **Extra Dependency** | None (built into sklearn) | `xgboost` | `lightgbm` | `catboost` |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] How does Gradient Boosting differ from Random Forest?</summary>

- **Concise Answer:** Random Forest trains deep trees **independently in parallel** on bootstrap samples and averages them to reduce variance. Gradient Boosting trains shallow trees **sequentially**, where each tree fits the negative gradient (errors) of the previous ensemble to reduce bias.
- **Go Deeper:** Because GBDTs fit residuals sequentially, adding too many trees without regularization/early stopping *can* overfit, unlike Random Forest.
- **Common Trap:** Saying AdaBoost and Gradient Boosting are identical — AdaBoost reweights misclassified samples, whereas GBDT fits pseudo-residuals of any differentiable loss.
</details>

<details>
<summary>2. [Basic] Why is `learning_rate` (shrinkage) usually lowered when increasing `n_estimators`?</summary>

- **Concise Answer:** Smaller `learning_rate` ($\eta \in [0.01, 0.05]$) takes smaller steps in function space, allowing more trees to correct subtle errors smoothly without overshooting or overfitting early.
- **Go Deeper:** Rule of thumb: halving `learning_rate` roughly doubles the optimal `n_estimators`, trading compute time for better generalization.
- **Common Trap:** Lowering `learning_rate` to `0.01` while leaving `n_estimators=100` (severe underfitting).
</details>

<details>
<summary>3. [Intermediate] How do `hist_gbc` and `lgbm_classifier` achieve 10x–50x speedups over `gbc`?</summary>

- **Concise Answer:** Instead of sorting continuous features at every node ($O(N \log N)$), they bucket continuous features into $\le 255$ discrete histogram bins once before training, turning split search into fast $O(\text{bins})$ integer histogram scans.
- **Go Deeper:** Subtraction trick: a sibling node's histogram is computed as `parent_hist - child_hist`, cutting work in half.
- **Common Trap:** Assuming 255-bin quantization hurts accuracy — in practice, the slight regularization often *improves* generalization.
</details>

<details>
<summary>4. [Intermediate] Contrast LightGBM's leaf-wise growth vs XGBoost's default depth-wise growth.</summary>

- **Concise Answer:** Depth-wise (`max_depth`) expands all nodes at the current depth evenly. Leaf-wise (`num_leaves`) always splits whichever single leaf yields the highest loss reduction, converging faster with fewer nodes — but risking overfitting on small datasets unless `max_depth` or `min_child_samples` is constrained.
- **Go Deeper:** A balanced binary tree of depth $d$ has $2^d$ leaves; in LightGBM, keep `num_leaves < 2**max_depth`.
- **Common Trap:** Setting `num_leaves=128` on a 1,000-row dataset.
</details>

<details>
<summary>5. [Advanced] Why does XGBoost use second-order gradients (Hessians) in addition to first-order gradients?</summary>

- **Concise Answer:** Using a second-order Taylor expansion $\mathcal{L} \approx \sum_i [g_i f_t(\mathbf{x}_i) + \frac{1}{2} h_i f_t(\mathbf{x}_i)^2]$ gives both a closed-form optimal leaf weight $w_j^* = -\frac{\sum_{i \in I_j} g_i}{\sum_{i \in I_j} h_i + \lambda}$ and an exact split gain formula, acting like Newton's method for faster, better-scaled steps.
- **Go Deeper:** For binary log-loss, $g_i = \hat{p}_i - y_i$ and $h_i = \hat{p}_i(1 - \hat{p}_i)$. Notice how `min_child_weight` in XGBoost sums $h_i$, preventing splits on leaves with very confident ($p \approx 0$ or $1$) samples!
- **Common Trap:** Thinking `min_child_weight` in XGBoost means "minimum sample count" (it's minimum sum of Hessians $h_i$, unlike `min_child_samples` in LightGBM).
</details>

---

## 11. Further Reading
- [scikit-learn HistGradientBoostingClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.HistGradientBoostingClassifier.html)
- [XGBoost Documentation](https://xgboost.readthedocs.io/en/stable/) | [LightGBM Documentation](https://lightgbm.readthedocs.io/en/stable/) | [CatBoost Documentation](https://catboost.ai/docs/)

---

**Navigation:** [Prev: 05 — Random Forest Classifier](./05-random-forest-classifier.md) | [Module Index](./README.md) | [Next: 07 — AdaBoost](./07-adaboost.md)

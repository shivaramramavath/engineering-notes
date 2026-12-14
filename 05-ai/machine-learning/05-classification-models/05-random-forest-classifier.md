# Random Forest Classifier (Model Card)

> A bagging ensemble of decorrelated decision trees trained on bootstrap samples with random feature subsampling (`max_features='sqrt'`) at each split, averaging predicted class probabilities to slash variance.

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Classification — Bagged Tree Ensemble) |
| **Level** | Beginner / Intermediate |
| **Prerequisites** | [`04-decision-tree-classifier.md`](./04-decision-tree-classifier.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (verified against `scikit-learn 1.9.1`) |
| **Library Baseline** | `scikit-learn 1.9.1` (`sklearn.ensemble.RandomForestClassifier`) |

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
- **Core Idea:** A single deep Decision Tree has low bias and high variance. Random Forest reduces variance by training $T$ deep trees independently in parallel, introducing two sources of randomness:
  1. **Bagging:** Each tree trains on a bootstrap sample (sampling $N$ rows with replacement, leaving ~36.8% out-of-bag).
  2. **Feature Subsampling:** At every split, only $m = \lfloor \sqrt{d} \rfloor$ random features are considered (`max_features='sqrt'`), decorrelating trees so strong predictors don't dominate every tree.
  Final probabilities average across all $T$ trees: $\hat{p}_k(\mathbf{x}) = \frac{1}{T} \sum_{t=1}^T \hat{p}_{t,k}(\mathbf{x})$.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    D["Training Data (N, d)"] --> B1["Bootstrap 1 + sqrt(d) splits"] --> T1["Tree 1"]
    D --> B2["Bootstrap 2 + sqrt(d) splits"] --> T2["Tree 2"]
    D --> BT["Bootstrap T + sqrt(d) splits"] --> TT["Tree T"]
    T1 --> A["Average predict_proba"]
    T2 --> A
    BT --> A
```

- **Hand-Worked Numeric Example (Soft Voting):** Suppose $T = 3$ trees predict class `1` probabilities for sample $\mathbf{x}$:
  - Tree 1: $p_1 = 0.80$, Tree 2: $p_2 = 0.70$, Tree 3: $p_3 = 0.20$.
  - **Soft vote (sklearn default):** $\hat{p}(y=1 \mid \mathbf{x}) = \frac{0.80 + 0.70 + 0.20}{3} = 0.567 \implies$ predicts `1` (note how Tree 3's uncertainty is preserved).
  - **Out-of-Bag (OOB) check:** Each sample is left out of $\approx (1 - 1/N)^N \approx e^{-1} \approx 36.8\%$ of trees, giving a free internal validation estimate when `oob_score=True`.
- **Complexity:** Training $O(T \cdot N \log N \cdot \sqrt{d})$ (parallelizable via `n_jobs=-1`), Inference $O(T \cdot \text{depth})$, Memory $O(T \cdot \text{nodes})$.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You want a strong, low-tuning, out-of-the-box tabular classifier that handles non-linearities and interactions without feature scaling.
  - Dataset is noisy and you want resistance to overfitting without careful learning-rate/early-stopping tuning.
- **Avoid When:**
  - You have ultra-high-dimensional sparse data (e.g., 50k TF-IDF features — use `logistic_regression` or `MultinomialNB`).
  - You need minimal memory footprint or sub-millisecond inference with hundreds of deep trees (`hist_gbc` / `lgbm_classifier` use shallower trees and are often faster and more accurate).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`../02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md).

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Binary & multiclass classification | `get_model("random_forest_classifier")` |
| **Feature Types** | Numeric and encoded categoricals | `build_preprocessor(...)` |
| **Min Data Size + Reason** | Works from $N \ge 100$ upward; shines at $1\text{k}\text{–}500\text{k}$ rows | — |
| **Scaling** | **Not required** | `numeric_unscaled` |
| **Native NaN** | Not supported in sklearn `RandomForestClassifier` — must impute | `SimpleImputer` in recipe |
| **Native Categoricals** | Not supported — use `categorical_ordinal` (compact) or `categorical_onehot` | `categorical_ordinal` |
| **Outlier Sensitivity** | Low for feature outliers; moderate for heavy label noise | Increase `min_samples_leaf` |
| **Class Imbalance Sensitivity** | Moderate — use `class_weight="balanced_subsample"` or threshold tuning | `class_weight` |
| **Multicollinearity Sensitivity** | Low for predictions; dilutes Gini importance across correlated features | Permutation / SHAP importance |
| **High-Dim Behavior** | Weak on ultra-sparse text; good on dense tabular up to a few thousand features | — |
| **Needs Labels** | Yes | — |
| **Toolkit Recipe Name** | `numeric_unscaled` or `categorical_ordinal` | `build_preprocessor` |
| **Common Data Mistakes** | Leaving `n_jobs=None` on large data; trusting Gini importance on correlated/high-card features | Set `n_jobs=-1` |

---

## 4. How to Use It (Toolkit Call)

1. Use `numeric_unscaled` or `categorical_ordinal` (trees handle ordinal integers cleanly without OHE blowup).
2. Build the pipeline with `"random_forest_classifier"` (`ml_toolkit` defaults to `n_estimators=50, random_state=42`; bump `n_estimators=200` for production).
3. Fit, inspect `oob_score_` if enabled, and evaluate with `evaluate_classification`.

```python
from ml_toolkit import build_preprocessor, build_training_pipeline, evaluate_classification
prep = build_preprocessor("categorical_ordinal", roles)
pipe = build_training_pipeline(prep, "random_forest_classifier", n_estimators=200, n_jobs=-1)
pipe.fit(X_train, y_train)
metrics = evaluate_classification(y_test, pipe.predict(X_test), pipe.predict_proba(X_test))
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** `predict(X)` returns `(N,)` class labels; `predict_proba(X)` returns `(N, K)` averaged leaf class probabilities.
- **Learned Artifacts:** `estimators_` (list of $T$ fitted trees), `feature_importances_`, `oob_score_` / `oob_decision_function_` (if `oob_score=True`), `classes_`.
- **Calibration / Uncertainty:** Averaging tends to push probabilities slightly away from $0$ and $1$ (underconfident, sigmoidal calibration curve). Calibrate with isotonic or Platt scaling if exact probabilities matter; see [`../13-postprocessing-toolkit/02-probability-calibration.md`](../13-postprocessing-toolkit/02-probability-calibration.md).

---

## 6. Key Hyperparameters
> Defaults verified from `scikit-learn 1.9.1` (`registry_params.json`). Note: `ml_toolkit` sets `n_estimators=50, random_state=42`.

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `n_estimators` | Number of trees $T$ | `100` | `100`–`500` | Lower variance, smoother probabilities, linear training/inference cost | **Tune first** |
| `max_depth` | Maximum depth per tree | `None` | `None`, `8`–`25` | Deeper trees reduce bias; capping depth shrinks model size & overfitting | **Tune first** |
| `min_samples_leaf` | Minimum samples in a leaf | `1` | `1`–`20` | Smooths noisy boundaries and reduces model size | **Tune first** |
| `max_features` | Features considered per split | `'sqrt'` | `'sqrt'`, `0.3`–`0.8` | Higher values lower bias per tree but increase tree correlation | Medium |
| `class_weight` | Class weighting | `None` | `None`, `'balanced'`, `'balanced_subsample'` | Increases minority recall | Medium |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** ROC-AUC, PR-AUC, Log-Loss, Macro-F1; see [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:** Plot OOB error vs `n_estimators` to verify convergence; compare Gini vs permutation importance on validation data.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Huge serialized model | `.pkl` file is hundreds of MB | `max_depth=None, min_samples_leaf=1` on large $N$ | Set `max_depth=15` or `min_samples_leaf=5` |
| Poor calibration | Reliability curve is S-shaped | Bagging variance pushes probs toward $0.5$ | Wrap in `CalibratedClassifierCV` |
| Misleading feature importance | Correlated features each look weak | Split credit is divided randomly across correlated columns | Use permutation importance or SHAP |
| Slow training | Single-core CPU bottleneck | `n_jobs=None` (1 core) | Set `n_jobs=-1` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Random Forest | ExtraTrees (`ExtraTreesClassifier`) | HistGradientBoosting (`hist_gbc`) |
| :--- | :--- | :--- | :--- |
| **Tree Building** | Parallel (bagging) | Parallel (random thresholds) | Sequential (boosting) |
| **Overfitting Risk** | Low (rarely overfits by adding trees) | Even lower variance | Can overfit if `max_iter` too high |
| **Tabular Accuracy** | High | High | Usually highest |
| **Model Size** | Large (deep trees) | Large | Compact (shallow trees) |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does Random Forest subsample features (`max_features='sqrt'`) at each split in addition to bagging?</summary>

- **Concise Answer:** If one or two features are very strong predictors, bagging alone would produce nearly identical trees that all split on the same top feature, keeping variance high. Subsampling features forces trees to explore different feature subsets, decorrelating them so averaging reduces variance.
- **Go Deeper:** Mathematically, the variance of an average of $T$ identically distributed variables with pairwise correlation $\rho$ is $\rho \sigma^2 + \frac{1-\rho}{T}\sigma^2$. Lowering $\rho$ lowers the asymptotic variance floor.
- **Common Trap:** Thinking `max_features='sqrt'` subsets features *once per tree* — in `RandomForestClassifier`, it resamples features independently at **every split node**.
</details>

<details>
<summary>2. [Basic] Does increasing `n_estimators` cause Random Forest to overfit?</summary>

- **Concise Answer:** No. Adding more trees only averages more independent bootstrap replicates, reducing variance toward the asymptotic limit without increasing complexity/overfitting.
- **Go Deeper:** Each tree is still trained independently on the same distribution; unlike Gradient Boosting, new trees do not chase residuals of previous trees.
- **Common Trap:** Confusing `n_estimators` in Random Forest (safe to increase) with `n_estimators` in Gradient Boosting (can overfit without early stopping).
</details>

<details>
<summary>3. [Intermediate] What is the Out-of-Bag (OOB) error, and why is its probability roughly 36.8%?</summary>

- **Concise Answer:** For a dataset of size $N$, the probability a sample is *not* picked in $N$ bootstrap draws with replacement is $(1 - 1/N)^N \to e^{-1} \approx 0.368$. Evaluating each sample using only the ~36.8% of trees that didn't see it gives a free validation estimate.
- **Go Deeper:** OOB score is convenient for quick checks, though k-fold CV is still preferred when comparing across different model families or doing target encoding.
- **Common Trap:** Using OOB error when `bootstrap=False` (raises an error because all samples are in-bag).
</details>

<details>
<summary>4. [Intermediate] Why is `categorical_ordinal` often better than `categorical_onehot` for Random Forests?</summary>

- **Concise Answer:** One-hot encoding spreads a categorical feature across many sparse binary columns, starving individual splits under `max_features='sqrt'` and forcing deeper, unbalanced trees. Ordinal encoding keeps the feature in one column (though trees still can't group arbitrary non-adjacent categories in a single split).
- **Go Deeper:** For high-cardinality categoricals, `categorical_target_safe` or `hist_gbc` / `lgbm_classifier` native categoricals are even stronger.
- **Common Trap:** Using `categorical_ordinal` for Logistic Regression or SVC (which wrongly assumes linear numeric ordering!).
</details>

<details>
<summary>5. [Advanced] Compare Bagging (Random Forest) vs Boosting (GBDT) in terms of bias and variance.</summary>

- **Concise Answer:** Bagging starts with low-bias, high-variance base learners (deep trees) and averages them in parallel to **reduce variance**. Boosting starts with high-bias, low-variance base learners (shallow trees) and fits residuals sequentially to **reduce bias**.
- **Go Deeper:** Because boosting reduces bias aggressively, it needs regularization (`learning_rate`, `max_depth`, `early_stopping`) to control variance.
- **Common Trap:** Assuming Random Forest reduces bias — averaging trees never lowers bias below that of a single tree.
</details>

---

## 11. Further Reading
- [scikit-learn RandomForestClassifier Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)

---

**Navigation:** [Prev: 04 — Decision Tree Classifier](./04-decision-tree-classifier.md) | [Module Index](./README.md) | [Next: 06 — Gradient Boosting Classifiers](./06-gradient-boosting-classifiers.md)

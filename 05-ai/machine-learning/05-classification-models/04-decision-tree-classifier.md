# Decision Tree Classifier (Model Card)

> A non-parametric, interpretable classifier that recursively splits feature space with axis-aligned thresholds to maximize node class purity (Gini impurity or entropy).

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Classification — Tree) |
| **Level** | Beginner |
| **Prerequisites** | [`../01-foundations/`](../01-foundations/README.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (verified against `scikit-learn 1.9.1`) |
| **Library Baseline** | `scikit-learn 1.9.1` (`sklearn.tree.DecisionTreeClassifier`) |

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
- **Core Idea:** A CART Decision Tree greedily partitions data using binary axis-aligned rules ($x_j \le t$) that maximize impurity reduction $\Delta I$:
  - **Gini Impurity** (default): $G(p) = 1 - \sum_{k=1}^K p_k^2$
  - **Entropy (Log-Loss):** $H(p) = -\sum_{k=1}^K p_k \log_2 p_k$
  Each leaf outputs the empirical class distribution of the training samples that landed in it.
- **How It Learns (Diagram):**

```mermaid
flowchart TD
    R["Root Node (N samples)"] -->|"x_j <= t"| L["Left Child (Gini_L)"]
    R -->|"x_j > t"| Rt["Right Child (Gini_R)"]
    L --> LL["Leaf: Class Proportions p_k"]
    Rt --> RL["Leaf: Class Proportions p_k"]
```

- **Hand-Worked Numeric Example (Gini Split):** Suppose a node has 10 samples: 6 class `1`, 4 class `0`.
  - Parent Gini: $G_{\text{parent}} = 1 - (0.6^2 + 0.4^2) = 1 - (0.36 + 0.16) = 0.48$.
  - Candidate split $x_1 \le 5$:
    - Left child (4 samples): 4 class `1`, 0 class `0` $\implies G_L = 1 - (1^2 + 0^2) = 0.0$.
    - Right child (6 samples): 2 class `1`, 4 class `0` $\implies G_R = 1 - ((2/6)^2 + (4/6)^2) = 1 - (1/9 + 4/9) = 4/9 \approx 0.444$.
  - Weighted child Gini: $\frac{4}{10}(0.0) + \frac{6}{10}(0.444) = 0.267$.
  - Impurity decrease: $\Delta G = 0.48 - 0.267 = 0.213$ (picked if highest across all features/thresholds).
- **Complexity:** Training $O(N \cdot d \cdot \log N)$ (sorting/scanning per split), Inference $O(\text{depth})$ (ultra-fast!), Memory $O(\text{nodes})$.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You need human-auditable `if/else` rules or a fast, non-linear, scale-invariant baseline.
  - Features have non-linear thresholds and interactions without manual feature engineering.
- **Avoid When:**
  - Predictive accuracy and stability are top priorities — single trees have **high variance** (small data changes alter the entire tree). Use [`05-random-forest-classifier.md`](./05-random-forest-classifier.md) or [`06-gradient-boosting-classifiers.md`](./06-gradient-boosting-classifiers.md) instead.
  - The true boundary is diagonal/linear (requires staircase approximations).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`../02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md).

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Binary & multiclass classification | `get_model("decision_tree_classifier")` |
| **Feature Types** | Numeric and ordinal/one-hot categoricals | `build_preprocessor(...)` |
| **Min Data Size + Reason** | Needs enough samples per leaf (`min_samples_leaf`) to avoid pure-noise leaves | — |
| **Scaling** | **Not required** — splits are invariant to monotonic feature transforms | `numeric_unscaled` |
| **Native NaN** | `scikit-learn` CART supports `NaN` in some configurations, but impute explicitly for consistency | `SimpleImputer` in recipe |
| **Native Categoricals** | Not native in sklearn `DecisionTreeClassifier` — encode first | `categorical_ordinal` / `onehot` |
| **Outlier Sensitivity** | Low for feature outliers (only rank order matters); High for label noise | Prune via `min_samples_leaf` |
| **Class Imbalance Sensitivity** | Moderate–High — majority class dominates leaf proportions | `class_weight="balanced"` |
| **Multicollinearity Sensitivity** | Low for predictions; splits importance arbitrarily among correlated features | — |
| **High-Dim Behavior** | Can overfit noisy features if unpruned; `max_features` helps | `max_depth` / `ccp_alpha` |
| **Needs Labels** | Yes | — |
| **Toolkit Recipe Name** | `numeric_unscaled` or `categorical_ordinal` | `build_preprocessor` |
| **Common Data Mistakes** | Leaving `max_depth=None` (grows until 100% train accuracy); high-cardinality ordinal bias | Set `max_depth` / `min_samples_leaf` |

---

## 4. How to Use It (Toolkit Call)

1. Use `numeric_unscaled` or `categorical_ordinal` (no scaling needed).
2. Build the pipeline with `"decision_tree_classifier"` (toolkit defaults to `max_depth=5, random_state=42` to prevent immediate overfitting).
3. Tune `max_depth`, `min_samples_leaf`, or `ccp_alpha` via cross-validation.

```python
from ml_toolkit import build_preprocessor, build_training_pipeline, evaluate_classification
prep = build_preprocessor("categorical_ordinal", roles)
pipe = build_training_pipeline(prep, "decision_tree_classifier", max_depth=5, min_samples_leaf=10)
pipe.fit(X_train, y_train)
metrics = evaluate_classification(y_test, pipe.predict(X_test), pipe.predict_proba(X_test))
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** `predict(X)` returns `(N,)` class labels; `predict_proba(X)` returns `(N, K)` empirical leaf class frequencies.
- **Learned Artifacts:** `tree_` (full binary tree structure), `feature_importances_` (normalized total impurity decrease per feature), `classes_`, `get_depth()`, `get_n_leaves()`.
- **Calibration / Uncertainty:** Unpruned trees output extreme $0.0/1.0$ leaf probabilities (overconfident). Pruned trees (`min_samples_leaf >= 20`) or calibrated trees give smoother estimates; see [`../13-postprocessing-toolkit/02-probability-calibration.md`](../13-postprocessing-toolkit/02-probability-calibration.md).

---

## 6. Key Hyperparameters
> Defaults verified from `scikit-learn 1.9.1` (`registry_params.json`). Note: `ml_toolkit` sets `max_depth=5, random_state=42`.

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `max_depth` | Maximum tree depth | `None` | `3`–`12` | Exponentially more splits, lower bias, higher variance | **Tune first** |
| `min_samples_leaf` | Minimum samples required in any leaf | `1` | `5`–`50` | Smoother leaves, prevents memorizing singletons, reduces variance | **Tune first** |
| `ccp_alpha` | Minimal cost-complexity pruning parameter | `0.0` | `0.0`–`0.05` | Prunes weak subtrees post-fit, reduces variance | Medium |
| `min_samples_split` | Minimum samples needed to split a node | `2` | `2`–`50` | Fewer splits near leaves | Low |
| `criterion` | Split impurity metric | `'gini'` | `'gini'`, `'entropy'`, `'log_loss'` | Minimal difference in practice (`gini` is slightly faster) | Low |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Accuracy, Macro-F1, ROC-AUC; see [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:** Compare train vs validation score across `max_depth` (`1..15`) to spot the exact depth where overfitting begins; inspect `export_text(tree)` to audit business logic.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Severe overfitting | 100% train accuracy, poor test accuracy | Default `max_depth=None, min_samples_leaf=1` | Constrain `max_depth` and `min_samples_leaf`, or use `ccp_alpha` |
| High instability | Small data resample flips top split | Greedy splitting on correlated features | Switch to `random_forest_classifier` |
| High-cardinality bias | ID-like columns dominate `feature_importances_` | More distinct values = more candidate split points | Drop IDs or use permutation importance |
| Staircase boundary | Needs deep tree for simple diagonal split | Axis-aligned splits only | Add linear combinations or use `logistic_regression` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Decision Tree | Random Forest (`random_forest_classifier`) | HistGradientBoosting (`hist_gbc`) |
| :--- | :--- | :--- | :--- |
| **Variance** | High (unstable) | Low (bagged average) | Low–Moderate (regularized boosting) |
| **Interpretability** | High (single rule set) | Low–Moderate (ensemble) | Low (needs SHAP) |
| **Predictive Accuracy** | Moderate | High | State-of-the-art on tabular |
| **Inference Speed** | Fastest ($O(\text{depth})$) | Moderate ($O(T \cdot \text{depth})$) | Fast–Moderate |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why don't Decision Trees require feature scaling?</summary>

- **Concise Answer:** Splits only compare a single feature against a threshold ($x_j \le t$), which depends solely on rank ordering. Monotonic transformations like scaling or taking logs preserve rank order and yield the exact same tree.
- **Go Deeper:** Distance-based models (k-NN, RBF SVC) and gradient-regularized models (Logistic Regression, MLP) *do* depend on feature magnitudes.
- **Common Trap:** Assuming trees are invariant to *non-monotonic* transforms or bad categorical encodings.
</details>

<details>
<summary>2. [Basic] Compare Gini impurity vs Entropy in classification trees.</summary>

- **Concise Answer:** Both measure node impurity and peak at uniform class distributions ($p_k = 1/K$). Gini ($1 - \sum p_k^2$) avoids logarithms and is slightly faster; Entropy ($-\sum p_k \log_2 p_k$) penalizes impure nodes slightly more, but they agree on ~98% of splits.
- **Go Deeper:** In `scikit-learn`, `criterion='log_loss'` is an alias for `'entropy'` (using natural log / cross-entropy).
- **Common Trap:** Spending hours tuning `criterion` instead of `max_depth` and `min_samples_leaf`.
</details>

<details>
<summary>3. [Intermediate] What is Cost-Complexity Pruning (`ccp_alpha`)?</summary>

- **Concise Answer:** Post-pruning that minimizes $R_\alpha(T) = R(T) + \alpha |T|$, where $R(T)$ is total leaf impurity and $|T|$ is the number of leaves. Increasing `ccp_alpha` collapses weak subtrees whose impurity gain doesn't justify their extra leaves.
- **Go Deeper:** `cost_complexity_pruning_path(X_train, y_train)` computes the exact sequence of effective `ccp_alpha` thresholds for cross-validation.
- **Common Trap:** Tuning `ccp_alpha` on the test set instead of CV.
</details>

<details>
<summary>4. [Intermediate] Why is Gini `feature_importances_` biased?</summary>

- **Concise Answer:** Impurity-based importance favors high-cardinality numeric or categorical features because they offer more candidate split thresholds, inflating training impurity reduction even for pure noise.
- **Go Deeper:** Use **permutation importance** on a held-out validation set (or SHAP) for unbiased feature ranking.
- **Common Trap:** Dropping a low-cardinality binary feature because its Gini importance was small.
</details>

<details>
<summary>5. [Advanced] Why does a Decision Tree struggle to extrapolate or model diagonal boundaries?</summary>

- **Concise Answer:** Every leaf predicts a constant class distribution within an axis-aligned hyperrectangle. Outside the training bounding box, predictions stay constant; along diagonal boundaries ($x_1 + x_2 > 0$), the tree must build a jagged staircase of many splits.
- **Go Deeper:** In classification, constant extrapolation is usually benign, whereas in regression it prevents predicting trends outside the training range.
- **Common Trap:** Using a deep single tree instead of Logistic Regression when the true signal is a clean linear combination.
</details>

---

## 11. Further Reading
- [scikit-learn DecisionTreeClassifier Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html)

---

**Navigation:** [Prev: 03 — SVM Classifier](./03-svm-classifier.md) | [Module Index](./README.md) | [Next: 05 — Random Forest Classifier](./05-random-forest-classifier.md)

# AdaBoost Classifier (Model Card)

> Adaptive Boosting: a sequential ensemble of weak learners (default decision stumps, `max_depth=1`) that iteratively increases the weights of misclassified samples and combines learners via accuracy-weighted voting.

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Classification — Reweighted Boosting) |
| **Level** | Intermediate |
| **Prerequisites** | [`04-decision-tree-classifier.md`](./04-decision-tree-classifier.md) |
| **Time to Read** | 12–18 minutes |
| **Status** | Complete (verified against `scikit-learn 1.9.1`) |
| **Library Baseline** | `scikit-learn 1.9.1` (`sklearn.ensemble.AdaBoostClassifier`) |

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
- **Core Idea:** AdaBoost (SAMME) starts with uniform sample weights $w_i = 1/N$. At iteration $m$, it trains a weak learner $h_m$ on the weighted dataset, computes its weighted error $\epsilon_m = \sum_{y_i \ne h_m(\mathbf{x}_i)} w_i$, assigns learner weight $\alpha_m = \eta \ln\left(\frac{1 - \epsilon_m}{\epsilon_m}\right)$ (for binary), and multiplies misclassified sample weights by $e^{\alpha_m}$ (then renormalizes). This minimizes **exponential loss** $\sum_i e^{-y_i F(\mathbf{x}_i)}$.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    W["Sample Weights w_i"] --> T["Fit Weak Learner h_m (Stump)"]
    T --> E["Compute Weighted Error eps_m & Alpha_m"]
    E --> U["Upweight Misclassified Samples"]
    U --> W
    E --> F["Weighted Sum sum(alpha_m * h_m)"]
```

- **Hand-Worked Numeric Example (1 Binary Step):** Suppose $N=4$ samples with initial weights $w = [0.25, 0.25, 0.25, 0.25]$.
  1. Stump $h_1$ misclassifies 1 sample (sample 4), so weighted error $\epsilon_1 = 0.25$.
  2. With `learning_rate` $\eta = 1.0$: $\alpha_1 = \frac{1}{2}\ln\left(\frac{1 - 0.25}{0.25}\right) = \frac{1}{2}\ln(3) \approx 0.549$.
  3. Unnormalized weight update ($w_i e^{-\alpha_1 y_i h_1(\mathbf{x}_i)}$): correct samples get $0.25 \cdot e^{-0.549} = 0.25 / \sqrt{3} \approx 0.144$; misclassified sample 4 gets $0.25 \cdot e^{+0.549} = 0.25 \sqrt{3} \approx 0.433$.
  4. Renormalizing ($3 \times 0.144 + 0.433 = 0.866$): sample 4 now has weight $0.433 / 0.866 = 0.50$ (half the total dataset weight!) for stump 2.
- **Complexity:** Training $O(M \cdot N \cdot d \log N)$ (for stump base learners), Inference $O(M \cdot \text{depth})$.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Clean, low-noise binary/multiclass tabular datasets where a simple ensemble of decision stumps suffices.
  - Educational or baseline comparison against Gradient Boosting.
- **Avoid When:**
  - Data has **noisy labels or severe outliers** — exponential loss $e^{-y F(\mathbf{x})}$ assigns exploding weights to mislabeled points, causing AdaBoost to obsess over noise.
  - Large-scale tabular benchmarks where `hist_gbc`, `xgb_classifier`, or `lgbm_classifier` are faster and more accurate.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`../02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md).

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Binary & multiclass classification | `get_model("adaboost")` |
| **Feature Types** | Numeric and encoded categoricals | `build_preprocessor(...)` |
| **Min Data Size + Reason** | Works on small-to-medium $N$ ($N \ge 100$) | — |
| **Scaling** | **Not required** (with default tree stump base estimator) | `numeric_unscaled` |
| **Native NaN** | Not supported — must impute | `SimpleImputer` in recipe |
| **Native Categoricals** | Not supported — encode first | `categorical_ordinal` |
| **Outlier Sensitivity** | **Very High for label noise / outliers** (exponential loss) | Clean noisy labels or use `hist_gbc` |
| **Class Imbalance Sensitivity** | Moderate — minority errors get upweighted naturally, but noisy minority points hurt | Tune `learning_rate` / `n_estimators` |
| **Multicollinearity Sensitivity** | Low for predictions | — |
| **High-Dim Behavior** | Moderate (stumps act as greedy feature selectors) | — |
| **Needs Labels** | Yes | — |
| **Toolkit Recipe Name** | `numeric_unscaled` or `categorical_ordinal` | `build_preprocessor` |
| **Common Data Mistakes** | Using AdaBoost on noisy datasets; using a deep tree as `estimator` without regularizing | Keep `max_depth=1` or `2` |

---

## 4. How to Use It (Toolkit Call)

1. Use `numeric_unscaled` or `categorical_ordinal` via `build_preprocessor`.
2. Build the pipeline with `"adaboost"` (default `n_estimators=50, learning_rate=1.0`).
3. Fit and evaluate; compare against `hist_gbc` on the same CV split.

```python
from ml_toolkit import build_preprocessor, build_training_pipeline, evaluate_classification
prep = build_preprocessor("categorical_ordinal", roles)
pipe = build_training_pipeline(prep, "adaboost", n_estimators=100, learning_rate=0.5)
pipe.fit(X_train, y_train)
metrics = evaluate_classification(y_test, pipe.predict(X_test), pipe.predict_proba(X_test))
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** `predict(X)` returns `(N,)` class labels; `predict_proba(X)` returns `(N, K)` probabilities; `decision_function(X)` returns weighted margin scores.
- **Learned Artifacts:** `estimators_`, `estimator_weights_` ($\alpha_m$), `estimator_errors_` ($\epsilon_m$), `feature_importances_`, `classes_`.
- **Calibration / Uncertainty:** Probabilities from exponential loss tend to cluster around $0.5$ (underconfident) or become distorted; calibrate with isotonic/Platt scaling ([`../13-postprocessing-toolkit/02-probability-calibration.md`](../13-postprocessing-toolkit/02-probability-calibration.md)).

---

## 6. Key Hyperparameters
> Defaults verified from `scikit-learn 1.9.1` (`registry_params.json`).

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `n_estimators` | Maximum number of boosting rounds | `50` | `50`–`500` | Lower bias, can overfit noisy data | **Tune first** |
| `learning_rate` | Shrinkage factor on each estimator's weight $\alpha_m$ | `1.0` | `0.05`–`1.0` | Faster weight updates; lowering it stabilizes noisy fits | **Tune first** |
| `estimator` | Base weak learner | `None` (`DecisionTreeClassifier(max_depth=1)`) | Depth `1`–`3` tree | Deeper base trees capture interactions but overfit faster | Medium |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Accuracy, Macro-F1, ROC-AUC; see [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:** Plot `staged_score(X_val, y_val)` across iterations to see if validation accuracy peaks early and drops due to label noise.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Noise memorization | Validation accuracy drops after 20–50 rounds | Exponential loss gives huge weights to mislabeled/outlier rows | Switch to `hist_gbc` (log-loss) or lower `learning_rate` |
| Early termination | `len(estimators_) < n_estimators` | Base learner hit $\epsilon_m \ge 1 - 1/K$ (worse than random) | Check data quality or use slightly deeper `estimator` (`max_depth=2`) |
| Poor calibration | Brier score / log-loss worse than ROC-AUC suggests | Exponential loss pushes scores differently from log-odds | Apply `CalibratedClassifierCV` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | AdaBoost (`adaboost`) | Gradient Boosting (`hist_gbc`) | Random Forest (`random_forest_classifier`) |
| :--- | :--- | :--- | :--- |
| **Loss Function** | Exponential loss | Log-loss (cross-entropy) | Bagged Gini/Entropy |
| **Noise Robustness** | Low (exponentially upweights noise) | Moderate–High | High |
| **Base Learner** | Stumps (`max_depth=1`) | Shallow trees (`max_leaf_nodes=31`) | Deep trees (`max_depth=None`) |
| **Tabular Benchmark Rank** | Good on clean small data | State-of-the-art | Strong baseline |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] How does AdaBoost weight training samples and weak learners?</summary>

- **Concise Answer:** Misclassified samples get their weights multiplied up so the next weak learner focuses on them; each weak learner gets a voting weight $\alpha_m$ proportional to $\ln\left(\frac{1-\epsilon_m}{\epsilon_m}\right)$, so more accurate learners have stronger votes.
- **Go Deeper:** A learner with $\epsilon_m = 0.5$ (random guessing in binary) gets $\alpha_m = 0$.
- **Common Trap:** Thinking AdaBoost trains learners in parallel like Random Forest.
</details>

<details>
<summary>2. [Basic] Why are decision stumps (`max_depth=1`) the default base estimator in AdaBoost?</summary>

- **Concise Answer:** Stumps have high bias and low variance, satisfying the "weak learner" requirement (slightly better than random) while keeping boosting resistant to immediate overfitting.
- **Go Deeper:** Using `max_depth=1` limits AdaBoost to additive single-feature effects (no feature interactions); `max_depth=2` allows pairwise interactions.
- **Common Trap:** Passing an unpruned `DecisionTreeClassifier()` (`max_depth=None`) as the base estimator, which gets 0 training error on round 1 and stops boosting immediately.
</details>

<details>
<summary>3. [Intermediate] Why is AdaBoost more sensitive to outliers and label noise than Gradient Boosting (`hist_gbc`)?</summary>

- **Concise Answer:** AdaBoost minimizes exponential loss $e^{-y f(\mathbf{x})}$, which grows exponentially for large negative margins (mislabeled points). Gradient Boosting for classification minimizes log-loss $\log(1 + e^{-y f(\mathbf{x})})$, which grows only linearly for large negative margins.
- **Go Deeper:** Exponentially large sample weights force later stumps to carve isolated regions around single corrupted points.
- **Common Trap:** Blaming "boosting in general" instead of exponential loss specifically.
</details>

<details>
<summary>4. [Intermediate] What happens in AdaBoost if a weak learner has weighted error $> 0.5$ in binary classification?</summary>

- **Concise Answer:** If $\epsilon_m > 0.5$ in binary classification, flipping its predictions gives error $1 - \epsilon_m < 0.5$; if it equals $0.5$ (or $\ge 1 - 1/K$ in SAMME multiclass), boosting stops early because the learner adds no signal.
- **Go Deeper:** `scikit-learn` implements SAMME, which generalizes the stopping threshold to $\epsilon_m < 1 - 1/K$ for $K$ classes.
- **Common Trap:** Assuming AdaBoost always runs all `n_estimators` rounds.
</details>

<details>
<summary>5. [Advanced] Can AdaBoost be viewed as Gradient Descent in function space?</summary>

- **Concise Answer:** Yes (Friedman et al., 2000). AdaBoost is forward stagewise additive modeling minimizing exponential loss $\sum_i \exp(-y_i F(\mathbf{x}_i))$, where the sample weights $w_i \propto \exp(-y_i F_{m-1}(\mathbf{x}_i))$ are literally the negative gradients of exponential loss!
- **Go Deeper:** This insight unified AdaBoost and Gradient Boosting into a single framework.
- **Common Trap:** Treating AdaBoost and GBDT as completely unrelated algorithms.
</details>

---

## 11. Further Reading
- [scikit-learn AdaBoostClassifier Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.AdaBoostClassifier.html)

---

**Navigation:** [Prev: 06 — Gradient Boosting Classifiers](./06-gradient-boosting-classifiers.md) | [Module Index](./README.md) | [Next: 08 — Voting and Stacking](./08-voting-and-stacking.md)

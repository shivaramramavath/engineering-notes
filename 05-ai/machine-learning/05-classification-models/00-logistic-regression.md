# Logistic Regression (Model Card)

> A linear, probabilistic classifier that models log-odds as a weighted sum of features and outputs well-calibrated class probabilities via the sigmoid (binary) or softmax (multiclass) function.

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Classification — Linear / GLM) |
| **Level** | Beginner |
| **Prerequisites** | [`../01-foundations/`](../01-foundations/README.md), [`../02-preprocessing-toolkit/05-scaling-and-transforms.md`](../02-preprocessing-toolkit/05-scaling-and-transforms.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (verified against `scikit-learn 1.9.1`) |
| **Library Baseline** | `scikit-learn 1.9.1` (`sklearn.linear_model.LogisticRegression`) |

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
- **Core Idea:** Despite its name, Logistic Regression is a **classification** algorithm. It computes a linear score $z = \mathbf{w}^\top \mathbf{x} + b$ and squashes it into $[0, 1]$ using the logistic sigmoid $\sigma(z) = \frac{1}{1 + e^{-z}}$ (or softmax for $K > 2$ classes). Training minimizes the regularized cross-entropy (log-loss):
  $$\mathcal{L}(\mathbf{w}, b) = -\frac{1}{N} \sum_{i=1}^{N} \left[ y_i \log \hat{p}_i + (1 - y_i)\log(1 - \hat{p}_i) \right] + \frac{1}{2C}\|\mathbf{w}\|_2^2$$
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X["Scaled Features X"] --> Z["Linear Score z = w^T x + b"]
    Z --> S["Sigmoid / Softmax p_hat"]
    S --> L["Minimize Regularized Log-Loss"]
    L --> W["Converged Weights coef_ & intercept_"]
```

- **Hand-Worked Numeric Example:** Suppose $w_1 = 0.8, w_2 = -0.5, b = -0.2$ and an input is $\mathbf{x} = [2.0, 1.0]^\top$:
  1. Linear score: $z = 0.8(2.0) + (-0.5)(1.0) - 0.2 = 1.6 - 0.5 - 0.2 = 0.9$.
  2. Probability: $\hat{p} = \sigma(0.9) = \frac{1}{1 + e^{-0.9}} \approx \frac{1}{1 + 0.4066} \approx 0.7109$.
  3. At default threshold $0.5$, predicted class is $1$. If true label is $y = 1$, log-loss for this sample is $-\ln(0.7109) \approx 0.3412$.
- **Complexity:** Training $O(N \cdot d \cdot \text{iters})$ for `lbfgs`/`saga`, Inference $O(d)$ (or $O(K \cdot d)$ for multiclass), Memory $O(K \cdot d)$ for weights.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You need a fast, interpretable, well-calibrated baseline for binary or multiclass tabular/text classification.
  - Features have an approximately linear relationship with the log-odds, or you have high-dimensional sparse data (e.g., TF-IDF text).
  - Stakeholders need feature-level directional explanations (odds ratios $e^{w_j}$).
- **Avoid When:**
  - The decision boundary is strongly non-linear without manual interaction/polynomial features.
  - Features contain unencoded categoricals or unscaled numeric columns with vastly different magnitudes.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`../02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md) — do not duplicate boilerplate here.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Binary & multiclass classification (via multinomial softmax) | `get_model("logistic_regression")` |
| **Feature Types** | Numeric and encoded categoricals / sparse TF-IDF | `build_preprocessor(...)` |
| **Min Data Size + Reason** | $\ge 10\text{–}20 \times d$ samples (or regularized when $d > N$) to avoid separation/overfitting | — |
| **Scaling** | **Required** for L1/L2 regularization fairness and fast L-BFGS convergence | `numeric_scaled` |
| **Native NaN** | Not supported — must impute before fitting | `SimpleImputer` in recipe |
| **Native Categoricals** | Not supported — must one-hot or target encode | `categorical_onehot` |
| **Outlier Sensitivity** | Moderate (outliers far on the wrong side of the boundary incur large log-loss) | Robust clipping / scaling |
| **Class Imbalance Sensitivity** | Moderate (intercept shifts toward majority; probabilities stay calibrated if unweighted) | `class_weight="balanced"` |
| **Multicollinearity Sensitivity** | High for coefficient interpretation (L2 stabilizes weights but splits importance) | `C` regularization |
| **High-Dim Behavior** | Strong with L2 or L1 (`l1_ratio=1.0`, `saga`/`liblinear`) on sparse text | `text_tfidf` |
| **Needs Labels** | Yes (`y` discrete class labels) | — |
| **Toolkit Recipe Name** | `numeric_scaled`, `categorical_onehot`, or `text_tfidf` | `build_preprocessor` |
| **Common Data Mistakes** | Skipping scaling (causes `ConvergenceWarning`), leaking target into encoding | `categorical_target_safe` |

---

## 4. How to Use It (Toolkit Call)

1. Select a scaling/encoding recipe (`numeric_scaled` or `categorical_onehot`) using `build_preprocessor`.
2. Wrap the preprocessor and `"logistic_regression"` in `build_training_pipeline` (toolkit sets `max_iter=1000, random_state=42`).
3. Fit on training data only, then call `predict_proba` and pass to `evaluate_classification` or threshold tuning.

```python
from ml_toolkit import build_preprocessor, build_training_pipeline, evaluate_classification
prep = build_preprocessor("categorical_onehot", roles)
pipe = build_training_pipeline(prep, "logistic_regression", C=1.0, class_weight="balanced")
pipe.fit(X_train, y_train)
metrics = evaluate_classification(y_test, pipe.predict(X_test), pipe.predict_proba(X_test))
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** `predict(X)` returns shape `(N,)` class labels; `predict_proba(X)` returns `(N, K)` calibrated probabilities summing to 1; `decision_function(X)` returns `(N,)` or `(N, K)` raw log-odds.
- **Learned Artifacts:** `coef_` (shape `(1, d)` for binary or `(K, d)` for multiclass), `intercept_`, `classes_`, `n_iter_`.
- **Calibration / Uncertainty:** Naturally well-calibrated when regularized appropriately and `class_weight=None`. If using `class_weight="balanced"`, recalibrate probabilities before using them as true risk estimates; see [`../13-postprocessing-toolkit/02-probability-calibration.md`](../13-postprocessing-toolkit/02-probability-calibration.md) and [`../13-postprocessing-toolkit/03-threshold-selection.md`](../13-postprocessing-toolkit/03-threshold-selection.md).

---

## 6. Key Hyperparameters
> Defaults verified from `scikit-learn 1.9.1` (`registry_params.json`). Note: `ml_toolkit` sets `max_iter=1000, random_state=42`.

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `C` | Inverse regularization strength ($1/\lambda$) | `1.0` | `1e-3` to `1e2` (log scale) | Less regularization, larger weights, lower bias, higher variance | **Tune first** |
| `l1_ratio` | Elastic-net mixing ($0=$ L2, $1=$ L1; used with `saga`) | `0.0` | `0.0`, `0.5`, `1.0` | More L1 sparsity (zeros out weak features) | Medium |
| `solver` | Optimization algorithm | `'lbfgs'` | `'lbfgs'`, `'saga'`, `'liblinear'` | `'saga'` handles L1/ElasticNet and large $N$; `'lbfgs'` is fast for L2 | Medium |
| `max_iter` | Maximum solver iterations | `100` | `500`–`5000` | Allows convergence on poorly conditioned/unscaled data | Low (set high) |
| `class_weight` | Per-class loss weights | `None` | `None`, `'balanced'` | Boosts minority recall at the expense of probability calibration | Medium |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Log-loss, ROC-AUC, PR-AUC (for imbalanced data), and F1/precision/recall at the chosen operating threshold; see [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:** Calibration curve (reliability diagram), coefficient magnitude inspection for collinearity, and `n_iter_ < max_iter` to confirm convergence.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| `ConvergenceWarning` | Solver stops before `tol` | Unscaled features or `max_iter=100` too small | Use `numeric_scaled` and `max_iter=1000` |
| Unstable coefficients | Huge weights with opposite signs | Multicollinear features + very large `C` | Decrease `C` (stronger L2) or drop collinear columns |
| Misinterpreted probabilities | Probabilities systematically too high for minority | Used `class_weight="balanced"` | Keep `class_weight=None` and tune threshold, or recalibrate |
| Underfitting non-linear data | High train & test log-loss | Linear boundary cannot separate classes | Add polynomial/spline features or switch to `hist_gbc` / `svc` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Logistic Regression | Linear SVC (`svc`, linear) | LDA (`lda`) |
| :--- | :--- | :--- | :--- |
| **Loss Function** | Log-loss (cross-entropy) | Hinge loss | Gaussian generative likelihood |
| **Probabilities** | Native & calibrated | Requires Platt scaling | Native (assumes Gaussian classes) |
| **Outlier Sensitivity** | Moderate | Low (only support vectors matter) | High (mean/covariance shift) |
| **High-Dim Sparse Text** | Excellent (`lbfgs`/`saga`) | Excellent (`LinearSVC`) | Poor without shrinkage |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why can't we use linear regression with a 0.5 threshold for classification?</summary>

- **Concise Answer:** Linear regression outputs unbounded values $(-\infty, +\infty)$, uses squared error (which penalizes overly confident *correct* predictions), and its decision boundary shifts heavily with outliers.
- **Go Deeper:** Logistic regression models log-odds via the sigmoid and optimizes log-loss, which is strictly convex and rewards confident correct predictions asymptotically.
- **Common Trap:** Claiming logistic regression has no closed-form because of non-convexity — log-loss *is* convex; it just lacks an analytical closed-form solution, requiring iterative solvers like L-BFGS.
</details>

<details>
<summary>2. [Basic] Why must features be scaled before fitting regularized Logistic Regression?</summary>

- **Concise Answer:** L1/L2 penalties shrink weights equally; if feature A is in millimeters and feature B is in kilometers, their weights have vastly different scales and are penalized unfairly. Scaling also improves Hessian conditioning so L-BFGS converges faster.
- **Go Deeper:** Without scaling, gradient steps oscillate along steep directions and crawl along flat ones.
- **Common Trap:** Scaling the *entire* dataset before train/test splitting — always fit `StandardScaler` inside a `Pipeline` on `X_train` only.
</details>

<details>
<summary>3. [Intermediate] What happens to Logistic Regression weights if data is linearly separable and `C` is very large?</summary>

- **Concise Answer:** Weights grow toward $\pm \infty$ to push $\sigma(z) \to 0$ or $1$ and drive log-loss toward zero, causing severe overfitting and numerical instability.
- **Go Deeper:** Regularization ($1/C > 0$) bounds $\|\mathbf{w}\|$ and guarantees a unique finite optimum.
- **Common Trap:** Thinking zero training log-loss is always desirable.
</details>

<details>
<summary>4. [Intermediate] How does `class_weight="balanced"` affect predicted probabilities?</summary>

- **Concise Answer:** It upweights minority-class errors during training, shifting the intercept and predicted probabilities upward for the minority class so they no longer reflect true population base rates.
- **Go Deeper:** You can recover calibrated probabilities via prior-odds correction or `CalibratedClassifierCV`, or simply keep `class_weight=None` and tune the decision threshold.
- **Common Trap:** Using `class_weight="balanced"` *and* expecting `predict_proba` to be calibrated for expected-value calculations.
</details>

<details>
<summary>5. [Advanced] Why is L2-regularized Logistic Regression preferred over L1 when features are highly correlated?</summary>

- **Concise Answer:** L2 distributes weight smoothly across correlated features, keeping predictions stable, whereas L1 arbitrarily picks one feature and zeros out the others, causing unstable feature selection across folds.
- **Go Deeper:** Elastic-Net (`0 < l1_ratio < 1`) combines grouping stability (L2) with sparsity (L1).
- **Common Trap:** Interpreting a zeroed-out L1 coefficient as "irrelevant" when it was merely collinear with a selected feature.
</details>

---

## 11. Further Reading
- [scikit-learn LogisticRegression Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)
- [`../13-postprocessing-toolkit/02-probability-calibration.md`](../13-postprocessing-toolkit/02-probability-calibration.md)

---

**Navigation:** [Prev: Module 05 Index](./README.md) | [Module Index](./README.md) | [Next: 01 — k-NN Classifier](./01-knn-classifier.md)

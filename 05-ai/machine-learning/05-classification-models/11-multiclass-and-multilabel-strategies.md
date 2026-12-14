# Multiclass and Multilabel Strategies (Model Card)

> Decomposition wrappers (`OneVsRestClassifier` and `OneVsOneClassifier`) that extend binary classifiers to $K$-class multiclass problems or multilabel indicator matrices ($y \in \{0, 1\}^{N \times L}$) where multiple labels can be active simultaneously.

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Classification — Decomposition Wrappers) |
| **Level** | Intermediate |
| **Prerequisites** | [`00-logistic-regression.md`](./00-logistic-regression.md), [`03-svm-classifier.md`](./03-svm-classifier.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (verified against `scikit-learn 1.9.1`) |
| **Library Baseline** | `scikit-learn 1.9.1` (`sklearn.multiclass.OneVsRestClassifier`, `OneVsOneClassifier`) |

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
- **Core Idea:** Not all problems are single-label binary classification:
  - **Multiclass** ($K > 2$ mutually exclusive classes, e.g., `cat`, `dog`, `bird`):
    - **One-vs-Rest (`OneVsRestClassifier`, OvR):** Trains $K$ binary classifiers (class $k$ vs all others). Predicts $\arg\max_k \hat{p}_k(\mathbf{x})$.
    - **One-vs-One (`OneVsOneClassifier`, OvO):** Trains $\frac{K(K-1)}{2}$ binary classifiers on every pair $(i, j)$ using only samples from those two classes. Predicts the class with the most pairwise wins (plus tie-breaking on confidence).
  - **Multilabel** ($L$ non-exclusive binary tags per sample, e.g., movie genres `["Action", "Sci-Fi"]`, encoded as a binary matrix $Y \in \{0, 1\}^{N \times L}$):
    - `OneVsRestClassifier` (Binary Relevance) trains $L$ independent binary classifiers, one per tag, allowing $0$, $1$, or multiple `1`s per sample.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X["Features X"] --> OVR["OneVsRest: K (or L) Binary Estimators"]
    X --> OVO["OneVsOne: K(K-1)/2 Pairwise Estimators"]
    OVR --> MC["Multiclass: Argmax | Multilabel: Per-Label Threshold"]
    OVO --> MV["Pairwise Majority Vote"]
```

- **Hand-Worked Numeric Example (OvR vs OvO for $K = 4$ classes):**
  - **Classifier count:** OvR trains $K = 4$ models, each on all $N$ rows. OvO trains $\frac{4(3)}{2} = 6$ models, each on only $\approx \frac{2}{4} N = \frac{N}{2}$ rows.
  - **OvR Multiclass Prediction:** Suppose 4 classifiers output positive scores $[0.20, 0.75, 0.40, 0.15]$ for sample $\mathbf{x}$. Notice they sum to $1.50 \ne 1.0$; OvR normalizes them ($[0.133, 0.500, 0.267, 0.100]$) and predicts class `1`.
  - **OvR Multilabel Prediction:** At threshold $0.5$ on raw independent probabilities $[0.20, 0.75, 0.65, 0.15]$, predicted multilabel vector is `[0, 1, 1, 0]` (two tags active!).
- **Complexity:** OvR training $O(K \cdot T_{\text{base}}(N))$; OvO training $O(K^2 \cdot T_{\text{base}}(2N/K))$ (faster than OvR for $O(N^2)$ kernel `SVC` when $K$ is moderate, slower when $K$ is huge).

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - **Multilabel classification:** `OneVsRestClassifier(get_model("logistic_regression"))` or `OneVsRestClassifier(get_model("hist_gbc"))` handles arbitrary binary indicator matrices $Y \in \{0, 1\}^{N \times L}$.
  - Wrapping a strictly binary or $O(N^2)$ classifier (`SVC` uses OvO internally; `OneVsOneClassifier` speeds up kernel methods on moderate $K$).
- **Avoid When:**
  - Single-label multiclass with models that **natively** support multinomial softmax (`logistic_regression`, `hist_gbc`, `xgb_classifier`, `lgbm_classifier`, `random_forest_classifier`, `mlp_classifier`) — native multinomial loss is usually better calibrated than OvR.
  - Multilabel problems with strong label dependencies where `ClassifierChain` is needed instead of independent OvR classifiers.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`../02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md).

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Multiclass ($K > 2$) or Multilabel ($Y \in \{0, 1\}^{N \times L}$) | `OneVsRestClassifier` / `OneVsOneClassifier` |
| **Feature Types** | Determined by the wrapped base estimator from `get_model(...)` | `build_preprocessor(...)` |
| **Min Data Size + Reason** | Every class/label needs enough positive examples ($\ge 10\text{–}20$) across CV folds | — |
| **Scaling** | Required if wrapped estimator needs scaling (`logistic_regression`, `svc`, `mlp_classifier`) | `numeric_scaled` |
| **Native NaN** | Only if wrapped estimator supports `NaN` (`hist_gbc`, `xgb_classifier`, `lgbm_classifier`) | `SimpleImputer` in recipe |
| **Native Categoricals** | Encode according to wrapped estimator | `categorical_onehot` / `ordinal` |
| **Outlier Sensitivity** | Inherited from wrapped estimator | — |
| **Class Imbalance Sensitivity** | **High in OvR** — each binary sub-problem compares $1/K$ positives vs $(K-1)/K$ negatives | `class_weight="balanced"` on base estimator |
| **Multicollinearity Sensitivity** | Inherited from wrapped estimator | — |
| **High-Dim Behavior** | OvR with `logistic_regression` scales well to thousands of text classes/tags | `text_tfidf` |
| **Needs Labels** | Yes (1D array for multiclass; 2D binary indicator matrix for multilabel) | — |
| **Toolkit Recipe Name** | Match wrapped estimator (`numeric_scaled` / `categorical_onehot` / `numeric_unscaled`) | `build_preprocessor` |
| **Common Data Mistakes** | Using OvR when native multinomial softmax is available; using `accuracy_score` (exact subset match) blindly on multilabel | Use `f1_score(..., average="micro"/"macro")` for multilabel |

---

## 4. How to Use It (Toolkit Call)

1. Choose an appropriate preprocessor for your base estimator (`numeric_scaled` for `logistic_regression`, `numeric_unscaled` for `hist_gbc`).
2. Wrap `get_model(...)` inside `OneVsRestClassifier(..., n_jobs=-1)` (or `OneVsOneClassifier`).
3. Fit on `(X_train, Y_train)` where `Y_train` is 1D (multiclass) or 2D binary indicator (multilabel), then evaluate with macro/micro F1 or Hamming loss.

```python
from sklearn.multiclass import OneVsRestClassifier
from sklearn.pipeline import Pipeline
from ml_toolkit import build_preprocessor, get_model
pipe = Pipeline([("prep", build_preprocessor("numeric_scaled", roles)), ("clf", OneVsRestClassifier(get_model("logistic_regression"), n_jobs=-1))])
pipe.fit(X_train, Y_train_multilabel)
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:**
  - Multiclass: `predict(X)` returns `(N,)`; `predict_proba(X)` returns `(N, K)` (OvR only — `OneVsOneClassifier` has `decision_function`, not `predict_proba`).
  - Multilabel (`OneVsRestClassifier`): `predict(X)` returns `(N, L)` binary matrix; `predict_proba(X)` returns `(N, L)` independent label probabilities (rows do **not** sum to 1!).
- **Learned Artifacts:** `estimators_` (list of $K$ or $K(K-1)/2$ fitted binary estimators), `classes_`, `multilabel_` (boolean).
- **Calibration / Uncertainty:** OvR multiclass probabilities are normalized post-hoc ($\hat{p}_k / \sum_j \hat{p}_j$), which can distort calibration compared to native softmax; for multilabel, tune per-label thresholds ([`../13-postprocessing-toolkit/03-threshold-selection.md`](../13-postprocessing-toolkit/03-threshold-selection.md)).

---

## 6. Key Hyperparameters
> Defaults from `scikit-learn 1.9.1` (`OneVsRestClassifier` and `OneVsOneClassifier`).

| Wrapper | Parameter | Default | Typical Range | Effect When Changed | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Both | `estimator` | *(required)* | Any `get_model(...)` classifier | Sets the base binary learner and its inductive bias | **Tune first** |
| Both | `n_jobs` | `None` | `None`, `-1` | Parallelizes fitting of the $K$ (or $K(K-1)/2$) binary models | **Tune first** (`-1`) |
| `OneVsRestClassifier` | `verbose` | `0` | `0`, `1` | Logs progress when $K$ or $L$ is large | Low |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:**
  - **Multiclass:** Macro-F1, Weighted-F1, Log-loss, Confusion Matrix; see [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
  - **Multilabel:** Micro-F1, Macro-F1, Hamming Loss, Subset Accuracy (exact match), Label-wise ROC-AUC.
- **Diagnostic Checks:** For multilabel, inspect per-label precision/recall to identify rare tags that need lower thresholds or `class_weight="balanced"`.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| OvR class imbalance | Rare classes never predicted in OvR | Each binary sub-problem sees $1$ vs $K-1$ classes | Set `class_weight="balanced"` or use native multinomial softmax |
| OvO explosion at large $K$ | $K = 100$ trains $4{,}950$ models | Quadratic $\frac{K(K-1)}{2}$ scaling | Use OvR ($100$ models) or native softmax |
| Missing `predict_proba` in OvO | `AttributeError` on `OneVsOneClassifier.predict_proba` | Pairwise wins don't directly form probabilities | Use `OneVsRestClassifier` or `decision_function` |
| Ignoring label correlations | Contradictory tag predictions in multilabel | OvR (Binary Relevance) models each label independently | Use `ClassifierChain` or a multi-output neural net |

---

## 9. Comparison with Nearest Alternatives

| Dimension | `OneVsRestClassifier` (OvR) | `OneVsOneClassifier` (OvO) | Native Softmax (`logistic_regression` / `hist_gbc`) |
| :--- | :--- | :--- | :--- |
| **Models Trained ($K$ classes)** | $K$ | $K(K-1)/2$ | $1$ joint model |
| **Multilabel Support** | Yes ($Y \in \{0, 1\}^{N \times L}$) | No | Only `MLPClassifier` / trees natively; OvR is standard |
| **Training Speed ($O(N^2)$ base)** | Slower (all $N$ rows per model) | Faster for moderate $K$ ($2N/K$ rows) | Fastest |
| **Probability Calibration** | Approximate (normalized) | No native `predict_proba` | Best (joint cross-entropy) |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What is the difference between Multiclass and Multilabel classification?</summary>

- **Concise Answer:** Multiclass assigns **exactly one** label out of $K > 2$ mutually exclusive classes (e.g., digit `0`–`9`). Multilabel assigns **zero, one, or multiple** non-exclusive binary tags simultaneously (e.g., an article tagged `["Finance", "AI"]`).
- **Go Deeper:** Multiclass targets are 1D (`(N,)`) and probabilities sum to 1 (softmax); multilabel targets are 2D binary indicator matrices (`(N, L)`) and probabilities are independent per label (sigmoids).
- **Common Trap:** Using `softmax` on a multilabel problem — softmax forces probabilities to sum to 1, suppressing co-occurring tags.
</details>

<details>
<summary>2. [Basic] How many binary classifiers do OvR and OvO train for $K = 10$ classes?</summary>

- **Concise Answer:** OvR trains $K = 10$ classifiers (each on all $N$ samples). OvO trains $\frac{K(K-1)}{2} = \frac{10 \times 9}{2} = 45$ classifiers (each on only the samples belonging to that pair of classes).
- **Go Deeper:** For $K = 100$, OvO trains $4{,}950$ classifiers, which quickly becomes impractical.
- **Common Trap:** Thinking OvO trains each classifier on all $N$ samples — it only uses the two classes in that pair.
</details>

<details>
<summary>3. [Intermediate] Why does `SVC` in `scikit-learn` default to OvO internally, while `LogisticRegression` uses multinomial softmax?</summary>

- **Concise Answer:** Kernel `SVC` scales super-linearly ($O(N^2)$–$O(N^3)$) with sample count $N$, so training $K(K-1)/2$ smaller problems of size $2N/K$ is faster than $K$ full-$N$ problems. `LogisticRegression` scales linearly $O(N \cdot d)$, so joint multinomial softmax is fast and gives better-calibrated probabilities.
- **Go Deeper:** Notice `SVC`'s `decision_function_shape='ovr'` only reshapes the output; the underlying solver still trains OvO!
- **Common Trap:** Assuming `SVC(decision_function_shape='ovr')` trains $K$ OvR SVMs.
</details>

<details>
<summary>4. [Intermediate] Why is Subset Accuracy (`accuracy_score`) often misleading for Multilabel classification?</summary>

- **Concise Answer:** Subset accuracy requires **every single label** in a row's $L$-length vector to match exactly; getting 9 out of 10 tags right scores `0.0`. Micro-F1, Macro-F1, and Hamming Loss give partial credit and reflect per-tag performance.
- **Go Deeper:** Micro-F1 aggregates TP/FP/FN globally (weighted by frequent labels), while Macro-F1 averages F1 equally across all labels (highlighting rare-tag failures).
- **Common Trap:** Reporting 5% subset accuracy as "broken" when Micro-F1 is 0.88.
</details>

<details>
<summary>5. [Advanced] When does `ClassifierChain` beat `OneVsRestClassifier` in multilabel tasks?</summary>

- **Concise Answer:** When labels are strongly correlated (e.g., if tag A is present, tag B is much more likely). `OneVsRestClassifier` predicts each label independently, whereas `ClassifierChain` feeds the predicted (or true, during training) earlier labels as extra features into subsequent classifiers.
- **Go Deeper:** Because label order in a chain matters, an ensemble of random-order `ClassifierChain`s is often used in practice.
- **Common Trap:** Using a single `ClassifierChain` with a poor label ordering where an inaccurate early classifier cascades errors to all downstream labels.
</details>

---

## 11. Further Reading
- [scikit-learn Multiclass and Multilabel Algorithms](https://scikit-learn.org/stable/modules/multiclass.html)

---

**Navigation:** [Prev: 10 — MLP Classifier](./10-mlp-classifier.md) | [Module Index](./README.md) | [Next: Module 06 — Clustering Models](../06-clustering-models/README.md)

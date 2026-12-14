# Voting and Stacking Classifiers (Model Card)

> Meta-ensembles that combine diverse model families (e.g., `logistic_regression` + `random_forest_classifier` + `hist_gbc`) either by averaging predictions (`VotingClassifier`) or training a meta-learner on out-of-fold predictions (`StackingClassifier`).

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Classification — Meta-Ensemble) |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [`00-logistic-regression.md`](./00-logistic-regression.md), [`05-random-forest-classifier.md`](./05-random-forest-classifier.md), [`06-gradient-boosting-classifiers.md`](./06-gradient-boosting-classifiers.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (verified against `scikit-learn 1.9.1`) |
| **Library Baseline** | `scikit-learn 1.9.1` (`sklearn.ensemble.VotingClassifier`, `StackingClassifier`) |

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
- **Core Idea:** Combining **diverse** base models (linear + tree + kernel/neural) reduces error because different model families make uncorrelated mistakes:
  - **`VotingClassifier`:**
    - `voting='hard'`: majority class vote across base estimators.
    - `voting='soft'`: weighted average of base `predict_proba` outputs (almost always preferred when base models output probabilities).
  - **`StackingClassifier`:** Generates **out-of-fold (OOF)** predictions from each base estimator via internal $K$-fold CV (`cv=5`), then trains a `final_estimator` (default `LogisticRegression()`) on those OOF predictions as meta-features—preventing target leakage.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X["Training Data"] --> M1["Base 1: logistic_regression (OOF)"]
    X --> M2["Base 2: random_forest_classifier (OOF)"]
    X --> M3["Base 3: hist_gbc (OOF)"]
    M1 --> C["Combine: Soft Vote OR Meta-Learner (Stacking)"]
    M2 --> C
    M3 --> C
    C --> Y["Final Class / Probability"]
```

- **Hand-Worked Numeric Example (Soft vs Hard Voting):** Suppose 3 diverse models predict class `1` probabilities for sample $\mathbf{x}$:
  - `logistic_regression`: $0.45$ (hard label `0`)
  - `random_forest_classifier`: $0.48$ (hard label `0`)
  - `hist_gbc`: $0.90$ (hard label `1`)
  - **Hard vote:** `0` wins 2 to 1.
  - **Soft vote (equal weights):** $\frac{0.45 + 0.48 + 0.90}{3} = 0.61 \implies$ `1` wins because `hist_gbc` was confident while the other two were near $0.5$.
- **Complexity:** Training `VotingClassifier` = sum of base fits; `StackingClassifier` = $K \times$ sum of base fits + 1 full refit of each base model + meta-learner fit.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You already have 2–4 strong, **diverse** tuned models (e.g., linear + GBDT + MLP/SVM) and want an extra 0.5%–2% lift in ROC-AUC / log-loss.
  - Variance reduction or smoother probability calibration is needed.
- **Avoid When:**
  - Latency, memory, or operational simplicity is critical (maintaining 4+ models in production adds complexity for small gains).
  - All base models are nearly identical (e.g., 3 Random Forests with different seeds — barely improves over 1 bigger forest).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`../02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md).

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Binary & multiclass classification | `VotingClassifier` / `StackingClassifier` + `get_model(...)` |
| **Feature Types** | Whatever each base pipeline expects (wrap each base model in its own `Pipeline`!) | `build_training_pipeline` |
| **Min Data Size + Reason** | `StackingClassifier` needs enough rows ($N \ge 300$) for internal `cv=5` OOF meta-features | — |
| **Scaling** | **Per-estimator:** scale inside `logistic_regression` / `svc` / `mlp_classifier` sub-pipelines, skip for trees | `numeric_scaled` / `numeric_unscaled` |
| **Native NaN** | Impute unless all base models support `NaN` | `SimpleImputer` in recipe |
| **Native Categoricals** | Encode per base estimator's sub-pipeline | `categorical_onehot` / `ordinal` |
| **Outlier Sensitivity** | Inherits robustness of the ensemble average | — |
| **Class Imbalance Sensitivity** | Use `cv=StratifiedKFold` (default in sklearn classifiers) and calibrated base probabilities | `StratifiedKFold` |
| **Multicollinearity Sensitivity** | Base OOF predictions are highly correlated; `LogisticRegression` meta-learner with L2 handles this well | Default `LogisticRegression` |
| **High-Dim Behavior** | Depends on base estimators | — |
| **Needs Labels** | Yes | — |
| **Toolkit Recipe Name** | Per-model `build_training_pipeline(build_preprocessor(...), key)` | `build_training_pipeline` |
| **Common Data Mistakes** | Fitting `StackingClassifier` meta-learner on in-sample predictions (leakage!); ensembling uncalibrated `SVC` with `predict_proba` | Use `StackingClassifier` built-in CV |

---

## 4. How to Use It (Toolkit Call)

1. Build separate pipelines for diverse base models using `build_training_pipeline` + `get_model` (so each model gets its own proper preprocessing).
2. Pass them as `(name, estimator)` tuples to `VotingClassifier(voting="soft")` or `StackingClassifier(cv=5)`.
3. Fit and verify that the ensemble actually beats the single best base model on held-out CV!

```python
from sklearn.ensemble import StackingClassifier
from ml_toolkit import build_preprocessor, build_training_pipeline, evaluate_classification
estimators = [("lr", build_training_pipeline(build_preprocessor("numeric_scaled", roles), "logistic_regression")), ("hgb", build_training_pipeline(build_preprocessor("numeric_unscaled", roles), "hist_gbc"))]
stack = StackingClassifier(estimators=estimators, cv=5).fit(X_train, y_train)
metrics = evaluate_classification(y_test, stack.predict(X_test), stack.predict_proba(X_test))
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** `predict(X)` returns `(N,)` class labels; `predict_proba(X)` returns `(N, K)` combined probabilities (for `voting='soft'` or `StackingClassifier`).
- **Learned Artifacts:** `estimators_` (fitted base models), `named_estimators_`, plus `final_estimator_` (in `StackingClassifier`, whose `coef_` shows how much weight each base model received).
- **Calibration / Uncertainty:** Averaging diverse models (`voting='soft'`) or fitting a `LogisticRegression` meta-learner in `StackingClassifier` often improves calibration; check [`../13-postprocessing-toolkit/02-probability-calibration.md`](../13-postprocessing-toolkit/02-probability-calibration.md).

---

## 6. Key Hyperparameters
> Defaults from `scikit-learn 1.9.1` (`VotingClassifier` and `StackingClassifier`).

| Estimator | Parameter | Default | Typical Range | Effect When Changed | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `VotingClassifier` | `voting` | `'hard'` | `'soft'` (recommended) | `'soft'` uses probability confidence instead of 0/1 votes | **Tune first** |
| `VotingClassifier` | `weights` | `None` (equal) | e.g. `[1, 2, 3]` | Upweights stronger base models | Medium |
| `StackingClassifier` | `final_estimator` | `None` (`LogisticRegression()`) | `LogisticRegression(C=...)`, `RidgeClassifier` | Simple regularized linear meta-learner avoids overfitting meta-features | **Tune first** |
| `StackingClassifier` | `cv` | `None` (5-fold stratified) | `5`–`10` | More folds = cleaner OOF meta-features, slower training | Medium |
| `StackingClassifier` | `passthrough` | `False` | `False`, `True` | `True` appends original `X` to meta-features (risks overfitting) | Low |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Log-loss, ROC-AUC, PR-AUC; see [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:** Always compare the ensemble's CV score against **every individual base model**; inspect `stack.final_estimator_.coef_` to see if a base model contributes zero or negative weight.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Meta-learner overfits | Stacking beats CV in-sample, loses on test | Manual stacking without out-of-fold CV | Always use `StackingClassifier(..., cv=5)` |
| Ensembling identical models | No gain over single model | Base models make the exact same errors | Combine distinct families (e.g., `logistic_regression` + `hist_gbc` + `mlp_classifier`) |
| Uncalibrated base probs in soft vote | One overconfident model dominates `VotingClassifier` | Mixing `GaussianNB` with `RandomForest` | Calibrate base models or use `StackingClassifier` |
| `AttributeError: predict_proba` | Soft voting crashes | Included `SVC()` without `CalibratedClassifierCV` | Wrap `SVC` in `CalibratedClassifierCV` or use `stack_method='decision_function'` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | `VotingClassifier` (soft) | `StackingClassifier` | Single Tuned `hist_gbc` |
| :--- | :--- | :--- | :--- |
| **Meta-Weights** | Manual (`weights`) or equal | Learned via OOF CV | N/A |
| **Training Cost** | $1\times$ base models | $K\times$ base models + meta | Fast |
| **Overfitting Risk** | Very low | Low (with simple linear meta-learner) | Moderate |
| **Production Complexity** | High | Highest | Low |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why is `voting='soft'` usually preferred over `voting='hard'`?</summary>

- **Concise Answer:** Soft voting averages predicted probabilities, preserving each model's confidence (e.g., $0.95$ vs $0.51$), whereas hard voting throws away confidence information and treats a $0.51$ guess the same as $0.99$.
- **Go Deeper:** Soft voting requires base models to output reasonably calibrated probabilities on a comparable scale.
- **Common Trap:** Using `voting='soft'` when one base model is `SVC` without probability calibration.
</details>

<details>
<summary>2. [Basic] What makes a good ensemble of base models?</summary>

- **Concise Answer:** **Accuracy and diversity.** Combining models from different inductive biases (e.g., linear + GBDT + neural/kernel) ensures their errors are weakly correlated, so averaging cancels mistakes.
- **Go Deeper:** Ensembling three slightly different GBDTs gives much less lift than ensembling one GBDT, one Logistic Regression, and one MLP.
- **Common Trap:** Adding a very weak model to a strong ensemble with equal weights — it can actually *hurt* performance.
</details>

<details>
<summary>3. [Intermediate] Why must `StackingClassifier` use out-of-fold (OOF) predictions to train the meta-learner?</summary>

- **Concise Answer:** If base models predict on the same training data they were fit on, overfit models (like deep trees) will have near-100% training accuracy; the meta-learner will assign all weight to the overfit model and fail on unseen test data.
- **Go Deeper:** OOF predictions ensure the meta-learner sees realistic generalization errors for each base model.
- **Common Trap:** Fitting base models on `X_train`, calling `predict_proba(X_train)`, and fitting `LogisticRegression` on those in-sample predictions.
</details>

<details>
<summary>4. [Intermediate] Why is a simple regularized linear model (`LogisticRegression`) usually the best `final_estimator` in stacking?</summary>

- **Concise Answer:** The meta-features (base model probabilities) are few in number, heavily collinear, and already non-linear transformations of `X`. A complex meta-learner (like a deep GBDT) easily overfits the OOF predictions, whereas L2-regularized Logistic Regression learns smooth, non-overfitting weights.
- **Go Deeper:** Restricting meta-learner weights to be non-negative (or inspecting `coef_`) also reveals if any base model is redundant.
- **Common Trap:** Using an untuned `XGBClassifier` as the stacking meta-learner.
</details>

<details>
<summary>5. [Advanced] When is `StackingClassifier` worth the extra complexity in production?</summary>

- **Concise Answer:** In high-stakes domains (credit scoring, fraud, competitive benchmarks) where a 0.5%–1% AUC gain justifies serving multiple models, or as a teacher model to distill into a single fast student model.
- **Go Deeper:** In latency-critical microservices, knowledge distillation (training one `lgbm_classifier` or `mlp_classifier` on the ensemble's soft predictions) captures most of the gain at $1\times$ inference cost.
- **Common Trap:** Deploying a 10-model stack in a real-time 10ms SLA service without measuring latency.
</details>

---

## 11. Further Reading
- [scikit-learn Ensemble User Guide (Voting & Stacking)](https://scikit-learn.org/stable/modules/ensemble.html#voting-classifier)

---

**Navigation:** [Prev: 07 — AdaBoost](./07-adaboost.md) | [Module Index](./README.md) | [Next: 09 — LDA and QDA](./09-lda-and-qda.md)

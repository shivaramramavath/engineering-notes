# How to Read a Model Card

> Every algorithm note in modules `04`–`12` follows a strict, zero-boilerplate **Model Card** format so you can compare models side-by-side in seconds and run any of them in at most 5 lines via `ml_toolkit`.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [02 Environment and Project Layout](./02-environment-and-project-layout.md) |
| **Time to Read** | 8 minutes |
| **Status** | Complete |
| **Version Baseline** | `ml_toolkit` (`scikit-learn 1.9.1`) |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions](#4-interfaces--abstractions)
5. [Minimal Verified Example](#5-minimal-verified-example)
6. [Edge Cases & Pitfalls](#6-edge-cases--pitfalls)
7. [Best Practices](#7-best-practices)
8. [When to Use & Comparison](#8-when-to-use--comparison)
9. [Production Notes (Caching, Queues & Observability)](#9-production-notes-caching-queues--observability)
10. [Interview Questions](#10-interview-questions)
11. [Practice Exercises](#11-practice-exercises)
12. [Summary & Cheat Sheet](#12-summary--cheat-sheet)
13. [Further Reading](#13-further-reading)

---

## 1. What & Why
- **Definition:** A Model Card in this track is a standardised, scannable instruction manual for a single algorithm family (e.g., `Ridge`, `XGBClassifier`, `DBSCAN`, `PCA`).
- **Problem Statement:** Traditional ML tutorials repeat 40 lines of `import pandas`, `train_test_split`, `StandardScaler`, and `classification_report` in every file, burying the few facts that actually differentiate one algorithm from another.
- **Real-World Relevance:** By centralising boilerplate in `ml_toolkit`, each card focuses 100% on **data requirements, mechanics, verified hyperparameters, numeric intuition, and trade-offs**.

---

## 2. Core Concepts
- **Key Terms & Invariants:** Every model card in `04`–`12` contains these exact sections:
  1. **Metadata Table:** Model name, registry key (`get_model("<key>")`), family, task type, and library version.
  2. **1. What It Is & Intuition:** Plain-English geometry/mechanism + Mermaid/ASCII diagram.
  3. **2. Data It Needs (13-Row Standard Table):** Task type, feature types, minimum data size + reason, scaling requirement, native `NaN` support, native categoricals, outlier sensitivity, class-imbalance sensitivity, multicollinearity sensitivity, high-dimensional behaviour, label requirement, `ml_toolkit` preprocessing recipe, and common data mistakes.
  4. **3. How to Use It (Numbered Steps):** Beginner-readable step-by-step recipe + **Quick Call (<= 5 lines)** calling `ml_toolkit`.
  5. **4. What It Produces:** Output shape/dtype, labels vs. probabilities vs. decision scores, key fitted attributes (`coef_`, `feature_importances_`, `labels_`), and postprocessing link (`13-postprocessing-toolkit/`).
  6. **5. Key Hyperparameters:** Verified defaults (introspected via `get_params()` or official docs), typical search ranges, effect when increased, and tune-first priority.
  7. **6. Hand-Worked Numeric Example:** Small 3–5 row calculation showing the math by hand.
  8. **7. Strengths, Limitations & Comparison:** Side-by-side table against 2–3 closest alternatives.
  9. **8. Interview Questions:** 5–8 `<details>` Q&As with concise answers, deep dives, and common traps.
- **Mental Model:** Read **Data It Needs** first to check if the model fits your dataset; read **Key Hyperparameters** second to know what to tune; use the **5-line Quick Call** to run it.

---

## 3. How It Works Internally

```mermaid
flowchart LR
    A[Read 13-Row Data Table] -->|Fits data regime?| B[Pick Toolkit Recipe]
    B --> C[Run 5-Line Quick Call]
    C --> D[Inspect Fitted Attributes & Outputs]
    D --> E[Tune High-Priority Params]
```

1. **Zero Repeated Boilerplate:** Never expect `train_test_split` or `StandardScaler` definitions inside a card; those live once in `02-preprocessing-toolkit/`.
2. **Verified Defaults:** Every default value in the hyperparameter table is checked against the installed library (`ML_FACTS.md`) or marked `"unverified (not installed in local scratch env)"` for optional libraries (`CatBoost`, `statsmodels`, `umap-learn`, etc.).

---

## 4. Interfaces & Abstractions
- Template definition: [`../../_templates/model-card-template.md`](../../_templates/model-card-template.md)
- Model registry contract: [`../03-model-registry/README.md`](../03-model-registry/README.md)

---

## 5. Minimal Verified Example
> **Setup:** Example of the **maximum 5-line Quick Call** pattern you will see inside every model card in `04`–`12`.

```python
from ml_toolkit import build_training_pipeline, evaluate_regression, get_model

pipe = build_training_pipeline(get_model("ridge"), roles=roles, recipe="linear")
pipe.fit(X_train, y_train)
metrics = evaluate_regression(y_val, pipe.predict(X_val))
```

**Observed Output (conceptual pattern):**
```text
Returns dict of {"rmse": ..., "mae": ..., "r2": ...} using the shared toolkit pipeline.
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Skipping the "Scaling" row in Data It Needs | Copying a tree recipe to Ridge/SVM/KNN | Dominant large-scale features crush accuracy | Match `recipe=` in `build_training_pipeline` to the card's requirement |
| Tuning low-priority parameters first | Guessing hyperparameters randomly | Wasted compute with flat CV curve | Follow the **Tune-First Priority** column (`High` -> `Medium` -> `Low`) |
| Treating uncalibrated scores as probabilities | Confusing `decision_function` or raw tree margins with `P(y=1)` | Broken business expected-value thresholds | Check "What It Produces" and apply `13-postprocessing-toolkit/` calibration |
| Assuming optional libraries are installed locally | Ignoring `(unverified)` notes | `ModuleNotFoundError` in local scratch env | Check `ML_FACTS.md` for locally installed vs. upstream-only packages |

---

## 7. Best Practices
- Use the **13-row Data It Needs** table as a pre-flight checklist before training.
- Always check **What It Produces** before feeding outputs to downstream thresholds or business rules.
- Cross-reference the card's **Comparison** table to verify you aren't missing a simpler or faster baseline.

---

## 8. When to Use & Comparison

| Documentation Format | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Model Card (`04`–`12`)** | Fast algorithm selection, verified defaults, tuning priority | Learning raw library internals from scratch | Ultra-scannable & DRY; assumes `ml_toolkit` conventions |
| **Toolkit Note (`02`, `03`, `13`–`17`)** | Understanding exact Python implementation & edge cases | Quick algorithm comparison | Full source code; longer read |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Cache fitted `Pipeline` objects via `ml_toolkit.persist.save_artifact`; never cache raw unfitted estimators.
- **Background Work:** Hyperparameter sweeps (`15-tuning-and-selection/`) should run in background worker queues, not request-handling threads.
- **Telemetry:** Log the exact registry key (e.g., `"ridge"`, `"xgb_clf"`) and hyperparameter dict with every experiment run.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does the 13-row "Data It Needs" table separate scaling, native NaN support, and multicollinearity?</summary>

- **Concise Answer:** Because those three properties immediately dictate preprocessing and model validity: distance/gradient models fail without scaling, most linear/SVM models crash on `NaN`, and unregularised linear coefficients explode under multicollinearity.
- **Go Deeper:** Tree models (`RandomForest`, `XGBoost`) are invariant to monotonic feature scaling, whereas `Ridge`, `SVR`, `KNN`, and `MLP` depend directly on feature norms.
- **Common Trap:** Applying `StandardScaler` blindly everywhere or forgetting imputation before `LogisticRegression`.
</details>

<details>
<summary>2. [Intermediate] What is the difference between a model's `predict`, `predict_proba`, and `decision_function` outputs?</summary>

- **Concise Answer:** `predict` returns discrete class labels (or continuous regression values), `predict_proba` returns estimated class probabilities summing to 1, and `decision_function` returns signed raw margins/distances from the separating hyperplane.
- **Go Deeper:** `SVC` does not natively output calibrated probabilities unless `probability=True` (Platt scaling) is enabled; its `decision_function` is an uncalibrated margin.
- **Common Trap:** Passing `decision_function` scores into a `0.5` probability threshold expecting calibrated risk.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Map Four Scenarios to Model Card Rows</summary>

- **Task:** For a dataset with 30% missing values, 50 numeric features on wildly different scales (`1e-3` to `1e7`), and 10,000 rows, which rows of the 13-row table eliminate `KNeighborsClassifier` without scaling/imputation?
- **Solution:**
  ```text
  - "Requires Scaling": Yes (Euclidean distance is dominated by the 1e7 feature).
  - "Native NaN Support": No (scikit-learn KNeighborsClassifier raises ValueError on NaN).
  Both rows require using the "linear"/"distance" preprocessing recipe (impute + scale) first.
  ```
</details>

---

## 12. Summary & Cheat Sheet
- Read **Data It Needs** -> **Quick Call** -> **What It Produces** -> **Key Hyperparameters**.
- Every card's Quick Call is <= 5 lines powered by `ml_toolkit`.
- Never trust unverified defaults—every table is anchored to `ML_FACTS.md` and `get_params()`.

---

## 13. Further Reading
- [Model Card Template](../../_templates/model-card-template.md)
- [ML Track Conventions](../ML_CONVENTIONS.md)

---

**Navigation:** [Prev: 02 Environment & Project Layout](./02-environment-and-project-layout.md) | [Module Index](./README.md) | [Next: 04 Toolkit Installation & Overview](./04-toolkit-installation-and-overview.md)

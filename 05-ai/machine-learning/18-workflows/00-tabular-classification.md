# Tabular Binary Classification (Production Pattern Recipe)

> End-to-end mixed-type binary classification (churn/fraud style) with stratified 3-way splitting, one-hot preprocessing, LightGBM training, probability calibration, F1 threshold tuning, KS drift check, and versioned artifact persistence.

| Metadata | Value |
| :--- | :--- |
| **Track** | machine-learning |
| **Level** | Intermediate |
| **Prerequisites** | [02-preprocessing-toolkit](../02-preprocessing-toolkit/README.md), [05-classification-models](../05-classification-models/README.md), [13-postprocessing-toolkit](../13-postprocessing-toolkit/README.md) |
| **Time to Implement** | 15–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Problem & Goal](#1-problem--goal)
2. [Architecture Diagram](#2-architecture-diagram)
3. [Components & Interfaces Used](#3-components--interfaces-used)
4. [Step-by-Step Implementation](#4-step-by-step-implementation)
5. [Verification & Expected Output](#5-verification--expected-output)
6. [Failure Modes, Retries & Fallbacks](#6-failure-modes-retries--fallbacks)
7. [Performance, Cost & Caching](#7-performance-cost--caching)
8. [Related Recipes & Further Reading](#8-related-recipes--further-reading)

---

## 1. Problem & Goal
- **Scenario:** Predict binary customer churn (`0` / `1`) from mixed numeric (`age`, `spend`) and categorical (`plan`) tabular features, returning calibrated probabilities and an F1-optimal decision threshold.
- **Success Criteria:**
  - Stratified train/validation/test split (`70% / 15% / 15%`) with zero preprocessing leakage.
  - Calibrated probabilities (`CalibratedClassifierCV`) and validation-tuned classification threshold.
  - Test `roc_auc >= 0.80`, KS drift check passing (`drifted == False`), and `.joblib` + `.meta.json` saved.

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    Raw["Raw DataFrame"] --> Val["validate_schema"]
    Val --> Split["split_train_val_test (stratified)"]
    Split --> Prep["build_preprocessor ('categorical_onehot')"]
    Prep --> Model["build_training_pipeline ('lgbm_classifier')"]
    Model --> Cal["calibrate_classifier (train)"]
    Cal --> Thresh["select_threshold_for_f1 (val)"]
    Thresh --> Eval["evaluate_classification (test)"]
    Eval --> Drift["ks_drift_check + save_artifact"]
```

---

## 3. Components & Interfaces Used
- **Shared Setup & Config:** [`00-config-and-project-conventions.md`](../02-preprocessing-toolkit/00-config-and-project-conventions.md) (`ColumnRoles`)
- **Ingestion & Splits:** [`01-loading-and-validating-data.md`](../02-preprocessing-toolkit/01-loading-and-validating-data.md), [`02-splitting-strategies.md`](../02-preprocessing-toolkit/02-splitting-strategies.md) (`validate_schema`, `split_train_val_test`)
- **Preprocessing & Model:** [`13-building-pipelines-with-column-transformer.md`](../02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md), [`00-the-model-zoo-registry-and-api.md`](../03-model-registry/00-the-model-zoo-registry-and-defaults.md) (`build_preprocessor`, `build_training_pipeline`)
- **Postprocessing & Evaluation:** [`02-probability-calibration.md`](../13-postprocessing-toolkit/02-probability-calibration.md), [`03-threshold-selection.md`](../13-postprocessing-toolkit/03-threshold-selection.md), [`00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md)
- **Persistence & Monitoring:** [`00-saving-and-loading-safely.md`](../17-saving-serving-and-monitoring/00-saving-and-loading-safely.md), [`04-drift-monitoring.md`](../17-saving-serving-and-monitoring/04-drift-monitoring.md)

---

## 4. Step-by-Step Implementation

1. Validate the input schema and declare `ColumnRoles` (`age`, `spend` numeric; `plan` categorical; `target` binary).
2. Create a stratified 3-way split (`tr`, `va`, `te`) so class ratios stay balanced across all folds.
3. Build a leakage-safe `ColumnTransformer` + `lgbm_classifier` pipeline and wrap it in `calibrate_classifier` on `tr`.
4. Tune the probability cutoff on `va` with `select_threshold_for_f1`, evaluate on `te` with `evaluate_classification`, check feature drift with `ks_drift_check`, and persist the calibrated model with `save_artifact`.

```python
# workflows/00_tabular_classification.py
import numpy as np, pandas as pd
from ml_toolkit import (
    ColumnRoles, build_preprocessor, build_training_pipeline, calibrate_classifier,
    evaluate_classification, ks_drift_check, save_artifact, select_threshold_for_f1,
    split_train_val_test, validate_schema,
)
rng, n = np.random.default_rng(42), 300
age, spend, plan = rng.normal(40, 12, n), rng.gamma(4, 25, n), rng.choice(["basic", "pro", "ent"], n)
logit = 0.04 * (spend - 100) - 0.03 * (age - 40) + np.where(plan == "basic", 0.8, -0.4)
df = validate_schema(pd.DataFrame({
    "age": age, "spend": spend, "plan": plan,
    "target": (rng.random(n) < 1 / (1 + np.exp(-logit))).astype(int),
}), ["age", "spend", "plan", "target"])
roles = ColumnRoles(numeric=("age", "spend"), categorical=("plan",), target="target")
tr, va, te = split_train_val_test(df, roles.target, stratify=True, seed=42)
pipe = build_training_pipeline(build_preprocessor("categorical_onehot", roles), "lgbm_classifier", n_estimators=40)
cal = calibrate_classifier(pipe, tr[["age", "spend", "plan"]], tr[roles.target])
t_opt = select_threshold_for_f1(va[roles.target].to_numpy(), cal.predict_proba(va[["age", "spend", "plan"]])[:, 1])
probs = cal.predict_proba(te[["age", "spend", "plan"]])[:, 1]
metrics = evaluate_classification(te[roles.target].to_numpy(), (probs >= t_opt).astype(int), probs)
drift = ks_drift_check(tr["spend"].to_numpy(), te["spend"].to_numpy())
path = save_artifact(cal, "artifacts_wf", model_name="churn_clf", version="v1", metrics={"roc_auc": metrics["roc_auc"]})
print(f"threshold={t_opt:.2f}", "roc_auc=", round(metrics["roc_auc"], 3), "f1=", round(metrics["f1_macro"], 3), "drift=", drift, "saved=", path.name)
```

---

## 5. Verification & Expected Output

Executed in `E:\Learning\ML-scratch\` against `ml_toolkit`:

```text
threshold=0.55 roc_auc= 0.84 f1= 0.775 drift= {'statistic': 0.1158730158730158, 'pvalue': 0.6605314915896945, 'drifted': False} saved= churn_clf-v1.joblib
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| Unseen category in `plan` at inference | Crash if encoder errors | `categorical_onehot` sets `handle_unknown="ignore"` |
| Severe class imbalance (< 2% positives) | `CalibratedClassifierCV(cv=3)` fails on tiny folds | Use `stratify=True` and fall back to `logistic_regression` with `class_weight="balanced"` |
| Feature distribution shift (`drifted=True`) | Stale threshold & degraded precision | Alert via `ks_drift_check` and trigger retraining pipeline |

---

## 7. Performance, Cost & Caching
- **Training Cost:** `lgbm_classifier` with `n_estimators=40` and 3-fold calibration trains in < 0.2s on 300 rows.
- **Inference:** `CalibratedClassifierCV` stores 3 fitted pipelines; batch `predict_proba` is vectorized and sub-millisecond per row.
- **Caching:** Persist the entire calibrated pipeline via `save_artifact` so preprocessing, model, and calibration travel as one atomic `.joblib`.

---

## 8. Related Recipes & Further Reading
- [Tabular Regression Workflow](./01-tabular-regression.md)
- [Probability Calibration](../13-postprocessing-toolkit/02-probability-calibration.md)
- [Drift Monitoring](../17-saving-serving-and-monitoring/04-drift-monitoring.md)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: Tabular Regression](./01-tabular-regression.md)

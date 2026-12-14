# Unsupervised Anomaly Detection (Production Pattern Recipe)

> End-to-end anomaly detection with schema validation, `IsolationForest` scoring, quantile-based alerting, top-K triage ranking, PSI score-drift monitoring, and artifact persistence.

| Metadata | Value |
| :--- | :--- |
| **Track** | machine-learning |
| **Level** | Intermediate |
| **Prerequisites** | [02-preprocessing-toolkit](../02-preprocessing-toolkit/README.md), [08-anomaly-detection-models](../08-anomaly-detection-models/README.md), [13-postprocessing-toolkit](../13-postprocessing-toolkit/README.md) |
| **Time to Implement** | 15–20 minutes |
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
- **Scenario:** Detect anomalous service telemetry (`latency`, `errors`) without ground-truth labels, surface the top-5 most severe incidents for on-call triage, and track score distribution shift via PSI.
- **Success Criteria:**
  - Model trained on baseline normal traffic (`contamination=0.05`).
  - Quantile-based alert mask (`anomaly_alerts`) and top-K severity indices (`top_k_indices`).
  - Score drift quantified via `population_stability_index` and detector saved via `save_artifact`.

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    Raw["Telemetry DataFrame"] --> Val["validate_schema"]
    Val --> Pipe["build_training_pipeline ('isolation_forest')"]
    Pipe --> Score["decision_function (train & test)"]
    Score --> Alert["anomaly_alerts (quantile_cutoff)"]
    Score --> TopK["top_k_indices (-test_scores, k=5)"]
    Score --> PSI["population_stability_index"]
    PSI --> Save["save_artifact (.joblib + .meta.json)"]
```

---

## 3. Components & Interfaces Used
- **Config & Validation:** [`00-config-and-project-conventions.md`](../02-preprocessing-toolkit/00-config-and-project-conventions.md), [`01-loading-and-validating-data.md`](../02-preprocessing-toolkit/01-loading-and-validating-data.md)
- **Model:** [`00-the-model-zoo-registry-and-api.md`](../03-model-registry/00-the-model-zoo-registry-and-defaults.md) (`isolation_forest`)
- **Postprocessing:** [`07-anomaly-score-to-alert.md`](../13-postprocessing-toolkit/07-anomaly-score-to-alert.md) (`anomaly_alerts`), [`04-top-k-and-ranking-outputs.md`](../13-postprocessing-toolkit/04-top-k-and-ranking-outputs.md) (`top_k_indices`)
- **Monitoring & Persistence:** [`04-drift-monitoring.md`](../17-saving-serving-and-monitoring/04-drift-monitoring.md) (`population_stability_index`), [`00-saving-and-loading-safely.md`](../17-saving-serving-and-monitoring/00-saving-and-loading-safely.md)

---

## 4. Step-by-Step Implementation

1. Validate telemetry columns (`latency`, `errors`) and declare `ColumnRoles`.
2. Fit a `numeric_scaled` + `isolation_forest` pipeline on the baseline window (`iloc[:160]`).
3. Compute `decision_function` scores on baseline and test windows (lower scores = more anomalous), flag alerts with `anomaly_alerts`, and rank the 5 worst anomalies with `top_k_indices(-test_scores, k=5)`.
4. Measure score shift with `population_stability_index` and persist with `save_artifact`.

```python
# workflows/03_anomaly_detection.py
import numpy as np, pandas as pd
from ml_toolkit import (
    ColumnRoles, anomaly_alerts, build_preprocessor, build_training_pipeline,
    population_stability_index, save_artifact, top_k_indices, validate_schema,
)
rng = np.random.default_rng(42)
normal = rng.normal(0.0, 1.0, (190, 2))
outliers = rng.uniform(5.0, 8.0, (10, 2))
df = validate_schema(pd.DataFrame(np.vstack([normal, outliers]), columns=["latency", "errors"]), ["latency", "errors"])
roles = ColumnRoles(numeric=("latency", "errors"))
pipe = build_training_pipeline(build_preprocessor("numeric_scaled", roles), "isolation_forest", contamination=0.05)
pipe.fit(df.iloc[:160])
train_scores = pipe.decision_function(df.iloc[:160])
test_scores = pipe.decision_function(df.iloc[160:])
alerts = anomaly_alerts(test_scores, quantile_cutoff=0.25)
top5 = top_k_indices(-test_scores, k=5)
psi = population_stability_index(train_scores, test_scores)
path = save_artifact(pipe, "artifacts_wf", model_name="iforest_anom", version="v1", metrics={"psi": psi})
print("alerts_count=", int(alerts.sum()), "top5_test_idx=", top5.tolist(), "psi=", round(psi, 3), "saved=", path.name)
```

---

## 5. Verification & Expected Output

Executed in `E:\Learning\ML-scratch\` against `ml_toolkit`:

```text
alerts_count= 10 top5_test_idx= [39, 38, 37, 36, 35] psi= 0.723 saved= iforest_anom-v1.joblib
```

*(Note: Indices `30..39` of the 40-row test slice correspond to the 10 injected outliers, all 10 of which are flagged and ranked at the top.)*

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| Training window contains heavy contamination | Baseline threshold shifts toward anomalies | Lower `contamination` or clean baseline window first |
| Local density anomalies missed by global splits | `isolation_forest` misses cluster-local outliers | Fall back to `lof` (`novelty=True`) |
| High PSI (`> 0.25`) without true incidents | Alert fatigue during traffic regime change | Re-fit baseline on recent normal traffic |

---

## 7. Performance, Cost & Caching
- **Latency:** `IsolationForest` scoring is $O(t \cdot \log \psi)$ per sample (100 trees, sub-sample 256), easily handling > 10k events/sec.
- **Alert Budget:** `anomaly_alerts(..., quantile_cutoff=...)` bounds paging volume even before labeled incidents exist.

---

## 8. Related Recipes & Further Reading
- [Customer Segmentation Workflow](./02-customer-segmentation.md)
- [Anomaly Score to Alert](../13-postprocessing-toolkit/07-anomaly-score-to-alert.md)
- [Drift Monitoring](../17-saving-serving-and-monitoring/04-drift-monitoring.md)

---

**Navigation:** [Prev: Customer Segmentation](./02-customer-segmentation.md) | [Module Index](./README.md) | [Next: Demand Forecasting](./04-demand-forecasting.md)

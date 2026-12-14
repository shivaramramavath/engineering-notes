# Unsupervised Customer Segmentation (Production Pattern Recipe)

> End-to-end customer clustering with schema validation, standard scaling, K-Means segmentation, silhouette evaluation, business-readable cluster profiling, and artifact persistence.

| Metadata | Value |
| :--- | :--- |
| **Track** | machine-learning |
| **Level** | Beginner |
| **Prerequisites** | [02-preprocessing-toolkit](../02-preprocessing-toolkit/README.md), [06-clustering-models](../06-clustering-models/README.md), [13-postprocessing-toolkit](../13-postprocessing-toolkit/README.md) |
| **Time to Implement** | 10–20 minutes |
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
- **Scenario:** Segment customers into actionable tiers (e.g., low-spend, mid-tier, high-value) from unlabeled `recency` and `spend` behavioral metrics.
- **Success Criteria:**
  - Features scaled via `numeric_scaled` so `spend` does not dominate Euclidean distance.
  - Silhouette score `>= 0.50` across `n_clusters=3`.
  - Unscaled cluster centroids (`profile_clusters`) produced for marketing stakeholders and pipeline saved.

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    Raw["Unlabeled Customer DataFrame"] --> Val["validate_schema"]
    Val --> Prep["build_preprocessor ('numeric_scaled')"]
    Prep --> KMeans["build_training_pipeline ('kmeans', k=3)"]
    KMeans --> Eval["evaluate_clustering (silhouette)"]
    KMeans --> Prof["profile_clusters (raw feature means)"]
    Eval --> Save["save_artifact (.joblib + .meta.json)"]
```

---

## 3. Components & Interfaces Used
- **Config & Validation:** [`00-config-and-project-conventions.md`](../02-preprocessing-toolkit/00-config-and-project-conventions.md), [`01-loading-and-validating-data.md`](../02-preprocessing-toolkit/01-loading-and-validating-data.md)
- **Scaling & Model:** [`05-scaling-and-transforms.md`](../02-preprocessing-toolkit/05-scaling-and-transforms.md), [`00-the-model-zoo-registry-and-api.md`](../03-model-registry/00-the-model-zoo-registry-and-defaults.md) (`kmeans`)
- **Evaluation & Profiling:** [`00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md) (`evaluate_clustering`), [`06-cluster-profiling.md`](../13-postprocessing-toolkit/06-cluster-profiling.md) (`profile_clusters`)
- **Persistence:** [`00-saving-and-loading-safely.md`](../17-saving-serving-and-monitoring/00-saving-and-loading-safely.md)

---

## 4. Step-by-Step Implementation

1. Validate the unlabeled customer table (`recency`, `spend`) and set `ColumnRoles`.
2. Build a `numeric_scaled` + `kmeans` (`n_clusters=3`) pipeline and call `fit_predict(df)`.
3. Evaluate cluster separation on the scaled feature matrix with `evaluate_clustering`.
4. Generate human-readable segment summaries on the original unscaled DataFrame with `profile_clusters`, and persist the pipeline with `save_artifact`.

```python
# workflows/02_customer_segmentation.py
import numpy as np, pandas as pd
from ml_toolkit import (
    ColumnRoles, build_preprocessor, build_training_pipeline,
    evaluate_clustering, profile_clusters, save_artifact, validate_schema,
)
rng = np.random.default_rng(42)
pts = np.vstack([rng.normal(c, 5.0, (60, 2)) for c in [[25, 20], [55, 80], [35, 50]]])
df = validate_schema(pd.DataFrame(pts, columns=["recency", "spend"]), ["recency", "spend"])
roles = ColumnRoles(numeric=("recency", "spend"))
pipe = build_training_pipeline(build_preprocessor("numeric_scaled", roles), "kmeans", n_clusters=3)
labels = pipe.fit_predict(df)
X_scaled = pipe.named_steps["prep"].transform(df)
metrics = evaluate_clustering(X_scaled, labels)
profiles = profile_clusters(df, labels)
path = save_artifact(pipe, "artifacts_wf", model_name="seg_kmeans", version="v1", metrics=metrics)
print("metrics=", {k: round(v, 3) for k, v in metrics.items()}, "saved=", path.name)
print(profiles.round(2))
```

---

## 5. Verification & Expected Output

Executed in `E:\Learning\ML-scratch\` against `ml_toolkit`:

```text
metrics= {'n_clusters': 3.0, 'silhouette': 0.683} saved= seg_kmeans-v1.joblib
         recency  spend
cluster                
0          35.98  49.68
1          24.84  19.56
2          54.56  80.10
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| Unscaled features with different units | Large-magnitude column dominates distances | Always pair `kmeans` with `numeric_scaled` |
| Non-spherical or noisy clusters | K-Means forces convex Voronoi cells | Fall back to `hdbscan` or `gmm` |
| Wrong `n_clusters` choice | Sub-optimal or unstable segments | Sweep `k` and pick peak `silhouette` score |

---

## 7. Performance, Cost & Caching
- **Scalability:** Standard `kmeans` is $O(n \cdot k \cdot d \cdot i)$; for > 100k customers, swap `"kmeans"` for `"minibatch_kmeans"`.
- **Serving:** Saved pipeline exposes `.predict(new_df)` to assign incoming customers to segments in real time.

---

## 8. Related Recipes & Further Reading
- [Anomaly Detection Workflow](./03-anomaly-detection.md)
- [Cluster Profiling](../13-postprocessing-toolkit/06-cluster-profiling.md)

---

**Navigation:** [Prev: Tabular Regression](./01-tabular-regression.md) | [Module Index](./README.md) | [Next: Anomaly Detection](./03-anomaly-detection.md)

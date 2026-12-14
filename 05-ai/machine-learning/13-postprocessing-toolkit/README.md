# Module 13: Postprocessing Toolkit (`13-postprocessing-toolkit/`)

> Turning raw `model.predict()` / `predict_proba()` arrays into calibrated probabilities, cost-optimal decisions, prediction intervals, cluster profiles, anomaly alerts, and typed API responses.

| Metadata | Value |
| :--- | :--- |
| **Track** | `05-ai/machine-learning/` |
| **Toolkit Module** | `ml_toolkit/postprocess.py` |
| **Prerequisites** | [03-preprocessing-toolkit](../03-preprocessing-toolkit/README.md), [14-evaluation-and-validation](../14-evaluation-and-validation/README.md) |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1`, NumPy `2.4.6`, pandas `3.0.3` |

---

## Module Overview

Training a model is only half the pipeline. Raw model outputs—log-space regressions, uncalibrated tree scores, raw anomaly densities, or integer class IDs—cannot be shipped directly to downstream services or business users without **postprocessing**.

All reusable postprocessing helpers live once in [`ml_toolkit/postprocess.py`](./00-predictions-to-outputs.md#2-verified-toolkit-implementation) and are referenced across every note in this module.

---

## Contents

| # | Note | Core Topic & Toolkit Symbol(s) | Level |
| :-: | :--- | :--- | :--- |
| 00 | [Predictions to Outputs](./00-predictions-to-outputs.md) | Postprocessing architecture + full `ml_toolkit/postprocess.py` | Beginner |
| 01 | [Inverse Transforms](./01-inverse-transforms.md) | `inverse_log_transform`, `decode_labels`, smearing bias | Beginner |
| 02 | [Probability Calibration](./02-probability-calibration.md) | `calibrate_classifier`, Platt vs Isotonic, Brier score | Intermediate |
| 03 | [Threshold Selection](./03-threshold-selection.md) | `select_threshold_for_f1`, cost-sensitive thresholding | Intermediate |
| 04 | [Top-K and Ranking Outputs](./04-top-k-and-ranking-outputs.md) | `top_k_indices`, `argpartition`, tie-breaking | Beginner |
| 05 | [Confidence and Prediction Intervals](./05-confidence-and-prediction-intervals.md) | `conformal_residual_interval`, split conformal coverage | Intermediate |
| 06 | [Cluster Profiling](./06-cluster-profiling.md) | `profile_clusters`, centroid lift, noise cluster `-1` | Beginner |
| 07 | [Anomaly Score to Alert](./07-anomaly-score-to-alert.md) | `anomaly_alerts`, score sign conventions, hysteresis | Intermediate |
| 08 | [Forecast Postprocessing](./08-forecast-postprocessing.md) | Bounds clipping, horizon intervals, reconciliation | Intermediate |
| 09 | [Output Schemas for APIs](./09-output-schemas-for-apis.md) | `PredictionResponse`, FastAPI/Pydantic serialization | Intermediate |
| 10 | [Error Analysis](./10-error-analysis.md) | Residual slicing, worst-$k$ audits, feedback loops | Intermediate |

---

## `ml_toolkit/postprocess.py` Quick Reference

| Symbol | Task | Input | Output |
| :--- | :--- | :--- | :--- |
| `PredictionResponse` | API response contract | `label`, `probability`, `interval` | Frozen dataclass |
| `inverse_log_transform` | Undo `np.log1p` targets | `y_log: np.ndarray` | `np.ndarray` (`expm1`) |
| `decode_labels` | Integer IDs $\to$ strings | `encoded`, `LabelEncoder` | `np.ndarray` of labels |
| `calibrate_classifier` | Probability calibration | `base_estimator`, `X`, `y`, `method` | `CalibratedClassifierCV` |
| `select_threshold_for_f1` | Optimal binary cutoff | `y_true`, `y_prob` | `float` threshold |
| `top_k_indices` | Ranked top-$k$ items | `scores`, `k` | `np.ndarray` of indices |
| `conformal_residual_interval` | Distribution-free intervals | `y_cal_true`, `y_cal_pred`, `y_new_pred`, `alpha` | `(lower, upper)` arrays |
| `profile_clusters` | Cluster feature means | `df`, `labels` | `pd.DataFrame` by cluster |
| `anomaly_alerts` | Quantile alert mask | `scores`, `quantile_cutoff` | Boolean `np.ndarray` |

---

**Navigation:** [Prev: 12-anomaly-and-time-series](../12-anomaly-and-time-series/README.md) | [ML Index](../README.md) | [Next: 00-predictions-to-outputs](./00-predictions-to-outputs.md)

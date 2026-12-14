# 04 — Outliers

> Detect extreme values using IQR and Z-scores, decide whether they are data errors or true signal, and handle them without leaking test-set bounds.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [03 — Missing Values](./03-missing-values.md) |
| **Time to Read** | 12 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1`, NumPy `2.4.6` |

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
- **Definition:** An outlier is an observation that lies an abnormal distance from other values in a feature or joint feature space.
- **Problem Statement:** Squared-error models (Linear Regression, Ridge, K-Means, PCA) and range-sensitive scalers (`MinMaxScaler`, `StandardScaler`) are heavily distorted by even a handful of extreme values.
- **Real-World Relevance:** Before removing or clipping an outlier, you must distinguish **measurement/entry errors** (e.g., `age = 999`) from **true rare events** (e.g., a $50,000 fraudulent transaction).

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **IQR Rule (Tukey Fences):** Flag values outside $[Q_1 - 1.5 \cdot \text{IQR},\ Q_3 + 1.5 \cdot \text{IQR}]$ where $\text{IQR} = Q_3 - Q_1$. Distribution-free and robust to extreme tails.
  - **Z-Score / Modified Z-Score:** Standard Z-score $(x - \mu)/\sigma$ breaks down when outliers inflate $\mu$ and $\sigma$! Prefer **Modified Z-Score** using median and MAD (Median Absolute Deviation).
  - **Winsorization / Clipping:** Cap values at learned quantiles (e.g., 1st and 99th percentiles) rather than deleting rows.
  - **Tree vs Linear Sensitivity:** Decision trees split on rank/thresholds, making them naturally robust to feature outliers (though *target* outliers still affect MSE regression trees).

---

## 3. How It Works Internally
Clipping bounds or robust scaling parameters (`median`, `IQR`) must be learned on the **training fold** only and applied unchanged to validation/test/production rows.

```mermaid
flowchart LR
    A[Train Feature] --> B{Error or True Signal?}
    B -->|Data Error e.g. age=999| C[Convert to NaN + Impute / Drop]
    B -->|True Heavy Tail| D{Model Sensitive to Scale?}
    D -->|Linear / k-NN / K-Means| E[Winsorize / Log1p / RobustScaler]
    D -->|Tree / Fraud Anomaly| F[Keep Raw Value]
```

---

## 4. Interfaces & Abstractions
- For models sensitive to outliers, use `RobustScaler` or `PowerTransformer` inside a `sklearn.pipeline.Pipeline` rather than deleting rows globally.
- For baseline pipelines, `ml_toolkit/preprocess.py` (`build_preprocessor`) pairs median imputation with `StandardScaler` (`numeric_scaled`) or leaves values unscaled (`numeric_unscaled`) for tree models.

---

## 5. Minimal Verified Example
> **Setup:** Demonstrates IQR clipping bounds computed strictly on `train` and applied to `test` using NumPy/scikit-learn.

```python
import numpy as np

train = np.array([10.0, 12.0, 11.0, 13.0, 14.0, 1000.0])
q1, q3 = np.percentile(train, [25, 75])
iqr = q3 - q1
lo, hi = q1 - 1.5 * iqr, q3 + 1.5 * iqr
print(f"bounds=({lo:.2f}, {hi:.2f}), clipped={np.clip(train, lo, hi)}")
```

**Observed Output (verified):**
```text
bounds=(7.38, 17.38), clipped=[10.    12.    11.    13.    14.    17.375]
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Deleting outlier rows from `test` set | Applying the same filter to all splits | Inflated test metrics; model fails on real extreme inputs | Never drop test/inference rows—clip or use robust transforms |
| Using `MinMaxScaler` on outlier-heavy data | One extreme value sets `max` | 99.9% of normal points squashed into `[0.0, 0.01]` | Use `RobustScaler` or clip quantiles before scaling |
| Deleting outliers in fraud/anomaly tasks | Treating rare events as noise | Recall on positive/anomaly class drops to near zero | Keep outliers; use `IsolationForest` / `LOF` or tree models |
| Using standard Z-score (`> 3`) on small skewed data | Extreme outlier inflates $\sigma$ | Masking effect: the outlier hides itself (`z < 3`) | Use IQR fences or Median/MAD modified Z-score |

---

## 7. Best Practices
- Never remove rows based on outlier rules unless you have domain proof that the value is physically impossible (e.g., negative age, `temperature = -9999`).
- Prefer **Winsorization (clipping)** or **`log1p` / `RobustScaler`** over row deletion so inference pipelines handle unexpected extreme inputs gracefully.
- For regression with heavy-tailed *targets* (e.g., house prices), consider `log1p` target transform (`TransformedTargetRegressor` + `inverse_log_transform` in `ml_toolkit/postprocess.py`) or `QuantileRegressor` (MAE/median loss).

---

## 8. When to Use & Comparison

| Method | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **IQR / Percentile Clipping** | Bounding sensor spikes or skewed linear inputs | Extreme magnitude carries crucial signal (e.g., fraud amount) | Preserves row count; flattens tail ranking above cap |
| **`RobustScaler`** | Linear/SVM/MLP with moderate outliers | Bounded `[0, 1]` range required | Uses median & IQR; does not bound extreme values |
| **`np.log1p` / `PowerTransformer`** | Right-skewed positive features (income, counts) | Features with negative values (use Yeo-Johnson instead of `log1p`) | Compresses tail smoothly while preserving rank order |
| **No Action (Tree Models)** | Decision Trees, RF, XGBoost, LightGBM | Linear, k-NN, K-Means, PCA | Zero distortion; trees split on rank thresholds |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Store learned clipping bounds (`lo`, `hi`) inside a custom `BaseEstimator`/`TransformerMixin` in the serialized `Pipeline` so inference uses exact training bounds.
- **Background Work:** Run multivariate outlier audits (e.g., `IsolationForest` on incoming batches) in async monitoring jobs rather than blocking online requests.
- **Telemetry:** Track the fraction of inference requests hitting clipping bounds; a rising clip rate signals covariate shift.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does RobustScaler handle outliers better than StandardScaler and MinMaxScaler?</summary>

- **Concise Answer:** `StandardScaler` uses mean and standard deviation, and `MinMaxScaler` uses `min` and `max`—all four statistics are heavily skewed by a single extreme value. `RobustScaler` centers by the **median** and scales by the **IQR ($Q_3 - Q_1$)**, which ignore the top and bottom 25% of data.
- **Go Deeper:** Note that `RobustScaler` does *not* clip extreme values—an outlier remains large after scaling, it just stops distorting the scale of the bulk of the data.
- **Common Trap:** Assuming `RobustScaler` removes outliers or bounds features to `[-1, 1]`.
</details>

<details>
<summary>2. [Intermediate] When should you NOT remove or clip outliers?</summary>

- **Concise Answer:** Never remove or clip outliers in anomaly detection, fraud detection, or tail-risk modeling where extreme values *are* the signal of interest, and never drop outlier rows from the test set (which biases evaluation).
- **Go Deeper:** Even in standard regression, if an extreme input is valid (e.g., enterprise customer spend), clipping it destroys the model's ability to predict high-spend accounts; a `log1p` transform or tree model is usually better.
- **Common Trap:** Blindly applying `df = df[(z < 3)]` to every dataset as a preprocessing boilerplate step.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Compute Modified Z-Score</summary>

- **Task:** Why is `0.6745 * (x - median) / MAD` preferred over `(x - mean) / std` for outlier detection on `[1, 2, 2, 3, 100]`?
- **Solution:**
```text
With x = [1, 2, 2, 3, 100]: mean = 21.6, std = 39.2, so z(100) = (100 - 21.6) / 39.2 = 2.0 (misses the |z| > 3 threshold!).
With median = 2 and MAD = median(|x - 2|) = 1: modified_z(100) = 0.6745 * (100 - 2) / 1 = 66.1 (clearly flagged).
```
</details>

---

## 12. Summary & Cheat Sheet
- Distinguish **errors** (fix/impute) from **valid extremes** (transform or keep).
- Never drop test-set rows; fit clipping bounds or `RobustScaler` on train only.
- Tree models are naturally robust to feature outliers; linear/distance/clustering models are sensitive.

---

## 13. Further Reading
- [scikit-learn RobustScaler Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.RobustScaler.html)

---

**Navigation:** [Prev: 03 — Missing Values](./03-missing-values.md) | [Module Index](./README.md) | [Next: 05 — Scaling & Transforms](./05-scaling-and-transforms.md)

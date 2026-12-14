# 10. Error Analysis

> Aggregate metrics (RMSE, F1, ROC-AUC) hide *where* and *why* a model fails; systematic post-prediction error analysis slices residuals and misclassifications to drive the highest-ROI model improvements.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00-predictions-to-outputs](./00-predictions-to-outputs.md), [14-evaluation-and-validation](../14-evaluation-and-validation/README.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, pandas `3.0.3`, scikit-learn `1.9.1` |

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
- **Definition:** Error analysis is the structured inspection of validation/OOF predictions against ground truth, sliced by features, segments, confidence levels, and worst-$k$ failures.
- **Problem Statement:** A classifier with 92% overall accuracy can have 40% accuracy on mobile users, or a regressor with `$12k` RMSE might be `$2k` off on 95% of homes and `$80k` off on luxury homes. Blindly tuning hyperparameters rarely fixes data quality, missing features, or segment-specific bugs.
- **Real-World Relevance:** Prevents silent fairness/slice regressions, uncovers label noise, and tells engineering teams whether to collect more data, engineer a new feature, or fix a threshold.

---

## 2. Core Concepts
- **Error Slicing (Cohort Analysis):** Group validation errors (`|y_true - y_pred|` or FP/FN rates) by categorical features (`region`, `device_type`) and binned numeric features (`age_bin`, `price_tier`).
- **Worst-$k$ Inspection (`top_k_indices`):** Rank validation rows by absolute residual $|y_i - \hat{y}_i|$ or cross-entropy loss $-y_i \ln \hat{p}_i - (1-y_i)\ln(1-\hat{p}_i)$ to inspect the 20–50 worst mistakes manually.
- **Residual Diagnostics (Regression):**
  - **Residuals vs. $\hat{y}$:** Funnel shape $\implies$ heteroscedasticity (try `log1p` target + `inverse_log_transform`).
  - **Residuals vs. Feature $x_j$:** U-shape $\implies$ missing non-linearity or interaction.
- **High-Confidence Mistakes (Classification):** Rows where $|\hat{p} - y| > 0.8$ often reveal **mislabeled training/validation data** or **data leakage** rather than model weakness.

---

## 3. How It Works Internally

```mermaid
flowchart LR
    A["OOF / Validation Predictions"] --> B["Compute Per-Row Error (|y - y_hat| or Log-Loss)"]
    B --> C["top_k_indices(errors, k=20) -> Worst-20 Audit"]
    B --> D["GroupBy Feature Slices -> Worst Segments"]
    C --> E["Action: Label Cleanup / New Feature / Calibration / Threshold"]
    D --> E
```

---

## 4. Interfaces & Abstractions
- **Toolkit Helpers:** Uses [`top_k_indices`](./04-top-k-and-ranking-outputs.md) and [`profile_clusters`](./06-cluster-profiling.md) (or `pd.DataFrame.groupby`) from [`ml_toolkit/postprocess.py`](./00-predictions-to-outputs.md#2-verified-toolkit-implementation) to rank worst errors and summarize error cohorts.
- **Evaluation & Explainability Links:** Pairs with [14-evaluation-and-validation](../14-evaluation-and-validation/README.md) and [16-explainability-and-interpretation](../16-explainability-and-interpretation/README.md) (SHAP on worst-$k$ rows).

---

## 5. Minimal Verified Example
> **Setup:** Uses `top_k_indices` from [`ml_toolkit/postprocess.py`](./00-predictions-to-outputs.md#2-verified-toolkit-implementation) to surface worst regression errors by slice.

```python
import numpy as np
import pandas as pd
from ml_toolkit.postprocess import top_k_indices

df_val = pd.DataFrame({
    "segment": ["retail", "retail", "enterprise", "enterprise", "enterprise"],
    "y_true": [100.0, 110.0, 500.0, 520.0, 480.0],
    "y_pred": [102.0, 105.0, 410.0, 515.0, 390.0],
})
df_val["abs_err"] = np.abs(df_val["y_true"] - df_val["y_pred"])

worst_idx = top_k_indices(df_val["abs_err"].to_numpy(), k=2)
print("Worst rows:\n", df_val.iloc[worst_idx])
print("\nMAE by segment:\n", df_val.groupby("segment")["abs_err"].mean())
```

**Observed Output (verified logic):**
```text
Worst rows:
       segment  y_true  y_pred  abs_err
2  enterprise   500.0   410.0     90.0
4  enterprise   480.0   390.0     90.0

MAE by segment:
 segment
enterprise    61.666667
retail         3.500000
```
Immediately reveals that the model systematically under-predicts `enterprise` (`-90` error), pointing to missing enterprise-tier features or under-weighting.

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Doing error analysis on the test set** | Inspecting `X_test` to invent new features | Overfitting to test quirks; invalidates final evaluation | Always run error analysis on **validation / OOF** splits |
| **Over-indexing on 1–2 noisy outliers** | Small sample in a slice | Adding brittle rules for an irreducible outlier | Check slice sample size (`count`) alongside mean error |
| **Ignoring label noise** | Assuming `y_true` is 100% infallible | Chasing impossible 100% accuracy | Audit top high-confidence errors for mislabels |
| **Confusing calibration error with ranking error** | High FP rate at `t=0.5` | Rebuilding features when only threshold/calibration was off | Check Brier score & threshold curve before redesigning features |

---

## 7. Best Practices
- Build a repeatable **error analysis checklist** after every baseline model:
  1. Check overall metric + Brier score (calibration).
  2. Slice metric across key business segments (`region`, `tier`, `channel`).
  3. Inspect `top_k_indices` (worst 20 errors) with SHAP/feature values.
  4. Categorize root causes (% label error, % missing feature, % rare edge case, % irreducible noise) before iterating.

---

## 8. When to Use & Comparison

| Analysis Method | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Slice-based GroupBy** | Detecting fairness/segment regressions | High-cardinality IDs without grouping | Fast, quantitative; requires pre-defined slices |
| **Worst-$k$ Audit (`top_k_indices`)** | Discovering unknown failure modes & mislabels | Huge datasets without summary stats | High insight per minute; manual inspection |
| **Error Tree (Surrogate Decision Tree on `abs_err`)** | Automatically discovering worst multi-feature slices | Tiny validation sets ($N < 100$) | Finds interactions automatically; can overfit small $N$ |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Continuous Error Slicing:** Run automated slice-level metric checks in CI/CD before promoting a new model version (block promotion if any critical segment degrades > 2%).
- **Observability:** Track production slice metrics once delayed ground truth arrives (e.g., 7-day chargeback or churn labels).

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why must error analysis be performed on validation/OOF data rather than the test set?</summary>

- **Concise Answer:** Because insights from error analysis directly guide feature engineering, data cleaning, and hyperparameter choices. Doing this on the test set leaks test information into modeling decisions, making the final test score optimistically biased.
- **Go Deeper:** Keep the test set locked until all error-analysis-driven iterations are finished, then evaluate once.
- **Common Trap:** Iterating back and forth between inspecting test errors and tweaking features.
</details>

<details>
<summary>2. [Intermediate] You inspect the top-20 highest-loss validation predictions and find 12 of them are actually mislabeled ground truth. What should you do?</summary>

- **Concise Answer:** Fix label noise in the *training* set (or improve the labeling pipeline), but be cautious about selectively cleaning only the *validation/test* set—if production data has the same label noise, cleaning only val makes metrics look artificially better than real-world performance.
- **Go Deeper:** Track both "raw val" and "clean gold-standard val" if you want to separate model capability from label noise.
- **Common Trap:** Hand-cleaning validation errors while leaving training data dirty.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Prioritize Error-Analysis Findings</summary>

- **Task:** Your validation set (1,000 rows) has 100 errors: 45 occur on missing `zip_code` rows, 35 are blurred/corrupted inputs, and 20 are irreducible random edge cases. Which bucket should you tackle first?
- **Solution:**
```text
Tackle the 45 missing zip_code errors first (45% of all errors) via better imputation, a missingness indicator, or upstream data-pipeline fixes.
```
</details>

---

## 12. Summary & Cheat Sheet
- Run error analysis on **validation/OOF** splits, never the test set.
- Combine **segment slicing** (`groupby`) with **worst-$k$ inspection** (`top_k_indices`).
- Always check calibration & thresholding before blaming features.
- Feed root causes back into data quality, feature engineering, or model selection.

---

## 13. Further Reading
- [Andrew Ng: Machine Learning Yearning (Error Analysis chapters)](https://info.deeplearning.ai/machine-learning-yearning-book)
- [14-evaluation-and-validation](../14-evaluation-and-validation/README.md)

---

**Navigation:** [Prev: 09-output-schemas-for-apis](./09-output-schemas-for-apis.md) | [Module Index](./README.md) | [Next: 14-evaluation-and-validation](../14-evaluation-and-validation/README.md)

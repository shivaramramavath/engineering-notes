# 02: Metric Formulas Quick Reference

> **Goal:** Exact mathematical definitions, ranges, baseline values, and selection rules for every evaluation and drift metric used in `ml_toolkit/evaluate.py` and `ml_toolkit/monitor.py`.

---

## 1. Regression Metrics (`evaluate_regression`)

Let $y_i$ be the true target, $\hat{y}_i$ the prediction, and $\bar{y} = \frac{1}{n}\sum_{i=1}^n y_i$.

| Metric | Formula | Range & Direction | Key Property / When to Use |
| :--- | :--- | :--- | :--- |
| **RMSE** | $\sqrt{\frac{1}{n}\sum_{i=1}^n (y_i - \hat{y}_i)^2}$ | $[0, \infty)$, **lower is better** | Same units as $y$; penalizes large errors quadratically (sensitive to outliers). |
| **MAE** | $\frac{1}{n}\sum_{i=1}^n \|y_i - \hat{y}_i\|$ | $[0, \infty)$, **lower is better** | Same units as $y$; linear penalty, robust to outliers (corresponds to conditional median). |
| **$R^2$** | $1 - \frac{\sum_{i=1}^n (y_i - \hat{y}_i)^2}{\sum_{i=1}^n (y_i - \bar{y})^2}$ | $(-\infty, 1]$, **higher is better** | $R^2 = 0$ equals predicting $\bar{y}$; $R^2 < 0$ means worse than constant mean baseline. |

---

## 2. Classification Metrics (`evaluate_classification`)

Let $TP, FP, TN, FN$ be true/false positives/negatives, $y_i \in \{0, 1\}$, and $p_i = P(\hat{y}_i = 1 \mid x_i)$.

| Metric | Formula | Range & Direction | Key Property / When to Use |
| :--- | :--- | :--- | :--- |
| **LogLoss** (Cross-Entropy) | $-\frac{1}{n}\sum_{i=1}^n \big[y_i \log p_i + (1 - y_i)\log(1 - p_i)\big]$ | $[0, \infty)$, **lower is better** | Strictly proper scoring rule; heavily penalizes confident wrong probabilities. |
| **Precision** | $\frac{TP}{TP + FP}$ | $[0, 1]$, **higher is better** | "Of predicted positives, how many are true?" Minimize false alarms (spam, fraud block). |
| **Recall** (TPR) | $\frac{TP}{TP + FN}$ | $[0, 1]$, **higher is better** | "Of actual positives, how many did we catch?" Minimize missed cases (cancer screening). |
| **$F_1$ Score** | $\frac{2 \cdot \text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}} = \frac{2TP}{2TP + FP + FN}$ | $[0, 1]$, **higher is better** | Harmonic mean of Precision and Recall; use `macro` for equal class weight, `weighted` for support-weighted. |
| **ROC-AUC** | $\int_0^1 \text{TPR}(\text{FPR}^{-1}(t))\,dt = P(s(x^+) > s(x^-))$ | $[0, 1]$, **higher is better** ($0.5$ = random) | Threshold-free ranking metric; can look overly optimistic under severe class imbalance ($TN \gg FP$). |
| **PR-AUC** (`average_precision_score`) | $\sum_k (R_k - R_{k-1}) P_k$ | $[0, 1]$, **higher is better** (random = positive rate $\pi$) | Focuses on the positive class; **always prefer over ROC-AUC** when positives are rare ($< 5\%$). |

> **Multiclass Averaging Rule:**
> - **Macro:** unweighted mean across classes (treats rare classes equally; default in `evaluate_classification`).
> - **Micro:** pools all $TP, FP, FN$ globally (equals Accuracy in single-label multiclass).
> - **Weighted:** weights each class score by its support $n_c / n$.

---

## 3. Clustering Metrics (`evaluate_clustering`)

| Metric | Formula | Range & Direction | Key Property / When to Use |
| :--- | :--- | :--- | :--- |
| **Silhouette Score** | $\frac{1}{n}\sum_{i=1}^n \frac{b(i) - a(i)}{\max(a(i), b(i))}$ | $[-1, 1]$, **higher is better** | $a(i)$ = mean intra-cluster distance, $b(i)$ = mean nearest-cluster distance. Requires $\ge 2$ clusters; favors convex/spherical clusters. |

---

## 4. Production Drift Metrics (`ml_toolkit/monitor.py`)

Let $E_j$ be the expected (training/baseline) bin proportion and $A_j$ be the actual (production) bin proportion across $B$ quantile bins (clipped at $\epsilon = 10^{-6}$).

| Metric | Formula | Thresholds / Interpretation | Toolkit Function |
| :--- | :--- | :--- | :--- |
| **PSI** (Population Stability Index) | $\sum_{j=1}^B (A_j - E_j)\,\ln\!\left(\frac{A_j}{E_j}\right)$ | $< 0.10$: no significant shift; $0.10\text{–}0.25$: moderate shift; $\ge 0.25$: major drift (investigate/retrain). | `population_stability_index(expected, actual)` |
| **KS Statistic** (2-Sample Kolmogorov–Smirnov) | $D = \sup_x \|F_{\text{exp}}(x) - F_{\text{act}}(x)\|$ | $D \in [0, 1]$; `drifted = (pvalue < 0.05)`. Sensitive to large $n$ (tiny shifts yield $p < 0.05$); inspect $D$ magnitude alongside $p$-value. | `ks_drift_check(expected, actual)` |

---

**Navigation:** [Prev: Data Requirements Matrix](./01-data-requirements-matrix.md) | [Module Index](./README.md) | [Next: Hyperparameter Quick Tables](./03-hyperparameter-quick-tables.md)

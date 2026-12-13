# Regression Metrics (MAE, MSE, RMSE, $R^2$, Adjusted $R^2$)

> **Summary:** Regression metrics quantify continuous prediction error: MAE measures average linear error robustly, MSE/RMSE penalize large outliers quadratically, $R^2$ measures variance explained relative to a mean baseline, and Adjusted $R^2$ penalizes adding uninformative features.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Beginner |
| **Prerequisites** | [03-train-validation-test-and-cross-validation.md](../00-foundations/03-train-validation-test-and-cross-validation.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
Given $n$ ground-truth values $y_i$ and predictions $\hat{y}_i$ (with residuals $e_i = y_i - \hat{y}_i$ and $p$ features):
- **MAE (Mean Absolute Error):** $\frac{1}{n} \sum_{i=1}^n |y_i - \hat{y}_i|$
- **MSE (Mean Squared Error):** $\frac{1}{n} \sum_{i=1}^n (y_i - \hat{y}_i)^2$
- **RMSE (Root Mean Squared Error):** $\sqrt{\text{MSE}} = \sqrt{\frac{1}{n} \sum_{i=1}^n (y_i - \hat{y}_i)^2}$
- **$R^2$ (Coefficient of Determination):** $1 - \frac{\text{SSR}}{\text{SST}} = 1 - \frac{\sum (y_i - \hat{y}_i)^2}{\sum (y_i - \bar{y})^2}$
- **Adjusted $R^2$:** $1 - (1 - R^2)\frac{n - 1}{n - p - 1}$

## 2. Why It Exists
Different business problems care differently about outlier errors, unit interpretability, and relative goodness-of-fit. For example, an error of `100` dollars vs. `10` errors of `10` dollars are identical under MAE, but the single `100` error is $10\times$ worse under MSE! Meanwhile, RMSE = `$20k` means nothing without knowing whether houses cost `$50k` or `$5M`—which is why $R^2$ provides a scale-free comparison against a naive mean predictor.

## 3. Intuition & Analogy
- **MAE:** Average dollar miss—every missed dollar counts the same, whether you're off by $1 or $100.
- **RMSE:** Punishes big misses quadratically—being off by $100 hurts **100x** more than being off by $10 (before the square root), keeping the model from making huge blunders.
- **$R^2$:** Grading your model against a lazy classmate who guesses the **average** ($\bar{y}$) for every question. $R^2 = 0.80$ means you eliminated 80% of the lazy classmate's squared error; $R^2 < 0$ means you did *worse* than guessing the average!

## 4. How It Works
```mermaid
flowchart LR
    Res[Residuals: e_i = y_i - y_hat_i] --> Abs[Abs: |e_i| -> MAE: Robust, Predicts Median]
    Res --> Sq[Squared: e_i^2 -> MSE / RMSE: Outlier-Sensitive, Predicts Mean]
    Sq --> R2[Compare to SST: R^2 = 1 - SSR/SST]
    R2 --> Adj[Penalize p Features: Adjusted R^2]
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Residual ($e_i$)** | $y_i - \hat{y}_i$: difference between actual target and predicted value. |
| **SST (Total Sum of Squares)** | $\sum (y_i - \bar{y})^2$: total variance in the target around its mean. |
| **SSR / SSE (Residual Sum of Squares)** | $\sum (y_i - \hat{y}_i)^2$: unexplained error remaining after model predictions. |
| **MAPE** | Mean Absolute Percentage Error: $\frac{100\%}{n} \sum \left|\frac{y_i - \hat{y}_i}{y_i}\right|$ (breaks if $y_i = 0$). |
| **Huber Loss** | Quadratic for small errors ($|e| \le \delta$), linear for large errors ($|e| > \delta$): smooth + outlier-robust. |

## 6. Worked Example / Numerical
*(Verified via Python in `E:\Learning\cs-scratch\verify_ml_metrics.py`)*

Given $n = 5$ samples with $p = 2$ features:
- $y_{\text{true}} = [100, 150, 200, 250, 300]$
- $y_{\text{pred}} = [110, 140, 210, 230, 340]$

1. **Residuals ($y - \hat{y}$):** `[-10, +10, -10, +20, -40]`.
2. **MAE:** $\frac{10 + 10 + 10 + 20 + 40}{5} = \frac{90}{5} = \mathbf{18.00}$.
3. **MSE:** $\frac{10^2 + 10^2 + 10^2 + 20^2 + 40^2}{5} = \frac{100 + 100 + 100 + 400 + 1600}{5} = \frac{2300}{5} = \mathbf{460.00}$.
4. **RMSE:** $\sqrt{460.00} = \mathbf{21.4476}$ (note $\text{RMSE} \ge \text{MAE}$ always; equality holds only when all $|e_i|$ are identical!).
5. **$R^2$:**
   - $\bar{y} = (100+150+200+250+300)/5 = 200$.
   - $\text{SST} = (-100)^2 + (-50)^2 + 0^2 + 50^2 + 100^2 = \mathbf{25,000}$.
   - $\text{SSR} = \mathbf{2,300}$.
   - $R^2 = 1 - \frac{2300}{25000} = 1 - 0.092 = \mathbf{0.9080}$.
6. **Adjusted $R^2$ ($n = 5, p = 2$):**
   - $R^2_{\text{adj}} = 1 - (1 - 0.9080)\frac{5 - 1}{5 - 2 - 1} = 1 - 0.092 \times \frac{4}{2} = 1 - 0.184 = \mathbf{0.8160}$.

## 7. Advantages, Disadvantages & Trade-Offs
- **MAE:** Same units as $y$, robust to outliers, optimal point estimate is the **conditional median**; non-differentiable at $0$ (subgradient needed).
- **MSE:** Smoothly differentiable ($2e_i$), optimal point estimate is the **conditional mean**; squared units ($\text{dollars}^2$) and very sensitive to outliers.
- **RMSE:** Same units as $y$ while preserving MSE's outlier sensitivity and differentiability (when squared in loss); still sensitive to outliers.
- **$R^2$:** Scale-free ($[-\infty, 1]$); on training data, $R^2$ **never decreases** when you add junk features! **Adjusted $R^2$** fixes this by penalizing $p$.

## 8. Comparison Table
| Metric | Units | Outlier Sensitivity | Optimal Constant Prediction | Range |
| :--- | :---: | :---: | :---: | :---: |
| **MAE** | Same as $y$ | Low (linear) | Median of $y$ | $[0, \infty)$ |
| **MSE** | $y^2$ | High (quadratic) | Mean of $y$ | $[0, \infty)$ |
| **RMSE** | Same as $y$ | High (quadratic) | Mean of $y$ | $[0, \infty)$ |
| **$R^2$** | Unitless | High (uses SSR) | $0.0$ for predicting $\bar{y}$ | $(-\infty, 1]$ |
| **Adjusted $R^2$** | Unitless | High (penalizes $p$) | Penalizes useless features | $(-\infty, 1]$ |

## 9. Real-World Usage
- **Supply Chain / Delivery ETA:** **MAE** (or quantile loss) is used when every minute late costs linearly; **RMSE** is used when being 2 hours late is catastrophically worse than being 10 minutes late.
- **Real Estate / Valuation:** **RMSE** + **$R^2$** (or **RMSLE** — Root Mean Squared Log Error — when errors are proportional across cheap and expensive homes).

## 10. Common Misconceptions
1. **"$R^2$ is always between 0 and 1."** — False! On a **validation/test set** (or for a bad/non-linear model), $\text{SSR}$ can exceed $\text{SST}$, making $R^2$ **negative**! (It is only guaranteed $\ge 0$ on training data for OLS with an intercept.)
2. **"High $R^2$ (0.95) proves the regression model has no bias or causal error."** — False! A linear model on $y = x^2$ over $[10, 20]$ can have $R^2 = 0.98$ while systematically curving the wrong way; always inspect residual plots!
3. **"RMSE is always strictly greater than MAE."** — $\text{MAE} \le \text{RMSE} \le \sqrt{n}\cdot\text{MAE}$; they are equal if and only if all absolute errors $|e_i|$ are equal.

## 11. Quick Revision
- **MAE** = robust, same units as $y$, minimizes toward **median**.
- **MSE/RMSE** = quadratic outlier penalty, minimizes toward **mean**; $\text{RMSE} \ge \text{MAE}$.
- **$R^2 = 1 - \text{SSR}/\text{SST}$** compares against predicting $\bar{y}$; can be **negative** on test data.
- **Adjusted $R^2$** penalizes adding useless features $p$.
- Use **RMSLE** or **MAPE** (if $y > 0$) when *relative/percentage* errors matter across orders of magnitude.
- **1-Minute Spoken Interview Answer:** "MAE measures average absolute error in the target's original units and is robust to outliers, corresponding to predicting the conditional median. MSE and its square root RMSE penalize large errors quadratically, making them sensitive to outliers and corresponding to the conditional mean. To judge performance relative to a baseline, $R^2$ measures the fraction of target variance explained compared to predicting the mean—though it can be negative on test data if the model performs worse than the mean. Because training $R^2$ never decreases when adding random features, Adjusted $R^2$ adds a degrees-of-freedom penalty for extra features."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] When should you choose MAE over RMSE (or vice versa)?</summary>

- **Concise Answer (2–5 sentences):** Choose **MAE** when all errors carry linear cost or when the dataset has extreme outliers you don't want dominating the model. Choose **RMSE** when large errors are disproportionately worse than small ones (e.g., predicting server load or ETA where a 10x error causes an SLA breach) and you want smooth gradients during training.
- **Go Deeper:** Note that $\text{RMSE} - \text{MAE}$ gap is itself a diagnostic: a huge gap means a few extreme outlier residuals are driving your RMSE.
- **Likely Follow-Up:** *What loss function combines the best of both?* — **Huber Loss** (quadratic near zero, linear for large residuals).
- **Common Trap:** Using MSE when the target is heavy-tailed (like house prices or salaries) without log-transforming—a few outliers hijack the entire fit.
</details>

<details>
<summary>2. [Basic] Why do we need Adjusted $R^2$ in addition to $R^2$?</summary>

- **Concise Answer (2–5 sentences):** Adding any new feature—even pure random noise—to an OLS regression can never decrease training $R^2$ (the optimizer can at worst set its weight to 0, and usually fits random correlation to slightly lower training SSR). Adjusted $R^2 = 1 - (1 - R^2)\frac{n-1}{n-p-1}$ penalizes the feature count $p$ and only increases if the new feature improves $R^2$ more than expected by chance.
- **Go Deeper:** On held-out validation/test data, regular $R^2$ already drops if a noisy feature overfits, so Adjusted $R^2$ is primarily useful for in-sample model comparison.
- **Likely Follow-Up:** *Can Adjusted $R^2$ be negative?* — Yes, whenever $R^2$ is close to 0 and $p$ is large relative to $n$.
- **Common Trap:** Saying Adjusted $R^2$ replaces cross-validation—CV is still far better for out-of-sample generalization.
</details>

<details>
<summary>3. [Intermediate] How can $R^2$ be negative?</summary>

- **Concise Answer (2–5 sentences):** $R^2 = 1 - \frac{\text{SSR}}{\text{SST}}$ compares your model's squared error ($\text{SSR}$) to the variance around the mean ($\text{SST}$). If your model's predictions on a test set (or without an intercept) are worse than simply predicting the constant mean $\bar{y}$ for every sample, $\text{SSR} > \text{SST}$ and $R^2 < 0$.
- **Go Deeper:** This frequently happens when a model overfits training noise or encounters distribution shift in the test set.
- **Likely Follow-Up:** *Can training $R^2$ of OLS with an intercept ever be negative?* — No, because OLS with an intercept can always set all slopes to 0 and predict $\bar{y}_{\text{train}}$, guaranteeing $\text{SSR} \le \text{SST}$ and $R^2 \in [0, 1]$.
- **Common Trap:** Claiming "$R^2$ is literally the square of something, so it can't be negative"—it only equals Pearson $r^2$ in specific in-sample linear regression settings!
</details>

<details>
<summary>4. [Intermediate] What is the difference in optimal constant prediction between MSE and MAE?</summary>

- **Concise Answer (2–5 sentences):** If a model must predict a single constant $c$ for a target distribution $Y$, minimizing MSE ($\mathbb{E}[(Y - c)^2]$) yields the **mean** $\mathbb{E}[Y]$, whereas minimizing MAE ($\mathbb{E}[|Y - c|]$) yields the **median** of $Y$.
- **Go Deeper:** This extends to conditional predictions: MSE-trained models estimate $\mathbb{E}[Y \mid X]$, while MAE-trained models estimate $\text{Median}(Y \mid X)$ (which is why MAE is 50th-percentile quantile regression!).
- **Likely Follow-Up:** *Why does this matter for skewed targets like delivery time or house prices?* — Predicting the mean on right-skewed data systematically over-predicts the typical (median) case.
- **Common Trap:** Using MAE-trained predictions when the business actually needs an unbiased sum/total across predictions (sums require the conditional *mean*, not the median!).
</details>

<details>
<summary>5. [Intermediate] When should you use MAPE or RMSLE instead of RMSE?</summary>

- **Concise Answer (2–5 sentences):** Use **MAPE** or **RMSLE** when target values span multiple orders of magnitude and *relative/percentage* error matters more than absolute error (e.g., predicting demand for items selling 5 units vs. 50,000 units). Note that MAPE explodes when $y_i = 0$ and penalizes over-prediction more heavily than under-prediction; RMSLE ($\sqrt{\frac{1}{n}\sum(\log(1+\hat{y}_i) - \log(1+y_i))^2}$) handles zeros cleanly and penalizes under-prediction more.
- **Go Deeper:** Training directly on `log1p(y)` with MSE/RMSE is equivalent to optimizing RMSLE!
- **Likely Follow-Up:** *Why does MAPE penalize over-prediction more?* — If $y=100, \hat{y}=150$, MAPE = $50\%$; if $y=100, \hat{y}=50$, MAPE = $50\%$. Wait: if $y=50, \hat{y}=100$, error is 100% (`50/50`); if $y=100, \hat{y}=50$, error is 50% (`50/100`)—so under-predicting is bounded at 100% (for $\hat{y} \ge 0$), while over-predicting is unbounded!
- **Common Trap:** Running MAPE on datasets containing `0` sales days and getting `inf`/`NaN`.
</details>

<details>
<summary>6. [Intermediate] Prove the inequality $\text{MAE} \le \text{RMSE} \le \sqrt{n} \cdot \text{MAE}$.</summary>

- **Concise Answer (2–5 sentences):** By Jensen's inequality (or Cauchy-Schwarz), $(\frac{1}{n}\sum |e_i|)^2 \le \frac{1}{n}\sum e_i^2$, so taking square roots gives $\text{MAE} \le \text{RMSE}$. Conversely, $\sum e_i^2 \le (\sum |e_i|)^2$ (since all terms are non-negative), so $\sqrt{\frac{1}{n}\sum e_i^2} \le \frac{1}{\sqrt{n}}\sum |e_i| = \sqrt{n}\cdot \text{MAE}$.
- **Go Deeper:** The upper bound $\text{RMSE} = \sqrt{n}\cdot \text{MAE}$ occurs when all error is concentrated in a single outlier and all other $n-1$ errors are 0.
- **Likely Follow-Up:** *When does $\text{RMSE} = \text{MAE}$?* — When every sample has the exact same error magnitude $|e_i| = c$.
- **Common Trap:** Reporting RMSE < MAE in a hand calculation—that's mathematically impossible!
</details>

<details>
<summary>7. [Advanced] Why can $R^2$ be misleading when comparing models across two different datasets?</summary>

- **Concise Answer (2–5 sentences):** Because $R^2 = 1 - \frac{\text{SSR}}{\text{SST}}$ divides by the target's total variance $\text{SST}$ in that specific dataset. If Dataset A has a wide target range (high $\text{SST}$) and Dataset B is a narrow subset (low $\text{SST}$), the *exact same model* with identical RMSE = $10$ can score $R^2 = 0.95$ on Dataset A and $R^2 = 0.20$ on Dataset B!
- **Go Deeper:** Always pair $R^2$ with an absolute-scale metric (RMSE or MAE) and check residual plots.
- **Likely Follow-Up:** *What happens to $R^2$ if you artificially restrict the range of $X$?* — $\text{SST}$ shrinks while error variance stays similar, so $R^2$ drops even though the physical model didn't worsen.
- **Common Trap:** Concluding a model is "broken" just because $R^2$ dropped when evaluated on a homogeneous subgroup.
</details>

<details>
<summary>8. [Advanced] What is Quantile Loss (Pinball Loss), and when is it superior to MAE and MSE?</summary>

- **Concise Answer (2–5 sentences):** Quantile Loss $L_q(y, \hat{y}) = \max(q(y - \hat{y}),\ (q - 1)(y - \hat{y}))$ predicts a chosen conditional quantile $q \in (0, 1)$ (at $q=0.5$, it reduces to $0.5 \cdot \text{MAE}$). It is superior whenever over-prediction and under-prediction have asymmetric costs—for example, inventory planning where stocking out ($y > \hat{y}$) costs $4\times$ more than holding excess stock ($q = 0.80$), or building 90% prediction intervals ($q=0.05, 0.95$).
- **Go Deeper:** Gradient boosted trees (LightGBM, XGBoost, CatBoost) natively support `quantile` objectives.
- **Likely Follow-Up:** *How do you compute a 90% prediction interval using Quantile Loss?* — Train two models at $q=0.05$ and $q=0.95$.
- **Common Trap:** Using MSE + $\pm 1.96 \cdot \text{RMSE}$ for prediction intervals when residuals are skewed or heteroscedastic.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Given $y_{\text{true}} = [10, 20, 30]$ and $y_{\text{pred}} = [12, 18, 36]$, compute MAE, MSE, RMSE, and $R^2$.

<details>
<summary>Solution 1</summary>

- Errors: `[-2, +2, -6]`.
- $\text{MAE} = (2 + 2 + 6)/3 = 10/3 \approx \mathbf{3.3333}$.
- $\text{MSE} = (4 + 4 + 36)/3 = 44/3 \approx \mathbf{14.6667}$.
- $\text{RMSE} = \sqrt{14.6667} \approx \mathbf{3.8297}$.
- $\bar{y} = 20 \implies \text{SST} = (10-20)^2 + (20-20)^2 + (30-20)^2 = 200$.
- $\text{SSR} = 44 \implies R^2 = 1 - 44/200 = 1 - 0.22 = \mathbf{0.78}$.
</details>

**Problem 2:** A regression model on $n = 101$ samples with $p = 10$ features has $R^2 = 0.82$. Compute Adjusted $R^2$.

<details>
<summary>Solution 2</summary>

$$R^2_{\text{adj}} = 1 - (1 - 0.82)\frac{101 - 1}{101 - 10 - 1} = 1 - 0.18 \times \frac{100}{90} = 1 - 0.20 = \mathbf{0.80}$$
</details>

## 14. Further Reading
- [scikit-learn — Regression Metrics](https://scikit-learn.org/stable/modules/model_evaluation.html#regression-metrics)
- [Rob Hyndman — Forecasting: Principles and Practice (Evaluating Forecast Accuracy)](https://otexts.com/fpp3/accuracy.html)

---
**Navigation:** [Previous: ROC-AUC & Precision-Recall Curves](./01-roc-auc-and-pr-curves.md) | [Module Index](./README.md) | [Next: Threshold Selection & Cost Matrices](./03-threshold-selection.md)

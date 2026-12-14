# Statistical Comparison of Models (McNemar's Test, CV Pitfalls & Bootstrap CIs)

> Determine whether Model B genuinely outperforms Model A or just got lucky on a finite test split—without falling into the correlated-CV-folds t-test trap.

| Metadata | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Prerequisites** | [`02-cross-validation-recipes.md`](./02-cross-validation-recipes.md) |
| **Time to Read** | 12 minutes |
| **Status** | Complete (scratch-verified) |
| **Version Baseline** | Python 3.14.0, scikit-learn 1.9.1, SciPy 1.18.1, NumPy 2.4.6 |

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
- **Definition:** Statistical model comparison tests whether the observed difference in performance between two models ($\Delta = M_2 - M_1$) is unlikely under the null hypothesis of equal performance.
- **Problem Statement:** A 1.5% accuracy gain on a 200-row test set might be pure sampling noise, while a naive paired t-test across 10 CV folds falsely assumes the folds are independent and produces inflated Type I error (false positives).
- **Real-World Relevance:** Before replacing a stable production model with a more complex or higher-latency candidate, teams need confidence intervals and hypothesis tests to verify the improvement is real.

---

## 2. Core Concepts
- **Why Naive Paired t-Test on $k$-Fold CV Fails:**
  - In $k$-fold CV, any two training folds share $\frac{k-2}{k-1}$ of their samples (e.g., 89% overlap in 10-fold CV).
  - Because fold scores are positively correlated, the naive sample variance underestimates the true variance, making $p$-values artificially tiny (Dietterich, 1998; Nadeau & Bengio, 2003).
- **McNemar's Test (Binary/Classification on a Held-Out Test Set):**
  - Compares two classifiers on the **exact same held-out test set** using the $2 \times 2$ contingency table of discordant pairs:
    - $n_{01}$: Model 1 wrong, Model 2 right.
    - $n_{10}$: Model 1 right, Model 2 wrong.
  - Continuity-corrected statistic:
    $$\chi^2 = \frac{(|n_{01} - n_{10}| - 1)^2}{n_{01} + n_{10}} \sim \chi^2_1$$
- **Paired Bootstrap Confidence Interval:**
  - Resamples `(y_true[idx], pred1[idx], pred2[idx])` with replacement $B \ge 1000$ times on the held-out test set and takes the 2.5th and 97.5th percentiles of $\Delta^{(b)} = \text{metric}(\text{pred2}^{(b)}) - \text{metric}(\text{pred1}^{(b)})$.
  - Works for **any** metric (accuracy, F1, ROC-AUC, PR-AUC, RMSE, MAE).

---

## 3. How It Works Internally
Both McNemar's test and paired bootstrap condition on the same test samples, eliminating sample-to-sample variance from the comparison.

```mermaid
flowchart LR
    A[Held-Out Test Set y_true] --> B[Model 1 Predictions]
    A --> C[Model 2 Predictions]
    B & C --> D{Metric Type}
    D -->|Hard Accuracy| E[McNemar 2x2 Discordant Pairs n01 vs n10]
    D -->|Any Metric: AUC, F1, RMSE| F[Paired Bootstrap B=1000 -> 95% CI]
```

---

## 4. Interfaces & Abstractions
- Uses `scipy.stats.chi2` for McNemar's test and `numpy.random.default_rng` for paired bootstrap resampling on predictions evaluated with [`00-metrics-by-task.md`](./00-metrics-by-task.md).

---

## 5. Minimal Verified Example
> **Setup:** Compares `LogisticRegression` vs `RandomForestClassifier` on a held-out test set (`n=150`) using McNemar's test and a 1,000-sample paired bootstrap 95% CI.

```python
import numpy as np
from scipy.stats import chi2
from sklearn.datasets import make_classification
from sklearn.ensemble import RandomForestClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split

X, y = make_classification(n_samples=500, n_features=15, n_informative=6, random_state=42)
X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.3, stratify=y, random_state=42)

m1 = LogisticRegression(random_state=42).fit(X_tr, y_tr)
m2 = RandomForestClassifier(n_estimators=50, random_state=42).fit(X_tr, y_tr)
c1 = m1.predict(X_te) == y_te
c2 = m2.predict(X_te) == y_te

n01 = int(np.sum(~c1 & c2))  # m1 wrong, m2 right
n10 = int(np.sum(c1 & ~c2))  # m1 right, m2 wrong
chi2_stat = (abs(n01 - n10) - 1) ** 2 / (n01 + n10)
p_val = float(1 - chi2.cdf(chi2_stat, df=1))
print(f"MCNEMAR: acc1={c1.mean():.4f}, acc2={c2.mean():.4f}, n01={n01}, n10={n10}, chi2={chi2_stat:.4f}, p={p_val:.4f}")

rng = np.random.default_rng(42)
diffs = [c2[idx := rng.integers(0, len(y_te), size=len(y_te))].mean() - c1[idx].mean() for _ in range(1000)]
ci = np.percentile(diffs, [2.5, 97.5])
print(f"BOOT_CI: diff={c2.mean()-c1.mean():.4f}, 95%_CI=[{ci[0]:.4f}, {ci[1]:.4f}]")
```

**Observed Output (scratch-verified):**
```text
MCNEMAR: acc1=0.7600, acc2=0.8733, n01=22, n10=5, chi2=9.4815, p=0.0021
BOOT_CI: diff=0.1133, 95%_CI=[0.0467, 0.1800]
```

Because `p = 0.0021 < 0.05` and the 95% bootstrap CI `[0.0467, 0.1800]` excludes `0`, Random Forest's `+11.33%` accuracy gain is statistically significant.

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Running `scipy.stats.ttest_rel` on 5-fold or 10-fold CV scores | Overlapping training sets violate independence | Inflated false-positive rate (claiming noise is significant) | Use McNemar's test / paired bootstrap on held-out test set, or Nadeau-Bengio corrected t-test on repeated CV |
| Using $\chi^2$ approximation in McNemar when $n_{01} + n_{10} < 25$ | Asymptotic $\chi^2_1$ is inaccurate for tiny discordant counts | Inaccurate $p$-value | Use exact binomial test (`scipy.stats.binomtest(min(n01, n10), n01 + n10, 0.5)`) |
| Unpaired bootstrap (resampling Model 1 and Model 2 independently) | Throws away positive correlation on the same test rows | Overly wide CIs that miss real differences | Always resample the **same** index array `idx` for both models |
| Comparing 20 models at $\alpha = 0.05$ without correction | Multiple hypothesis testing | ~64% chance of at least one false positive | Apply Holm-Bonferroni correction or evaluate only pre-registered finalists on the test set |

---

## 7. Best Practices
- Use **paired bootstrap** (`B >= 1000`) as your default tool for comparing ROC-AUC, PR-AUC, F1, or RMSE on a held-out test set.
- Use **McNemar's test** (or exact binomial McNemar when $n_{01} + n_{10} < 25$) for hard classification accuracy comparisons.
- Report **effect size + 95% CI**, not just a $p$-value: a statistically significant `+0.002` AUC gain may not justify a 10x latency increase.

---

## 8. When to Use & Comparison

| Method | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **McNemar's Test** | Paired binary accuracy on a held-out test set | Comparing continuous metrics (RMSE, ROC-AUC) | Fast, exact, but ignores probability calibration/ranking |
| **Paired Bootstrap CI** | Any metric (AUC, F1, RMSE, MAE) on a held-out test set | Tiny test sets ($n < 30$) where bootstrap distribution is discrete | Non-parametric, general, requires $B \approx 1000$ resamples |
| **Naive Paired t-Test on CV Folds** | Never recommended for overlapping $k$-fold CV | Always | Underestimates variance due to fold overlap |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Shadow / A-B Deployment:** Offline McNemar and bootstrap tests gate offline promotion; online A/B tests with sequential testing or CUPED variance reduction validate real business KPIs.
- **Reproducibility:** Seed `np.random.default_rng(42)` so bootstrap CIs are deterministic across CI runs.

---

## 10. Interview Questions

<details>
<summary>1. [Intermediate] Why is a standard paired t-test across 10-fold CV scores statistically invalid?</summary>

- **Concise Answer:** In $k$-fold CV, the training sets of different folds overlap heavily (e.g., 8/9 of training data is shared between any two 10-fold splits), making the fold scores correlated rather than independent. Ignoring this correlation underestimates standard error and produces overly optimistic $p$-values.
- **Go Deeper:** Nadeau and Bengio (2003) introduced a variance correction factor $\left(\frac{1}{k} + \frac{n_{\text{test}}}{n_{\text{train}}}\right)$ for repeated CV, or you can evaluate on a held-out test set with McNemar's test / paired bootstrap.
- **Common Trap:** Calling `ttest_rel(cv_scores_a, cv_scores_b)` and reporting $p < 0.05$ as proof.
</details>

<details>
<summary>2. [Intermediate] What do $n_{01}$ and $n_{10}$ represent in McNemar's test, and why are concordant pairs ($n_{00}, n_{11}$) ignored?</summary>

- **Concise Answer:** $n_{01}$ is the count of test samples where Model 1 is wrong and Model 2 is right; $n_{10}$ is where Model 1 is right and Model 2 is wrong. Concordant pairs (both right or both wrong) carry zero information about which model is better, so McNemar tests whether $n_{01}$ and $n_{10}$ differ from a 50/50 split.
- **Go Deeper:** When $n_{01} + n_{10} < 25$, replace the $\chi^2$ approximation with an exact two-sided binomial test on $\min(n_{01}, n_{10})$ out of $n_{01} + n_{10}$ trials.
- **Common Trap:** Building a confusion matrix of predicted vs true labels instead of Model 1 correctness vs Model 2 correctness.
</details>

<details>
<summary>3. [Advanced] Why should you use a paired bootstrap rather than independent CIs for Model 1 and Model 2?</summary>

- **Concise Answer:** Because both models are evaluated on the exact same test set, their scores are positively correlated (easy samples are easy for both). Computing the CI of `metric2 - metric1` on shared resampled indices cancels out sample difficulty variance, giving a much tighter, more accurate interval for the difference.
- **Go Deeper:** Two overlapping individual 95% CIs do **not** necessarily imply a non-significant difference; always compute the CI of the paired difference directly.
- **Common Trap:** Checking if individual CIs overlap instead of computing the paired difference CI.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Compute McNemar's Statistic by Hand</summary>

- **Task:** On a 200-sample test set, Model A and Model B agree on 170 samples. On the 30 discordant samples, Model B is right and Model A is wrong on 22, while Model A is right and Model B is wrong on 8. Compute the continuity-corrected $\chi^2$ statistic. Is it significant at $\alpha = 0.05$ (critical value `3.841`)?
- **Solution:**
```text
n01 = 22, n10 = 8
chi2 = (|22 - 8| - 1)^2 / (22 + 8) = 13^2 / 30 = 169 / 30 = 5.633
Since 5.633 > 3.841, p < 0.05 (specifically p ≈ 0.0176): Model B is significantly better.
```
</details>

---

## 12. Summary & Cheat Sheet
- Never run a naive `ttest_rel` on overlapping $k$-fold CV scores.
- Use **McNemar's test** for paired binary accuracy on a held-out test set (exact binomial if $n_{01} + n_{10} < 25$).
- Use **paired bootstrap** (`B >= 1000`) for 95% CIs on any metric (ROC-AUC, PR-AUC, F1, RMSE).

---

## 13. Further Reading
- [Dietterich (1998): Approximate Statistical Tests for Comparing Supervised Classification Learning Algorithms](https://www.cs.ubc.ca/~murphyk/Teaching/StatNLP/papers/dietterich98.pdf)
- [SciPy `chi2` and `binomtest` Documentation](https://docs.scipy.org/doc/scipy/reference/stats.html)

---

**Navigation:** [Prev: Learning & Validation Curves](./03-learning-and-validation-curves.md) | [Module Index](./README.md) | [Next: Evaluation Pitfalls](./05-evaluation-pitfalls.md)

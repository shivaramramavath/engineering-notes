# Probability and Statistics Refresher

> Machine Learning is statistical inference at scale: probability quantifies uncertainty, **Bayes' rule** updates beliefs with evidence, and **MLE/MAP** connect probability directly to loss functions and regularisation.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [03 Loss Functions & Optimisation Intuition](./03-loss-functions-and-optimisation-intuition.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete |
| **Version Baseline** | Theory-only (track-wide) |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions](#4-interfaces--abstractions)
5. [Minimal Worked Numeric Example](#5-minimal-worked-numeric-example)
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
- **Definition:** Probability models the data-generating process (`P(X, Y)`); statistics infers parameters, confidence intervals, and hypothesis tests from finite samples.
- **Problem Statement:** Ignoring base rates (Bayes' rule), mistaking correlation for causation, or reporting point metrics without variance/confidence intervals leads to false discoveries and uncalibrated risk scores.
- **Real-World Relevance:** Naive Bayes, Logistic Regression (MLE), Ridge/Lasso (MAP), Gaussian Mixture Models, A/B testing (`p`-values), and drift detection (KS test) all rest directly on these concepts.

---

## 2. Core Concepts
- **Bayes' Rule:** `P(Y | X) = P(X | Y) * P(Y) / P(X)`. Combines **prior** `P(Y)` with **likelihood** `P(X | Y)` to yield **posterior** `P(Y | X)`.
- **MLE (Maximum Likelihood Estimation):** Finds `theta` maximising `P(D | theta)` (equivalently minimising negative log-likelihood: Gaussian noise -> MSE; Bernoulli -> LogLoss).
- **MAP (Maximum A Posteriori):** Maximises `P(theta | D) proportional to P(D | theta) * P(theta)` (Gaussian prior -> L2 regularisation; Laplace prior -> L1 regularisation).
- **Key Distributions:** **Bernoulli/Binomial** (binary outcomes), **Normal/Gaussian** (continuous noise, CLT), **Poisson** (event counts), **Log-Normal** (skewed prices/latencies).
- **Hypothesis Testing & Confidence Intervals:**
  - **p-value:** `P(data at least this extreme | H_0 is true)` — *not* `P(H_0 is true)`.
  - **Confidence Interval (95% CI):** Range constructed so 95% of repeated samples bracket the true parameter; narrows as `1 / sqrt(n)`.

---

## 3. How It Works Internally

```mermaid
flowchart LR
    A[Prior P_Y: Base Rate] --> C[Posterior P_Y_given_X]
    B[Likelihood P_X_given_Y: Evidence] --> C
    C --> D[Decision Threshold / Expected Cost]
```

1. **Central Limit Theorem (CLT):** The mean of `n` independent samples converges to a Normal distribution with standard error `sigma / sqrt(n)`, regardless of the underlying distribution's shape (given finite variance).
2. **Expected Value & Variance:** `E[aX + b] = aE[X] + b`; `Var(aX + b) = a² Var(X)`; for independent `X, Y`, `Var(X + Y) = Var(X) + Var(Y)`.

---

## 4. Interfaces & Abstractions
- **Theory Companion:** [`../../../07-cs-fundamentals/machine-learning-core/README.md`](../../../07-cs-fundamentals/machine-learning-core/README.md)
- **Applied Modules:** Naive Bayes & Logistic Regression (`05-classification-models/`), Calibration (`13-postprocessing-toolkit/`), KS Drift Test (`17-saving-serving-and-monitoring/`).

---

## 5. Minimal Worked Numeric Example
**Bayes' Rule & Base-Rate Fallacy (Fraud Screening):**
- Prior fraud rate: `P(Fraud) = 0.01` (1%), so `P(Legit) = 0.99`.
- Detector sensitivity (TPR): `P(Alert | Fraud) = 0.90`.
- Detector false-positive rate (FPR): `P(Alert | Legit) = 0.05`.

What is `P(Fraud | Alert)`?
1. Joint probability of Alert & Fraud: `0.90 * 0.01 = 0.0090`.
2. Joint probability of Alert & Legit: `0.05 * 0.99 = 0.0495`.
3. Total `P(Alert) = 0.0090 + 0.0495 = 0.0585`.
4. Posterior `P(Fraud | Alert) = 0.0090 / 0.0585 ≈ 0.1538` (**15.4%**!).

Even with a 90%-accurate detector, **84.6% of alerts are false positives** because the base rate (1%) is low.

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Base-rate fallacy | Ignoring `P(Y)` when interpreting precision/alerts | Deploying high-FPR models on rare events | Compute posterior with Bayes' rule; track PR-AUC |
| Misinterpreting `p < 0.05` as "95% chance effect is real" | Confusing `P(D | H_0)` with `P(H_0 | D)` | Overclaiming weak A/B test results | Report effect size + 95% CI alongside `p`-value |
| Multiple testing / p-hacking | Running 20 subgroup tests at `alpha = 0.05` | 1 spurious "significant" win by pure chance | Apply Bonferroni / Benjamini-Hochberg FDR correction |
| Treating skewed data as Gaussian | Applying mean ± 2*std to log-normal prices/latencies | Negative lower bounds, poor outlier detection | Log-transform or use quantiles/IQR |

---

## 7. Best Practices
- Always check class base rates before setting alerting thresholds.
- Report **confidence intervals** (via bootstrap or `mean ± 1.96 * SE`) alongside point CV scores.
- Pre-register A/B test sample size and primary metric to avoid peeking/multiple-testing inflation.

---

## 8. When to Use & Comparison

| Approach | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **MLE** | Large datasets where data overwhelms priors | Small `n` or collinear features (`p` large) | Unbiased asymptotically; prone to overfitting on small `n` |
| **MAP (Regularised)** | Small-to-medium `n`, high-dimensional tabular data | Prior is severely misspecified | Reduces variance via prior; introduces small bias |
| **Bootstrap CI** | Non-parametric uncertainty on any metric (F1, AUC) | Tiny `n < 20` or dependent time-series without block bootstrap | Distribution-free; `B`x compute cost |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Pre-compute empirical quantile/bin edges from training baselines for fast online drift tests.
- **Background Work:** Run bootstrap confidence intervals and KS drift checks in batch monitoring jobs.
- **Telemetry:** Track predicted positive rate vs. expected base rate; divergence signals prior shift.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Explain the connection between MLE, MSE, and LogLoss.</summary>

- **Concise Answer:** Minimising MSE is mathematically identical to Maximum Likelihood Estimation (MLE) under Gaussian target noise `y = f(x) + N(0, sigma²)`, while minimising Binary Cross-Entropy (LogLoss) is MLE under a Bernoulli likelihood `y ~ Bernoulli(sigma(f(x)))`.
- **Go Deeper:** Adding a Gaussian prior on weights turns MLE into MAP, which adds the L2 Ridge penalty `lambda * ||w||²`.
- **Common Trap:** Treating loss functions as arbitrary heuristics rather than likelihood assumptions about the noise distribution.
</details>

<details>
<summary>2. [Intermediate] What is a p-value, and why is statistical significance not the same as practical significance?</summary>

- **Concise Answer:** A `p`-value is the probability of observing a test statistic at least as extreme as the sample's assuming the null hypothesis `H_0` is true. With massive `n` (e.g., 10M users), a tiny `0.01%` lift can yield `p < 0.001` (statistically significant) while having zero business value (not practically significant).
- **Go Deeper:** Always inspect the **effect size** and its **confidence interval** to judge whether a lift justifies engineering/deployment cost.
- **Common Trap:** Saying `p = 0.03` means "there is a 3% probability the null hypothesis is true."
</details>

<details>
<summary>3. [Intermediate] Why does the variance of the sample mean shrink as `1/n` while standard error shrinks as `1/sqrt(n)`?</summary>

- **Concise Answer:** Summing `n` independent variables multiplies variance by `n`, and dividing by `n` divides variance by `n²`, leaving `Var(mean) = sigma² / n`. Taking the square root gives standard error `sigma / sqrt(n)`.
- **Go Deeper:** To cut your confidence-interval width in half, you need **4x** as many independent samples.
- **Common Trap:** Thinking doubling sample size halves the standard error.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Compute a 95% Confidence Interval</summary>

- **Task:** A validation sample of `n = 100` predictions has mean error `0.40` and sample standard deviation `s = 2.0`. Compute the approximate 95% confidence interval (`mean ± 1.96 * s / sqrt(n)`).
- **Solution:** Standard error `SE = 2.0 / sqrt(100) = 0.20`. Margin of error = `1.96 * 0.20 = 0.392`. 95% CI = `[0.008, 0.792]`.
</details>

---

## 12. Summary & Cheat Sheet
- **Bayes' Rule:** `Posterior = Likelihood * Prior / Evidence` (never ignore base rates!).
- **MLE -> Data Loss** (Gaussian -> MSE, Bernoulli -> LogLoss); **MAP -> Data Loss + Regularisation**.
- **Standard Error** scales as `1 / sqrt(n)` (4x data to halve error bars).

---

## 13. Further Reading
- [CS Fundamentals: Probability & A/B Testing](../../../07-cs-fundamentals/machine-learning-core/04-evaluation/README.md)
- [Seeing Theory: Visual Intro to Probability & Statistics](https://seeing-theory.brown.edu/)

---

**Navigation:** [Prev: 03 Loss Functions & Optimisation Intuition](./03-loss-functions-and-optimisation-intuition.md) | [Module Index](./README.md) | [Next: 05 Linear Algebra & Calculus Refresher](./05-linear-algebra-and-calculus-refresher.md)

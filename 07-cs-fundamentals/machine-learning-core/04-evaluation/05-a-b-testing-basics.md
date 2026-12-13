# A/B Testing Basics

> **Summary:** Online A/B testing is a randomized controlled experiment that splits live traffic between a Control (A) and Treatment (B) to measure causal business impact using hypothesis testing, confidence intervals, and statistical power—bridging offline ML metrics with real-world product outcomes.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [02-ml-workflow.md](../00-foundations/02-ml-workflow.md) |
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
An **A/B Test** is a randomized controlled experiment in production where users (or sessions/items) are randomly assigned to **Control (A)** (current model/system) or **Treatment (B)** (new model/feature). We test:
- **Null Hypothesis ($H_0$):** $\mu_B = \mu_A$ (no difference in true metric).
- **Alternative Hypothesis ($H_1$):** $\mu_B \ne \mu_A$ (two-sided) or $\mu_B > \mu_A$ (one-sided).
We compute a test statistic (e.g., two-sample $z$-test or Welch's $t$-test), a **$p$-value**, and a **95% confidence interval** to decide whether to ship Treatment B.

## 2. Why It Exists
Offline metrics (AUC, RMSE) do not capture user behavior, feedback loops, latency trade-offs, or downstream business KPIs (revenue, retention). Randomization eliminates **confounding variables** (day-of-week, seasonality, user demographics), isolating the **causal** effect of the new ML model.

## 3. Intuition & Analogy
Imagine testing whether a **new fertilizer (B)** grows taller tomatoes than the **old fertilizer (A)**:
- If you use A in May and B in June, warmer June weather confounds the result (before-after bias).
- Instead, you flip a coin for each plant in the *same* greenhouse at the *same* time (randomization), wait until enough plants grow to rule out luck (statistical power), and check if the height difference is real ($p < 0.05$) and meaningful (confidence interval).

## 4. How It Works
```mermaid
flowchart LR
    Design[1. Define OEC, Guardrails, MDE, Alpha=0.05, Power=0.80] --> Size[2. Compute Sample Size n & Duration >= 1-2 Weeks]
    Size --> Rand[3. Hash-Randomize Users to Control A / Treatment B]
    Rand --> Sanity[4. Run SRM Check & AA Sanity]
    Sanity --> Test[5. Two-Sample Z/T Test at Fixed End]
    Test -->|p < alpha & Guardrails OK| Ship[Ship B]
    Test -->|p >= alpha or Guardrail Regression| Reject[Keep A / Iterate]
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Significance Level ($\alpha$)** | Probability of Type I error (false positive—shipping a useless change); typically $\alpha = 0.05$. |
| **Statistical Power ($1 - \beta$)** | Probability of detecting a true effect of size MDE (avoiding Type II error $\beta$); typically $0.80$. |
| **MDE (Minimum Detectable Effect)** | Smallest practical lift worth detecting; smaller MDE requires quadratically larger sample size ($n \propto 1/\text{MDE}^2$). |
| **$p$-value** | Probability of observing a difference at least as extreme as the data *assuming $H_0$ is true*. |
| **SRM (Sample Ratio Mismatch)** | Traffic split deviates significantly from intended ratio (e.g., 50/50 split yields 52/48), signaling a logging/bucketing bug. |
| **Guardrail Metrics** | Operational/health metrics (latency, crash rate, unsubscribe rate) that must *not* degrade even if primary metric wins. |

## 6. Worked Example / Numerical
*(Verified via Python in `E:\Learning\cs-scratch\verify_ml_metrics.py`)*

Suppose we A/B test a new recommendation model on checkout conversion rate ($\alpha = 0.05$, two-sided):
- **Control (A):** $n_1 = 10,000$ users, $c_1 = 500$ conversions $\implies \hat{p}_1 = 0.0500$ (5.00%).
- **Treatment (B):** $n_2 = 10,000$ users, $c_2 = 580$ conversions $\implies \hat{p}_2 = 0.0580$ (5.80%, a +16% relative lift).

1. **Pooled Proportion:**
   $$\hat{p}_{\text{pool}} = \frac{500 + 580}{10000 + 10000} = \frac{1080}{20000} = 0.0540$$
2. **Standard Error (under $H_0$):**
   $$\text{SE} = \sqrt{0.0540 \times (1 - 0.0540) \left(\frac{1}{10000} + \frac{1}{10000}\right)} = \sqrt{0.051084 \times 0.0002} = \mathbf{0.003196}$$
3. **Z-Statistic:**
   $$z = \frac{0.0580 - 0.0500}{0.003196} = \frac{0.0080}{0.003196} = \mathbf{2.5028}$$
4. **Two-Sided $p$-value:**
   $$p = 2 \cdot (1 - \Phi(2.5028)) = \mathbf{0.0123}$$
Since $p = 0.0123 < \alpha = 0.05$, we **reject $H_0$**: the +0.80 percentage point lift is statistically significant!

## 7. Advantages, Disadvantages & Trade-Offs
- **Pros:** Gold standard for causal inference, eliminates selection/time confounding, validates real business impact and latency together.
- **Cons:** Slow (often 1–2+ weeks for weekly seasonality), cannot test huge simultaneous UI overhauls easily, suffers from **network interference** (e.g., marketplace/social graphs where A and B users interact).

## 8. Comparison Table
| Concept / Pitfall | What Happens | How to Fix / Handle |
| :--- | :--- | :--- |
| **Peeking (Optional Stopping)** | Checking $p < 0.05$ daily and stopping early inflates Type I error to 20–30%+ | Pre-commit sample size, or use Sequential Testing / Always-Valid $p$-values |
| **Multiple Testing** | Testing 20 metrics at $\alpha = 0.05$ expects 1 false positive by chance | Bonferroni ($\alpha / m$) or Benjamini-Hochberg (FDR) |
| **SRM (Sample Ratio Mismatch)** | Buggy bucketing/bot filtering skews 50/50 split | Run Chi-squared check on counts; **invalidate** test if SRM fails ($p < 0.001$) |
| **Novelty / Primacy Effect** | Users click shiny new UI temporarily, then revert | Run experiment $\ge 1$–$2$ full weeks; compare Day 1 vs. Day 14 |
| **Network Interference (SUTVA)** | Treatment users affect Control users (e.g., ride-sharing supply) | Cluster randomization (by city/region) or switchback experiments |

## 9. Real-World Usage
- **Search, Ads & Recommendations:** Every ranking model change goes through online A/B tests with **OEC (Overall Evaluation Criterion)** + latency/crash guardrails + SRM checks.
- **Variance Reduction (CUPED):** Mature experimentation platforms (Microsoft, Netflix, Airbnb) use pre-experiment user covariates (**CUPED**) to shrink variance and cut required sample sizes by 30–50%.

## 10. Common Misconceptions
1. **"$p = 0.03$ means there is a 97% probability that Treatment B is better than A."** — False! A $p$-value is $P(\text{data} \mid H_0)$, *not* $P(H_0 \mid \text{data})$!
2. **"If $p = 0.20$, the experiment proved A and B are identical."** — False! Failing to reject $H_0$ can simply mean the test was **underpowered** (sample size too small for the true effect).
3. **"Statistical significance ($p < 0.05$) means you should ship."** — False! With 100M users, a tiny $+0.001\%$ lift can have $p < 0.0001$ yet not justify the engineering/latency cost (**practical significance**).

## 11. Quick Revision
- **Randomization** isolates causal impact; run for at least **1–2 full weekly cycles**.
- **Sample size** scales as $n \propto \frac{\sigma^2}{\text{MDE}^2}$.
- Always check **SRM** (Sample Ratio Mismatch) and **guardrail metrics** before trusting lift.
- Avoid **peeking** (inflates false positives) and **multiple testing** without correction.
- Distinguish **statistical significance** ($p < \alpha$) from **practical significance** (lift $>$ MDE / ROI).
- **1-Minute Spoken Interview Answer:** "An online A/B test randomly assigns users to Control A or Treatment B to measure the causal business impact of an ML model. Before launching, we define a primary metric, guardrail metrics like latency, a significance level $\alpha$ (usually 0.05), power (usually 0.80), and a Minimum Detectable Effect to calculate the required sample size—running for at least one to two weeks to capture weekly seasonality. During analysis, we first check for Sample Ratio Mismatch to rule out bucketing bugs, avoid peeking or uncorrected multiple testing which inflate false positives, and ship only if the lift is both statistically significant and practically meaningful without hurting guardrails."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What does a $p$-value actually mean (and what does it NOT mean)?</summary>

- **Concise Answer (2–5 sentences):** The $p$-value is the probability of observing a test statistic at least as extreme as the one measured in your experiment, *assuming the null hypothesis ($H_0$: no true difference) is true*. It is **not** the probability that $H_0$ is true or the probability that your result happened by luck.
- **Go Deeper:** Computing $P(H_1 \mid \text{data})$ requires a Bayesian prior $P(H_1)$ via Bayes' theorem.
- **Likely Follow-Up:** *If $p = 0.001$ vs. $p = 0.04$, does $p = 0.001$ mean the effect size is larger?* — Not necessarily! A tiny effect with huge $n$ gives $p = 0.001$; always check the confidence interval of the lift.
- **Common Trap:** Saying "$p = 0.04$ means there is a 4% chance the null hypothesis is true."
</details>

<details>
<summary>2. [Basic] What are Statistical Power and Minimum Detectable Effect (MDE), and how do they affect sample size?</summary>

- **Concise Answer (2–5 sentences):** Statistical power ($1 - \beta$, typically 80%) is the probability of correctly detecting a true effect of size MDE when one exists. MDE is the smallest lift worth detecting for the business. Required sample size per group scales roughly as $n \approx \frac{16 \sigma^2}{\text{MDE}^2}$ (for $\alpha=0.05$, power $=0.80$), meaning halving the MDE quadruples the required sample size!
- **Go Deeper:** For binary conversion rate $p$, variance is $\sigma^2 = p(1-p)$, which peaks at $p=0.5$ and is smaller for rare conversions (though relative MDE is harder!).
- **Likely Follow-Up:** *How can you reduce required sample size without lowering power?* — Use variance-reduction techniques like **CUPED** (using pre-experiment user history) or pick a less noisy metric.
- **Common Trap:** Running an underpowered test for 2 days, getting $p = 0.30$, and concluding "the new model has zero effect."
</details>

<details>
<summary>3. [Intermediate] Why is "peeking" at an A/B test every day and stopping as soon as $p < 0.05$ dangerous?</summary>

- **Concise Answer (2–5 sentences):** Even when $H_0$ is completely true, a random walk of $p$-values will occasionally dip below $0.05$ by chance. Checking daily and stopping the moment $p < 0.05$ acts like multiple testing over time, inflating the true false-positive rate from 5% to 20–30%+.
- **Go Deeper:** If stakeholders demand continuous monitoring with early stopping, use **Sequential Testing** (e.g., mSPRT / alpha-spending functions like O'Brien-Fleming) which adjusts the significance boundary dynamically.
- **Likely Follow-Up:** *Is it okay to peek just to check for crashes/guardrails?* — Yes, checking operational guardrails/SRM early is good practice, just don't stop early for a *positive* primary metric win!
- **Common Trap:** Stopping an A/B test on Day 2 because "$p$ hit 0.03!"
</details>

<details>
<summary>4. [Intermediate] What is Sample Ratio Mismatch (SRM), and what should you do if you see it?</summary>

- **Concise Answer (2–5 sentences):** SRM occurs when the actual traffic split between Control and Treatment differs significantly from the configured ratio (e.g., expecting 50,000 / 50,000 but observing 51,200 / 48,800, checked via a Chi-squared goodness-of-fit test at $p < 0.001$). If SRM is present, **invalidate and discard the experiment immediately**, because an instrumentation, bot-filtering, or redirect latency bug has broken randomization!
- **Go Deeper:** For instance, if Treatment B is 200 ms slower and users close the tab before the analytics event fires, B loses rows and only patient users remain—creating massive selection bias!
- **Likely Follow-Up:** *How do you fix SRM?* — Debug bucketing hash keys, trigger assignment logging *before* treatment execution, and check bot/timeout filters.
- **Common Trap:** Trying to "just weight or normalize the metrics" and ship anyway despite an SRM failure.
</details>

<details>
<summary>5. [Intermediate] Explain the Multiple Testing Problem and two ways to correct for it.</summary>

- **Concise Answer (2–5 sentences):** If you test 20 independent metrics (or 20 user segments) at $\alpha = 0.05$ when nothing actually changed, the probability of seeing at least one false positive is $1 - (1 - 0.05)^{20} \approx 64\%$. Two fixes are **Bonferroni correction** (use threshold $\alpha / m$, controlling Family-Wise Error Rate—very conservative) and **Benjamini-Hochberg** (controlling False Discovery Rate—higher power).
- **Go Deeper:** The best practical defense is pre-registering **one primary OEC metric** before the test starts, treating secondary metrics as exploratory.
- **Likely Follow-Up:** *When is Bonferroni too conservative?* — When testing hundreds of correlated metrics; Benjamini-Hochberg (FDR) is preferred.
- **Common Trap:** Slicing an experiment by 15 countries/devices post-hoc and claiming "it worked on iOS users in Germany ($p=0.03$)!"
</details>

<details>
<summary>6. [Intermediate] Why should the randomization unit match the analysis unit (e.g., User-level vs. Pageview-level)?</summary>

- **Concise Answer (2–5 sentences):** Standard $z/t$-tests assume observations are independent. If you randomize by **user** (so a user always sees A or B), but compute $p$-values over **pageviews/clicks**, multiple pageviews from the same user are correlated, causing the naive formula to underestimate standard error and produce false positives.
- **Go Deeper:** If randomization is by user and analysis is per-session or per-pageview, compute variance using **Cluster-Robust Standard Errors** or the **Delta Method** (or aggregate to user-level averages).
- **Likely Follow-Up:** *When would you randomize by session instead of user?* — Almost never for UI/model changes (inconsistent UX), except maybe isolated backend latency tests.
- **Common Trap:** Treating 100,000 pageviews from 5,000 users as $n = 100,000$ independent samples!
</details>

<details>
<summary>7. [Advanced] What is Network Interference (SUTVA violation) in A/B testing, and how do you solve it?</summary>

- **Concise Answer (2–5 sentences):** Standard A/B testing assumes the Stable Unit Treatment Value Assumption (SUTVA): one user's treatment doesn't affect another user's outcome. In two-sided marketplaces (Uber, Airbnb) or social networks, Treatment B users compete for the same drivers/listings as Control A users, spilling over and biasing the lift estimate.
- **Go Deeper:** Solutions include **Cluster Randomization** (randomize entire cities or social graph clusters) or **Switchback Experiments** (alternate the entire market between A and B over time blocks).
- **Likely Follow-Up:** *What is the downside of cluster randomization?* — The effective sample size $n$ drops from millions of users to dozens of cities, slashing statistical power.
- **Common Trap:** Running a standard user-level A/B test on a ride-sharing matching algorithm and double-counting cannibalized rides.
</details>

<details>
<summary>8. [Advanced] How does CUPED (Controlled-experiment Using Pre-Experiment Data) speed up A/B tests?</summary>

- **Concise Answer (2–5 sentences):** CUPED reduces metric variance by subtracting a user's pre-experiment baseline behavior $X_i$ (which is uncorrelated with random treatment assignment) from their experiment metric $Y_i$: $Y_i^{\text{cuped}} = Y_i - \theta (X_i - \bar{X})$, where $\theta = \text{Cov}(Y, X)/\text{Var}(X)$. Because heavy users stay heavy users, $Y_i^{\text{cuped}}$ has much lower variance while keeping the exact same expected treatment lift!
- **Go Deeper:** Variance reduction factor is $(1 - \rho^2)$, where $\rho = \text{Corr}(X, Y)$; if $\rho = 0.7$, variance drops by $\sim 50\%$, cutting required test duration in half!
- **Likely Follow-Up:** *Why must $X_i$ strictly come from BEFORE the experiment started?* — If $X_i$ overlaps with the experiment, treatment could affect $X_i$, biasing the estimate.
- **Common Trap:** Thinking CUPED changes the average treatment effect—it only reduces variance, leaving the unbiased expectation intact.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** An experiment splits traffic 50/50 and logs 100,000 users in Control and 96,000 users in Treatment. Should you analyze the conversion lift?

<details>
<summary>Solution 1</summary>

**No—check for Sample Ratio Mismatch (SRM) first!** Out of 196,000 users, expected is 98,000 each ($\chi^2 = \frac{2000^2}{98000} + \frac{2000^2}{98000} \approx 81.6$, $p < 10^{-18}$). This is a massive SRM bug; invalidate the test and fix the bucketing/logging pipeline.
</details>

**Problem 2:** You run an A/B test where Control has 2,000 users and 100 conversions ($p_1 = 0.05$), and Treatment has 2,000 users and 130 conversions ($p_2 = 0.065$). Compute the two-proportion $z$-statistic.

<details>
<summary>Solution 2</summary>

- $\hat{p}_{\text{pool}} = (100 + 130) / 4000 = 230 / 4000 = 0.0575$.
- $\text{SE} = \sqrt{0.0575 \times 0.9425 \times (\frac{1}{2000} + \frac{1}{2000})} = \sqrt{0.054194 \times 0.001} \approx 0.007362$.
- $z = (0.065 - 0.050) / 0.007362 \approx \mathbf{2.038}$ ($p \approx 0.0416 < 0.05$).
</details>

## 14. Further Reading
- [Kohavi, Tang, Xu — Trustworthy Online Controlled Experiments (A Practical Guide to A/B Testing)](https://experimentguide.com/)
- [Evan Miller — How Not To Run an A/B Test](https://www.evanmiller.org/how-not-to-run-an-ab-test.html)

---
**Navigation:** [Previous: Cross-Validation Pitfalls](./04-cross-validation-pitfalls.md) | [Module Index](./README.md) | Next: —

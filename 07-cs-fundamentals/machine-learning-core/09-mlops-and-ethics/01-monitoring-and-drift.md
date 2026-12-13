# Monitoring & Drift

> **Summary:** ML monitoring tracks system health, data distributions, and predictive performance in production to detect data drift and concept drift before model accuracy silently degrades.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [00-deployment-and-serving](./00-deployment-and-serving.md), [04-evaluation](../04-evaluation/README.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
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

**ML Monitoring** is the continuous observability of a deployed model across three layers:
1. **Infrastructure Health:** Latency (p50/p95/p99), throughput, CPU/GPU utilisation, error rates.
2. **Data & Prediction Distributions:** Detecting **data drift** (changes in input $P(X)$) and **prediction drift** (changes in $\hat{P}(Y)$) when ground-truth labels are delayed or unavailable.
3. **Model Performance:** Tracking accuracy, F1, RMSE, or business KPIs once ground-truth labels $Y$ arrive, to catch **concept drift** (changes in $P(Y \mid X)$).

---

## 2. Why It Exists

Unlike traditional software—which either works or throws an exception—ML models **degrade silently**. The world changes after training: user behaviour shifts, macroeconomic conditions evolve, upstream data pipelines break (e.g., a sensor outputs `0` instead of `null`), and adversaries adapt (e.g., spammers/fraudsters). Monitoring provides early warning triggers for debugging, human-in-the-loop review, or automated retraining.

---

## 3. Intuition & Analogy

Imagine a weather-based clothing recommender trained in summer:
- **Data Drift (Covariate Shift):** Autumn arrives and temperatures drop from 30°C to 10°C. The relationship "if 10°C -> wear a jacket" is still valid, but the model is now seeing inputs ($X$) far outside its summer training range.
- **Concept Drift:** A sudden cultural fashion shift (or remote-work boom) means people at 20°C stop buying suits and start buying hoodies. Even for the *exact same* input $X$, the true label $P(Y \mid X)$ has changed.

---

## 4. How It Works

### Drift Taxonomy & Detection Pipeline

```mermaid
flowchart TD
    Prod["Production Inputs X & Predictions y_hat"] --> DataCheck["Input Drift Check (PSI, KS, Chi-Square)"]
    DataCheck -->|"PSI >= 0.25 or KS p < 0.01"| Alert1["Alert: Data Drift / Pipeline Bug"]
    Prod --> LabelWait["Delayed Ground Truth Y Arrives"]
    LabelWait --> PerfCheck["Performance & Concept Drift Check (F1, RMSE, Calibration)"]
    PerfCheck -->|"Metric Drop > Threshold"| Alert2["Trigger Retraining / Investigation"]
```

### Statistical Drift Metrics

1. **Population Stability Index (PSI):** Measures how much a binned distribution has shifted from a reference (baseline) dataset $E$ to a current dataset $A$:
   $$\text{PSI} = \sum_{i=1}^{B} (A_i - E_i) \ln\left(\frac{A_i}{E_i}\right)$$
   where $E_i$ and $A_i$ are the proportions of samples in bin $i$. Standard rules of thumb:
   - $\text{PSI} < 0.10$: No significant shift.
   - $0.10 \le \text{PSI} < 0.25$: Moderate shift (monitor closely).
   - $\text{PSI} \ge 0.25$: Significant shift (investigate / retrain).

2. **Kolmogorov–Smirnov (KS) Test:** A non-parametric test comparing two continuous 1D empirical cumulative distribution functions (CDFs) $F_{\text{ref}}(x)$ and $F_{\text{curr}}(x)$:
   $$D = \sup_x \left| F_{\text{ref}}(x) - F_{\text{curr}}(x) \right|$$
   Produces a $p$-value indicating whether the two samples came from the same distribution.

3. **Chi-Square ($\chi^2$) Test / Jensen–Shannon Divergence (JSD):** Used for categorical features (Chi-Square) or symmetric, bounded distribution distance (JSD $\in [0, 1]$).

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Data Drift (Covariate Shift)** | Input distribution $P(X)$ changes while $P(Y \mid X)$ remains unchanged. |
| **Concept Drift** | The underlying relationship $P(Y \mid X)$ between features and target changes over time. |
| **Label Shift (Prior Shift)** | Target distribution $P(Y)$ changes (e.g., seasonal spike in flu cases) while $P(X \mid Y)$ stays fixed. |
| **Prediction Drift** | Shift in the model's output distribution $P(\hat{Y})$, useful as a proxy when true labels $Y$ are delayed. |
| **PSI** | Population Stability Index; binned symmetric KL-like metric quantifying distribution shift. |
| **KS Statistic** | Maximum vertical distance between two empirical CDFs for continuous variables. |
| **Delayed Feedback** | Gap between prediction time and when ground truth $Y$ is observed (e.g., 30-day loan default). |

---

## 6. Worked Example / Numerical

### Computing Population Stability Index (PSI)
Suppose a credit model's `age_group` feature is split into 4 bins. We compare the training baseline ($E_i$) against this week's production traffic ($A_i$):

| Bin | Baseline $E_i$ | Current $A_i$ | $A_i - E_i$ | $\ln(A_i / E_i)$ | $(A_i - E_i)\ln(A_i / E_i)$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 18–25 | 0.25 | 0.10 | $-0.15$ | $-0.9163$ | $0.1374$ |
| 26–35 | 0.35 | 0.25 | $-0.10$ | $-0.3365$ | $0.0336$ |
| 36–50 | 0.25 | 0.35 | $+0.10$ | $+0.3365$ | $0.0336$ |
| 51+ | 0.15 | 0.30 | $+0.15$ | $+0.6931$ | $0.1040$ |

Summing the last column:
$$\text{PSI} = 0.1374 + 0.0336 + 0.0336 + 0.1040 = 0.3087$$

Since $\text{PSI} = 0.3087 \ge 0.25$, this indicates a **significant population shift** toward older applicants—warranting investigation and potential recalibration or retraining. *(Note: In practice, add a tiny $\epsilon$ like $10^{-6}$ if any bin has $0$ count to avoid $\ln(0)$.)*

---

## 7. Advantages, Disadvantages & Trade-Offs

| Method | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **PSI** | Easy to interpret thresholds ($0.1, 0.25$); works on both continuous (binned) and categorical features; sample-size insensitive. | Sensitive to bin boundaries; univariate (misses feature-correlation shifts). |
| **KS Test** | Non-parametric, no binning required for continuous features. | With huge $N$ (millions of rows), tiny irrelevant shifts yield $p < 0.001$ (over-sensitive); univariate only. |
| **Embedding / Classifier Drift** | Detects multivariate drift across high-dimensional inputs (images, text, tabular interactions). | Harder to pinpoint *which* specific feature broke; requires training an adversarial "domain classifier". |

---

## 8. Comparison Table

| Drift Type | Formal Change | Detectable Without Labels $Y$? | Typical Cause | Primary Fix |
| :--- | :--- | :--- | :--- | :--- |
| **Data Drift (Covariate Shift)** | $P(X)$ changes, $P(Y \mid X)$ fixed | Yes | New user segment, upstream schema/unit change | Fix pipeline bug; importance weighting; expand training data |
| **Concept Drift** | $P(Y \mid X)$ changes | No (needs $Y$ or proxy) | Changed human behaviour, inflation, new fraud tactics | Retrain on recent data; sliding window / online learning |
| **Label Shift** | $P(Y)$ changes, $P(X \mid Y)$ fixed | Partially (via $P(\hat{Y})$) | Seasonal demand surge, pandemic | Prior-probability adjustment / recalibration |

---

## 9. Real-World Usage

- **Credit & Risk Scoring:** Banks run monthly PSI reports on every input feature and predicted score band to satisfy regulatory model-risk management.
- **Fraud & Spam Systems:** Adversarial concept drift occurs weekly as attackers discover new patterns; teams monitor precision/recall on human-audited samples and retrain continuously.
- **Data Quality Guardrails:** Before checking statistical drift, production pipelines run schema/null/range assertions (e.g., Great Expectations) to catch broken ETL jobs immediately.

---

## 10. Common Misconceptions

1. **"If input data drifts ($P(X)$ changes), the model's accuracy automatically drops."**
   - *Reality:* Not necessarily. If drift happens on an unimportant feature or within a region where $P(Y \mid X)$ is well-learned, accuracy may stay flat. Conversely, concept drift can ruin accuracy even with zero input drift.
2. **"A low KS $p$-value on 1 million production rows means we must retrain immediately."**
   - *Reality:* Statistical significance ($p$-value) scales with sample size $N$. On millions of rows, a 0.1% shift triggers $p < 0.001$. Always pair $p$-values with an **effect size** metric (like PSI, Wasserstein distance, or KS $D$-statistic).
3. **"Automated retraining on a fixed cron schedule solves all drift."**
   - *Reality:* Blindly retraining on corrupted data or poisoned feedback loops bakes errors into the new model. Retraining must be gated by data-quality checks and offline/shadow validation.

---

## 11. Quick Revision

- **Three Monitoring Layers:** System (latency/errors), Data/Prediction Distributions (PSI, KS), Model Performance (F1/RMSE on delayed labels).
- **Data Drift vs. Concept Drift:** Data drift = $P(X)$ shifts (detectable without labels); Concept drift = $P(Y \mid X)$ shifts (requires ground-truth labels or proxies).
- **PSI Thresholds:** $<0.1$ stable, $0.1\text{–}0.25$ moderate, $\ge 0.25$ significant shift.
- **Pitfall:** Huge $N$ makes hypothesis tests ($p$-values) hyper-sensitive—use effect-size metrics (PSI, Wasserstein) and focus on high-importance features.
- **1-Minute Spoken Interview Answer:** "Production ML models fail silently because the real world shifts after training. Monitoring covers three layers: system health like p99 latency, input and prediction distribution shifts, and actual accuracy once delayed ground-truth labels arrive. Data drift—or covariate shift—is a change in the input distribution $P(X)$, which we detect without labels using metrics like PSI or the KS test. Concept drift is a change in the underlying relationship $P(Y \mid X)$, which requires ground truth or proxy feedback to catch. In practice, I prioritise monitoring high-importance features using effect-size metrics like PSI rather than raw $p$-values, and gate any automated retraining behind data-quality and shadow validation checks."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between data drift and concept drift?</summary>

- **Concise Answer (2–5 sentences):** Data drift (covariate shift) means the distribution of input features $P(X)$ has changed, while the relationship between inputs and targets $P(Y \mid X)$ remains the same. Concept drift means $P(Y \mid X)$ itself has changed—the same input now maps to a different true outcome.
- **Go Deeper:** Data drift can be detected immediately at inference time without labels (using PSI, KS, etc.), whereas concept drift strictly requires ground-truth labels (or strong proxy signals) to confirm.
- **Likely Follow-Up:** *Give an example of concept drift.* Before 2020, "high airline booking volume" meant strong economic travel; during early 2020 lockdowns, the same historical features no longer predicted the same demand.
- **Common Trap:** Using "data drift" as a catch-all term for every performance drop.
</details>

<details>
<summary>2. [Basic] Why can't we always monitor production accuracy in real time?</summary>

- **Concise Answer (2–5 sentences):** In many domains, ground-truth labels arrive with significant **delayed feedback**—for example, a 30-to-90-day loan default window, or a 1-year customer churn horizon. Until labels arrive, teams must monitor input drift, prediction drift, and fast proxy metrics (e.g., immediate user complaints or overrides).
- **Go Deeper:** In high-stakes domains like medical diagnosis or fraud, teams also sample predictions for rapid human expert auditing to get a small, unbiased labelled stream quickly.
- **Likely Follow-Up:** *What is a danger of relying only on observed labels?* Selection bias—e.g., in loan approval, you only observe default outcomes for applicants you *approved*, never for those you *rejected*.
- **Common Trap:** Assuming accuracy/F1 is available immediately after every HTTP prediction response.
</details>

<details>
<summary>3. [Intermediate] Explain PSI and how you interpret its values.</summary>

- **Concise Answer (2–5 sentences):** Population Stability Index (PSI) measures how much a feature or score distribution has shifted between a baseline dataset and current production data by binning values and summing $(A_i - E_i)\ln(A_i / E_i)$. Standard thresholds treat PSI < 0.1 as stable, 0.1–0.25 as moderate shift, and ≥ 0.25 as significant drift.
- **Go Deeper:** Unlike KL divergence, PSI is symmetric and has widely adopted operational thresholds. However, it is univariate and depends on how bins are chosen (usually deciles on the baseline).
- **Likely Follow-Up:** *What happens if a bin has 0 samples in production?* $\ln(0)$ is undefined, so implementations clip proportions to a small floor (e.g., $10^{-6}$) or merge sparse bins.
- **Common Trap:** Alerting equally on PSI ≥ 0.25 for a near-zero-importance feature and the #1 most important feature—always weight drift alerts by feature importance.
</details>

<details>
<summary>4. [Intermediate] Why is the Kolmogorov–Smirnov (KS) test often problematic on large production datasets?</summary>

- **Concise Answer (2–5 sentences):** The KS test's $p$-value depends on sample size $N$; with millions of production events, even a tiny, practically meaningless shift (like a 0.2% change in mean) produces $p < 0.001$ and triggers false alarms. Practitioners should inspect the effect size (KS statistic $D$, PSI, or Wasserstein distance) or test on fixed-size subsamples.
- **Go Deeper:** Additionally, KS is strictly univariate and 1D, so it will miss multivariate drift where marginal distributions stay identical but feature correlations break (e.g., `age` and `income` swap rows).
- **Likely Follow-Up:** *How do you detect multivariate drift?* Train a binary "adversarial/domain classifier" to distinguish training samples (label 0) from production samples (label 1)—if its ROC-AUC is significantly > 0.5, multivariate drift exists.
- **Common Trap:** Treating $p < 0.05$ as an automatic trigger to retrain a production model.
</details>

<details>
<summary>5. [Intermediate] What is a feedback loop in production ML, and how do you monitor for it?</summary>

- **Concise Answer (2–5 sentences):** A feedback loop occurs when a model's predictions influence the future data it is trained on—for example, a recommender only showing popular items, causing users to click only those items, which reinforces their dominance. You monitor it by reserving a small random exploration slice (e.g., 1–2% epsilon-greedy traffic) to collect unbiased outcomes.
- **Go Deeper:** Similar loops happen in predictive policing (sending patrols to area A finds more minor infractions, justifying even more patrols in area A) and credit scoring (never observing rejected applicants).
- **Likely Follow-Up:** *How do you mitigate selection bias in retraining?* Use Inverse Propensity Scoring (IPS) on logged exploration data or counterfactual evaluation.
- **Common Trap:** Assuming more production training data is always better—feedback-loop data amplifies existing biases.
</details>

<details>
<summary>6. [Intermediate] Your monitoring dashboard shows Prediction Drift ($\hat{Y}$ shifted sharply), but none of the top features show Data Drift. What could be wrong?</summary>

- **Concise Answer (2–5 sentences):** Possible causes include: (1) **multivariate drift** where marginal feature distributions look normal but feature correlations changed, (2) a silent **model/config change** (e.g., someone updated a threshold or deployed a different model artifact), or (3) drift concentrated in a **tail/rare feature** with high weight.
- **Go Deeper:** Check the model version hash first, then run a correlation matrix diff or domain classifier to catch multivariate shifts.
- **Likely Follow-Up:** *What if a feature's missingness rate jumped from 1% to 15%?* That would usually show up in data-quality checks, unless missing values are silently imputed to the median before drift logging—always log raw *and* preprocessed features.
- **Common Trap:** Logging drift metrics *after* aggressive clipping/imputation, which hides upstream data corruption.
</details>

<details>
<summary>7. [Advanced] Design an automated retraining trigger that avoids catastrophic regressions.</summary>

- **Concise Answer (2–5 sentences):** Combine a multi-signal trigger (sustained concept drift on delayed labels or high-importance feature PSI ≥ 0.25) with strict pre-retraining data-quality gates (schema, null rate, label balance). After training, require the new model to beat the current production model on a curated golden evaluation set and pass shadow/canary checks before promotion.
- **Go Deeper:** Always include a **circuit breaker**: if retraining fails validation twice in a row, page an engineer instead of looping, and maintain a "last known good" artifact for instant rollback.
- **Likely Follow-Up:** *Should you retrain on all historical data or a sliding window?* Under concept drift, a recent sliding window (or exponentially decayed sample weights) adapts faster than weighting 5-year-old stale data equally.
- **Common Trap:** Retraining blindly on a 7-day cron without checking whether recent labels are corrupted or delayed.
</details>

<details>
<summary>8. [Advanced] How do you monitor LLM or unstructured-data (vision/NLP) models for drift?</summary>

- **Concise Answer (2–5 sentences):** You cannot compute PSI directly on raw text or image pixels, so you project inputs into **dense embeddings** (or extract metadata like prompt length, language, token count, and image brightness) and measure embedding drift using Cosine/MMD/Wasserstein distance or a domain classifier. For LLMs, also monitor output guardrails: refusal rate, latency, JSON parse failure rate, and sampled LLM-as-a-Judge scores.
- **Go Deeper:** Clustering production embeddings (e.g., via UMAP/k-Means) helps surface emerging user intents or out-of-distribution topics that were absent during fine-tuning.
- **Likely Follow-Up:** *What is a common non-ML drift in LLM apps?* Upstream prompt template edits or external API model version updates silently changing output formatting.
- **Common Trap:** Trying to run univariate KS tests on 768 individual embedding dimensions without multiple-testing correction—each raw dimension lacks standalone semantic meaning.
</details>

---

## 13. Practice Problems with Solutions

### Problem 1: Diagnosing Drift Type
Classify each scenario as **Data Drift**, **Concept Drift**, **Label Shift**, or **Training-Serving Skew**:
1. A house-price model trained in 2019 underpredicts prices in 2022 for identical 3-bedroom homes.
2. An upstream service changes `user_income` from USD/year to USD/month without telling the ML team.
3. A flu-prediction model sees a 5x spike in flu cases during winter, while symptoms per flu case remain unchanged.

<details>
<summary>Solution</summary>

1. **Concept Drift:** For the exact same features $X$, the target $P(Y \mid X)$ increased due to inflation/housing market shift.
2. **Data Drift / Pipeline Bug (Schema Skew):** $P(X)$ shifted by 12x due to a unit mismatch at serving time.
3. **Label Shift (Prior Shift):** $P(Y)$ spiked seasonally while $P(X \mid Y)$ stayed constant.

</details>

### Problem 2: Interpreting Drift Signals
Feature `country` has PSI = 0.40 (importance = 0.01), while `debt_to_income` has PSI = 0.28 (importance = 0.45). Both exceed 0.25. Which one should you investigate first and why?

<details>
<summary>Solution</summary>

Investigate **`debt_to_income`** first. Drift impact on model predictions is roughly proportional to $\text{Drift} \times \text{Feature Importance}$. A 0.28 PSI shift on the dominant feature (`importance = 0.45`) will severely distort predictions, whereas a shift in a near-zero-importance feature (`0.01`) has minimal immediate impact.

</details>

---

## 14. Further Reading
- [Evidently AI: ML Monitoring & Drift Guides](https://www.evidentlyai.com/ml-in-production)
- [Google: Rules of Machine Learning (Monitoring & Feedback)](https://developers.google.com/machine-learning/guides/rules-of-ml)
- [Chip Huyen: Designing Machine Learning Systems (Data Distribution Shifts)](https://huyenchip.com/mlops/)

---
**Navigation:** [Previous: Deployment & Serving](./00-deployment-and-serving.md) | [Module Index](./README.md) | [Next: Bias, Fairness & Explainability](./02-bias-fairness-and-explainability.md)

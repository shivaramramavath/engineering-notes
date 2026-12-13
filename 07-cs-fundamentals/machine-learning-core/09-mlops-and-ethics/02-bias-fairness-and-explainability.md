# Bias, Fairness & Explainability

> **Summary:** Responsible ML combines fairness metrics to audit and mitigate disparate impact across protected groups with explainability methods like SHAP and LIME to make model decisions transparent and accountable.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [04-evaluation](../04-evaluation/README.md), [01-monitoring-and-drift](./01-monitoring-and-drift.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–35 min |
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

**Bias, Fairness & Explainability** form the core pillars of Responsible AI:
- **Algorithmic Bias & Fairness:** Measuring and mitigating systematic, unjustified disparities in model predictions or error rates across sensitive groups (e.g., gender, race, age).
- **Explainability (XAI):** Techniques that attribute a model's global behaviour or individual prediction $\hat{y}$ to its input features—most notably **SHAP** (game-theoretic Shapley values) and **LIME** (local surrogate models).

---

## 2. Why It Exists

1. **Regulatory & Legal Compliance:** Credit, hiring, healthcare, and insurance regulations (e.g., GDPR Article 22, US ECOA adverse-action notices, EU AI Act) require explanations for automated decisions and forbid unlawful discrimination.
2. **Debugging & Trust:** High-accuracy models can rely on spurious correlations ("Clever Hans" effects, such as classifying wolves by snow backgrounds). Explainability surfaces these shortcuts before deployment.
3. **Human-in-the-Loop Decisions:** Doctors, loan officers, and fraud analysts need actionable reasons—not just a bare probability score—to act on model recommendations.

---

## 3. Intuition & Analogy

- **SHAP (Shapley Values):** Imagine 3 teammates working together on a project that earns a \$600 bonus. To split it fairly, you ask: *"How much extra value did Alice bring when joining every possible subset of teammates?"* Averaging Alice's marginal contribution across all subsets gives her exact Shapley share—and all shares sum to the total bonus.
- **LIME:** A complex neural network is like a curved mountain range. Globally it is non-linear, but if you zoom in around *one hiker's exact spot*, the ground looks flat—so LIME fits a simple linear plane right around that single point to explain why the hiker is moving up or down.

---

## 4. How It Works

### Explainability Workflow (Global vs. Local)

```mermaid
flowchart LR
    Model["Black-Box Model f(x)"] --> Global["Global XAI (Permutation Importance, Mean |SHAP|)"]
    Model --> Local["Local XAI (Single Prediction f(x_i))"]
    Local --> SHAP["SHAP: Exact/Tree Shapley Additive Values"]
    Local --> LIME["LIME: Perturb x_i -> Fit Weighted Linear Surrogate"]
```

### Core Fairness Metrics (Protected Attribute $A \in \{0, 1\}$)
1. **Demographic (Statistical) Parity:** Selection rate is equal across groups:
   $$P(\hat{Y} = 1 \mid A = 0) = P(\hat{Y} = 1 \mid A = 1)$$
   *(Often measured via **Disparate Impact Ratio** $\frac{P(\hat{Y}=1 \mid A=\text{unprivileged})}{P(\hat{Y}=1 \mid A=\text{privileged})}$, where $< 0.80$ violates the "four-fifths rule".)*
2. **Equal Opportunity:** True Positive Rate (Recall) is equal across groups—qualified individuals have the same chance of being selected:
   $$P(\hat{Y} = 1 \mid Y = 1, A = 0) = P(\hat{Y} = 1 \mid Y = 1, A = 1)$$
3. **Equalized Odds:** Both True Positive Rate **and** False Positive Rate are equal across groups:
   $$P(\hat{Y} = 1 \mid Y = y, A = 0) = P(\hat{Y} = 1 \mid Y = y, A = 1), \quad y \in \{0, 1\}$$

### Core Explainability Methods
- **SHAP (SHapley Additive exPlanations):** Computes each feature $i$'s contribution $\phi_i$ so that:
  $$f(x) = \phi_0 + \sum_{i=1}^{M} \phi_i$$
  where $\phi_0 = \mathbb{E}[f(X)]$ is the baseline prediction. **TreeSHAP** computes exact Shapley values for tree ensembles in polynomial time; **KernelSHAP** approximates them model-agnostically.
- **LIME (Local Interpretable Model-agnostic Explanations):** Perturbs an instance $x$ to create synthetic neighbours $z$, queries $f(z)$, weights neighbours by proximity $\pi_x(z)$ to $x$, and fits a sparse linear model $g(z)$ whose coefficients explain the local decision.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Protected Attribute** | Sensitive feature (race, gender, age, religion) legally or ethically protected from discrimination. |
| **Proxy Variable** | Non-sensitive feature (e.g., ZIP code) strongly correlated with a protected attribute. |
| **Demographic Parity** | Equal positive prediction rates across groups, regardless of base rates. |
| **Equal Opportunity** | Equal True Positive Rates (TPR) across groups. |
| **Equalized Odds** | Equal TPR and equal FPR across groups. |
| **Calibration (within groups)** | Predicted probability $p$ corresponds to true outcome rate $p$ equally well for every group. |
| **Shapley Value ($\phi_i$)** | Unique game-theoretic attribution satisfying Efficiency, Symmetry, Dummy, and Additivity. |
| **Model Card** | Standardised documentation detailing a model's intended use, training data, subgroup metrics, and limitations. |

---

## 6. Worked Example / Numerical

### Part A: Fairness Metrics Audit
A loan-approval model evaluates 1,000 applicants from Group A and 1,000 from Group B:
- **Group A (600 qualified, 400 unqualified):** $\text{TP}=480, \text{FN}=120, \text{FP}=80, \text{TN}=320$.
- **Group B (400 qualified, 600 unqualified):** $\text{TP}=240, \text{FN}=160, \text{FP}=60, \text{TN}=540$.

Compute the fairness metrics:
1. **Selection Rates & Demographic Parity:**
   $$\text{SR}_A = \frac{480 + 80}{1000} = 0.56, \quad \text{SR}_B = \frac{240 + 60}{1000} = 0.30$$
   $$\text{DP Difference} = 0.56 - 0.30 = 0.26, \quad \text{Disparate Impact Ratio} = \frac{0.30}{0.56} = 0.5357 < 0.80 \text{ (fails 4/5 rule)}$$
2. **Equal Opportunity (TPR):**
   $$\text{TPR}_A = \frac{480}{600} = 0.80, \quad \text{TPR}_B = \frac{240}{400} = 0.60 \implies \text{EOpp Difference} = 0.20$$
3. **False Positive Rate (for Equalized Odds):**
   $$\text{FPR}_A = \frac{80}{400} = 0.20, \quad \text{FPR}_B = \frac{60}{600} = 0.10 \implies \text{FPR Difference} = 0.10$$
Both Equal Opportunity and Equalized Odds show substantial disparity against Group B.

### Part B: Exact 2-Feature Shapley Value
Suppose a loan model predicts approval probability with baseline $v(\emptyset) = 0.20$, and for an applicant with `(Income=High, Credit=Good)`:
- $v(\{\text{Income}\}) = 0.50$, $v(\{\text{Credit}\}) = 0.40$, $v(\{\text{Income, Credit}\}) = 0.80$.

Marginal contributions of **Income** across the 2 permutations:
- Order (Income, Credit): $v(\{\text{Income}\}) - v(\emptyset) = 0.50 - 0.20 = 0.30$
- Order (Credit, Income): $v(\{\text{Income, Credit}\}) - v(\{\text{Credit}\}) = 0.80 - 0.40 = 0.40$
$$\phi_{\text{Income}} = \frac{0.30 + 0.40}{2} = 0.35$$
Similarly for **Credit**:
$$\phi_{\text{Credit}} = \frac{(0.40 - 0.20) + (0.80 - 0.50)}{2} = \frac{0.20 + 0.30}{2} = 0.25$$
Check **Efficiency**: $\phi_0 + \phi_{\text{Income}} + \phi_{\text{Credit}} = 0.20 + 0.35 + 0.25 = 0.80 = f(x)$.

---

## 7. Advantages, Disadvantages & Trade-Offs

| Method | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **SHAP** | Strong theoretical guarantees (local accuracy, consistency); TreeSHAP is fast and exact for GBDTs/Random Forests. | KernelSHAP is slow ($O(2^M)$ approximated); standard SHAP assumes feature independence when sampling coalitions, which can create unrealistic feature combinations. |
| **LIME** | Fast, intuitive, model-agnostic (works on text, images, tabular). | Unstable—re-running LIME with a different random seed or perturbation width can yield different explanations. |
| **Fairness Interventions** | Pre-processing (reweighting), in-processing (adversarial debiasing), and post-processing (group thresholds) reduce disparity. | **Impossibility Theorem:** When base rates $P(Y=1 \mid A)$ differ across groups, you cannot simultaneously satisfy Calibration, Equalized Odds, and Demographic Parity. |

---

## 8. Comparison Table

| Dimension | SHAP | LIME | Permutation Importance |
| :--- | :--- | :--- | :--- |
| **Scope** | Local & Global (aggregated) | Local (single instance) | Global only |
| **Theoretical Basis** | Cooperative Game Theory (Shapley) | Local linear surrogate | Drop in validation metric |
| **Consistency / Stability** | Exact/consistent (TreeSHAP) | Sensitive to perturbation sampling | Sensitive to correlated features |
| **Speed** | Fast for trees (TreeSHAP); slow for arbitrary black-box | Fast per instance | $O(\text{features} \times \text{eval})$ |

---

## 9. Real-World Usage

- **Adverse Action Notices in Lending:** Banks use TreeSHAP on XGBoost credit models to list the top 3–4 concrete reasons a loan was declined (e.g., high credit utilisation, short credit history).
- **Healthcare Triage:** Clinicians inspect SHAP waterfall plots to verify a sepsis-risk model is reacting to valid vitals rather than hospital-ward metadata.
- **Model Cards:** Organisations publish Model Cards alongside foundation models and high-risk classifiers documenting subgroup F1/FPR gaps and out-of-scope uses.

---

## 10. Common Misconceptions

1. **"Dropping the protected attribute (e.g., `gender` or `race`) makes a model fair ('fairness through unawareness')."**
   - *Reality:* Protected attributes are strongly encoded in **proxy variables** (ZIP code, browsing history, name, school). Removing the column hides the problem while making fairness auditing harder.
2. **"SHAP values prove causal relationships."**
   - *Reality:* SHAP explains what the *model* learned (associational attribution), not real-world causality. A high SHAP value for `ice_cream_sales` in predicting drownings reflects correlation, not cause.
3. **"A model can satisfy all fairness definitions at the same time."**
   - *Reality:* By the Chouldechova / Kleinberg **Fairness Impossibility Theorem**, if two groups have different base rates ($P(Y=1 \mid A=0) \ne P(Y=1 \mid A=1)$), an imperfect classifier cannot simultaneously achieve Demographic Parity, Equalized Odds, and Calibration. You must choose the metric aligned with domain ethics.

---

## 11. Quick Revision

- **Fairness Through Unawareness Fails:** Proxy variables leak protected attributes; you must actively audit subgroup metrics.
- **Key Fairness Metrics:** Demographic Parity (equal selection rate), Equal Opportunity (equal TPR), Equalized Odds (equal TPR and FPR).
- **Impossibility Theorem:** Different base rates prevent satisfying Calibration, Demographic Parity, and Equalized Odds simultaneously.
- **SHAP vs. LIME:** SHAP uses game-theoretic Shapley values (consistent, additive, exact for trees via TreeSHAP); LIME fits a local linear surrogate around perturbed samples (fast, model-agnostic, but unstable).
- **1-Minute Spoken Interview Answer:** "Responsible ML requires auditing both fairness and explainability. Simply removing sensitive columns like race or gender doesn't make a model fair because proxy features like ZIP code still encode them. Instead, we audit subgroup metrics—such as Demographic Parity for equal selection rates, or Equal Opportunity and Equalized Odds for equal error rates—recognising that when base rates differ, the impossibility theorem forces a domain-specific trade-off. For explainability, I prefer SHAP over LIME when possible: SHAP uses Shapley values from game theory, giving consistent, additive feature attributions that sum to the prediction, whereas LIME fits a local linear surrogate around perturbations, which is model-agnostic but can be unstable across runs."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why doesn't "fairness through unawareness" (dropping sensitive columns) work?</summary>

- **Concise Answer (2–5 sentences):** Dropping protected attributes like race or gender fails because other features—called **proxy variables** (such as ZIP code, income, occupation, or shopping patterns)—are correlated with them and allow the model to reconstruct the sensitive attribute indirectly. Moreover, removing the column prevents you from auditing subgroup disparities.
- **Go Deeper:** In high-dimensional data (text, images, clickstreams), proxies are virtually impossible to scrub completely. Modern fairness workflows retain protected attributes strictly for *auditing and bias mitigation*, not as direct decision inputs.
- **Likely Follow-Up:** *What are the three stages where you can intervene to reduce bias?* Pre-processing (reweighting/resampling data), In-processing (fairness constraints/adversarial debiasing), and Post-processing (group-specific decision thresholds).
- **Common Trap:** Claiming "our model can't be biased because it doesn't see race or gender."
</details>

<details>
<summary>2. [Basic] Contrast SHAP and LIME.</summary>

- **Concise Answer (2–5 sentences):** Both explain individual predictions, but SHAP computes game-theoretic Shapley values that average a feature's marginal contribution across all coalitions, guaranteeing additive consistency. LIME perturbs the input locally and fits a weighted sparse linear model, making it fast and model-agnostic but sensitive to random sampling and perturbation hyperparameters.
- **Go Deeper:** For tree ensembles (XGBoost, LightGBM, Random Forest), **TreeSHAP** computes exact Shapley values in polynomial time, making SHAP the clear default for tabular ML.
- **Likely Follow-Up:** *How do you get global feature importance from SHAP?* Average the absolute SHAP values $\frac{1}{N}\sum_{j=1}^N |\phi_i^{(j)}|$ across the dataset.
- **Common Trap:** Using SHAP to make causal claims ("increasing X by 1 will cause Y to rise")—SHAP only describes the model's learned associations.
</details>

<details>
<summary>3. [Intermediate] When should you choose Equal Opportunity over Demographic Parity?</summary>

- **Concise Answer (2–5 sentences):** Choose **Equal Opportunity** (equal True Positive Rate) when qualified individuals in all groups should have an equal chance of receiving a positive outcome, even if base qualification rates differ—such as hiring, university admissions, or medical diagnosis. Choose **Demographic Parity** when historical labels themselves are biased or when equal representation in outcomes is mandated (e.g., outreach quotas).
- **Go Deeper:** Enforcing Demographic Parity when base rates genuinely differ can force a model to either reject qualified candidates from one group or accept unqualified candidates from another.
- **Likely Follow-Up:** *What is Equalized Odds?* A stricter version requiring both TPR and FPR to be equal across groups—useful in criminal justice or fraud where false positives carry heavy penalties.
- **Common Trap:** Assuming Demographic Parity is always the "fairest" metric regardless of context.
</details>

<details>
<summary>4. [Intermediate] Explain the Fairness Impossibility Theorem in plain terms.</summary>

- **Concise Answer (2–5 sentences):** The Chouldechova/Kleinberg impossibility theorem proves that whenever two groups have different base rates of the true outcome ($P(Y=1 \mid A=0) \ne P(Y=1 \mid A=1)$), no imperfect classifier can simultaneously satisfy Calibration (scores mean the same risk across groups), Equalized Odds (equal TPR and FPR), and Demographic Parity.
- **Go Deeper:** Therefore, fairness is not a purely mathematical optimisation problem—stakeholders must explicitly decide which fairness criterion aligns with legal and ethical goals for the specific application.
- **Likely Follow-Up:** *What is the only case where all three can hold?* Either a perfect classifier (zero errors) or identical base rates across all groups.
- **Common Trap:** Promising stakeholders that post-processing can make a model calibrated, equal-odds, and demographic-parity compliant all at once.
</details>

<details>
<summary>5. [Intermediate] What are the three stages of bias mitigation, and what is a trade-off of post-processing?</summary>

- **Concise Answer (2–5 sentences):** Bias mitigation occurs at **Pre-processing** (resampling, reweighting, or transforming training data), **In-processing** (adding fairness regularisation penalties to the loss), or **Post-processing** (adjusting group-specific classification thresholds on a trained model). Post-processing is easy to apply without retraining, but it often reduces overall accuracy and explicitly uses the protected attribute at inference time, which may face legal restrictions.
- **Go Deeper:** Pre-processing is model-agnostic and addresses historical label/representation bias early, while in-processing achieves the best accuracy–fairness Pareto frontier for a fixed model family.
- **Likely Follow-Up:** *What is representation bias vs. measurement bias?* Representation bias means a subgroup is under-sampled; measurement bias means labels or features are systematically noisier for a subgroup (e.g., arrest records used as a proxy for crime).
- **Common Trap:** Fixing post-processing thresholds on the test set and reporting that same test set's fairness metrics—threshold tuning must be done on a separate validation/calibration split.
</details>

<details>
<summary>6. [Intermediate] Why can Permutation Importance and SHAP disagree on correlated features?</summary>

- **Concise Answer (2–5 sentences):** Permutation importance shuffles one column independently, creating unrealistic out-of-distribution combinations (e.g., `height = 190cm, weight = 10kg`) and splitting credit arbitrarily between correlated features. TreeSHAP (path-dependent) conditions on tree splits, though interventional SHAP also faces correlation issues unless conditional sampling is used.
- **Go Deeper:** If two identical features $X_1 = X_2$ exist, permutation importance for each can drop near zero because the model still reads the unshuffled copy! SHAP splits credit 50/50 between them.
- **Likely Follow-Up:** *How do you handle correlated features before interpreting importance?* Group correlated features (e.g., via hierarchical clustering) and permute/explain them together.
- **Common Trap:** Dropping a feature because its permutation importance is low without checking if it is simply collinear with another feature.
</details>

<details>
<summary>7. [Advanced] How does TreeSHAP achieve polynomial time complexity compared to the $O(2^M)$ exponential complexity of general Shapley values?</summary>

- **Concise Answer (2–5 sentences):** Exact Shapley values require evaluating all $2^M$ feature subsets. TreeSHAP exploits the hierarchical structure of decision trees by tracking the proportion of all possible subsets flowing down each branch simultaneously in a single recursive traversal, reducing complexity from $O(T L 2^M)$ to $O(T L D^2)$ (where $T$ = trees, $L$ = leaves, $D$ = max depth).
- **Go Deeper:** Because tree depth $D$ is typically small (e.g., 6–10), TreeSHAP runs in milliseconds even on datasets with hundreds of features.
- **Likely Follow-Up:** *What is a limitation of path-dependent TreeSHAP?* It can assign non-zero attribution to a feature that was never actually split on if it is correlated with features in the tree, unless interventional TreeSHAP is used.
- **Common Trap:** Thinking TreeSHAP works for neural networks—for deep nets, DeepSHAP or GradientSHAP approximations are used instead.
</details>

<details>
<summary>8. [Advanced] You discover your hiring-screening model has a 0.65 Disparate Impact Ratio against a protected group. Walk through your root-cause investigation.</summary>

- **Concise Answer (2–5 sentences):** First, verify data integrity and sample sizes (confidence intervals) per subgroup. Second, inspect **measurement/historical bias** in the training labels (were past human hiring decisions biased?). Third, use SHAP grouped by subgroup to see which features drive the gap (proxy variables like university name or employment gaps). Finally, evaluate pre-/in-processing mitigation and document trade-offs in a Model Card with legal/domain stakeholders.
- **Go Deeper:** Also check **feature missingness** by subgroup—if a subgroup has more missing values imputed to a penalised default, that alone can cause disparate impact.
- **Likely Follow-Up:** *Should you just set a lower score threshold for the disadvantaged group?* Only if legally permissible in your jurisdiction; in many regions (e.g., US employment law), explicit group-based threshold adjustments at inference time can constitute disparate treatment.
- **Common Trap:** Jumping straight to post-processing threshold tuning without checking whether biased historical labels caused the gap.
</details>

---

## 13. Practice Problems with Solutions

### Problem 1: Auditing Equal Opportunity
A medical screening model is evaluated on 200 positive patients in Group X (170 detected, 30 missed) and 100 positive patients in Group Y (70 detected, 30 missed). Does this satisfy Equal Opportunity?

<details>
<summary>Solution</summary>

Compute True Positive Rate (Recall) per group:
- $\text{TPR}_X = \frac{170}{200} = 0.85$
- $\text{TPR}_Y = \frac{70}{100} = 0.70$
The Equal Opportunity gap is $0.85 - 0.70 = 0.15$ (15 percentage points). It **does not** satisfy Equal Opportunity; Group Y patients are missed at twice the rate (30% vs. 15% FNR).

</details>

### Problem 2: Checking SHAP Efficiency
A model's baseline expected prediction is $\phi_0 = 0.35$. For a specific customer, the SHAP values are $\phi_{\text{age}} = +0.12$, $\phi_{\text{income}} = +0.28$, $\phi_{\text{debt}} = -0.15$, and all other features have $\phi_i = 0$. What is the model's prediction $f(x)$ for this customer?

<details>
<summary>Solution</summary>

By the Efficiency (Local Accuracy) property of Shapley values:
$$f(x) = \phi_0 + \sum_i \phi_i = 0.35 + 0.12 + 0.28 - 0.15 = 0.60$$

</details>

---

## 14. Further Reading
- [Christoph Molnar: Interpretable Machine Learning (SHAP & LIME)](https://christophm.github.io/interpretable-ml-book/)
- [Fairlearn Documentation: Fairness Metrics & Mitigation](https://fairlearn.org/)
- [Mitchell et al.: Model Cards for Model Reporting](https://arxiv.org/abs/1810.03993)

---
**Navigation:** [Previous: Monitoring & Drift](./01-monitoring-and-drift.md) | [Module Index](./README.md) | [Next: —](./README.md)

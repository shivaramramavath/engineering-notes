# Naive Bayes

> **Summary:** A fast, probabilistic generative classifier that applies Bayes' theorem under the "naive" assumption that all input features are conditionally independent given the class label.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Beginner |
| **Prerequisites** | [k-Nearest Neighbors (kNN)](./02-knn.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–25 min |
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
Naive Bayes is a family of **generative** probabilistic classifiers based on Bayes' Theorem:

$$P(y \mid \mathbf{x}) = \frac{P(y) \prod_{j=1}^{d} P(x_j \mid y)}{P(\mathbf{x})}$$

Because the denominator $P(\mathbf{x})$ is constant across all classes $y$, prediction selects the class maximizing the numerator:
$$\hat{y} = \arg\max_y \left[ \ln P(y) + \sum_{j=1}^d \ln P(x_j \mid y) \right]$$

---

## 2. Why It Exists
Estimating the full joint distribution $P(x_1, x_2, \dots, x_d \mid y)$ requires an exponential number of parameters (e.g., $2^d - 1$ for $d$ binary features), which is intractable for text or high-dimensional data. By assuming conditional independence ($P(\mathbf{x} \mid y) = \prod_j P(x_j \mid y)$), Naive Bayes reduces parameter estimation from $O(2^d)$ to $O(d)$, enabling ultra-fast training on small or massive datasets.

---

## 3. Intuition & Analogy
Imagine a doctor diagnosing whether a patient has the flu based on fever, cough, and fatigue. Even though fever and fatigue are actually correlated in reality, the doctor scores each symptom independently ("if flu, how likely is fever? how likely is cough?") and multiplies the evidence with the baseline flu rate. Even with that simplification, the final ranking of diseases is often remarkably accurate.

---

## 4. How It Works

```mermaid
flowchart LR
    A["Training Data (X, y)"] --> B["Estimate Class Priors P(y)"]
    A --> C["Estimate Feature Likelihoods P(x_j | y) with Smoothing"]
    B --> D["Sum Log-Prior + Log-Likelihoods for Query x"]
    C --> D
    D --> E["Pick argmax_y Posterior Score"]
```

### Step-by-Step Mechanics
1. **Compute Priors:** $P(y = c) = \frac{N_c}{N}$ (frequency of each class).
2. **Compute Likelihoods $P(x_j \mid y)$** depending on the variant:
   - **Multinomial NB (word counts/TF-IDF):**
     $$P(w_j \mid c) = \frac{\text{count}(w_j, c) + \alpha}{\sum_{v=1}^V \text{count}(w_v, c) + \alpha V}$$
     where $\alpha = 1$ is **Laplace smoothing** and $V$ is vocabulary size.
   - **Bernoulli NB (binary word presence $0/1$):** Models presence and absence explicitly.
   - **Gaussian NB (continuous features):** Assumes $x_j \mid y=c \sim \mathcal{N}(\mu_{jc}, \sigma_{jc}^2)$.
3. **Log-Space Inference:** Sum $\ln P(y) + \sum_j \ln P(x_j \mid y)$ to prevent floating-point underflow from multiplying many small probabilities.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Prior $P(y)$** | Baseline probability of class $y$ before observing features. |
| **Likelihood $P(\mathbf{x} \mid y)$** | Probability of observing features $\mathbf{x}$ given class $y$. |
| **Posterior $P(y \mid \mathbf{x})$** | Updated probability of class $y$ after observing $\mathbf{x}$. |
| **Conditional Independence** | Assumption that $P(x_i, x_j \mid y) = P(x_i \mid y) P(x_j \mid y)$ for $i \ne j$. |
| **Laplace (Add-$\alpha$) Smoothing** | Adding $\alpha$ (typically $1$) to numerator counts and $\alpha V$ to denominator to avoid zero-probability collapse. |
| **Generative Model** | Model that learns the joint distribution $P(\mathbf{x}, y)$ (via $P(\mathbf{x}\mid y)P(y)$) rather than $P(y \mid \mathbf{x})$ directly. |

---

## 6. Worked Example / Numerical
Classify the query email **"win free"** as **Spam** or **Ham** using Multinomial Naive Bayes with Laplace smoothing ($\alpha = 1$, vocabulary $V = 4$: `{win, free, meeting, project}`).

**Training Corpus:**
- **Spam (2 docs):** `"win free win"`, `"free meeting"` $\rightarrow$ Total words $= 5$ (`win`: 2, `free`: 2, `meeting`: 1, `project`: 0)
- **Ham (2 docs):** `"meeting project"`, `"project win"` $\rightarrow$ Total words $= 4$ (`win`: 1, `free`: 0, `meeting`: 1, `project`: 2)
- **Priors:** $P(\text{Spam}) = 2/4 = 0.5$, $P(\text{Ham}) = 2/4 = 0.5$.

1. **Compute Smoothed Likelihoods ($\text{denom} = N_c + \alpha V$):**
   - For Spam ($5 + 4 = 9$):
     - $P(\text{win} \mid \text{Spam}) = \frac{2 + 1}{9} = \frac{3}{9} = \frac{1}{3}$
     - $P(\text{free} \mid \text{Spam}) = \frac{2 + 1}{9} = \frac{3}{9} = \frac{1}{3}$
   - For Ham ($4 + 4 = 8$):
     - $P(\text{win} \mid \text{Ham}) = \frac{1 + 1}{8} = \frac{2}{8} = \frac{1}{4}$
     - $P(\text{free} \mid \text{Ham}) = \frac{0 + 1}{8} = \frac{1}{8}$ *(Notice Laplace smoothing prevents $0$!)*

2. **Compute Unnormalized Posteriors for `"win free"`:**
   - $\text{Score}(\text{Spam}) = 0.5 \times \frac{1}{3} \times \frac{1}{3} = \frac{1}{18} \approx 0.0556$
   - $\text{Score}(\text{Ham}) = 0.5 \times \frac{1}{4} \times \frac{1}{8} = \frac{1}{64} \approx 0.0156$

3. **Normalize & Predict:**
   $$P(\text{Spam} \mid \text{"win free"}) = \frac{0.0556}{0.0556 + 0.0156} \approx 0.7805$$
   Predict **Spam**.

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Single-pass $O(nd)$ training and $O(Kd)$ inference—among the fastest classifiers available.
  - Works well with very high-dimensional sparse data (text) and small sample sizes.
  - Naturally handles multiclass problems and missing features (simply omit the missing feature from the product).
- **Disadvantages:**
  - **Poorly calibrated probabilities:** Because correlated features get double-counted, predicted probabilities are pushed toward $0$ or $1$ even when ranking is accurate.
  - Cannot learn feature interactions (e.g., `"not"` + `"good"`).
- **Trade-Offs:**
  - High bias (strong independence assumption) but very low variance, making it surprisingly competitive when training data is scarce.

---

## 8. Comparison Table
| Aspect | Multinomial NB | Bernoulli NB | Gaussian NB | Logistic Regression |
| :--- | :--- | :--- | :--- | :--- |
| **Input Type** | Non-negative counts / TF-IDF | Binary ($0/1$) presence | Continuous real values | Any scaled/encoded |
| **Model Type** | Generative | Generative | Generative | Discriminative |
| **Feature Independence Assumed?** | Yes | Yes | Yes | No |
| **Probability Calibration** | Poor (overconfident) | Poor (overconfident) | Moderate/Poor | Good |
| **Small-Data Performance** | Strong | Strong | Strong | Needs regularization |

---

## 9. Real-World Usage
- **Spam Filtering & Text Categorization:** Classic fast baseline for email spam detection, sentiment analysis, and topic routing.
- **Real-Time Document Tagging:** Low-latency streaming classification where training and updating counts incrementally (`partial_fit`) is required.

---

## 10. Common Misconceptions
- **"Naive Bayes assumes features are completely independent."** False. It assumes **conditional independence given the class label** ($x_1 \perp x_2 \mid y$), which is weaker than marginal independence.
- **"If features are correlated, Naive Bayes fails completely."** False. Classification accuracy only depends on which class has the highest posterior score (`argmax`), not on exact probability calibration, so Naive Bayes often still classifies accurately despite correlated features.
- **"Zero-frequency words just get ignored."** False. Without Laplace smoothing, a single unseen word multiplies the entire class probability by $0$, wiping out all other evidence.

---

## 11. Quick Revision
- Applies Bayes' theorem with the conditional independence assumption: $P(\mathbf{x}\mid y) = \prod_j P(x_j \mid y)$.
- **Laplace smoothing** ($\alpha = 1$) prevents a single unseen feature value from zeroing out the entire posterior.
- Always compute in **log space** ($\sum \ln P$) to avoid floating-point underflow.
- Three main variants: **Gaussian** (continuous), **Multinomial** (word counts), **Bernoulli** (binary presence).
- Great at classification ranking ($\arg\max$), but **poorly calibrated** probabilities when features are correlated.
- **1-Minute Spoken Interview Answer:** "Naive Bayes is a generative classifier based on Bayes' theorem that assumes all features are conditionally independent given the class label. That assumption reduces parameter estimation to $O(d)$, making training a single pass over the data and inference blazingly fast, especially for high-dimensional sparse text. In practice, we use log-probabilities to prevent numerical underflow and Laplace smoothing so unseen feature values don't zero out the entire product. Its main weakness is that correlated features cause overconfident, poorly calibrated probabilities, though the final `argmax` class prediction often remains surprisingly accurate."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is Naive Bayes called "naive"?</summary>

- **Concise Answer (2–5 sentences):** It makes the "naive" assumption that all input features are conditionally independent of one another given the class label: $P(x_1, \dots, x_d \mid y) = \prod_j P(x_j \mid y)$. In real data (like words in a sentence), features are rarely independent, yet this simplification makes computation tractable.
- **Go Deeper:** Without this assumption, estimating the joint distribution would require exponential data in $d$.
- **Likely Follow-Up:** Does Naive Bayes assume marginal independence $P(x_1, x_2) = P(x_1)P(x_2)$? *Answer:* No, only conditional independence given $y$.
- **Common Trap:** Saying it assumes features are independent of the *target* $y$ (if they were, the model couldn't learn anything!).
</details>

<details>
<summary>2. [Basic] What is Laplace smoothing, and why is it necessary in Naive Bayes?</summary>

- **Concise Answer (2–5 sentences):** If a word in a test document never appeared in training documents of class $c$, its likelihood $P(w \mid c) = 0$. Because Naive Bayes multiplies likelihoods together, that single zero wipes out the entire posterior probability for class $c$. Laplace smoothing adds a pseudocount $\alpha$ (usually $1$) to every word count and $\alpha V$ to the denominator so no probability is ever zero.
- **Go Deeper:** Higher $\alpha$ increases regularization (pulling likelihoods toward a uniform distribution $1/V$).
- **Likely Follow-Up:** What if a test document contains a word not in the training vocabulary $V$ at all? *Answer:* Out-of-vocabulary (OOV) tokens are typically ignored or mapped to an `<UNK>` token.
- **Common Trap:** Forgetting to add $\alpha V$ to the denominator, which breaks probability normalization ($\sum P \ne 1$).
</details>

<details>
<summary>3. [Basic] Why do we use log-probabilities during Naive Bayes inference?</summary>

- **Concise Answer (2–5 sentences):** Multiplying hundreds or thousands of small probabilities (e.g., $10^{-4} \times 10^{-3} \times \dots$) quickly underflows standard 64-bit floating-point precision to `0.0`. Taking logarithms converts products into sums ($\ln(ab) = \ln a + \ln b$), which are numerically stable and monotonic, preserving the `argmax` class.
- **Go Deeper:** To recover normalized probabilities from log-scores, apply the **log-sum-exp** trick before exponentiating.
- **Likely Follow-Up:** Does taking logs change the predicted class? *Answer:* No, because $\ln$ is strictly monotonically increasing.
- **Common Trap:** Claiming log-probabilities are used to make the model linear—though they *do* reveal that Multinomial/Bernoulli NB has a linear decision boundary!
</details>

<details>
<summary>4. [Intermediate] Compare Multinomial, Bernoulli, and Gaussian Naive Bayes.</summary>

- **Concise Answer (2–5 sentences):** **Multinomial NB** models feature counts (e.g., word frequencies) using a multinomial distribution and ignores words absent from the query. **Bernoulli NB** models binary presence/absence ($0$ or $1$) and explicitly penalizes the absence of characteristic words. **Gaussian NB** handles continuous features by fitting a mean $\mu_{jc}$ and variance $\sigma_{jc}^2$ per feature per class.
- **Go Deeper:** Bernoulli NB often works better on short texts (tweets, headlines), while Multinomial NB excels on longer documents.
- **Likely Follow-Up:** Can Gaussian NB handle categorical features? *Answer:* Not natively; you'd use `CategoricalNB` or mix models.
- **Common Trap:** Feeding negative standardized values into Multinomial NB, which requires non-negative inputs.
</details>

<details>
<summary>5. [Intermediate] Why are Naive Bayes probability estimates poorly calibrated?</summary>

- **Concise Answer (2–5 sentences):** When two features are strongly correlated (e.g., `"San"` and `"Francisco"`), Naive Bayes treats them as independent evidence and multiplies their likelihood ratios twice. This double-counting pushes posterior probabilities toward extreme values ($0.0001$ or $0.9999$), making the model overconfident.
- **Go Deeper:** You can fix calibration post-hoc using Platt scaling or Isotonic Regression.
- **Likely Follow-Up:** Why does classification accuracy often remain high despite bad calibration? *Answer:* As long as the overconfident score still ranks the true class highest, `argmax` is unaffected.
- **Common Trap:** Using raw Naive Bayes `predict_proba` outputs directly as true risk probabilities in decision systems.
</details>

<details>
<summary>6. [Intermediate] Compare Naive Bayes and Logistic Regression.</summary>

- **Concise Answer (2–5 sentences):** Naive Bayes is **generative** (models $P(\mathbf{x} \mid y)P(y)$) and converges faster with very small datasets ($O(\log d)$ samples), whereas Logistic Regression is **discriminative** (models $P(y \mid \mathbf{x})$ directly) and achieves lower asymptotic error on large datasets because it makes no feature-independence assumption.
- **Go Deeper:** Ng & Jordan (2001) famously showed that Naive Bayes has higher asymptotic bias but lower variance, often beating Logistic Regression when $n$ is small, while Logistic Regression wins as $n$ grows.
- **Likely Follow-Up:** Are their decision boundaries shaped differently? *Answer:* Multinomial/Bernoulli NB actually has a **linear** decision boundary in log-space, just like Logistic Regression.
- **Common Trap:** Claiming Logistic Regression always outperforms Naive Bayes regardless of dataset size.
</details>

<details>
<summary>7. [Intermediate] How does Naive Bayes handle missing values at training or inference time?</summary>

- **Concise Answer (2–5 sentences):** At training time, each likelihood $P(x_j \mid y)$ is estimated independently from the non-missing values of feature $j$. At inference time, if feature $j$ is missing for a query, you simply marginalize it out by omitting $P(x_j \mid y)$ from the product—no imputation is strictly needed.
- **Go Deeper:** This assumes data is Missing Completely at Random (MCAR) or Missing at Random (MAR).
- **Likely Follow-Up:** Why can't Logistic Regression do this as easily? *Answer:* Logistic Regression multiplies a weight vector by a full feature vector $\mathbf{x}$; missing entries require imputation or indicator features.
- **Common Trap:** Assuming you must drop the entire row if one feature is missing in Naive Bayes.
</details>

<details>
<summary>8. [Advanced] Show why Gaussian Naive Bayes can produce a quadratic decision boundary, whereas Multinomial Naive Bayes produces a linear one.</summary>

- **Concise Answer (2–5 sentences):** In Multinomial NB, the log-posterior is $\ln P(y) + \sum_j x_j \ln P(w_j \mid y)$, which is purely linear in the feature counts $x_j$, yielding a linear hyperplane boundary. In Gaussian NB, the log-likelihood contains $-\frac{(x_j - \mu_{jc})^2}{2\sigma_{jc}^2}$. If class variances $\sigma_{jc}^2$ differ between classes, the $x_j^2$ terms do not cancel when subtracting class log-posteriors, creating a **quadratic** decision boundary.
- **Go Deeper:** If we constrain $\sigma_{jc}^2 = \sigma_j^2$ (shared variance across classes), the $x_j^2$ terms cancel and Gaussian NB becomes linear.
- **Likely Follow-Up:** What is the analogous relationship between LDA and QDA? *Answer:* Shared covariance gives linear LDA; class-specific covariance gives quadratic QDA.
- **Common Trap:** Assuming all Naive Bayes variants have linear decision boundaries.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** In a binary Naive Bayes classifier, $P(y=1) = 0.2$, $P(y=0) = 0.8$. For a query with feature $x$, $P(x \mid y=1) = 0.6$ and $P(x \mid y=0) = 0.1$. Compute $P(y=1 \mid x)$.
- **Solution:**
  - Numerator for $y=1$: $0.2 \times 0.6 = 0.12$.
  - Numerator for $y=0$: $0.8 \times 0.1 = 0.08$.
  - $P(y=1 \mid x) = \frac{0.12}{0.12 + 0.08} = \frac{0.12}{0.20} = 0.60$.

**Problem 2:** A vocabulary has $V = 1{,}000$ words. In class Spam, total word count is $2{,}000$ and the word `"urgent"` appears $0$ times. With $\alpha = 1$, what is $P(\text{"urgent"} \mid \text{Spam})$?
- **Solution:** $\frac{0 + 1}{2000 + 1000} = \frac{1}{3000} \approx 0.000333$.

---

## 14. Further Reading
- [Scikit-Learn Naive Bayes Documentation](https://scikit-learn.org/stable/modules/naive_bayes.html)
- [Stanford NLP (Jurafsky & Martin) — Chapter 4: Naive Bayes and Sentiment Classification](https://web.stanford.edu/~jurafsky/slp3/)
- [Ng & Jordan (2001) — On Discriminative vs. Generative Classifiers](https://ai.stanford.edu/~ang/papers/nips01-discriminativegenerative.pdf)

---
**Navigation:** [Previous: k-Nearest Neighbors (kNN)](./02-knn.md) | [Module Index](./README.md) | [Next: Support Vector Machines (SVM)](./04-svm.md)

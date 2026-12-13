# Logistic Regression

> **Summary:** A linear classification algorithm that models the probability of a binary (or multiclass) outcome by passing a linear combination of features through the logistic sigmoid (or softmax) function and minimizing cross-entropy loss.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Beginner |
| **Prerequisites** | [Linear Regression](./00-linear-regression.md) |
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
Despite its name, Logistic Regression is a **classification** algorithm. For binary classification ($y \in \{0, 1\}$), it computes a linear score (logit) $z = \mathbf{w}^\top \mathbf{x} + b$ and maps it to a calibrated probability $\hat{p} \in (0, 1)$ using the **sigmoid** function:

```text
p_hat = sigma(z) = 1 / (1 + exp(-z))
```

A class label is assigned by comparing $\hat{p}$ against a decision threshold $\tau$ (commonly $0.5$, or tuned for precision/recall).

---

## 2. Why It Exists
Using Linear Regression directly for classification fails because:
1. Outputs $\mathbf{w}^\top \mathbf{x} + b$ are unbounded $(-\infty, +\infty)$ rather than valid probabilities in $[0, 1]$.
2. Extreme correct predictions skew the decision boundary under MSE loss.

Logistic Regression solves both by squashing logits into $(0, 1)$ and optimizing **Binary Cross-Entropy (Log Loss)**, which is convex and heavily penalizes confident wrong predictions.

---

## 3. Intuition & Analogy
Think of a dimmer switch with a smooth S-curve response. Far to the left (very negative score), the light is essentially off ($p \approx 0$); far to the right (very positive score), the light is fully on ($p \approx 1$). Around the middle ($z = 0$), the probability is $0.5$ and changes fastest with small changes in input—this $z = 0$ line is the **linear decision boundary**.

---

## 4. How It Works

```mermaid
flowchart LR
    A["Input x"] --> B["Linear Score z = w^T x + b"]
    B --> C["Sigmoid p = 1 / (1 + e^-z)"]
    C --> D["Log Loss = -y log(p) - (1-y) log(1-p)"]
    D --> E["Gradient Update w := w - lr * (p - y) x"]
    C --> F{"p >= threshold?"}
    F -- "Yes" --> G["Predict Class 1"]
    F -- "No" --> H["Predict Class 0"]
```

### Step-by-Step Mechanics
1. **Log-Odds (Logit) Linearity:** Logistic Regression assumes the log-odds of the positive class is linear in $\mathbf{x}$:
   $$\ln\left(\frac{p}{1 - p}\right) = \mathbf{w}^\top \mathbf{x} + b$$
2. **Probability Mapping:** Solving for $p$ gives $\hat{p} = \sigma(z) = \frac{1}{1 + e^{-z}}$.
3. **Loss Function (Binary Cross-Entropy / Log Loss):** Derived from Maximum Likelihood Estimation of a Bernoulli target:
   $$J(\mathbf{w}, b) = -\frac{1}{n} \sum_{i=1}^n \left[ y_i \ln(\hat{p}_i) + (1 - y_i)\ln(1 - \hat{p}_i) \right]$$
4. **Optimization:** Unlike Linear Regression, there is **no closed-form solution**. However, $J(\mathbf{w}, b)$ is strictly convex, so Gradient Descent, L-BFGS, or Newton-Raphson converges to the global minimum. The gradient has the clean form $\nabla_{\mathbf{w}} J = \frac{1}{n}\mathbf{X}^\top(\hat{\mathbf{p}} - \mathbf{y})$.
5. **Multiclass Extension:** Replace sigmoid with **Softmax** ($\text{softmax}(z_k) = \frac{e^{z_k}}{\sum_j e^{z_j}}$) and minimize Categorical Cross-Entropy (Multinomial Logistic Regression), or use One-vs-Rest (OvR).

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Sigmoid ($\sigma(z)$)** | Smooth S-shaped function $\frac{1}{1 + e^{-z}}$ mapping $(-\infty, \infty)$ to $(0, 1)$. |
| **Logit (Log-Odds)** | Natural logarithm of the odds: $\ln\left(\frac{p}{1-p}\right) = \mathbf{w}^\top \mathbf{x} + b$. |
| **Odds Ratio** | $e^{w_j}$; multiplicative change in odds for a 1-unit increase in feature $x_j$. |
| **Binary Cross-Entropy (Log Loss)** | Convex classification loss $-\left[y\ln\hat{p} + (1-y)\ln(1-\hat{p})\right]$. |
| **Decision Boundary** | Hyperplane $\mathbf{w}^\top \mathbf{x} + b = 0$ (when threshold $= 0.5$) separating classes. |
| **Softmax** | Multiclass generalization of sigmoid producing a probability distribution over $K$ classes. |

---

## 6. Worked Example / Numerical
Suppose a trained logistic regression model has $b = 0.5$, $w_1 = 1.2$, $w_2 = -0.8$. Evaluate an input $\mathbf{x} = (2, 1)$ with threshold $\tau = 0.5$.

1. **Compute Logit $z$:**
   $$z = 0.5 + 1.2(2) + (-0.8)(1) = 0.5 + 2.4 - 0.8 = 2.1$$

2. **Apply Sigmoid:**
   $$\hat{p} = \frac{1}{1 + e^{-2.1}} \approx \frac{1}{1 + 0.1225} \approx 0.8909$$

3. **Classification Decision:**
   Since $\hat{p} = 0.8909 \ge 0.5$, predict **Class 1**.

4. **Compute Log Loss:**
   - If true label $y = 1$: $\text{Loss} = -\ln(0.8909) \approx 0.1155$ (low loss, confident & correct).
   - If true label $y = 0$: $\text{Loss} = -\ln(1 - 0.8909) = -\ln(0.1091) \approx 2.2155$ (high loss, confident & wrong).

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Outputs well-calibrated probabilities, not just hard labels.
  - Fast training and $O(d)$ inference; scales to millions of sparse features (e.g., bag-of-words).
  - Interpretable via odds ratios ($e^{w_j}$).
- **Disadvantages:**
  - Assumes a **linear decision boundary** in feature space (cannot solve XOR without feature engineering or kernels).
  - Without regularization, weights diverge to $\pm\infty$ if classes are **linearly separable**.
- **Trade-Offs:**
  - $L_2$ regularization prevents infinite weights on separable data and improves generalization; $L_1$ yields sparse models for high-dimensional data.

---

## 8. Comparison Table
| Aspect | Linear Regression | Logistic Regression | Linear SVM |
| :--- | :--- | :--- | :--- |
| **Task** | Regression | Classification | Classification |
| **Output** | Unbounded $\hat{y} \in \mathbb{R}$ | Probability $\hat{p} \in (0, 1)$ | Margin score $f(\mathbf{x}) \in \mathbb{R}$ |
| **Loss Function** | MSE | Binary Cross-Entropy (Log Loss) | Hinge Loss |
| **Closed-Form Solution** | Yes (Normal Equation) | No (iterative optimization) | No (QP / SGD) |
| **Sensitivity to Outliers** | High | Moderate (bounded gradient) | Low (only support vectors matter) |

---

## 9. Real-World Usage
- **Click-Through Rate (CTR) Prediction:** Predicting ad click probability at web scale over sparse high-dimensional categorical features.
- **Credit Scoring & Risk Modeling:** Regulated finance applications where probability calibration and feature interpretability (log-odds) are legally required.
- **Medical Diagnosis & Baseline NLP:** Disease risk estimation and TF-IDF text classification baselines.

---

## 10. Common Misconceptions
- **"Logistic Regression is a regression algorithm."** False. It predicts class probabilities and is used for classification.
- **"The decision boundary is curved because sigmoid is an S-curve."** False. The decision boundary $\sigma(\mathbf{w}^\top \mathbf{x} + b) = \tau$ simplifies to $\mathbf{w}^\top \mathbf{x} + b = \ln\frac{\tau}{1-\tau}$, which is still a **hyperplane** (linear).
- **"You can use MSE loss with sigmoid."** You *can*, but it makes the loss surface **non-convex** with flat gradients (vanishing gradient) when predictions are confidently wrong. Cross-entropy is convex and keeps gradients strong.

---

## 11. Quick Revision
- Maps linear logit $z = \mathbf{w}^\top \mathbf{x} + b$ through sigmoid $\sigma(z) = \frac{1}{1+e^{-z}}$ to get $\hat{p} \in (0, 1)$.
- Minimizes Binary Cross-Entropy (Log Loss), which is convex in $\mathbf{w}, b$.
- No closed-form solution; solved via Gradient Descent, L-BFGS, or Newton's method.
- Decision boundary is always **linear** in the input features.
- Requires regularization ($L_2$/$L_1$) especially when data is linearly separable, otherwise weights grow without bound.
- Feature scaling is important for convergence speed and fair regularization.
- **1-Minute Spoken Interview Answer:** "Logistic regression is a linear classifier that estimates class probabilities by passing a linear combination of features through the sigmoid function. It is trained by minimizing binary cross-entropy loss—which comes from maximum likelihood estimation under a Bernoulli model—using iterative optimizers like L-BFGS or gradient descent because there is no closed-form solution. Its decision boundary is a hyperplane, it produces well-calibrated probabilities, and each weight represents the change in log-odds per unit change in that feature. We typically add $L_2$ or $L_1$ regularization to prevent weights from diverging on linearly separable data."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is it called Logistic "Regression" if it is used for classification?</summary>

- **Concise Answer (2–5 sentences):** It performs regression on the **log-odds** (a continuous value in $(-\infty, +\infty)$) and maps that continuous output to a probability in $(0, 1)$ via the logistic (sigmoid) function. Thresholding that probability turns it into a classifier.
- **Go Deeper:** In statistics, it is a Generalized Linear Model (GLM) with a Bernoulli response distribution and a logit link function.
- **Likely Follow-Up:** What is the link function in linear regression? *Answer:* The identity link.
- **Common Trap:** Saying it's just a historical naming mistake without mentioning log-odds or probability regression.
</details>

<details>
<summary>2. [Basic] Why don't we use MSE as the loss function for Logistic Regression?</summary>

- **Concise Answer (2–5 sentences):** Pairing sigmoid with MSE creates a **non-convex** loss surface with local minima, making optimization unreliable. Additionally, when $\hat{p}$ is near $0$ or $1$ and wrong, the sigmoid derivative $\hat{p}(1-\hat{p})$ approaches $0$, causing gradients to vanish and learning to stall.
- **Go Deeper:** With Binary Cross-Entropy, the $\hat{p}(1-\hat{p})$ factor cancels out during differentiation, leaving the clean, convex gradient $(\hat{p} - y)\mathbf{x}$.
- **Likely Follow-Up:** Does cross-entropy guarantee a unique global minimum? *Answer:* Yes, it is convex (and strictly convex with $L_2$ regularization).
- **Common Trap:** Only saying "MSE is for regression" instead of explaining non-convexity and vanishing gradients.
</details>

<details>
<summary>3. [Basic] How do you interpret the weights in Logistic Regression?</summary>

- **Concise Answer (2–5 sentences):** A weight $w_j$ represents the change in **log-odds** of the positive class for a 1-unit increase in $x_j$, holding other features constant. Equivalently, $e^{w_j}$ is the **odds ratio**—the multiplicative factor by which the odds change.
- **Go Deeper:** Unlike linear regression, a 1-unit increase in $x_j$ does *not* cause a constant additive change in probability $\hat{p}$, because the sigmoid curve is non-linear.
- **Likely Follow-Up:** If $w_1 = 0.693$, what happens to the odds when $x_1$ increases by 1? *Answer:* $e^{0.693} \approx 2$, so the odds double.
- **Common Trap:** Saying "$w_j$ is the change in probability per unit change in $x_j$."
</details>

<details>
<summary>4. [Intermediate] What happens to unregularized Logistic Regression if the training data is linearly separable?</summary>

- **Concise Answer (2–5 sentences):** The weights $\|\mathbf{w}\|$ will diverge toward infinity. Because a separating hyperplane achieves $y_i (\mathbf{w}^\top \mathbf{x}_i + b) > 0$ for all points, scaling $\mathbf{w}$ up pushes $\hat{p}$ closer to $1$ (or $0$) and drives cross-entropy loss asymptotically toward $0$.
- **Go Deeper:** Adding $L_2$ or $L_1$ regularization penalizes large weights, bounding $\|\mathbf{w}\|$ and yielding a unique finite solution.
- **Likely Follow-Up:** Does this happen in Linear SVM too? *Answer:* No, hard-margin SVM maximizes the geometric margin, which uniquely fixes $\|\mathbf{w}\|$.
- **Common Trap:** Thinking linearly separable data makes Logistic Regression converge faster and cleaner without regularization.
</details>

<details>
<summary>5. [Intermediate] How does Logistic Regression handle multiclass classification?</summary>

- **Concise Answer (2–5 sentences):** There are two main ways: **One-vs-Rest (OvR)**, which trains $K$ independent binary classifiers (class $k$ vs. all others), and **Multinomial (Softmax) Regression**, which learns $K$ weight vectors jointly and normalizes scores via $\text{softmax}(z_k) = \frac{e^{z_k}}{\sum_j e^{z_j}}$ under Categorical Cross-Entropy loss.
- **Go Deeper:** Softmax is preferred when classes are mutually exclusive because predicted probabilities sum to 1 cleanly without post-hoc normalization.
- **Likely Follow-Up:** What is the relationship between Softmax for $K=2$ and Sigmoid? *Answer:* They are mathematically equivalent (Sigmoid is Softmax with one class score fixed to 0).
- **Common Trap:** Saying Logistic Regression is strictly binary and cannot do multiclass.
</details>

<details>
<summary>6. [Intermediate] How do you handle class imbalance in Logistic Regression?</summary>

- **Concise Answer (2–5 sentences):** You can apply **class weights** (e.g., `class_weight='balanced'`), which scales the cross-entropy loss of minority-class samples higher, or keep standard training and **tune the decision threshold** $\tau$ using Precision-Recall or ROC curves. Note that class weighting shifts predicted probabilities upward, requiring recalibration if true probabilities are needed.
- **Go Deeper:** Under-sampling or SMOTE can also be used, but threshold tuning preserves true calibrated probabilities while optimizing F1 or business cost.
- **Likely Follow-Up:** Does class imbalance affect the slope $\mathbf{w}$ or mostly the intercept $b$? *Answer:* Under a true logistic model, imbalance mainly shifts the intercept $b$ by $\ln\frac{\pi_{\text{sample}}}{\pi_{\text{true}}}$.
- **Common Trap:** Changing class weights and still assuming the output $\hat{p}$ is a true real-world probability.
</details>

<details>
<summary>7. [Advanced] Derive the gradient of Binary Cross-Entropy with respect to $w_j$.</summary>

- **Concise Answer (2–5 sentences):** For a single sample, $\mathcal{L} = -y\ln\hat{p} - (1-y)\ln(1-\hat{p})$ where $\hat{p} = \sigma(z)$ and $z = \mathbf{w}^\top \mathbf{x} + b$. By the chain rule, $\frac{\partial \mathcal{L}}{\partial \hat{p}} = \frac{\hat{p}-y}{\hat{p}(1-\hat{p})}$ and $\frac{\partial \hat{p}}{\partial z} = \hat{p}(1-\hat{p})$. Multiplying them cancels the denominator, giving $\frac{\partial \mathcal{L}}{\partial z} = \hat{p} - y$, so $\frac{\partial \mathcal{L}}{\partial w_j} = (\hat{p} - y)x_j$.
- **Go Deeper:** Notice this has the exact same form as the Linear Regression gradient $(\hat{y} - y)x_j$, except $\hat{p}$ is passed through $\sigma(z)$.
- **Likely Follow-Up:** Why is this cancellation numerically helpful? *Answer:* It prevents division by zero when $\hat{p}$ saturates near $0$ or $1$.
- **Common Trap:** Forgetting the chain rule factor $\sigma(z)(1-\sigma(z))$ or miscomputing the sign.
</details>

<details>
<summary>8. [Advanced] Compare Logistic Regression and Linear Discriminant Analysis (LDA) for classification.</summary>

- **Concise Answer (2–5 sentences):** Both produce linear decision boundaries, but Logistic Regression is **discriminative** (models $P(y \mid \mathbf{x})$ directly with no assumptions on $P(\mathbf{x} \mid y)$), whereas LDA is **generative** (assumes $\mathbf{x} \mid y$ is multivariate Gaussian with shared covariance $\Sigma$). When Gaussian assumptions hold, LDA is more sample-efficient; when they don't (e.g., skewed or binary features), Logistic Regression is more robust.
- **Go Deeper:** LDA can also fail less awkwardly on perfectly separable data because the Gaussian covariance estimate keeps parameters finite.
- **Likely Follow-Up:** When would QDA be better than both? *Answer:* When each class has a significantly different covariance matrix, requiring a quadratic boundary.
- **Common Trap:** Thinking Logistic Regression assumes Gaussian features.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A logistic regression model outputs logit $z = 0$. What is $\hat{p}$, and what are the odds?
- **Solution:** $\hat{p} = \frac{1}{1 + e^0} = 0.5$. The odds are $\frac{\hat{p}}{1-\hat{p}} = \frac{0.5}{0.5} = 1$ (1:1 odds).

**Problem 2:** If a model predicts $\hat{p} = 0.8$ for a sample whose true label is $y = 1$, what is the Binary Cross-Entropy loss?
- **Solution:** $\mathcal{L} = -\ln(0.8) \approx 0.2231$.

---

## 14. Further Reading
- [Scikit-Learn LogisticRegression Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)
- [ISLR — Chapter 4: Classification (Logistic Regression)](https://www.statlearning.com/)
- [Stanford CS229 — Generalized Linear Models & Logistic Regression](https://cs229.stanford.edu/main_notes.pdf)

---
**Navigation:** [Previous: Linear Regression](./00-linear-regression.md) | [Module Index](./README.md) | [Next: k-Nearest Neighbors (kNN)](./02-knn.md)

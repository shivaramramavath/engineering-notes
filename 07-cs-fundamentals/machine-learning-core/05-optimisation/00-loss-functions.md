# Loss Functions

> **Summary:** A loss function maps a model's prediction and the true target to a scalar non-negative penalty that quantifies prediction error and guides parameter updates during training.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Beginner |
| **Prerequisites** | [ML Foundations](../00-foundations/README.md), [Supervised Algorithms](../02-supervised-algorithms/README.md) |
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

A **loss function** (also called an **error function** or **criterion** per sample) is a mathematical function $\mathcal{L}(y, \hat{y})$ that measures how far a model's predicted output $\hat{y}$ is from the ground-truth target $y$.

When aggregated over an entire dataset or mini-batch (plus any regularisation penalty), it forms the **cost function** (or **objective function**) $J(\theta)$:

```text
J(theta) = (1 / N) * sum_{i=1..N} L(y_i, y_hat_i) + Regularisation(theta)
```

Training a parametric ML model means finding parameters $\theta^*$ that minimise $J(\theta)$.

---

## 2. Why It Exists

1. **Differentiable Proxy for Task Goals:** Evaluation metrics like 0-1 classification accuracy or F1-score are non-differentiable step functions with zero gradients almost everywhere. Loss functions (such as cross-entropy) provide smooth, differentiable surrogates so gradient-based optimisers can improve parameters.
2. **Encodes Error Asymmetry & Outlier Sensitivity:** Choosing MSE vs. MAE vs. Huber tells the model whether large errors should be penalised quadratically or linearly.
3. **Probabilistic Grounding:** Many standard loss functions arise directly from **Maximum Likelihood Estimation (MLE)**—minimising MSE corresponds to MLE under Gaussian noise; minimising Cross-Entropy corresponds to MLE under Bernoulli or Categorical distributions.

---

## 3. Intuition & Analogy

Imagine tuning a bow and arrow at an archery target:
- **Loss function** is the scoring rule you use during practice.
- **MAE (L1)** scores every centimetre off the bullseye linearly—being 10 cm off is twice as bad as 5 cm off.
- **MSE (L2)** squares the distance—being 10 cm off is **four times** as bad as 5 cm off, so you obsessively eliminate wild misses even if it slightly hurts your average on tight shots.
- **Cross-Entropy** is like a confidence-weighted bet: if you say "I am 99% sure it will rain" and it stays sunny, you pay a huge logarithmic penalty; if you say "60% sure" and you are wrong, the penalty is much smaller.

---

## 4. How It Works

```mermaid
flowchart LR
    X["Input Features x"] --> M["Model f(x; theta)"]
    M --> Yhat["Prediction y_hat"]
    Y["True Target y"] --> L["Loss Function L(y, y_hat)"]
    Yhat --> L
    L --> J["Mean Cost J(theta) over Batch"]
    J --> G["Gradient dJ/dtheta"]
    G --> U["Optimiser Updates theta"]
```

### Core Loss Formulas

**Regression:**
- **Mean Squared Error (MSE / L2 Loss):** $\mathcal{L}_{\text{MSE}} = \frac{1}{N}\sum_{i=1}^{N}(y_i - \hat{y}_i)^2$
- **Mean Absolute Error (MAE / L1 Loss):** $\mathcal{L}_{\text{MAE}} = \frac{1}{N}\sum_{i=1}^{N}|y_i - \hat{y}_i|$
- **Huber Loss (Smooth L1):** Quadratic for $|e| \le \delta$, linear for $|e| > \delta$:
  ```text
  L_delta(e) = 0.5 * e^2                if |e| <= delta
             = delta * (|e| - 0.5*delta) if |e| > delta
  where e = y - y_hat
  ```

**Classification:**
- **Binary Cross-Entropy (BCE / Log Loss):**
  ```text
  L_BCE = -( y * log(p) + (1 - y) * log(1 - p) ),   p = sigmoid(z)
  ```
- **Categorical Cross-Entropy (CCE):** For $C$ classes with one-hot target $y_c \in \{0,1\}$ and softmax probabilities $p_c$:
  ```text
  L_CCE = - sum_{c=1..C} y_c * log(p_c)
  ```
- **Hinge Loss (SVM):** For $y \in \{-1, +1\}$ and raw margin score $z$:
  ```text
  L_hinge = max(0, 1 - y * z)
  ```
- **Focal Loss:** Down-weights easy, high-confidence examples to focus on hard/minority samples:
  ```text
  L_focal = - alpha_t * (1 - p_t)^gamma * log(p_t)
  ```

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Loss Function** | Per-example scalar error $\mathcal{L}(y_i, \hat{y}_i)$ measuring prediction discrepancy. |
| **Cost / Objective Function** | Dataset-wide or batch-wide average loss plus any regularisation term, $J(\theta)$. |
| **Surrogate Loss** | Smooth, differentiable loss (e.g., cross-entropy, hinge) used in place of non-differentiable 0-1 loss. |
| **Log-Loss (Cross-Entropy)** | Negative log-likelihood of the true class under the predicted probability distribution. |
| **Convexity** | Property where every local minimum is a global minimum (e.g., MSE for linear regression, BCE for logistic regression). |
| **Logits** | Raw, unnormalised model scores $z$ before applying sigmoid or softmax. |
| **Focal Loss** | Modulated cross-entropy with $(1-p_t)^\gamma$ factor for severe class imbalance. |

---

## 6. Worked Example / Numerical

Suppose a binary classifier outputs logits $z$ and predicted probabilities $p = \sigma(z)$ for 3 samples:

| Sample | True Label $y$ | Predicted Probability $p$ | $\mathcal{L}_{\text{BCE}}$ |
| :---: | :---: | :---: | :---: |
| 1 | $1$ | $0.90$ | $-\ln(0.90) \approx 0.1054$ |
| 2 | $0$ | $0.20$ | $-\ln(1 - 0.20) = -\ln(0.80) \approx 0.2231$ |
| 3 | $1$ | $0.10$ | $-\ln(0.10) \approx 2.3026$ |

**Step-by-step cost calculation:**
1. Sample 1 (confident & right): $-\ln(0.90) = 0.1054$.
2. Sample 2 (confident & right): $-\ln(0.80) = 0.2231$.
3. Sample 3 (confident & wrong): $-\ln(0.10) = 2.3026$ — notice this single confident mistake dominates the batch!
4. **Mean BCE Cost:**
   ```text
   J = (0.1054 + 0.2231 + 2.3026) / 3 = 2.6311 / 3 = 0.8770
   ```

**Regression comparison on an outlier:**
Suppose errors $e = y - \hat{y}$ are $[1, 1, 10]$:
- **MSE:** $(1^2 + 1^2 + 10^2)/3 = 102/3 = 34.0$ (the outlier contributes $100/102 \approx 98\%$ of the loss).
- **MAE:** $(1 + 1 + 10)/3 = 12/3 = 4.0$ (outlier contributes $10/12 \approx 83\%$, and its gradient magnitude is constant $\pm 1$, not $2 \times 10 = 20$).

---

## 7. Advantages, Disadvantages & Trade-Offs

- **MSE:**
  - *Pros:* Smooth everywhere; closed-form solution for linear regression; strongly penalises large errors.
  - *Cons:* Sensitive to outliers; gradient grows linearly with error, which can cause exploding gradients on noisy targets.
- **MAE:**
  - *Pros:* Robust to outliers (gradient magnitude is constant $\pm 1$ regardless of error size).
  - *Cons:* Non-differentiable at $e = 0$; constant gradient size even near the minimum causes oscillation unless learning rate is decayed.
- **Huber Loss:**
  - *Pros:* Combines smooth quadratic behaviour near zero with linear robustness to outliers.
  - *Cons:* Introduces an extra hyperparameter $\delta$ that must be tuned.
- **Cross-Entropy vs. MSE for Classification:**
  - *Pros (CE):* Gradient with sigmoid/softmax simplifies to $(p - y)$, avoiding vanishing gradients when predictions are confidently wrong.
  - *Cons (MSE on sigmoid):* Gradient includes $\sigma'(z) = p(1-p)$, which approaches $0$ when $p \to 0$ or $p \to 1$, stalling learning even on completely wrong predictions.

---

## 8. Comparison Table

| Loss Function | Task | Differentiable Everywhere? | Outlier Sensitivity | Probabilistic Interpretation |
| :--- | :--- | :---: | :---: | :--- |
| **MSE (L2)** | Regression | Yes | High (quadratic) | Gaussian noise MLE |
| **MAE (L1)** | Regression | No (at $0$) | Low (linear) | Laplace noise MLE |
| **Huber** | Regression | Yes | Medium (tunable $\delta$) | Hybrid Gaussian/Laplace |
| **Binary Cross-Entropy** | Binary Classification | Yes | High for confident errors | Bernoulli MLE |
| **Categorical Cross-Entropy** | Multi-class Classification | Yes | High for confident errors | Categorical MLE |
| **Hinge Loss** | Margin Classification (SVM) | No (at $yz=1$) | Low beyond margin | None (max-margin) |

---

## 9. Real-World Usage

- **Tabular & Demand Forecasting:** Huber or Quantile (Pinball) loss when outliers (e.g., holiday spikes) exist or asymmetric under/over-prediction costs matter.
- **Computer Vision & NLP Classification:** Cross-Entropy (often with **label smoothing**, e.g., $0.9$ instead of $1.0$ to prevent overconfidence and improve calibration).
- **Object Detection (RetinaNet):** **Focal Loss** to handle 1,000:1 background-to-foreground anchor imbalance.
- **Metric Learning & Retrieval:** **Triplet Loss** or **InfoNCE / Contrastive Loss** to pull positive pairs together and push negatives apart in embedding space.

---

## 10. Common Misconceptions

1. **"Loss function and evaluation metric are the same thing."**
   - *Correction:* You train with a differentiable loss (e.g., Cross-Entropy) and evaluate business performance with a metric (e.g., Precision@K, ROC-AUC, F1).
2. **"MSE is fine for logistic regression / binary classification."**
   - *Correction:* MSE paired with a sigmoid output creates a **non-convex** loss surface with flat plateaus where $\sigma'(z) \approx 0$, slowing or stalling gradient descent.
3. **"Lower training loss always means a better model."**
   - *Correction:* Overfitting drives training loss toward zero while validation loss rises.
4. **"Cross-entropy requires hard 0/1 labels."**
   - *Correction:* Cross-entropy works seamlessly with soft probability targets (e.g., label smoothing or knowledge distillation).

---

## 11. Quick Revision

- A loss function measures per-sample error; the cost function averages loss over the batch/dataset (plus regularisation).
- **MSE** = Gaussian MLE, smooth, outlier-sensitive; **MAE** = Laplace MLE, outlier-robust, non-smooth at 0; **Huber** bridges both.
- **Cross-Entropy** = Bernoulli/Categorical MLE; pairs with sigmoid/softmax so gradients equal $(p - y)$ and never saturate on confident mistakes.
- **Hinge loss** enforces a margin ($yz \ge 1$) and ignores correctly classified points beyond the margin.
- **Focal loss** adds $(1 - p_t)^\gamma$ to down-weight easy examples under heavy class imbalance.
- **1-Minute Spoken Interview Answer:** *"A loss function quantifies how wrong a model's prediction is compared to the ground truth and provides the differentiable gradient signal for optimisation. For regression, we use MSE when large errors are unacceptable and data is clean, MAE when outliers are present, or Huber loss to get the best of both. For classification, we use Cross-Entropy rather than MSE because it aligns with maximum likelihood for probabilities and its gradient simplifies cleanly to prediction minus target, avoiding sigmoid saturation when the model is confidently wrong."*

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a loss function, a cost function, and an evaluation metric?</summary>

- **Concise Answer (2–5 sentences):** A loss function measures the error on a single training example, whereas a cost function is the aggregate objective (typically average loss plus regularisation) minimised over a batch or dataset. An evaluation metric measures domain performance on validation/test data and does not need to be differentiable. During training, optimisers differentiate the cost function, while practitioners track evaluation metrics to select models.
- **Go Deeper:** For example, accuracy and F1-score are step functions of predicted probabilities, so their gradients are zero almost everywhere; Cross-Entropy acts as a smooth surrogate loss.
- **Likely Follow-Up:** *Can you use an evaluation metric directly as a loss?* Only if it is differentiable (e.g., RMSE/MAE in regression); otherwise you need a smooth surrogate.
- **Common Trap:** Using the terms interchangeably without noting differentiability requirements.
</details>

<details>
<summary>2. [Basic] Why do we use Cross-Entropy instead of MSE for classification with sigmoid/softmax?</summary>

- **Concise Answer (2–5 sentences):** Cross-Entropy arises from Maximum Likelihood Estimation for Bernoulli/Categorical distributions and yields a convex objective for logistic regression. Crucially, its gradient with respect to logits $z$ is simply $(p - y)$, meaning large errors produce large gradients. In contrast, MSE with sigmoid produces a non-convex surface and multiplies the error by $\sigma'(z) = p(1-p)$, which vanishes when the model is confidently wrong.
- **Go Deeper:** If $y=1$ and $p=0.001$, $\sigma'(z) \approx 0.001$, so MSE barely updates the weights, whereas Cross-Entropy has gradient $p - y = -0.999$, driving rapid correction.
- **Likely Follow-Up:** *What happens if you pass raw logits vs. probabilities to BCEWithLogitsLoss?* Passing logits allows fusing sigmoid and log into a numerically stable log-sum-exp computation, avoiding `log(0)` overflow/underflow.
- **Common Trap:** Saying "MSE doesn't work because labels are 0 and 1"—the real issue is non-convexity and vanishing gradients through $\sigma'(z)$.
</details>

<details>
<summary>3. [Basic] When would you choose MAE over MSE, and what is Huber loss?</summary>

- **Concise Answer (2–5 sentences):** Choose MAE when the target contains significant outliers, because MAE penalises errors linearly rather than quadratically, preventing extreme points from dominating the fit. Huber loss behaves quadratically like MSE for small errors ($|e| \le \delta$) and linearly like MAE for large errors ($|e| > \delta$). This gives smooth gradients near the minimum while staying robust to outliers.
- **Go Deeper:** MAE predicts the conditional **median**, whereas MSE predicts the conditional **mean**.
- **Likely Follow-Up:** *Why does MAE sometimes oscillate near convergence?* Its gradient is $\pm 1$ regardless of how close $\hat{y}$ is to $y$, so without learning-rate decay it steps past the minimum.
- **Common Trap:** Forgetting that Huber loss requires tuning the threshold $\delta$.
</details>

<details>
<summary>4. [Intermediate] How are MSE and Cross-Entropy connected to Maximum Likelihood Estimation (MLE)?</summary>

- **Concise Answer (2–5 sentences):** Under MLE, we maximise the likelihood $P(y \mid x; \theta)$, which is equivalent to minimising the negative log-likelihood $-\sum \log P(y_i \mid x_i; \theta)$. Assuming Gaussian noise $y \sim \mathcal{N}(\hat{y}, \sigma^2)$, the negative log-likelihood simplifies directly to MSE. Assuming a Bernoulli or Categorical target distribution yields Binary or Categorical Cross-Entropy.
- **Go Deeper:** Similarly, assuming Laplace-distributed noise $P(y \mid \hat{y}) \propto \exp(-|y-\hat{y}|/b)$ yields MAE loss.
- **Likely Follow-Up:** *Does changing the Gaussian variance $\sigma^2$ change the optimal weights in plain MSE?* No, $\sigma^2$ only scales the loss by a constant; it only matters if you predict heteroscedastic uncertainty $\sigma(x)$.
- **Common Trap:** Thinking loss functions are arbitrary heuristics rather than derived from distributional assumptions.
</details>

<details>
<summary>5. [Intermediate] Explain Hinge Loss and how it differs from Binary Cross-Entropy.</summary>

- **Concise Answer (2–5 sentences):** Hinge loss is $\max(0, 1 - yz)$ for $y \in \{-1, +1\}$ and raw score $z$. Once a point is correctly classified with a margin of at least $1$ ($yz \ge 1$), its loss and gradient become exactly zero. Binary Cross-Entropy, by contrast, never reaches zero for finite logits and keeps pushing probabilities toward $0$ or $1$.
- **Go Deeper:** Because points outside the margin have zero gradient in Hinge loss, SVMs depend only on **support vectors** near the decision boundary, whereas logistic regression is influenced by all points.
- **Likely Follow-Up:** *Can you get calibrated probabilities directly from Hinge loss?* No, Hinge loss outputs uncalibrated margin scores; you need Platt scaling or isotonic regression afterward.
- **Common Trap:** Mixing up label encodings ($y \in \{-1, +1\}$ for Hinge vs. $y \in \{0, 1\}$ for BCE).
</details>

<details>
<summary>6. [Intermediate] What is Focal Loss and why is it useful for imbalanced datasets?</summary>

- **Concise Answer (2–5 sentences):** Focal Loss modifies Cross-Entropy by multiplying it by a modulating factor $(1 - p_t)^\gamma$, where $p_t$ is the predicted probability of the true class and $\gamma \ge 0$ is the focusing parameter. When an example is easy and well-classified ($p_t \to 1$), $(1 - p_t)^\gamma \to 0$, sharply down-weighting its contribution to the loss. This prevents abundant easy negatives from overwhelming gradients for rare hard positives.
- **Go Deeper:** For $\gamma = 2$ and $p_t = 0.9$, $(1 - 0.9)^2 = 0.01$, reducing the loss by $100\times$ compared to standard Cross-Entropy; for a hard example with $p_t = 0.1$, $(1 - 0.1)^2 = 0.81$.
- **Likely Follow-Up:** *How does Focal Loss compare to simple class weighting ($\alpha$-balanced CE)?* Class weights balance positive/negative totals, while Focal Loss distinguishes **easy vs. hard** examples within each class.
- **Common Trap:** Setting $\gamma$ too high without tuning $\alpha$, which can destabilise early training.
</details>

<details>
<summary>7. [Intermediate] Why is it numerically unstable to compute Softmax followed by `log(p)` separately?</summary>

- **Concise Answer (2–5 sentences):** Computing $\text{softmax}(z)$ requires exponentiating logits $e^{z_i}$, which can overflow to `inf` for large logits or underflow to `0` for very negative logits, causing `log(0) = -inf` or `NaN`. Combining them into `log_softmax` using the **log-sum-exp trick** subtracts $m = \max_j z_j$ from all logits first. This guarantees the largest exponent is $e^0 = 1$, preventing overflow and underflow.
- **Go Deeper:** Mathematically, $\log \frac{e^{z_i}}{\sum_j e^{z_j}} = (z_i - m) - \log \sum_j e^{z_j - m}$.
- **Likely Follow-Up:** *In PyTorch, what does `nn.CrossEntropyLoss` expect as input?* Raw unnormalised logits, because it internally applies `log_softmax` + `NLLLoss`.
- **Common Trap:** Applying `softmax` at the end of the model and then passing probabilities into `CrossEntropyLoss`, which applies softmax a second time.
</details>

<details>
<summary>8. [Advanced] What is Label Smoothing and how does it affect the Cross-Entropy loss?</summary>

- **Concise Answer (2–5 sentences):** Label smoothing replaces hard one-hot targets ($1$ for true class, $0$ for others) with soft targets: $1 - \epsilon$ for the true class and $\epsilon / (C - 1)$ for the remaining classes. This prevents the model from driving logits to $\pm\infty$ to achieve $p \to 1$, acting as a regulariser that reduces overconfidence and improves calibration.
- **Go Deeper:** Equivalently, label smoothing adds a KL-divergence penalty between a uniform distribution and the model's predicted distribution.
- **Likely Follow-Up:** *When can label smoothing hurt?* When you later perform knowledge distillation, as teacher models trained with label smoothing can lose fine-grained dark-knowledge relative rankings.
- **Common Trap:** Thinking label smoothing changes the argmax prediction at inference—it primarily regularises logit magnitudes and calibration.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Compute MSE, MAE, and Huber Loss ($\delta = 2$) for errors $e = [-1, 2, 5]$.
- **Solution:**
  - **MSE:** $( (-1)^2 + 2^2 + 5^2 ) / 3 = (1 + 4 + 25) / 3 = 30 / 3 = 10.0$.
  - **MAE:** $( |-1| + |2| + |5| ) / 3 = (1 + 2 + 5) / 3 = 8 / 3 \approx 2.667$.
  - **Huber ($\delta = 2$):**
    - $|e_1| = 1 \le 2 \implies 0.5 \times 1^2 = 0.5$
    - $|e_2| = 2 \le 2 \implies 0.5 \times 2^2 = 2.0$
    - $|e_3| = 5 > 2 \implies 2 \times (5 - 0.5 \times 2) = 2 \times 4 = 8.0$
    - Mean Huber = $(0.5 + 2.0 + 8.0) / 3 = 10.5 / 3 = 3.5$.

**Problem 2:** A 3-class classifier outputs logits $z = [2.0, 1.0, 0.0]$ for a sample whose true class is index 0. Compute the Cross-Entropy loss (use $e^2 \approx 7.389$, $e^1 \approx 2.718$, $e^0 = 1$).
- **Solution:**
  - Sum of exponentials: $7.389 + 2.718 + 1.0 = 11.107$.
  - $p_0 = 7.389 / 11.107 \approx 0.6653$.
  - $\mathcal{L}_{\text{CCE}} = -\ln(0.6653) \approx 0.4075$.

---

## 14. Further Reading
- [PyTorch Loss Functions Documentation](https://pytorch.org/docs/stable/nn.html#loss-functions)
- [Scikit-learn Loss Functions & Metrics User Guide](https://scikit-learn.org/stable/modules/model_evaluation.html)
- [Deep Learning Book — Chapter 5 & 6 (Goodfellow, Bengio, Courville)](https://www.deeplearningbook.org/)
- [Focal Loss for Dense Object Detection (Lin et al., 2017)](https://arxiv.org/abs/1708.02002)

---
**Navigation:** [Previous: —](#) | [Module Index](./README.md) | [Next: Gradient Descent Variants](./01-gradient-descent-variants.md)

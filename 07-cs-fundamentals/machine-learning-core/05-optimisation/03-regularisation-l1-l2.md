# Regularisation (L1 & L2)

> **Summary:** L1 and L2 regularisation add a weight-magnitude penalty to the training objective to constrain model complexity, reduce variance, and prevent overfitting.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Beginner |
| **Prerequisites** | [Loss Functions](./00-loss-functions.md), [Gradient Descent Variants](./01-gradient-descent-variants.md) |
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

**Regularisation** modifies the training objective or training process to discourage overly complex models that memorise noise in the training set. **L1 (Lasso)** and **L2 (Ridge)** regularisation add a penalty proportional to the $\ell_1$-norm or squared $\ell_2$-norm of the model weights $w$ (excluding bias $b$):

```text
J_L1(w) = Loss(y, y_hat) + lambda * sum(|w_j|)
J_L2(w) = Loss(y, y_hat) + (lambda / 2) * sum(w_j^2)
```

where $\lambda \ge 0$ is the **regularisation strength** hyperparameter.

---

## 2. Why It Exists

1. **Bias-Variance Trade-Off:** High-capacity models with many features or collinear predictors can fit training noise by assigning huge positive and negative weights that cancel out on training data but explode on unseen test data.
2. **Ill-Conditioned / High-Dimensional Data ($p > n$):** When features outnumber samples or are collinear, $(X^T X)$ is singular or near-singular. L2 adds $\lambda I$ to $(X^T X + \lambda I)$, making it invertible and numerically stable.
3. **Feature Selection (Sparsity):** When many features are irrelevant, L1 drives their weights to **exact zero**, yielding smaller, more interpretable models.

---

## 3. Intuition & Analogy

Imagine packing a backpack for a hike with a strict weight budget:
- **Unregularised Model:** Brings every gadget in the house, including 5 umbrellas and a blender, just in case.
- **L2 (Ridge):** Tells you "every item's weight counts quadratically—don't carry anything super heavy, spread the load lightly across useful items." Everything stays in the bag, just shrunk down.
- **L1 (Lasso):** Charges a flat tax per gram—to stay under budget, you **throw out** useless items completely (weights become $0$) and only keep the essentials.

Geometrically, the constraint region for L1 is a **diamond** (with sharp corners on the coordinate axes), while L2 is a **circle/sphere**. Expanding loss contours are much more likely to hit a sharp corner of the L1 diamond—where one or more weights are exactly zero!

---

## 4. How It Works

```mermaid
flowchart LR
    L["Data Loss L(y, y_hat)"] --> Sum["Total Cost J = L + Penalty"]
    P1["L1 Penalty: lambda * sum(|w_j|)"] -->|"Sparsity (exact 0s)"| Sum
    P2["L2 Penalty: (lambda/2) * sum(w_j^2)"] -->|"Shrinkage (small weights)"| Sum
    Sum --> G["Gradient Update"]
```

### Gradient Mechanics
- **L2 Gradient Contribution:** $\frac{\partial}{\partial w_j} \left(\frac{\lambda}{2} w_j^2\right) = \lambda w_j$.
  - Update in SGD: $w_j \leftarrow (1 - \eta\lambda) w_j - \eta \frac{\partial \mathcal{L}}{\partial w_j}$.
  - Because $w_j$ is multiplied by $(1 - \eta\lambda) < 1$ every step, L2 is also called **weight decay**. Notice that as $w_j \to 0$, the penalty gradient $\lambda w_j \to 0$, so weights shrink asymptotically toward zero without hitting exact zero.
- **L1 Gradient Contribution:** $\frac{\partial}{\partial w_j} (\lambda |w_j|) = \lambda \cdot \text{sign}(w_j)$ (for $w_j \ne 0$).
  - Update in SGD: $w_j \leftarrow w_j - \eta\lambda \cdot \text{sign}(w_j) - \eta \frac{\partial \mathcal{L}}{\partial w_j}$.
  - Even when $w_j$ is tiny (e.g., $0.001$), L1 subtracts a **constant** $\eta\lambda$, pushing unimportant weights all the way to $0$.
- **Elastic Net:** Combines both penalties:
  ```text
  Penalty = lambda_1 * sum(|w_j|) + (lambda_2 / 2) * sum(w_j^2)
  ```

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **L1 Regularisation (Lasso)** | Adds $\lambda \sum |w_j|$ to the loss; induces sparse weights (exact zeros) and performs embedded feature selection. |
| **L2 Regularisation (Ridge)** | Adds $\frac{\lambda}{2} \sum w_j^2$ to the loss; shrinks all weights smoothly toward zero, especially large ones. |
| **Elastic Net** | Weighted combination of L1 and L2 penalties; handles correlated features better than pure L1. |
| **Regularisation Strength ($\lambda$)** | Hyperparameter controlling the penalty weight ($\lambda=0 \implies$ no regularisation; $\lambda \to \infty \implies$ underfitting). |
| **Weight Decay** | Multiplying weights by $(1 - \eta\lambda)$ at each step; identical to L2 in vanilla SGD, decoupled in AdamW. |
| **MAP Estimation** | Maximum A Posteriori; L2 corresponds to a Gaussian prior on weights, L1 corresponds to a Laplace prior. |

---

## 6. Worked Example / Numerical

Suppose a linear model has weights $w = [3.0, -0.5, 0.0]$ and data loss $\mathcal{L} = 4.0$, with $\lambda = 0.2$.

**1. Compute Total Cost $J$:**
- **L1 Penalty:** $0.2 \times (|3.0| + |-0.5| + |0.0|) = 0.2 \times 3.5 = 0.70 \implies J_{L1} = 4.0 + 0.70 = 4.70$.
- **L2 Penalty:** $\frac{0.2}{2} \times (3.0^2 + (-0.5)^2 + 0.0^2) = 0.1 \times (9.0 + 0.25 + 0) = 0.925 \implies J_{L2} = 4.0 + 0.925 = 4.925$.

**2. Compute One SGD Step ($\eta = 0.1$) if Data Gradient $\nabla_w \mathcal{L} = [0.0, 0.0, 0.0]$ (pure penalty effect):**
- **Under L2:**
  - $w_1 \leftarrow 3.0 - 0.1(0.2 \times 3.0) = 3.0 - 0.06 = 2.94$ (shrinks by 2%).
  - $w_2 \leftarrow -0.5 - 0.1(0.2 \times -0.5) = -0.5 + 0.01 = -0.49$ (shrinks by 2%).
- **Under L1:**
  - $w_1 \leftarrow 3.0 - 0.1(0.2 \times +1) = 3.0 - 0.02 = 2.98$.
  - $w_2 \leftarrow -0.5 - 0.1(0.2 \times -1) = -0.5 + 0.02 = -0.48$.
Notice L2 shrinks the large weight $3.0$ much harder ($-0.06$ vs $-0.02$), while L1 applies the same constant pull ($0.02$) regardless of weight size, allowing small weights to cross zero!

---

## 7. Advantages, Disadvantages & Trade-Offs

- **L1 (Lasso):**
  - *Pros:* Automatic feature selection (sparse models, lower inference memory/latency, interpretable).
  - *Cons:* Non-differentiable at $w = 0$ (requires subgradients/proximal methods); when two features are highly correlated, L1 arbitrarily picks one and zeros the other.
- **L2 (Ridge):**
  - *Pros:* Smooth and differentiable everywhere; closed-form solution for Ridge regression; distributes weight evenly across correlated features; prevents extreme weights.
  - *Cons:* Keeps all features non-zero (no automatic feature selection).
- **Elastic Net:**
  - *Pros:* Achieves sparsity while grouping correlated features together.
  - *Cons:* Introduces two hyperparameters ($\lambda_1, \lambda_2$ or $\alpha, \text{l1\_ratio}$) to tune.

---

## 8. Comparison Table

| Property | L1 (Lasso) | L2 (Ridge) | Elastic Net |
| :--- | :--- | :--- | :--- |
| **Penalty Term** | $\lambda \sum |w_j|$ | $\frac{\lambda}{2} \sum w_j^2$ | $\lambda_1 \sum |w_j| + \frac{\lambda_2}{2}\sum w_j^2$ |
| **Sparsity (Exact Zeros)** | Yes | No (approaches $0$) | Yes |
| **Differentiable at $0$** | No | Yes | No |
| **Correlated Features** | Picks one, zeros others | Splits weight equally | Groups them together |
| **Bayesian Prior** | Laplace | Gaussian | Laplace + Gaussian |
| **Closed-Form (Linear Reg)** | No | Yes: $(X^TX + \lambda I)^{-1}X^Ty$ | No |

---

## 9. Real-World Usage

- **Deep Learning / Transformers:** **L2 / Weight Decay** (typically `weight_decay=0.01` or `0.1` in `AdamW`) is applied to weight matrices—but **not** to bias vectors or LayerNorm/BatchNorm scale parameters.
- **Tabular / Healthcare / Finance:** **Lasso** or **Elastic Net** when interpretability and dropping noisy/irrelevant features matter (e.g., genomics with 20,000 genes and 500 patients).
- **Feature Scaling Prerequisite:** Always standardise features (`StandardScaler`) before applying L1/L2, otherwise features with smaller numerical scales get unfairly penalised because their weights must be larger.

---

## 10. Common Misconceptions

1. **"Regularise the bias term $b$ too."**
   - *Correction:* Biases only shift the output offset and do not contribute to curvature/variance across features; regularising $b$ adds unnecessary underfitting bias.
2. **"L1 and L2 don't require feature scaling."**
   - *Correction:* If feature $x_1$ is in metres ($0.001\text{--}0.01$) and $x_2$ is in millimetres ($1\text{--}10$), $w_1$ must be $1000\times$ larger than $w_2$ for the same effect, so L1/L2 will unfairly crush $w_1$. Always standardise features first!
3. **"Higher $\lambda$ always improves generalisation."**
   - *Correction:* Excessive $\lambda$ forces all weights toward zero, causing **underfitting** (high bias).

---

## 11. Quick Revision

- **L1 (Lasso)** penalises $\sum |w_j|$, uses a constant $\pm\lambda$ gradient, produces **sparse weights (exact zeros)**, and acts as a Laplace prior.
- **L2 (Ridge)** penalises $\sum w_j^2$, uses a $\lambda w_j$ gradient, **shrinks all weights smoothly** (especially large ones), and acts as a Gaussian prior.
- **Elastic Net** combines L1 + L2 to get sparsity without erratic behaviour on correlated features.
- Do **not** regularise bias terms or normalisation parameters ($\gamma, \beta$).
- Always **standardise features** before applying L1/L2 regularisation.
- **1-Minute Spoken Interview Answer:** *"L1 and L2 regularisation prevent overfitting by adding a penalty on weight magnitudes to the loss function. L2, or Ridge, penalises the sum of squared weights, which shrinks large weights aggressively and spreads weight across correlated features, corresponding to a Gaussian prior. L1, or Lasso, penalises the sum of absolute weights, applying a constant push toward zero that drives irrelevant weights to exact zero and performs automatic feature selection. In practice, we standardise features first, exclude bias terms from regularisation, and use Elastic Net when we want sparsity on correlated features."*

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why does L1 produce sparse weights (exact zeros) while L2 does not?</summary>

- **Concise Answer (2–5 sentences):** Geometrically, the L1 constraint region is a diamond with sharp corners lying directly on the coordinate axes, so expanding elliptical loss contours are very likely to intersect a corner where one or more weights equal zero. Analytically, L1's gradient is $\pm\lambda$ regardless of weight magnitude, pushing small weights all the way across zero. L2's gradient is $\lambda w_j$, which shrinks toward zero as $w_j$ gets small, so weights decay asymptotically without hitting exact zero.
- **Go Deeper:** In 2D, the L1 ball $|w_1| + |w_2| \le c$ has vertices at $(\pm c, 0)$ and $(0, \pm c)$, whereas the L2 disk $w_1^2 + w_2^2 \le c$ is smooth everywhere.
- **Likely Follow-Up:** *Does L1 ever fail to hit exact zero in vanilla SGD?* Yes—due to mini-batch noise, weights bounce around zero; exact zeros require proximal gradient methods or thresholding.
- **Common Trap:** Saying "L1 sets weights to zero because $|w|$ is smaller than $w^2$"—for $|w| < 1$, $|w|$ is actually *larger* than $w^2$, which is precisely why L1 penalises small weights harder!
</details>

<details>
<summary>2. [Basic] Why should we standardise features before applying L1 or L2 regularisation?</summary>

- **Concise Answer (2–5 sentences):** L1 and L2 penalise the raw numerical magnitude of weights $w_j$. If two features carry identical predictive power but one is measured in kilometres and the other in millimetres, the kilometre feature requires a $10^6\times$ larger weight. Without scaling, regularisation unfairly penalises the large-scale weight and distorts feature selection.
- **Go Deeper:** Note that **tree-based models** (Decision Trees, Random Forests, XGBoost) are invariant to monotonic feature scaling, whereas linear models, SVMs, kNN, and neural nets with L1/L2 are not.
- **Likely Follow-Up:** *Do you fit `StandardScaler` on the full dataset before splitting?* No—fit only on the training fold and transform validation/test folds to avoid data leakage.
- **Common Trap:** Forgetting that unregularised OLS linear regression is scale-invariant in predictions, but *regularised* Ridge/Lasso is **not**.
</details>

<details>
<summary>3. [Basic] Why is the bias term $b$ typically excluded from L1/L2 regularisation?</summary>

- **Concise Answer (2–5 sentences):** The bias term only shifts the decision boundary or regression hyperplane up/down (controlling the baseline mean) and does not interact with input features to increase model curvature or variance. Regularising $b$ makes the model sensitive to the target mean and adds unnecessary underfitting bias without meaningful variance reduction.
- **Go Deeper:** In neural networks, LayerNorm/BatchNorm gain ($\gamma$) and bias ($\beta$) parameters are also excluded from weight decay in AdamW.
- **Likely Follow-Up:** *What happens if you do regularise $b$ when targets are centred around 1,000?* The model is forced to pull predictions toward 0, hurting accuracy.
- **Common Trap:** Applying `weight_decay` blindly to all tensors in a custom training loop without filtering out biases and norm layers.
</details>

<details>
<summary>4. [Intermediate] How do L1 and L2 behave when two features are strongly correlated?</summary>

- **Concise Answer (2–5 sentences):** L2 regularisation distributes the weight roughly equally between correlated features (e.g., $w_1 \approx w_2 \approx 0.5$) because $0.5^2 + 0.5^2 = 0.5 < 1.0^2 + 0^2 = 1.0$, which stabilises the model. L1 regularisation has a flat penalty along $w_1 + w_2 = c$, so it arbitrarily picks one feature and drives the other to zero, making feature selection unstable across bootstrap samples.
- **Go Deeper:** **Elastic Net** solves this by adding an L2 term to L1, encouraging correlated features to enter or leave the model together (the "grouping effect").
- **Likely Follow-Up:** *Which one is better if you care about predictive accuracy on correlated features?* Usually L2 or Elastic Net, as averaging correlated noisy measurements reduces variance.
- **Common Trap:** Using Lasso for feature importance and assuming a zeroed-out feature is useless—it might just be redundant with a kept feature.
</details>

<details>
<summary>5. [Intermediate] Explain the Bayesian (MAP) interpretation of L1 and L2 regularisation.</summary>

- **Concise Answer (2–5 sentences):** Under Maximum A Posteriori (MAP) estimation, we maximise $P(w \mid D) \propto P(D \mid w) P(w)$, or equivalently minimise $-\log P(D \mid w) - \log P(w)$. Placing a zero-mean **Gaussian prior** $w_j \sim \mathcal{N}(0, \tau^2)$ yields $-\log P(w) \propto \sum w_j^2$, which is **L2 regularisation**. Placing a zero-mean **Laplace prior** $P(w_j) \propto \exp(-|w_j|/b)$ yields $-\log P(w) \propto \sum |w_j|$, which is **L1 regularisation**.
- **Go Deeper:** The Laplace distribution has a sharp peak at $0$ and heavier tails than a Gaussian, reflecting a prior belief that most weights are exactly zero while a few can be large.
- **Likely Follow-Up:** *How does $\lambda$ relate to the Gaussian prior variance $\tau^2$?* $\lambda \propto 1/\tau^2$—a tighter prior (smaller variance) means stronger regularisation (larger $\lambda$).
- **Common Trap:** Confusing MLE (no prior / uniform prior) with MAP (explicit prior $\implies$ regularisation).
</details>

<details>
<summary>6. [Intermediate] How does Ridge Regression fix multicollinearity in Ordinary Least Squares?</summary>

- **Concise Answer (2–5 sentences):** In OLS, the closed-form solution is $(X^T X)^{-1} X^T y$. When features are collinear or $p > n$, $X^T X$ is singular or has near-zero eigenvalues, causing $(X^T X)^{-1}$ to explode and produce huge, unstable weights. Ridge adds $\lambda I$ to the diagonal, giving $(X^T X + \lambda I)^{-1} X^T y$, which shifts all eigenvalues by $+\lambda$ and guarantees invertibility.
- **Go Deeper:** Larger $\lambda$ reduces the condition number of $(X^T X + \lambda I)$, trading a small amount of bias for a large reduction in variance.
- **Likely Follow-Up:** *What happens to the degrees of freedom as $\lambda$ increases?* Effective degrees of freedom $\text{df}(\lambda) = \sum_j \frac{\sigma_j^2}{\sigma_j^2 + \lambda}$ decreases smoothly from $p$ toward $0$.
- **Common Trap:** Thinking Ridge drops collinear columns—it shrinks them together rather than dropping them.
</details>

<details>
<summary>7. [Advanced] Why is L2 regularisation in neural networks often called "weight decay," and when are they NOT the same?</summary>

- **Concise Answer (2–5 sentences):** In vanilla SGD, adding $\frac{\lambda}{2}\|w\|_2^2$ to the loss adds $\lambda w$ to the gradient, yielding $w_{t+1} = (1 - \eta\lambda)w_t - \eta g_t$, which literally decays weights by $(1-\eta\lambda)$ each step. However, in adaptive optimisers like Adam, adding $\lambda w$ to the gradient causes the penalty to be divided by $\sqrt{\hat{v}_t}$, weakening decay for parameters with large gradients. **AdamW** decouples weight decay from the adaptive gradient step so weight decay and L2 regularisation are distinct.
- **Go Deeper:** In deep networks with BatchNorm/LayerNorm, weight decay also controls the effective learning rate on scale-invariant layers by preventing weight norms from growing unboundedly.
- **Likely Follow-Up:** *What is a typical `weight_decay` value in AdamW for Transformers?* Often `0.01` or `0.1` (note: this is larger than classic L2 $\lambda$ in SGD like `1e-4` because `eta` is smaller).
- **Common Trap:** Assuming `optim.Adam(..., weight_decay=0.01)` performs decoupled weight decay—it implements coupled L2 regularisation.
</details>

<details>
<summary>8. [Advanced] Besides L1/L2, what are other forms of regularisation in ML/DL and how do they interact?</summary>

- **Concise Answer (2–5 sentences):** Common alternatives include **Dropout** (randomly zeroing activations during training), **Data Augmentation** (expanding effective training diversity), **Early Stopping** (halting training before validation loss rises), **Label Smoothing**, and **BatchNorm** (which adds mini-batch noise). Early stopping actually mimics L2 regularisation in linear models by restricting how far weights can travel from their zero initialisation.
- **Go Deeper:** In linear regression with GD starting at $w=0$, stopping after $T$ steps with step size $\eta$ corresponds roughly to Ridge with $\lambda \approx 1/(T\eta)$.
- **Likely Follow-Up:** *Do we still need heavy Dropout in modern ResNets or LLMs?* ResNets mostly rely on BatchNorm + weight decay + data augmentation, while LLMs rely on weight decay + massive datasets (often 0 dropout in pre-training, small dropout in fine-tuning).
- **Common Trap:** Thinking regularisation only means adding a term to the loss function.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Given weights $w = [2, -1, 0.5]$ and $\lambda = 0.4$, compute the L1 penalty and L2 penalty ($\frac{\lambda}{2}\sum w_j^2$).
- **Solution:**
  - L1 penalty: $0.4 \times (|2| + |-1| + |0.5|) = 0.4 \times 3.5 = 1.4$.
  - L2 penalty: $\frac{0.4}{2} \times (2^2 + (-1)^2 + 0.5^2) = 0.2 \times (4 + 1 + 0.25) = 0.2 \times 5.25 = 1.05$.

**Problem 2:** In Ridge regression, $X^T X$ has eigenvalues $[10, 1, 0.01]$. What are the eigenvalues of $(X^T X + \lambda I)$ for $\lambda = 0.99$, and how does the condition number ($\lambda_{\max}/\lambda_{\min}$) change?
- **Solution:**
  - Original condition number: $10 / 0.01 = 1000$ (ill-conditioned).
  - With $\lambda = 0.99$: eigenvalues become $[10.99, 1.99, 1.00]$.
  - New condition number: $10.99 / 1.00 = 10.99$ (nearly $100\times$ more stable!).

---

## 14. Further Reading
- [Scikit-learn Linear Models — Ridge, Lasso, ElasticNet](https://scikit-learn.org/stable/modules/linear_model.html)
- [Elements of Statistical Learning — Chapter 3 (Hastie, Tibshirani, Friedman)](https://hastie.su.domains/ElemStatLearn/)
- [Decoupled Weight Decay Regularization (Loshchilov & Hutter, 2017)](https://arxiv.org/abs/1711.05101)

---
**Navigation:** [Previous: Learning Rate & Schedules](./02-learning-rate-and-schedules.md) | [Module Index](./README.md) | [Next: —](#)

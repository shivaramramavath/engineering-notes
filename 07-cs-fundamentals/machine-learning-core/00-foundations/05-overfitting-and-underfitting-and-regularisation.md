# Overfitting, Underfitting & Regularisation

> **Summary:** Underfitting occurs when a model is too simple to capture underlying patterns (high bias), overfitting occurs when it memorizes training noise (high variance), and regularisation constrains model complexity—via penalties (L1/L2), structural limits, or training techniques (Dropout, Early Stopping)—to improve generalization.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [04-bias-variance-tradeoff.md](./04-bias-variance-tradeoff.md) |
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
- **Underfitting:** The model fails to learn the underlying signal in the training data (high training error and high validation error).
- **Overfitting:** The model fits random noise and idiosyncrasies in the training set so closely that it fails to generalize to unseen data (very low training error, high validation error).
- **Regularisation:** Any modification to a learning algorithm intended to reduce generalization error (variance) rather than training error—most classically by adding a penalty term $\lambda \Omega(w)$ to the loss function:
  $$\mathcal{L}_{\text{reg}}(w) = \mathcal{L}_{\text{data}}(w) + \lambda \Omega(w)$$

## 2. Why It Exists
Real-world datasets are finite and noisy. Without constraints, expressive models (deep trees, high-degree polynomials, neural networks) can achieve zero training error by memorizing every outlier, resulting in catastrophic failure in production. Regularisation enforces **Occam's Razor**: among models that fit the data reasonably well, prefer the simpler, smoother one.

## 3. Intuition & Analogy
- **Underfitting:** A student who barely opens the textbook and tries to answer every exam question with one generic sentence.
- **Overfitting:** A student who memorizes the exact page numbers and wording of practice problems—if a number changes on the real exam, they fail.
- **Regularisation:** Putting a **word-count or complexity budget** on the student's cheat sheet so they are forced to write down general principles rather than memorizing individual answers.

## 4. How It Works
```mermaid
flowchart TD
    M[Check Train vs Val Error] -->|Both High| UF[Underfitting: High Bias]
    M -->|Train Low, Val High| OF[Overfitting: High Variance]
    UF --> FixU[Add Features / Increase Capacity / Lower Lambda]
    OF --> FixO[Regularise: L1, L2, Dropout, Early Stop, Prune, More Data]
```

**L1 (Lasso) vs. L2 (Ridge) Penalty Mechanics:**
- **L2 (Ridge):** $\mathcal{L} + \lambda \sum w_j^2$ — shrinks weights smoothly toward zero (proportional to $w_j$), keeping all features with small weights.
- **L1 (Lasso):** $\mathcal{L} + \lambda \sum |w_j|$ — constant subgradient $\pm\lambda$ pushes small/irrelevant weights to **exact zero**, performing automatic feature selection.
- **Elastic Net:** Combines both: $\lambda_1 \sum |w_j| + \lambda_2 \sum w_j^2$.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **L1 Regularisation (Lasso)** | Penalty proportional to $\sum |w_j|$; produces sparse models (exact zeros). |
| **L2 Regularisation (Ridge / Weight Decay)** | Penalty proportional to $\sum w_j^2$; shrinks weights smoothly, handles multicollinearity well. |
| **Elastic Net** | Linear combination of L1 and L2 penalties; handles correlated feature groups while still inducing sparsity. |
| **Dropout** | Neural network regulariser that randomly zeroes activations with probability $p$ during training, acting like implicit ensembling. |
| **Early Stopping** | Halting iterative training (GD/Boosting) when validation loss stops improving for $k$ epochs (patience). |
| **Data Augmentation** | Synthesizing label-preserving perturbations (flips, crops, noise) to expand effective training diversity. |

## 6. Worked Example / Numerical
Suppose unregularized linear regression gives weights $w = [5.0, 0.2]$ with data MSE $= 1.0$. Compare two models on a penalty budget with $\lambda = 0.5$:
- **Model A** ($w_A = [5.0, 0.2]$, data MSE $= 1.0$):
  - **L2 Penalty:** $0.5 \times (5.0^2 + 0.2^2) = 0.5 \times 25.04 = 12.52 \implies \text{Total Loss} = 13.52$.
  - **L1 Penalty:** $0.5 \times (|5.0| + |0.2|) = 0.5 \times 5.2 = 2.60 \implies \text{Total Loss} = 3.60$.
- **Model B** (smoother weights $w_B = [2.0, 0.0]$, slightly higher data MSE $= 1.8$):
  - **L2 Penalty:** $0.5 \times (2.0^2 + 0^2) = 2.00 \implies \text{Total Loss} = 1.8 + 2.00 = 3.80$ (beats Model A's $13.52$!).
  - **L1 Penalty:** $0.5 \times (|2.0| + 0) = 1.00 \implies \text{Total Loss} = 1.8 + 1.00 = 2.80$ (beats Model A's $3.60$!).

Because large weights are heavily penalized, the optimizer prefers **Model B**, trading a tiny increase in training MSE for a much simpler, better-generalizing solution.

## 7. Advantages, Disadvantages & Trade-Offs
- **L2 (Ridge):** Closed-form solution $(X^TX + \lambda I)^{-1}X^Ty$ makes ill-conditioned matrices invertible; does not zero out irrelevant features.
- **L1 (Lasso):** Produces sparse, interpretable models; unstable when features are highly correlated (arbitrarily picks one and zeroes the rest).
- **Dropout:** Very effective in deep neural nets; slows convergence and isn't needed as much when BatchNorm/huge datasets are used.

## 8. Comparison Table
| Technique | Model Family | Mechanism | Key Hyperparameter | Side Effect |
| :--- | :--- | :--- | :--- | :--- |
| **L1 (Lasso)** | Linear / NN | Adds $\lambda \sum |w_j|$ | $\lambda$ (or $C = 1/\lambda$) | Sparse weights (feature selection) |
| **L2 (Ridge)** | Linear / NN | Adds $\lambda \sum w_j^2$ | $\lambda$ (weight decay) | Smooth weight shrinkage |
| **Tree Pruning / Depth** | Decision Trees / GBDT | Caps `max_depth`, `min_samples_leaf`, `gamma` | `max_depth`, `ccp_alpha` | Prevents memorizing tiny leaves |
| **Dropout** | Neural Networks | Drops neurons with prob $p$ at train time | Dropout rate $p \in [0.1, 0.5]$ | Increases training epochs needed |
| **Early Stopping** | Iterative (SGD, GBDT) | Stops when val loss rises | `patience` | Requires a clean validation set |

## 9. Real-World Usage
- **Finance & Healthcare (L1/Elastic Net):** Sparse linear models with L1/Elastic Net are favored when regulators require knowing exactly which 10 features drive a credit decision.
- **Deep Learning:** AdamW (**decoupled Weight Decay** = L2), Dropout, Label Smoothing, and Data Augmentation are standard in training CNNs and Transformers.
- **Gradient Boosted Trees (XGBoost/LightGBM):** Use `reg_lambda` (L2 on leaf weights), `reg_alpha` (L1), `max_depth`, `subsample`, `colsample_bytree`, and `early_stopping_rounds`.

## 10. Common Misconceptions
1. **"You should also regularise the bias/intercept term $b$."** — False! Penalizing the intercept shifts all predictions toward zero arbitrarily; regularisation should only penalize feature weights $w$.
2. **"You don't need to scale features before L1/L2 regularisation."** — False! Features with smaller numerical scales (e.g., `0.001` vs `100,000`) require larger weights $w_j$ to have the same effect, so unscaled features get penalized unfairly.
3. **"Dropout is kept active during inference/testing."** — False! Dropout is turned **off** at test time (weights/activations are scaled by $1-p$, or inverted dropout scales by $1/(1-p)$ during training) so predictions are deterministic.

## 11. Quick Revision
- **Underfitting:** Model too simple $\to$ high train & val error.
- **Overfitting:** Model too complex $\to$ low train error, high val error.
- **L1 (Lasso)** yields **sparse** weights (diamond constraint corners); **L2 (Ridge)** shrinks weights smoothly (circular constraint).
- **Scale features** before L1/L2 regularisation; **do not** penalize the intercept.
- **Early stopping**, **Dropout**, **Data Augmentation**, and **Tree Pruning** are all forms of regularisation.
- **1-Minute Spoken Interview Answer:** "Underfitting happens when a model is too simple to capture the data's true structure, resulting in high training and validation error. Overfitting happens when a model memorizes noise in the training set, giving low training error but poor validation performance. Regularisation prevents overfitting by constraining model complexity. In linear and neural models, L2 regularisation shrinks weights smoothly toward zero, while L1 regularisation drives irrelevant weights to exact zero for feature selection. Other key regularisers include Early Stopping, Dropout in neural networks, Data Augmentation, and max-depth/leaf constraints in decision trees."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why does L1 regularisation produce sparse weights (exact zeros) while L2 does not?</summary>

- **Concise Answer (2–5 sentences):** Geometrically, the L1 constraint region $|w_1| + |w_2| \le t$ is a diamond with sharp corners lying on the coordinate axes, so elliptical loss contours are very likely to touch a corner where one weight is exact zero. By contrast, the L2 circle $w_1^2 + w_2^2 \le t$ is smooth with no corners.
- **Go Deeper:** Algebraically, L1's penalty gradient is constant ($\pm\lambda$) even as $w_j \to 0$, pushing small weights all the way to zero, whereas L2's gradient ($2\lambda w_j$) shrinks to zero as $w_j \to 0$, leaving tiny non-zero values.
- **Likely Follow-Up:** *When should you prefer Elastic Net over pure L1?* — When features are strongly correlated; L1 arbitrarily picks one and drops the rest, whereas Elastic Net groups them together.
- **Common Trap:** Saying L1 "deletes features automatically before training"—it zeroes weights *during* optimization.
</details>

<details>
<summary>2. [Basic] Why must you standardize/scale features before applying L1 or L2 regularisation?</summary>

- **Concise Answer (2–5 sentences):** L1 and L2 penalize the raw magnitude of weights $w_j$. If Feature A is in kilometers (`0.5`) and Feature B is in millimeters (`500,000`), Feature A needs a $1,000,000\times$ larger weight to have the same predictive impact—meaning regularisation would unfairly crush Feature A simply because of its units.
- **Go Deeper:** Tree-based models (Random Forest, XGBoost) are invariant to monotonic feature scaling for splits, though XGBoost's `reg_lambda`/`reg_alpha` penalizes *leaf weights*, not input feature scales.
- **Likely Follow-Up:** *Should you scale the target variable $y$?* — Usually not required for L1/L2, though scaling $y$ can help gradient descent convergence in neural nets.
- **Common Trap:** Fitting the scaler on the entire dataset before splitting—always fit the scaler on training data only.
</details>

<details>
<summary>3. [Intermediate] How does Dropout work during training vs. inference?</summary>

- **Concise Answer (2–5 sentences):** During training, Dropout randomly sets each neuron's output to zero with probability $p$ on each forward pass, forcing the network not to rely on any single neuron (preventing co-adaptation). During inference, Dropout is disabled so all neurons are active and outputs are deterministic.
- **Go Deeper:** With **inverted dropout** (standard in PyTorch/TensorFlow), surviving activations during training are scaled by $\frac{1}{1-p}$ so that no scaling is needed at inference time and expected activation magnitudes match.
- **Likely Follow-Up:** *Why is Dropout compared to an ensemble?* — Each mini-batch samples a different thinned sub-network; at test time, using all weights approximates averaging exponentially many sub-networks.
- **Common Trap:** Leaving `model.train()` enabled during evaluation, which keeps Dropout active and produces noisy, worse test predictions.
</details>

<details>
<summary>4. [Intermediate] Explain Early Stopping and why it acts as a regulariser.</summary>

- **Concise Answer (2–5 sentences):** Early Stopping monitors validation loss at each epoch/boosting round and stops training once validation loss fails to improve for a set number of steps (`patience`), restoring the best checkpoint. It acts like L2 regularisation because stopping early prevents weights from growing large enough to fit training noise.
- **Go Deeper:** For quadratic losses trained with gradient descent from $w_0 = 0$, stopping at iteration $t$ is mathematically analogous to L2 regularisation with $\lambda \propto \frac{1}{t \eta}$.
- **Likely Follow-Up:** *What is the downside of Early Stopping?* — You lose part of the training data to a validation monitor, and you can't jointly optimize training-set size without extra care.
- **Common Trap:** Stopping on *training* loss instead of *validation* loss—training loss keeps dropping even while overfitting.
</details>

<details>
<summary>5. [Intermediate] How do you prevent overfitting in Decision Trees and Gradient Boosted Trees?</summary>

- **Concise Answer (2–5 sentences):** For single Decision Trees, cap `max_depth`, increase `min_samples_split`/`min_samples_leaf`, or apply cost-complexity pruning (`ccp_alpha`). For GBDT (XGBoost/LightGBM), combine shallow trees (`max_depth` 3–8), small learning rate (`eta`), row/column subsampling (`subsample`, `colsample_bytree`), L1/L2 leaf penalties, and early stopping.
- **Go Deeper:** A small learning rate (`shrinkage`) forces each tree to take small steps, requiring more trees but generalizing much better.
- **Likely Follow-Up:** *What happens if `min_samples_leaf=1` on an unpruned tree?* — Each leaf can isolate a single noisy point, yielding 100% training accuracy and severe overfitting.
- **Common Trap:** Increasing `n_estimators` in Random Forest thinking it will overfit—Random Forest does not overfit from adding more trees (though it plateaus), whereas GBDT *can* overfit if `n_estimators` is too large.
</details>

<details>
<summary>6. [Intermediate] What is the effect of increasing $\lambda$ (or decreasing $C = 1/\lambda$ in scikit-learn)?</summary>

- **Concise Answer (2–5 sentences):** Increasing $\lambda$ (or decreasing $C$, since $C$ is inverse regularisation strength in `LogisticRegression` and `SVC`) strengthens the penalty, shrinking weights closer to zero. This reduces variance and overfitting, but if pushed too far, increases bias and causes underfitting.
- **Go Deeper:** Always check the API convention: `Ridge(alpha=...)` uses $\alpha = \lambda$, while `LogisticRegression(C=...)` uses $C = 1/\lambda$.
- **Likely Follow-Up:** *What happens when $C \to \infty$ in Logistic Regression?* — Regularisation vanishes; on linearly separable data, weights diverge to infinity trying to push sigmoid outputs to exact 0 and 1.
- **Common Trap:** Increasing `C` in scikit-learn thinking it *increases* regularisation—it actually *weakens* regularisation!
</details>

<details>
<summary>7. [Advanced] Why does L2 regularisation (Ridge) make $(X^TX + \lambda I)$ invertible even when features are collinear or $p > n$?</summary>

- **Concise Answer (2–5 sentences):** When features are collinear or $p > n$, $X^TX$ is singular (has zero eigenvalues) and cannot be inverted. Adding $\lambda I$ ($\lambda > 0$) shifts every eigenvalue $\mu_i$ of $X^TX$ to $\mu_i + \lambda > 0$, making the matrix strictly positive definite and invertible.
- **Go Deeper:** This also lowers the condition number $\frac{\mu_{\max} + \lambda}{\mu_{\min} + \lambda}$, stabilizing numerical inversion and reducing weight variance.
- **Likely Follow-Up:** *Does OLS work when $p > n$ without regularisation?* — No, OLS has infinitely many solutions with zero training error; Ridge finds the unique minimum-L2-norm solution.
- **Common Trap:** Thinking L2 drops collinear features—it splits the weight evenly across correlated features instead of zeroing one out.
</details>

<details>
<summary>8. [Advanced] What is Label Smoothing and how does it regularise classifiers?</summary>

- **Concise Answer (2–5 sentences):** Label Smoothing replaces hard one-hot targets (`[0, 1, 0]`) with soft targets (`[ε/K, 1 - ε + ε/K, ε/K]`, e.g., `0.05` and `0.90`). It prevents the classifier from driving logits to $\pm\infty$ to match exact probabilities of 0 and 1, reducing overconfidence and improving calibration and generalization.
- **Go Deeper:** It is widely used in image classification (Inception, ViT) and Transformer language models.
- **Likely Follow-Up:** *How does Label Smoothing affect knowledge distillation?* — Excessively strong label smoothing can erase relative similarity information between negative classes, slightly hurting teacher-student distillation.
- **Common Trap:** Using Label Smoothing when you need exact calibrated raw probabilities without recalibration—it intentionally pulls predicted probabilities away from 0 and 1.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Given weights $w = [3, -4, 0.1]$ and data loss $2.0$, compute total loss under (a) L1 regularisation with $\lambda = 0.5$ and (b) L2 regularisation with $\lambda = 0.5$.

<details>
<summary>Solution 1</summary>

- (a) L1: $2.0 + 0.5 \times (|3| + |-4| + |0.1|) = 2.0 + 0.5 \times 7.1 = 5.55$.
- (b) L2: $2.0 + 0.5 \times (3^2 + (-4)^2 + 0.1^2) = 2.0 + 0.5 \times (9 + 16 + 0.01) = 2.0 + 12.505 = 14.505$.
</details>

**Problem 2:** You train a `LogisticRegression` model and see 99% train accuracy and 62% val accuracy. Should you **increase** or **decrease** `C` in scikit-learn?

<details>
<summary>Solution 2</summary>

**Decrease `C`** (since $C = 1/\lambda$, smaller `C` means stronger regularisation to fix overfitting).
</details>

## 14. Further Reading
- [scikit-learn — Linear Models (Ridge, Lasso, ElasticNet)](https://scikit-learn.org/stable/modules/linear_model.html)
- [Srivastava et al. (2014) — Dropout: A Simple Way to Prevent Neural Networks from Overfitting](https://jmlr.org/papers/v15/srivastava14a.html)

---
**Navigation:** [Previous: Bias-Variance Trade-Off](./04-bias-variance-tradeoff.md) | [Module Index](./README.md) | [Next: Data Leakage](./06-data-leakage.md)

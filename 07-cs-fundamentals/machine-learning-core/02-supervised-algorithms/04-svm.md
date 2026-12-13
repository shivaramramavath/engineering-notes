# Support Vector Machines (SVM)

> **Summary:** A margin-maximizing supervised algorithm that finds the optimal separating hyperplane (or non-linear boundary via the kernel trick) with the largest geometric distance to the nearest training points of any class.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [Naive Bayes](./03-naive-bayes.md), [Logistic Regression](./01-logistic-regression.md) |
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
A Support Vector Machine (SVM) is a discriminative classifier (and regressor via SVR) that finds the decision boundary $\mathbf{w}^\top \mathbf{x} + b = 0$ maximizing the **margin**—the distance between the boundary and the closest training samples from each class, called **support vectors**. Using **kernels**, SVMs can efficiently learn non-linear boundaries in high-dimensional spaces.

---

## 2. Why It Exists
Any separating hyperplane achieves 0% training error on linearly separable data, but infinitely many such hyperplanes exist—some dangerously close to one class. SVM selects the unique **maximum-margin** hyperplane to maximize generalization to unseen test points, and handles non-separable or non-linear data via slack variables ($C$) and kernels.

---

## 3. Intuition & Analogy
Imagine separating red and blue marbles on a table with a wooden ruler. You don't just want *any* line between them—you want the **widest possible street** (no-man's-land) between the two groups, with the decision line running right down the center of the street. Only the marbles touching the curbs of the street (the support vectors) hold the street in place; moving any other marble farther away doesn't budge the line at all.

---

## 4. How It Works

```mermaid
flowchart LR
    A["Scaled Input Features X, Labels y in {-1, +1}"] --> B{"Linearly Separable?"}
    B -- "Yes (Hard Margin)" --> C["Minimize 0.5 ||w||^2 s.t. y_i(w^T x_i + b) >= 1"]
    B -- "Noisy / Overlapping (Soft Margin)" --> D["Minimize 0.5 ||w||^2 + C * sum(xi_i)"]
    B -- "Non-linear Boundary" --> E["Apply Kernel K(x_i, x_j) = phi(x_i)^T phi(x_j)"]
    C --> F["Solve Convex QP -> Support Vectors"]
    D --> F
    E --> F
    F --> G["Predict sign(sum alpha_i y_i K(x_i, x) + b)"]
```

### Step-by-Step Mechanics
1. **Geometric Margin:** The distance from a point $\mathbf{x}$ to hyperplane $\mathbf{w}^\top \mathbf{x} + b = 0$ is $\frac{|\mathbf{w}^\top \mathbf{x} + b|}{\|\mathbf{w}\|_2}$. Fixing the functional margin on support vectors to $|\mathbf{w}^\top \mathbf{x}_i + b| = 1$ gives a total street width (margin) of $\frac{2}{\|\mathbf{w}\|_2}$.
2. **Soft-Margin Objective (Hinge Loss + $L_2$):** Maximizing $\frac{2}{\|\mathbf{w}\|_2}$ is equivalent to minimizing $\frac{1}{2}\|\mathbf{w}\|_2^2$. Allowing margin violations via slack variables $\xi_i \ge 0$ gives:
   $$\min_{\mathbf{w}, b} \frac{1}{2}\|\mathbf{w}\|_2^2 + C \sum_{i=1}^n \max\left(0,\; 1 - y_i(\mathbf{w}^\top \mathbf{x}_i + b)\right)$$
   where $y_i \in \{-1, +1\}$ and $C > 0$ controls the penalty for margin violations.
3. **Dual Formulation & Kernel Trick:** The dual optimization depends only on dot products $\mathbf{x}_i^\top \mathbf{x}_j$. Replacing $\mathbf{x}_i^\top \mathbf{x}_j$ with a kernel function $K(\mathbf{x}_i, \mathbf{x}_j) = \phi(\mathbf{x}_i)^\top \phi(\mathbf{x}_j)$ computes inner products in a high- (or infinite-) dimensional feature space without ever explicitly computing $\phi(\mathbf{x})$.
   - **Linear:** $K(\mathbf{x}, \mathbf{z}) = \mathbf{x}^\top \mathbf{z}$
   - **Polynomial:** $K(\mathbf{x}, \mathbf{z}) = (\gamma \mathbf{x}^\top \mathbf{z} + r)^d$
   - **RBF (Gaussian):** $K(\mathbf{x}, \mathbf{z}) = \exp(-\gamma \|\mathbf{x} - \mathbf{z}\|_2^2)$

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Support Vectors** | Training points with $\alpha_i > 0$ that lie on or inside the margin and uniquely define the hyperplane. |
| **Margin** | Distance between the two parallel margin hyperplanes: $\frac{2}{\|\mathbf{w}\|_2}$. |
| **Hinge Loss** | $\max(0, 1 - y_i f(\mathbf{x}_i))$; zero for points outside the margin on the correct side. |
| **Hyperparameter $C$** | Regularization trade-off: large $C$ = narrow margin, low bias, high variance; small $C$ = wide margin, higher bias. |
| **Kernel Trick** | Computing $\phi(\mathbf{x}_i)^\top \phi(\mathbf{x}_j)$ directly via $K(\mathbf{x}_i, \mathbf{x}_j)$ without materializing $\phi(\mathbf{x})$. |
| **RBF Gamma ($\gamma$)** | Inverse bandwidth of Gaussian kernel; large $\gamma$ = tight local influence (overfitting risk). |

---

## 6. Worked Example / Numerical
Consider a 2D linearly separable dataset with positive point $P_1 = (3, 3)$ ($y = +1$) and negative point $P_2 = (1, 1)$ ($y = -1$). Find the maximum-margin hyperplane.

1. **Symmetry & Direction:**
   The vector connecting $P_2$ to $P_1$ is $(3-1, 3-1) = (2, 2)$, so $\mathbf{w}$ is parallel to $(1, 1)$: let $\mathbf{w} = (w, w)$ and midpoint $\mathbf{m} = (2, 2)$ lie on $\mathbf{w}^\top \mathbf{x} + b = 0$.

2. **Enforce Margin Constraints ($y_i(\mathbf{w}^\top \mathbf{x}_i + b) = 1$):**
   - At $P_1(3,3)$: $3w + 3w + b = 1 \implies 6w + b = 1$
   - At $P_2(1,1)$: $-(1w + 1w + b) = 1 \implies 2w + b = -1$

3. **Solve for $w$ and $b$:**
   Subtracting the second equation from the first:
   $$4w = 2 \implies w = 0.5, \quad b = -1 - 2(0.5) = -2$$
   Hyperplane: $0.5x_1 + 0.5x_2 - 2 = 0$ (i.e., $x_1 + x_2 = 4$).

4. **Compute Margin Width:**
   $$\|\mathbf{w}\|_2 = \sqrt{0.5^2 + 0.5^2} = \sqrt{0.5} \approx 0.7071$$
   $$\text{Total Margin} = \frac{2}{\|\mathbf{w}\|_2} = \frac{2}{\sqrt{0.5}} = 2\sqrt{2} \approx 2.8284$$
   *(Check: Euclidean distance between $(3,3)$ and $(1,1)$ is $\sqrt{2^2 + 2^2} = 2\sqrt{2}$!)*

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Effective in high-dimensional spaces (even when $d > n$).
  - Memory-efficient at inference: only stores support vectors, not the full dataset.
  - Convex optimization guarantees a unique global optimum.
- **Disadvantages:**
  - **Poor scaling with $n$:** Kernel SVM training takes $O(n^2)$ to $O(n^3)$ time and $O(n^2)$ memory, impractical for $n > 100{,}000$ (use `LinearSVC` or SGD for large $n$).
  - **No native probabilities:** Outputs raw margin distances; probabilities require expensive Platt scaling (cross-validation).
  - Sensitive to feature scaling and hyperparameter tuning ($C, \gamma$).
- **Trade-Offs:**
  - Large $C$ / large $\gamma$ $\rightarrow$ complex boundary, low bias, high variance (overfits).
  - Small $C$ / small $\gamma$ $\rightarrow$ smooth boundary, high bias, low variance (underfits).

---

## 8. Comparison Table
| Aspect | SVM (RBF Kernel) | Linear SVM | Logistic Regression |
| :--- | :--- | :--- | :--- |
| **Decision Boundary** | Non-linear | Linear | Linear |
| **Loss Function** | Hinge Loss | Hinge Loss | Log Loss (Cross-Entropy) |
| **Training Complexity** | $O(n^2 d)$ to $O(n^3)$ | $O(nd)$ | $O(nd \cdot \text{epochs})$ |
| **Native Probabilities** | No (needs Platt scaling) | No | Yes (calibrated) |
| **Outlier Sensitivity** | Moderate (controlled by $C$) | Moderate | Moderate |

---

## 9. Real-World Usage
- **Bioinformatics & Genomics:** Classifying gene expression microarrays where $d \gg n$ (thousands of genes, hundreds of patients).
- **Text Classification (Linear SVM):** Fast, accurate baseline for high-dimensional sparse TF-IDF vectors.
- **Image/Handwriting Recognition (Classical CV):** Digits and object classification before deep CNNs dominated.

---

## 10. Common Misconceptions
- **"SVMs don't need feature scaling."** False. Distance-based kernels like RBF and the $L_2$ margin penalty $\|\mathbf{w}\|_2^2$ depend heavily on feature scales; unscaled features distort the margin.
- **"The kernel trick transforms the data and stores a huge matrix of new coordinates."** False. It computes the inner product in the higher-dimensional space directly without ever explicitly constructing the transformed vectors.
- **"Smaller $C$ means less regularization."** False. $C$ multiplies the *error* term, not the penalty term! Smaller $C$ = **stronger** regularization (wider margin, more violations allowed); larger $C$ = **weaker** regularization.

---

## 11. Quick Revision
- Maximizes the geometric margin $\frac{2}{\|\mathbf{w}\|_2}$ between classes; only **support vectors** determine the boundary.
- **Always scale features** before training an SVM.
- **Hyperparameter $C$:** small $C$ = wider margin (more regularization); large $C$ = narrower margin (less regularization).
- **RBF $\gamma$:** small $\gamma$ = wide, smooth influence; large $\gamma$ = tight, wiggly boundary (overfits).
- **Kernel trick:** computes $\phi(\mathbf{x}_i)^\top \phi(\mathbf{x}_j)$ implicitly via $K(\mathbf{x}_i, \mathbf{x}_j)$.
- Kernel SVM scales poorly ($O(n^2)$–$O(n^3)$) for large $n$; use Linear SVM or tree ensembles instead.
- **1-Minute Spoken Interview Answer:** "An SVM finds the separating hyperplane that maximizes the geometric margin—the distance to the closest points of each class, called support vectors. Because only support vectors define the boundary, SVMs are robust to points far from the decision boundary and generalize well in high-dimensional spaces. For noisy data, soft-margin SVM introduces a hyperparameter $C$ balancing margin width against classification errors, and for non-linear boundaries, the kernel trick like RBF computes dot products in an infinite-dimensional space without explicitly transforming features. Key caveats are that features must be scaled, kernel SVMs scale $O(n^2)$ to $O(n^3)$ with sample size, and outputs aren't native probabilities."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are support vectors, and what happens if you remove non-support-vector points?</summary>

- **Concise Answer (2–5 sentences):** Support vectors are the training points that lie on or inside the margin (having non-zero dual weights $\alpha_i > 0$). They are the only points that determine the position and orientation of the hyperplane. Removing any non-support-vector point does not change the learned decision boundary at all.
- **Go Deeper:** This sparsity in the dual solution is why SVMs only need to store support vectors at inference time.
- **Likely Follow-Up:** Does moving a support vector change the boundary? *Answer:* Yes, immediately.
- **Common Trap:** Thinking all training points contribute to the SVM boundary like in Logistic Regression.
</details>

<details>
<summary>2. [Basic] Explain the role of hyperparameters $C$ and $\gamma$ in an RBF SVM.</summary>

- **Concise Answer (2–5 sentences):** $C$ controls the penalty for misclassified or margin-violating points: a **large $C$** enforces a narrow margin with fewer training errors (low bias, high variance), while a **small $C$** allows a wider margin with more violations (higher bias, lower variance). $\gamma$ controls the width of the RBF kernel: a **large $\gamma$** gives each support vector a very narrow radius of influence (wiggly boundary, overfits), while a **small $\gamma$** gives a smooth, broad boundary.
- **Go Deeper:** They are typically tuned together on a log-grid (e.g., $C \in [0.1, 1, 10, 100]$, $\gamma \in [0.001, 0.01, 0.1, 1]$).
- **Likely Follow-Up:** What happens if $\gamma$ is way too large? *Answer:* Each training point forms an isolated island around itself—100% training accuracy, terrible test accuracy.
- **Common Trap:** Reversing $C$ (thinking $C$ is $\lambda$ in Ridge, whereas $C \propto 1/\lambda$).
</details>

<details>
<summary>3. [Basic] Why is feature scaling essential for SVMs?</summary>

- **Concise Answer (2–5 sentences):** SVMs maximize the geometric margin $\frac{2}{\|\mathbf{w}\|_2}$ and (with RBF/Polynomial kernels) compute Euclidean distances or dot products between feature vectors. A feature with a large numeric range will dominate the distance metric and distort the margin orientation.
- **Go Deeper:** Scaling (StandardScaler or MinMaxScaler) also speeds up the QP/SMO solver convergence.
- **Likely Follow-Up:** Should you fit the scaler on the full dataset before splitting? *Answer:* No—fit only on the training fold to prevent data leakage.
- **Common Trap:** Thinking linear SVMs don't need scaling (they still do, because $\|\mathbf{w}\|_2^2$ penalizes weights equally).
</details>

<details>
<summary>4. [Intermediate] What is the Kernel Trick, and what makes a function a valid kernel?</summary>

- **Concise Answer (2–5 sentences):** The Kernel Trick replaces dot products $\phi(\mathbf{x}_i)^\top \phi(\mathbf{x}_j)$ in the dual SVM formulation with a kernel function $K(\mathbf{x}_i, \mathbf{x}_j)$, allowing non-linear boundaries in high- (or infinite-) dimensional spaces without computing $\phi(\mathbf{x})$ explicitly. By **Mercer's Theorem**, a function $K$ is a valid kernel if it is symmetric and its Gram matrix $K_{ij} = K(\mathbf{x}_i, \mathbf{x}_j)$ is positive semi-definite for any finite set of points.
- **Go Deeper:** For example, $K(\mathbf{x}, \mathbf{z}) = (\mathbf{x}^\top \mathbf{z})^2$ in 2D corresponds to $\phi(x_1, x_2) = (x_1^2, \sqrt{2}x_1 x_2, x_2^2)$, computed in $O(d)$ instead of $O(d^2)$.
- **Likely Follow-Up:** Why is RBF said to map to an infinite-dimensional space? *Answer:* Expanding $e^{-\gamma \|\mathbf{x}-\mathbf{z}\|^2}$ via Taylor series yields an infinite sum of polynomial terms.
- **Common Trap:** Saying the kernel trick *reduces* dimensionality (it implicitly projects into a *higher*-dimensional space where data becomes linearly separable).
</details>

<details>
<summary>5. [Intermediate] Compare Logistic Regression and Linear SVM.</summary>

- **Concise Answer (2–5 sentences):** Both learn linear hyperplanes, but Logistic Regression minimizes **Log Loss** (every point contributes a non-zero gradient, outputting calibrated probabilities), whereas Linear SVM minimizes **Hinge Loss** + $L_2$ (points safely outside the margin have zero loss and zero gradient). In practice, their accuracies are often similar, with Logistic Regression preferred when probabilities are needed and SVM slightly more robust to points far from the boundary.
- **Go Deeper:** Log Loss decays exponentially for correctly classified points, never reaching exactly zero, while Hinge Loss is strictly zero for $y_i f(\mathbf{x}_i) \ge 1$.
- **Likely Follow-Up:** How do you get probabilities from an SVM? *Answer:* Platt scaling (fitting a 1D logistic regression on the SVM's raw decision scores via cross-validation).
- **Common Trap:** Saying SVM is always better than Logistic Regression.
</details>

<details>
<summary>6. [Intermediate] Why do kernel SVMs struggle on large datasets ($n > 100{,}000$)?</summary>

- **Concise Answer (2–5 sentences):** Solving the dual Quadratic Programming problem requires computing and caching the $n \times n$ kernel matrix, which takes $O(n^2)$ memory and $O(n^2)$ to $O(n^3)$ time. For $n = 100{,}000$, an $n \times n$ float64 matrix alone requires ~80 GB of RAM.
- **Go Deeper:** For large $n$, use a Linear SVM (`LinearSVC` or `SGDClassifier(loss='hinge')`) which runs in $O(nd)$, or use random Fourier features / Nyström approximation to approximate the RBF kernel.
- **Likely Follow-Up:** How does `SGDClassifier` avoid the $O(n^2)$ bottleneck? *Answer:* It optimizes the *primal* hinge loss directly via stochastic gradient descent.
- **Common Trap:** Confusing $d$ (feature count, where SVM excels) with $n$ (sample count, where kernel SVM struggles).
</details>

<details>
<summary>7. [Intermediate] How does SVM handle multiclass classification?</summary>

- **Concise Answer (2–5 sentences):** SVMs are natively binary, so multiclass is handled via decomposition: **One-vs-One (OvO)** trains $\frac{K(K-1)}{2}$ binary classifiers (each on a pair of classes) and uses majority voting, while **One-vs-Rest (OvR)** trains $K$ classifiers (each class vs. all others). `SVC` in scikit-learn defaults to OvO because each pair uses a smaller subset of data, making kernel training faster.
- **Go Deeper:** OvO scales better for kernel SVMs when $K$ is moderate, whereas `LinearSVC` defaults to OvR.
- **Likely Follow-Up:** What is a downside of OvO when $K$ is large (e.g., $K=1000$)? *Answer:* $\frac{1000 \times 999}{2} \approx 500{,}000$ models must be trained and queried.
- **Common Trap:** Claiming `SVC` uses Softmax by default.
</details>

<details>
<summary>8. [Advanced] Why does maximizing the margin $\frac{2}{\|\mathbf{w}\|_2}$ improve generalization?</summary>

- **Concise Answer (2–5 sentences):** From statistical learning theory (Vapnik-Chervonenkis theory), a larger margin restricts the effective **VC dimension** (capacity) of the hyperplane class. Specifically, for points inside a ball of radius $R$, the VC dimension of hyperplanes with margin $\gamma$ is bounded by $O(R^2 / \gamma^2)$, so maximizing $\gamma$ tightens the generalization error bound regardless of the ambient dimension $d$.
- **Go Deeper:** This explains why SVMs can generalize well even when $d > n$ (e.g., in infinite-dimensional RBF spaces), provided the margin is large.
- **Likely Follow-Up:** Why do we minimize $\frac{1}{2}\|\mathbf{w}\|_2^2$ instead of maximizing $\frac{2}{\|\mathbf{w}\|_2}$ directly? *Answer:* Minimizing $\frac{1}{2}\|\mathbf{w}\|_2^2$ is a smooth, convex quadratic objective with linear constraints.
- **Common Trap:** Giving only a hand-wavy geometric answer without connecting margin width to model capacity/VC dimension.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A linear SVM has $\mathbf{w} = (3, 4)$ and $b = -5$. What is the total margin width, and on which side of the boundary does $\mathbf{x} = (2, 1)$ lie?
- **Solution:** $\|\mathbf{w}\|_2 = \sqrt{3^2 + 4^2} = 5$. Margin width $= \frac{2}{5} = 0.4$. Score at $(2,1)$: $3(2) + 4(1) - 5 = 5 \ge 1$, so it lies on the **positive** side, outside the margin.

**Problem 2:** If a training point has $y_i = +1$ and raw score $f(\mathbf{x}_i) = 0.4$, what is its Hinge Loss?
- **Solution:** $\max(0, 1 - (+1)(0.4)) = 0.6$.

---

## 14. Further Reading
- [Scikit-Learn Support Vector Machines Documentation](https://scikit-learn.org/stable/modules/svm.html)
- [Stanford CS229 — Support Vector Machines](https://cs229.stanford.edu/main_notes.pdf)
- [Burges (1998) — A Tutorial on Support Vector Machines for Pattern Recognition](https://www.microsoft.com/en-us/research/publication/a-tutorial-on-support-vector-machines-for-pattern-recognition/)

---
**Navigation:** [Previous: Naive Bayes](./03-naive-bayes.md) | [Module Index](./README.md) | [Next: Decision Trees](./05-decision-trees.md)

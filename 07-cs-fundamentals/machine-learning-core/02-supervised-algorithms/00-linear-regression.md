# Linear Regression

> **Summary:** A parametric supervised learning algorithm that models a continuous target variable as a linear combination of input features by minimizing the sum of squared residuals.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Beginner |
| **Prerequisites** | [ML Foundations](../00-foundations/README.md) |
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
Linear Regression models the relationship between a scalar continuous target $y$ and one or more input features $\mathbf{x} = (x_1, x_2, \dots, x_d)$ using a linear equation:

```text
y_hat = w_0 + w_1 * x_1 + w_2 * x_2 + ... + w_d * x_d
```

Here, $w_0$ is the bias (intercept) and $w_1, \dots, w_d$ are the learned weights (coefficients). Training finds the parameter vector $\mathbf{w}$ that minimizes the Mean Squared Error (MSE) between predicted values $\hat{y}_i$ and true targets $y_i$.

---

## 2. Why It Exists
Real-world problems frequently require predicting continuous quantities—such as housing prices, server latency, or energy demand—from measurable inputs. Before reaching for complex black-box models, practitioners need a fast, interpretable, and mathematically well-understood baseline that establishes whether a linear signal exists and quantifies each feature's marginal effect.

---

## 3. Intuition & Analogy
Imagine stretching a rubber band across a scatter plot of points where each point is connected to a straight wooden rod by a vertical spring. Each spring pulls the rod up or down with force proportional to the distance squared. The rod settles at the unique angle and height where all upward and downward pulls balance out—that resting position is the Ordinary Least Squares (OLS) line.

---

## 4. How It Works
Linear Regression can be solved either analytically via the **Normal Equation** or iteratively via **Gradient Descent**.

```mermaid
flowchart LR
    A["Input Features X and Targets y"] --> B["Initialize Weights w"]
    B --> C["Compute Predictions y_hat = Xw"]
    C --> D["Compute Loss MSE = mean((y - y_hat)^2)"]
    D --> E{"Converged or Normal Eq?"}
    E -- "Gradient Descent" --> F["Update w := w - lr * grad(MSE)"]
    F --> C
    E -- "Normal Equation" --> G["w = (X^T X)^-1 X^T y"]
    G --> H["Final Linear Model"]
```

### Step-by-Step Mechanics
1. **Model Formulation:** Augment $\mathbf{X}$ ($n \times d$) with a column of ones for the intercept $w_0$, yielding $\mathbf{X} \in \mathbb{R}^{n \times (d+1)}$ and $\hat{\mathbf{y}} = \mathbf{X}\mathbf{w}$.
2. **Objective Function (OLS):** Minimize $J(\mathbf{w}) = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2 = \frac{1}{n} \|\mathbf{y} - \mathbf{X}\mathbf{w}\|_2^2$.
3. **Closed-Form Solution (Normal Equation):** Setting $\nabla_{\mathbf{w}} J(\mathbf{w}) = 0$ yields $\mathbf{w}^* = (\mathbf{X}^\top \mathbf{X})^{-1}\mathbf{X}^\top \mathbf{y}$, which takes $O(nd^2 + d^3)$ time.
4. **Iterative Solution (Gradient Descent):** When $d$ is large (e.g., $d > 10{,}000$) or $\mathbf{X}^\top \mathbf{X}$ is singular, update $\mathbf{w} \leftarrow \mathbf{w} - \eta \frac{2}{n}\mathbf{X}^\top(\mathbf{X}\mathbf{w} - \mathbf{y})$ until convergence.
5. **Regularization:** Add $L_2$ penalty $\lambda \|\mathbf{w}\|_2^2$ (Ridge) to handle multicollinearity, or $L_1$ penalty $\lambda \|\mathbf{w}\|_1$ (Lasso) to induce sparsity.

### Classical OLS Assumptions (LINE)
- **L**inearity: $E[y \mid \mathbf{x}]$ is linear in parameters $\mathbf{w}$.
- **I**ndependence: Observations and residuals are independent.
- **N**ormality: Residuals $\epsilon_i \sim \mathcal{N}(0, \sigma^2)$ (needed for confidence intervals/hypothesis tests, not for point predictions).
- **E**qual variance (Homoscedasticity): $\text{Var}(\epsilon_i \mid \mathbf{x}_i) = \sigma^2$ is constant across all $\mathbf{x}_i$.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Residual** | The difference between observed and predicted value: $e_i = y_i - \hat{y}_i$. |
| **Ordinary Least Squares (OLS)** | Estimation method that minimizes the sum of squared residuals. |
| **Normal Equation** | Closed-form matrix solution $\mathbf{w} = (\mathbf{X}^\top \mathbf{X})^{-1}\mathbf{X}^\top \mathbf{y}$. |
| **Multicollinearity** | High correlation among predictor features, inflating weight variance and making $\mathbf{X}^\top \mathbf{X}$ near-singular. |
| **Homoscedasticity** | Constant variance of error terms across all levels of independent variables. |
| **Ridge ($L_2$) / Lasso ($L_1$)** | Regularized linear regression variants adding squared or absolute weight penalties to prevent overfitting. |
| **$R^2$ (Coefficient of Determination)** | Proportion of target variance explained by the model: $1 - \frac{SS_{\text{res}}}{SS_{\text{tot}}}$. |

---

## 6. Worked Example / Numerical
Fit a simple linear regression $\hat{y} = w_0 + w_1 x$ to the 5 data points: $(1, 2), (2, 3), (3, 5), (4, 4), (5, 6)$.

1. **Compute Means:**
   - $\bar{x} = \frac{1 + 2 + 3 + 4 + 5}{5} = 3.0$
   - $\bar{y} = \frac{2 + 3 + 5 + 4 + 6}{5} = 4.0$

2. **Compute Slope $w_1$:**
   $$w_1 = \frac{\sum_{i=1}^5 (x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^5 (x_i - \bar{x})^2}$$
   - Numerator: $(-2)(-2) + (-1)(-1) + (0)(1) + (1)(0) + (2)(2) = 4 + 1 + 0 + 0 + 4 = 9$
   - Denominator: $(-2)^2 + (-1)^2 + 0^2 + 1^2 + 2^2 = 4 + 1 + 0 + 1 + 4 = 10$
   - $w_1 = \frac{9}{10} = 0.9$

3. **Compute Intercept $w_0$:**
   - $w_0 = \bar{y} - w_1 \bar{x} = 4.0 - 0.9(3.0) = 1.3$
   - Fitted line: $\hat{y} = 1.3 + 0.9x$

4. **Compute Predictions and MSE:**
   - Predictions $\hat{y}$: $[2.2, 3.1, 4.0, 4.9, 5.8]$
   - Residuals $y - \hat{y}$: $[-0.2, -0.1, +1.0, -0.9, +0.2]$
   - Squared residuals: $[0.04, 0.01, 1.00, 0.81, 0.04]$
   - $\text{MSE} = \frac{0.04 + 0.01 + 1.00 + 0.81 + 0.04}{5} = \frac{1.90}{5} = 0.38$

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Extremely fast training and $O(d)$ inference.
  - Highly interpretable: each $w_j$ is the expected change in $y$ per unit increase in $x_j$ (holding other features fixed).
  - Convex loss surface guarantees a unique global minimum (when $\mathbf{X}^\top \mathbf{X}$ is invertible or $L_2$-regularized).
- **Disadvantages:**
  - High bias if the true relationship is non-linear (underfits unless polynomial/interaction features are engineered).
  - Sensitive to outliers because squared error penalizes large residuals quadratically.
  - Unstable coefficients under multicollinearity.
- **Trade-Offs:**
  - Normal Equation gives an exact solution without tuning a learning rate, but scales poorly ($O(d^3)$) for high-dimensional data; Gradient Descent scales linearly in $d$ per step but requires feature scaling and learning-rate tuning.

---

## 8. Comparison Table
| Aspect | OLS Linear Regression | Ridge Regression ($L_2$) | Lasso Regression ($L_1$) | Polynomial Regression |
| :--- | :--- | :--- | :--- | :--- |
| **Penalty Term** | None | $\lambda \sum w_j^2$ | $\lambda \sum \|w_j\|$ | Optional ($L_1$/$L_2$) |
| **Feature Selection** | No | No (shrinks toward 0) | Yes (sets some $w_j = 0$) | Depends on penalty |
| **Handles Multicollinearity** | Poorly | Well | Selects one from group | Poorly without Ridge |
| **Closed-Form Solution** | Yes | Yes | No (iterative) | Yes (for fixed degree) |
| **Risk of Overfitting** | Low (unless $d \approx n$) | Very low | Low | High for large degree |

---

## 9. Real-World Usage
- **Baseline Modeling:** First benchmark in tabular regression pipelines before trying tree ensembles.
- **Econometrics & Finance:** Factor models (CAPM), elasticity estimation, and demand forecasting where coefficient interpretability and p-values matter.
- **Ad-Tech & Capacity Planning:** Estimating CPU/memory utilization vs. request rate, or revenue lift vs. ad spend.

---

## 10. Common Misconceptions
- **"Linear regression requires features to be normally distributed."** False. OLS assumes *residuals* are normal only for valid hypothesis tests and confidence intervals, not for point estimation or prediction.
- **"Linear regression can only model straight lines."** False. It must be linear in the *parameters* $\mathbf{w}$, not necessarily in the raw inputs $\mathbf{x}$. Adding $x^2$, $\log(x)$, or $x_1 x_2$ as features still yields a linear model.
- **"Higher $R^2$ always means a better model."** False. Adding any feature (even random noise) never decreases training $R^2$. Use Adjusted $R^2$ or cross-validated RMSE/MAE instead.

---

## 11. Quick Revision
- Models $\hat{y} = \mathbf{w}^\top \mathbf{x} + w_0$ by minimizing Mean Squared Error (MSE).
- Convex objective: unique global optimum via Normal Equation $\mathbf{w} = (\mathbf{X}^\top \mathbf{X})^{-1}\mathbf{X}^\top \mathbf{y}$ or Gradient Descent.
- Normal Equation complexity is $O(nd^2 + d^3)$; switch to Gradient Descent when $d$ is large.
- Feature scaling is not strictly required for OLS Normal Equation predictions, but is essential for Gradient Descent and regularized models (Ridge/Lasso).
- Multicollinearity inflates weight variance; fix with Ridge ($L_2$), PCA, or dropping correlated features.
- Outliers heavily skew OLS due to squared error; consider Huber loss or MAE if outliers are prevalent.
- **1-Minute Spoken Interview Answer:** "Linear regression predicts a continuous target as a weighted sum of input features by minimizing the mean squared error between predictions and true values. Because MSE is convex, it has a unique global minimum that we can solve analytically using the Normal Equation in $O(d^3)$ time or iteratively using Gradient Descent when the feature count is large. Its main strengths are speed, simplicity, and direct interpretability of coefficients, while its main limitations are assuming linearity in parameters, sensitivity to outliers due to squared error, and instability under multicollinearity—which we address using Ridge or Lasso regularization."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why do we minimize squared error instead of absolute error or raw error in OLS?</summary>

- **Concise Answer (2–5 sentences):** Raw errors cancel out positive and negative residuals, so minimizing their sum fails. Squared error penalizes both positive and negative errors, is smooth and differentiable everywhere (enabling a closed-form Normal Equation), and corresponds to Maximum Likelihood Estimation (MLE) under Gaussian noise.
- **Go Deeper:** Absolute error ($L_1$) is non-differentiable at zero and has no closed-form solution, though it is more robust to outliers. Squared error gives larger weight to large errors, which aligns with minimizing variance.
- **Likely Follow-Up:** When would you prefer MAE or Huber loss over MSE? *Answer:* When the dataset has heavy-tailed outliers that shouldn't dominate the fit.
- **Common Trap:** Saying "squared error is used because it's always better than MAE" without mentioning differentiability or outlier sensitivity.
</details>

<details>
<summary>2. [Basic] What is the difference between Normal Equation and Gradient Descent for Linear Regression?</summary>

- **Concise Answer (2–5 sentences):** The Normal Equation computes $\mathbf{w} = (\mathbf{X}^\top \mathbf{X})^{-1}\mathbf{X}^\top \mathbf{y}$ in one analytical step with no learning rate to tune, but requires $O(d^3)$ matrix inversion. Gradient Descent updates weights iteratively in $O(nd)$ per step, making it much faster when $d$ is large or when $\mathbf{X}^\top \mathbf{X}$ is non-invertible.
- **Go Deeper:** In practice, libraries like `scikit-learn` use SVD or QR decomposition rather than explicit matrix inversion for numerical stability.
- **Likely Follow-Up:** Does Gradient Descent require feature scaling? *Answer:* Yes, unscaled features create elongated loss contours that slow convergence.
- **Common Trap:** Forgetting that Normal Equation fails when $\mathbf{X}^\top \mathbf{X}$ is singular (e.g., $d > n$ or exact duplicate features) unless pseudo-inverse or $L_2$ regularization is used.
</details>

<details>
<summary>3. [Basic] What happens to Linear Regression if you add a duplicate feature?</summary>

- **Concise Answer (2–5 sentences):** The matrix $\mathbf{X}^\top \mathbf{X}$ becomes singular (non-invertible) because columns are linearly dependent, so there is no unique OLS solution—infinitely many weight pairs $(w_1, w_2)$ produce the exact same predictions.
- **Go Deeper:** Using Ridge regression ($L_2$) adds $\lambda \mathbf{I}$ to $\mathbf{X}^\top \mathbf{X}$, guaranteeing invertibility and splitting the weight evenly between the duplicate features.
- **Likely Follow-Up:** Does a duplicate feature hurt test-set predictions if we use Ridge? *Answer:* Predictions remain stable, though individual feature importances are diluted.
- **Common Trap:** Claiming the model crashes with no workaround, rather than explaining non-uniqueness and how Ridge/pseudo-inverse resolves it.
</details>

<details>
<summary>4. [Intermediate] How does Linear Regression relate to Maximum Likelihood Estimation (MLE)?</summary>

- **Concise Answer (2–5 sentences):** If we assume $y_i = \mathbf{w}^\top \mathbf{x}_i + \epsilon_i$ where $\epsilon_i \stackrel{\text{iid}}{\sim} \mathcal{N}(0, \sigma^2)$, then maximizing the log-likelihood of the data with respect to $\mathbf{w}$ reduces algebraically to minimizing $\sum (y_i - \mathbf{w}^\top \mathbf{x}_i)^2$, which is OLS.
- **Go Deeper:** Similarly, placing a zero-mean Gaussian prior on $\mathbf{w}$ and maximizing the posterior (MAP estimation) yields Ridge Regression, while a Laplace prior yields Lasso Regression.
- **Likely Follow-Up:** What noise distribution corresponds to minimizing MAE? *Answer:* A Laplace distribution on the residuals.
- **Common Trap:** Confusing the normality of *residuals* with normality of *input features*.
</details>

<details>
<summary>5. [Intermediate] Why does multicollinearity hurt Linear Regression, and how do you detect and fix it?</summary>

- **Concise Answer (2–5 sentences):** Multicollinearity means predictors are highly correlated, making $\mathbf{X}^\top \mathbf{X}$ ill-conditioned. Small changes in training data cause huge swings in estimated weights (high variance), even if predictions stay accurate. You detect it via Variance Inflation Factor (VIF > 5 or 10) or correlation matrices, and fix it by dropping redundant features, applying PCA, or using Ridge regularization.
- **Go Deeper:** When $\mathbf{X}^\top \mathbf{X}$ has near-zero eigenvalues, inverting it amplifies noise along those directions by $1/\lambda_{\min}$.
- **Likely Follow-Up:** Why does Ridge fix this better than Lasso if you want to keep all correlated features? *Answer:* Ridge shrinks correlated weights together; Lasso arbitrarily picks one and zeros the others.
- **Common Trap:** Saying multicollinearity ruins prediction accuracy on in-distribution test data—it primarily ruins *coefficient interpretability and stability*.
</details>

<details>
<summary>6. [Intermediate] Why doesn't $R^2$ alone tell you if a linear model is good?</summary>

- **Concise Answer (2–5 sentences):** $R^2$ never decreases when you add features to a training set, even pure noise, and a high $R^2$ can still occur on a non-linear dataset (like Anscombe's quartet). You should inspect residual plots for non-linear patterns, check Adjusted $R^2$, and evaluate RMSE/MAE on a held-out validation set.
- **Go Deeper:** Can $R^2$ be negative? Yes, on a test set (or if an intercept is omitted), if the model performs worse than predicting the constant mean $\bar{y}$.
- **Likely Follow-Up:** Write the formula for Adjusted $R^2$. *Answer:* $1 - (1 - R^2)\frac{n - 1}{n - d - 1}$.
- **Common Trap:** Thinking $R^2$ is always bounded between 0 and 1.
</details>

<details>
<summary>7. [Intermediate] Why must features be scaled before applying Ridge or Lasso, even though OLS predictions are scale-invariant?</summary>

- **Concise Answer (2–5 sentences):** In OLS, multiplying a feature by 10 simply divides its learned weight by 10, leaving predictions unchanged. In Ridge and Lasso, the penalty $\lambda \sum w_j^2$ or $\lambda \sum |w_j|$ penalizes weight magnitudes equally, so features with larger numeric scales (which naturally have smaller weights) get penalized less than features with small numeric scales.
- **Go Deeper:** Standardization (zero mean, unit variance) ensures every feature's coefficient is on a comparable scale before applying a uniform $\lambda$.
- **Likely Follow-Up:** Should you standardize the target $y$? *Answer:* Usually not necessary if an unpenalized intercept $w_0$ is included, though centering $y$ is common.
- **Common Trap:** Saying scaling is only for Gradient Descent speed and forgetting its effect on regularization penalties.
</details>

<details>
<summary>8. [Advanced] Under the Gauss-Markov theorem, what makes OLS the "BLUE" estimator, and when does it fail?</summary>

- **Concise Answer (2–5 sentences):** The Gauss-Markov theorem states that if errors have zero mean, are uncorrelated, and have equal variance (homoscedasticity), OLS is the Best Linear Unbiased Estimator (BLUE)—meaning it has the lowest variance among all linear unbiased estimators. It does *not* require normality of errors. However, OLS is no longer minimum-variance under heteroscedasticity or autocorrelation, and biased estimators like Ridge can achieve lower total MSE (via the bias-variance trade-off) when $d$ is large or features are collinear.
- **Go Deeper:** Under heteroscedasticity, Weighted Least Squares (WLS) is BLUE instead of OLS.
- **Likely Follow-Up:** How can Ridge beat BLUE if OLS has minimum variance among unbiased estimators? *Answer:* Ridge trades a small amount of bias for a much larger reduction in variance, lowering total MSE.
- **Common Trap:** Claiming Gauss-Markov requires Gaussian errors (normality is only needed for exact finite-sample $t$/$F$ tests, not BLUE).
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Given points $(1, 3), (2, 5), (3, 7)$, find the OLS line $\hat{y} = w_0 + w_1 x$ and its MSE.
- **Solution:** $\bar{x} = 2$, $\bar{y} = 5$. $w_1 = \frac{(-1)(-2) + 0 + (1)(2)}{(-1)^2 + 0 + 1^2} = \frac{4}{2} = 2$. $w_0 = 5 - 2(2) = 1$. Line: $\hat{y} = 1 + 2x$. All points lie exactly on the line, so $\text{MSE} = 0$.

**Problem 2:** A linear model predicts $\hat{y} = 10 + 0.5x$ where $x$ is measured in meters. If you convert $x$ to centimeters ($x_{\text{cm}} = 100x$), what are the new OLS weights $w_0'$ and $w_1'$?
- **Solution:** To keep $\hat{y}$ identical, $w_0' = 10$ and $w_1' = \frac{0.5}{100} = 0.005$.

---

## 14. Further Reading
- [Scikit-Learn Linear Models Documentation](https://scikit-learn.org/stable/modules/linear_model.html)
- [An Introduction to Statistical Learning (ISLR) — Chapter 3: Linear Regression](https://www.statlearning.com/)
- [Stanford CS229 Lecture Notes — Supervised Learning & Linear Regression](https://cs229.stanford.edu/main_notes.pdf)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Logistic Regression](./01-logistic-regression.md)

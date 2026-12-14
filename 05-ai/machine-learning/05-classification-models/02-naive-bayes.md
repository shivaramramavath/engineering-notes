# Naive Bayes Classifier (Model Card)

> A fast, generative probabilistic classifier that applies Bayes' theorem under the strong ("naive") assumption that all features are conditionally independent given the class label.

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Classification — Generative / Probabilistic) |
| **Level** | Beginner |
| **Prerequisites** | [`../01-foundations/`](../01-foundations/README.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (verified against `scikit-learn 1.9.1`) |
| **Library Baseline** | `scikit-learn 1.9.1` (`sklearn.naive_bayes.GaussianNB`, `MultinomialNB`, `BernoulliNB`) |

---

## Table of Contents
1. [What It Is](#1-what-it-is)
2. [When to Use (and When NOT to Use)](#2-when-to-use-and-when-not-to-use)
3. [Data It Needs (Inputs & Preprocessing)](#3-data-it-needs-inputs--preprocessing)
4. [How to Use It (Toolkit Call)](#4-how-to-use-it-toolkit-call)
5. [What It Produces (Outputs & Artifacts)](#5-what-it-produces-outputs--artifacts)
6. [Key Hyperparameters](#6-key-hyperparameters)
7. [Evaluation & Diagnostics](#7-evaluation--diagnostics)
8. [Pitfalls & Failure Modes](#8-pitfalls--failure-modes)
9. [Comparison with Nearest Alternatives](#9-comparison-with-nearest-alternatives)
10. [Interview Questions](#10-interview-questions)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is
- **Core Idea:** Naive Bayes models the joint distribution $P(\mathbf{x}, y) = P(y)\prod_{j=1}^d P(x_j \mid y)$ by assuming features are conditionally independent given $y$. In log-space (to prevent underflow):
  $$\hat{y} = \arg\max_{c} \left[ \log P(y=c) + \sum_{j=1}^d \log P(x_j \mid y=c) \right]$$
  - `GaussianNB` (registry key `gaussian_nb`): models continuous $x_j \mid y=c \sim \mathcal{N}(\mu_{c,j}, \sigma_{c,j}^2)$.
  - `MultinomialNB` / `BernoulliNB`: model word counts / binary indicators with Laplace/Lidstone smoothing $\alpha$ (classic text baseline).
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X["Training Data (X, y)"] --> P["Estimate Class Priors P(y)"]
    X --> L["Estimate Per-Feature Likelihoods P(x_j | y)"]
    P --> B["Combine via Bayes' Rule in Log-Space"]
    L --> B
    B --> Y["Argmax Class & Posterior Probabilities"]
```

- **Hand-Worked Numeric Example (`GaussianNB`):** Suppose 2 classes ($y \in \{0, 1\}$) with priors $P(0)=0.5, P(1)=0.5$, and 1 feature $x$:
  - Class $0$: $\mu_0 = 0, \sigma_0^2 = 1$. Class $1$: $\mu_1 = 2, \sigma_1^2 = 1$.
  - Given $x = 1.5$:
    - $P(x=1.5 \mid 0) = \frac{1}{\sqrt{2\pi}} e^{-(1.5-0)^2 / 2} \approx 0.3989 \cdot e^{-1.125} \approx 0.1295$.
    - $P(x=1.5 \mid 1) = \frac{1}{\sqrt{2\pi}} e^{-(1.5-2)^2 / 2} \approx 0.3989 \cdot e^{-0.125} \approx 0.3521$.
  - Unnormalized posteriors: $0.5 \times 0.1295 = 0.0648$ (class 0) vs $0.5 \times 0.3521 = 0.1761$ (class 1).
  - Normalized: $P(y=1 \mid x=1.5) = \frac{0.1761}{0.0648 + 0.1761} \approx 0.731$ $\implies$ predicts class `1`.
- **Complexity:** Training $O(N \cdot d)$ (single pass over data!), Inference $O(K \cdot d)$, Memory $O(K \cdot d)$.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You need an ultra-fast $O(N \cdot d)$ baseline on small data or high-dimensional text (`MultinomialNB` with `text_tfidf`).
  - Streaming / online updates are needed (`partial_fit`).
  - Features are approximately independent or rank-ordering matters more than exact probability calibration.
- **Avoid When:**
  - You need well-calibrated probabilities on tabular data with strongly correlated features (Naive Bayes double-counts correlated evidence, pushing probabilities toward $0$ and $1$).
  - Complex feature interactions (XOR-like rules) drive the target.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`../02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md).

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Binary & multiclass classification | `get_model("gaussian_nb")` |
| **Feature Types** | Continuous for `GaussianNB`; non-negative counts/TF-IDF for `MultinomialNB` | `build_preprocessor(...)` |
| **Min Data Size + Reason** | Very small ($N \ge 20\text{–}50$) — estimates only $2Kd$ scalar parameters | — |
| **Scaling** | Not required for `GaussianNB` (each feature has its own $\mu, \sigma^2$) | `numeric_unscaled` |
| **Native NaN** | Not supported — must impute | `SimpleImputer` in recipe |
| **Native Categoricals** | Not supported directly in `GaussianNB` (use `OrdinalEncoder` + `CategoricalNB` or OHE) | `categorical_onehot` |
| **Outlier Sensitivity** | Moderate–High for `GaussianNB` (outliers distort class $\mu$ and $\sigma^2$) | Outlier clipping / robust check |
| **Class Imbalance Sensitivity** | Moderate — controlled directly by learned or user-supplied `priors` | `priors` parameter |
| **Multicollinearity Sensitivity** | **High for calibration** (double-counts correlated features), low for ranking | Drop redundant features |
| **High-Dim Behavior** | Excellent for `MultinomialNB` on sparse text; `GaussianNB` works if `var_smoothing` is tuned | `text_tfidf` |
| **Needs Labels** | Yes | — |
| **Toolkit Recipe Name** | `numeric_unscaled` (or `numeric_scaled` / `text_tfidf` for `MultinomialNB`) | `build_preprocessor` |
| **Common Data Mistakes** | Passing negative values to `MultinomialNB`; using `GaussianNB` on binary sparse OHE features | Match variant to feature distribution |

---

## 4. How to Use It (Toolkit Call)

1. Choose `numeric_unscaled` (or `numeric_scaled`) for `GaussianNB` via `build_preprocessor`.
2. Build the pipeline with `"gaussian_nb"` (`var_smoothing` defaults to `1e-9`).
3. Fit and evaluate; if using probabilities for downstream decisions, check calibration.

```python
from ml_toolkit import build_preprocessor, build_training_pipeline, evaluate_classification
prep = build_preprocessor("numeric_unscaled", roles)
pipe = build_training_pipeline(prep, "gaussian_nb", var_smoothing=1e-9)
pipe.fit(X_train, y_train)
metrics = evaluate_classification(y_test, pipe.predict(X_test), pipe.predict_proba(X_test))
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** `predict(X)` returns `(N,)` class labels; `predict_proba(X)` returns `(N, K)` posterior probabilities; `predict_log_proba(X)` returns log posteriors.
- **Learned Artifacts:** `class_prior_`, `class_count_`, `theta_` (per-class feature means, shape `(K, d)`), `var_` (per-class variances, shape `(K, d)`).
- **Calibration / Uncertainty:** **Poorly calibrated** when features are correlated (probabilities cluster near 0 and 1). Calibrate with isotonic or Platt scaling ([`../13-postprocessing-toolkit/02-probability-calibration.md`](../13-postprocessing-toolkit/02-probability-calibration.md)).

---

## 6. Key Hyperparameters
> Defaults verified from `scikit-learn 1.9.1` (`registry_params.json`).

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `var_smoothing` | Portion of largest variance added to all variances for stability | `1e-09` | `1e-10` to `1e-1` (log scale) | Smooths likelihood curves, reduces overfitting to near-zero variance features | **Tune first** |
| `priors` | Prior probabilities of classes | `None` (learned) | `None` or array summing to 1 | Overrides empirical class frequencies (useful for known base-rate shift) | Medium |

*(For `MultinomialNB` / `BernoulliNB`, the key hyperparameter is `alpha=1.0` for Laplace/Lidstone smoothing.)*

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Accuracy, Macro-F1, ROC-AUC (often surprisingly strong even when log-loss is poor); see [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:** Compare ROC-AUC vs Log-Loss / Brier Score to detect overconfident probabilities from correlated features.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Overconfident probabilities | Great ROC-AUC, terrible Log-Loss | Correlated features violate conditional independence | Calibrate with `CalibratedClassifierCV` or switch to `logistic_regression` |
| Zero-variance crash / NaN | Numerical instability on constant features | Feature variance $\sigma_{c,j}^2 = 0$ in a class | Increase `var_smoothing` (e.g., `1e-6`) |
| Wrong Naive Bayes variant | Poor accuracy on sparse word counts | Used `GaussianNB` instead of `MultinomialNB` | Use `MultinomialNB` for counts/TF-IDF |
| Skewed continuous features | Poor fit in `GaussianNB` | Heavy-tailed data violates Gaussian assumption | Apply log/power transform before fitting |

---

## 9. Comparison with Nearest Alternatives

| Dimension | GaussianNB (`gaussian_nb`) | Logistic Regression (`logistic_regression`) | LDA (`lda`) |
| :--- | :--- | :--- | :--- |
| **Model Type** | Generative (diagonal cov) | Discriminative | Generative (shared full cov) |
| **Feature Correlation** | Ignored (assumes independence) | Handled natively | Modeled via covariance matrix |
| **Training Speed** | $O(N \cdot d)$ (fastest) | $O(N \cdot d \cdot \text{iters})$ | $O(N d^2 + d^3)$ |
| **Probability Calibration** | Often overconfident | Well-calibrated | Good if Gaussian holds |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What is "naive" about Naive Bayes?</summary>

- **Concise Answer:** It assumes all features are conditionally independent given the class label: $P(x_1, \dots, x_d \mid y) = \prod_{j=1}^d P(x_j \mid y)$, which is rarely true in real data.
- **Go Deeper:** This reduces parameter count from exponential/quadratic to linear $O(K \cdot d)$, making it fast and data-efficient even when $N$ is small.
- **Common Trap:** Saying features are *marginally* independent ($P(x_1, x_2) = P(x_1)P(x_2)$) — the assumption is *conditional* independence given $y$.
</details>

<details>
<summary>2. [Basic] Why can Naive Bayes still classify accurately even when features are correlated?</summary>

- **Concise Answer:** Classification only depends on whether the correct class has the *highest* posterior score (rank order), not on whether the probability values themselves are exact.
- **Go Deeper:** As long as the decision boundary sign stays intact, overconfident probabilities (e.g., 0.999 instead of 0.75) still yield the right hard prediction.
- **Common Trap:** Assuming high accuracy means Naive Bayes probabilities are safe for expected-value or risk scoring without calibration.
</details>

<details>
<summary>3. [Intermediate] What is the zero-frequency problem and how does smoothing solve it?</summary>

- **Concise Answer:** In discrete/text Naive Bayes, if a word never appears in class $c$ during training, $P(w \mid c) = 0$ wipes out the entire product $\prod_j P(x_j \mid c) = 0$ regardless of all other features. Laplace/Lidstone smoothing adds $\alpha > 0$ pseudocounts so no likelihood is ever zero.
- **Go Deeper:** In `GaussianNB`, `var_smoothing` plays an analogous role by adding a small floor to feature variances so division by zero never occurs.
- **Common Trap:** Setting `alpha=0` in `MultinomialNB` on text with unseen vocabulary at test time.
</details>

<details>
<summary>4. [Intermediate] Why is Naive Bayes computation done in log-space?</summary>

- **Concise Answer:** Multiplying hundreds or thousands of small probabilities ($< 1$) causes floating-point underflow to `0.0`; taking logs turns products into sums $\sum_j \log P(x_j \mid y)$ which are numerically stable.
- **Go Deeper:** `logsumexp` is then used to normalize log-posteriors back into valid probabilities.
- **Common Trap:** Multiplying raw likelihoods in a custom implementation and getting `0/0 = NaN`.
</details>

<details>
<summary>5. [Advanced] Compare Naive Bayes vs Logistic Regression as training set size $N \to \infty$.</summary>

- **Concise Answer:** Naive Bayes has lower variance and converges faster at very small $N$ ($O(\log d)$ samples), whereas Logistic Regression has lower asymptotic bias and outperforms Naive Bayes at large $N$ when independence is violated (Ng & Jordan, 2002).
- **Go Deeper:** They form a generative-discriminative pair: when Gaussian/independence assumptions hold, both converge to the same linear boundary, but LR wins when they don't.
- **Common Trap:** Using Naive Bayes as the final model on a 500k-row correlated tabular dataset when LR or GBDT is strictly better.
</details>

---

## 11. Further Reading
- [scikit-learn Naive Bayes User Guide](https://scikit-learn.org/stable/modules/naive_bayes.html)

---

**Navigation:** [Prev: 01 — k-NN Classifier](./01-knn-classifier.md) | [Module Index](./README.md) | [Next: 03 — SVM Classifier](./03-svm-classifier.md)

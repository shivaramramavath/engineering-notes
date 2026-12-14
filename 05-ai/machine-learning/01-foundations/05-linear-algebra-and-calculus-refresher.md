# Linear Algebra and Calculus Refresher

> Tabular ML represents data as matrices `X`, similarity as **dot products**, PCA as **eigendecomposition/SVD**, and training as **gradients & the chain rule** walking downhill.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [04 Probability & Statistics Refresher](./04-probability-and-statistics-refresher.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete |
| **Version Baseline** | Theory-only (track-wide) |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions](#4-interfaces--abstractions)
5. [Minimal Worked Numeric Example](#5-minimal-worked-numeric-example)
6. [Edge Cases & Pitfalls](#6-edge-cases--pitfalls)
7. [Best Practices](#7-best-practices)
8. [When to Use & Comparison](#8-when-to-use--comparison)
9. [Production Notes (Caching, Queues & Observability)](#9-production-notes-caching-queues--observability)
10. [Interview Questions](#10-interview-questions)
11. [Practice Exercises](#11-practice-exercises)
12. [Summary & Cheat Sheet](#12-summary--cheat-sheet)
13. [Further Reading](#13-further-reading)

---

## 1. What & Why
- **Definition:** Linear algebra manipulates vectors, matrices, norms, projections, and factorisations (`SVD`); multivariable calculus computes partial derivatives, gradients, Hessians, and the chain rule for optimisation.
- **Problem Statement:** Without geometric intuition for rank, multicollinearity (`X^T X` near-singular), vector norms, and gradient direction, linear models blow up numerically, PCA outputs are misinterpreted, and neural-net backprop feels like magic.
- **Real-World Relevance:** `OLS`, `Ridge`, `SVM`, `k-NN`, `k-Means`, `PCA`, `TruncatedSVD`, and `PyTorch` backpropagation are direct applications of these primitives.

---

## 2. Core Concepts
- **Vectors, Dot Products & Cosine Similarity:** `u . v = sum(u_i * v_i) = ||u|| * ||v|| * cos(theta)`. Measures alignment; `u . v = 0` means orthogonal (uncorrelated if centred).
- **Norms:**
  - **L1 (`||v||_1`):** `sum(|v_i|)` (Manhattan distance).
  - **L2 (`||v||_2`):** `sqrt(sum(v_i²))` (Euclidean length).
- **Rank & Multicollinearity:** Matrix `X` (`n x p`) has **full column rank** if no column is a linear combination of others. If columns are collinear, `X^T X` is singular (or ill-conditioned), making `(X^T X)^{-1}` unstable.
- **Eigenvalues & SVD:**
  - Symmetric covariance matrix `Sigma = U * Lambda * U^T`: eigenvectors `U` are principal directions; eigenvalues `Lambda` are variances along those axes.
  - **SVD (`X = U * S * V^T`):** Works on any rectangular matrix `X` without forming `X^T X` explicitly (numerically stabler).
- **Gradient & Chain Rule:**
  - Gradient `grad f(w)` points in the direction of **steepest ascent**; `-grad f(w)` points in the direction of **steepest descent**.
  - Chain rule: `dL/dw = (dL/dy_hat) * (dy_hat/dz) * (dz/dw)`—backpropagation caches intermediate activations to evaluate this in one backward pass.

---

## 3. How It Works Internally

```mermaid
flowchart LR
    A[Data Matrix X: n rows x p cols] --> B[Dot Products / Norms: Linear & Distance Models]
    A --> C[SVD / Eigendecomposition: PCA & Ridge Stability]
    B --> D[Gradient + Chain Rule: Iterative Optimisation]
```

1. **Projection Intuition (OLS):** Ordinary Least Squares projects target vector `y` orthogonally onto the column space of `X`, so the residual vector `e = y - X*w` is orthogonal to every feature column (`X^T (y - X*w) = 0`), giving the Normal Equations `X^T X w = X^T y`.
2. **Conditioning:** Ridge adds `lambda * I` to `X^T X`, lifting all eigenvalues by `+lambda` so the matrix is always strictly positive definite and invertible even when `p > n`.

---

## 4. Interfaces & Abstractions
- **Theory Companion:** [`../../../07-cs-fundamentals/machine-learning-core/11-cheatsheets/README.md`](../../../07-cs-fundamentals/machine-learning-core/11-cheatsheets/README.md)
- **Applied Modules:** `Ridge` (`04-regression-models/`), `PCA` / `TruncatedSVD` (`07-dimensionality-reduction-models/`), `MLP` (`11-neural-network-models/`).

---

## 5. Minimal Worked Numeric Example
1. **Dot Product & Cosine Similarity:** Let `u = (3, 4)` and `v = (4, 3)`:
   - `u . v = 3*4 + 4*3 = 24`.
   - `||u||_2 = sqrt(3² + 4²) = 5`; `||v||_2 = sqrt(4² + 3²) = 5`.
   - `cos(theta) = 24 / (5 * 5) = 0.96` (very aligned vectors).
2. **Chain Rule (Single Neuron):** `z = w * x`, `y_hat = z²`, `L = (y_hat - y)²`. Given `x = 2`, `w = 1`, `y = 10`:
   - Forward: `z = 1 * 2 = 2`, `y_hat = 2² = 4`, `L = (4 - 10)² = 36`.
   - Backward: `dL/dy_hat = 2*(4 - 10) = -12`; `dy_hat/dz = 2*z = 4`; `dz/dw = x = 2`.
   - `dL/dw = (-12) * 4 * 2 = -96` (increasing `w` sharply lowers `L`).

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Inverting `X^T X` directly with collinear features | Duplicate or sum-to-1 one-hot columns | Exploding weights (`±1e12`), `LinAlgError` | Drop redundant dummy (`drop="first"`) or use Ridge / SVD |
| Computing Euclidean distance in high dimensions (`p > 100`) | Curse of dimensionality | Ratio of nearest to farthest distance approaches `1` | Reduce dimensions (PCA) or use cosine/tree models |
| Exploding/vanishing gradients in deep chains | Multiplying many Jacobians `< 1` or `> 1` | `NaN` weights or frozen early layers | Use ReLU, residual connections, proper init, gradient clipping |
| Running PCA on unscaled features | Variance dominated by large-unit columns | PC1 just mirrors the column with largest numeric scale | Standardise (`StandardScaler`) before PCA |

---

## 7. Best Practices
- Use **SVD-based solvers** (`np.linalg.lstsq` / `scikit-learn` defaults) rather than explicitly inverting `X^T X`.
- Always **standardise** before PCA, k-NN, SVM, and L1/L2 linear models.
- Check for near-zero variance or perfectly collinear columns during preprocessing.

---

## 8. When to Use & Comparison

| Operation | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Euclidean (L2) Distance** | Dense scaled numeric features | Sparse high-dim text (TF-IDF) | Sensitive to magnitude & scale |
| **Cosine Similarity** | Sparse text/embedding vectors where direction > length | Magnitude itself carries meaning (e.g., spend) | Scale-invariant; ignores norm |
| **SVD / PCA** | Correlated dense numeric matrices | Sparse matrices (use `TruncatedSVD` instead of `PCA` to avoid densifying) | Captures max variance; linear projections only |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Cache `PCA` projection matrices (`components_`) and pre-normalised embedding vectors for fast cosine dot products.
- **Background Work:** Heavy `SVD` / `n x n` kernel computations belong in offline batch workers.
- **Telemetry:** Monitor `NaN`/`Inf` gradients in neural training and explained-variance drift in PCA pipelines.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does adding `lambda * I` in Ridge regression fix multicollinearity?</summary>

- **Concise Answer:** Multicollinearity causes `X^T X` to have near-zero eigenvalues, making `(X^T X)^{-1}` blow up. Adding `lambda * I` shifts every eigenvalue from `sigma_i²` to `sigma_i² + lambda`, guaranteeing invertibility and bounding coefficient variance.
- **Go Deeper:** In SVD terms, OLS divides by `sigma_i`, while Ridge scales by `sigma_i / (sigma_i² + lambda)`, smoothly damping tiny singular directions.
- **Common Trap:** Thinking Ridge drops collinear features—it keeps all of them and splits weight evenly among correlated copies.
</details>

<details>
<summary>2. [Intermediate] What is the geometric meaning of PCA's eigenvectors and eigenvalues?</summary>

- **Concise Answer:** Eigenvectors of the centred covariance matrix are mutually orthogonal axes ordered by maximum captured variance, and each corresponding eigenvalue equals the exact amount of variance along that axis.
- **Go Deeper:** `explained_variance_ratio_` is simply each eigenvalue divided by the sum of all eigenvalues.
- **Common Trap:** Forgetting to centre/standardise features before eigendecomposition, which mixes mean offset or unit scale into PC1.
</details>

<details>
<summary>3. [Intermediate] Why does the gradient point in the direction of steepest ascent?</summary>

- **Concise Answer:** By the first-order Taylor expansion, `f(w + delta) ≈ f(w) + grad_f(w) . delta`. By Cauchy-Schwarz, for a fixed step length `||delta||`, the dot product `||grad_f|| * ||delta|| * cos(theta)` is maximised when `theta = 0` (parallel to `grad_f`) and minimised when `theta = 180°` (parallel to `-grad_f`).
- **Go Deeper:** This only holds locally (infinitesimal steps), which is why large learning rates can overshoot minima along curved valleys.
- **Common Trap:** Confusing the gradient (a vector in parameter space) with the derivative of a scalar function.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Compute Ridge Shrinkage via Singular Value</summary>

- **Task:** If a feature direction has singular value `sigma = 0.1` and Ridge penalty `lambda = 1.0`, compare the OLS amplification factor `1 / sigma` vs. the Ridge factor `sigma / (sigma² + lambda)`.
- **Solution:** OLS amplifies noise by `1 / 0.1 = 10.0x`. Ridge scales it to `0.1 / (0.01 + 1.0) ≈ 0.099x`—a ~100x reduction in noise amplification.
</details>

---

## 12. Summary & Cheat Sheet
- **Dot Product / Cosine:** Measures alignment; `0` = orthogonal.
- **Multicollinearity:** Makes `X^T X` ill-conditioned; fixed by Ridge (`+lambda*I`) or SVD.
- **Gradient (`-grad L`):** Local steepest descent; **chain rule** propagates error backward through layers.

---

## 13. Further Reading
- [3Blue1Brown: Essence of Linear Algebra](https://www.3blue1brown.com/topics/linear-algebra)
- [CS Fundamentals: Cheatsheets & Math Refreshers](../../../07-cs-fundamentals/machine-learning-core/11-cheatsheets/README.md)

---

**Navigation:** [Prev: 04 Probability & Statistics Refresher](./04-probability-and-statistics-refresher.md) | [Module Index](./README.md) | [Next: 06 Evaluation Concepts](./06-evaluation-concepts.md)

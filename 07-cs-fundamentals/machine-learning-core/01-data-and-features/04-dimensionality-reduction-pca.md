# Dimensionality Reduction & PCA

> **Summary:** Principal Component Analysis (PCA) is an unsupervised linear dimensionality reduction technique that projects correlated high-dimensional features onto orthogonal axes (principal components) ordered by maximum retained variance.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [01-scaling-and-encoding.md](./01-scaling-and-encoding.md) |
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
**Dimensionality Reduction** maps data from $\mathbb{R}^p$ to $\mathbb{R}^k$ ($k \ll p$) while preserving essential structure. **Principal Component Analysis (PCA)** finds $k$ orthogonal unit vectors $v_1, \dots, v_k$ (Principal Components) such that projecting centered data $X$ onto them **maximizes retained variance** (equivalently, **minimizes squared reconstruction error** $\|X - X V_k V_k^T\|_F^2$).

## 2. Why It Exists
High-dimensional datasets suffer from correlated redundant features, high memory/compute costs, visualization limits (humans can only see 2D/3D), and the curse of dimensionality. PCA compresses $p$ correlated features into $k$ uncorrelated components, denoising data and speeding up downstream models.

## 3. Intuition & Analogy
Imagine photographing a **3D teapot** onto a **2D wall**:
- If you shine the flashlight straight down onto the lid, you just see a boring circle—you lose the handle and spout (low variance).
- If you shine the flashlight from the side, you capture the spout, body, and handle in one silhouette—the **maximum spread (variance)** of the 3D object's shadow!
PCA rotates the coordinate axes to find the camera angles that preserve the widest, most informative shadows.

## 4. How It Works
```mermaid
flowchart LR
    X[Raw X: n x p] --> Scale[1. Standardize: Mean=0, Std=1]
    Scale --> Cov[2. Compute Covariance Matrix Sigma = X^T X / n-1]
    Cov --> Eig[3. Eigendecomposition / SVD: Sigma v = lambda v]
    Eig --> Sort[4. Sort Eigenvectors by Descending Eigenvalue lambda]
    Sort --> TopK[5. Keep Top k Vectors W: p x k]
    TopK --> Proj[6. Project: Z = X W: n x k]
```

*(Note: Production libraries like scikit-learn compute PCA via **SVD** of the centered data matrix $X = U \Sigma V^T$ directly for better numerical stability and $O(\min(n^2p, np^2))$ efficiency, avoiding forming $X^TX$ explicitly.)*

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Principal Component (PC)** | Orthogonal linear combination of original features; $\text{PC}_1$ captures maximum variance, $\text{PC}_2$ captures maximum remaining orthogonal variance, etc. |
| **Eigenvalue ($\lambda_i$)** | Variance of the data projected onto the $i$-th principal component. |
| **Explained Variance Ratio** | $\frac{\lambda_i}{\sum_{j=1}^p \lambda_j}$: fraction of total dataset variance captured by $\text{PC}_i$. |
| **Loadings** | Weights in eigenvector $v_i$ showing how much each original feature contributes to $\text{PC}_i$. |
| **Scree Plot** | Plot of eigenvalues or cumulative explained variance vs. number of components $k$ (used to pick $k$, e.g., 95% threshold). |
| **t-SNE / UMAP** | Non-linear dimensionality reduction methods primarily used for 2D/3D visualization of clusters. |

## 6. Worked Example / Numerical
*(Verified via Python in `E:\Learning\cs-scratch\verify_ml_metrics.py`)*

Given 4 2D points: $(2, 1.5),\ (4, 4.5),\ (6, 5.5),\ (8, 8.5)$:
1. **Mean-Center:**
   - $\mu_x = (2+4+6+8)/4 = 5.0$, $\mu_y = (1.5+4.5+5.5+8.5)/4 = 5.0$.
   - Centered $X_c = [(-3, -3.5),\ (-1, -0.5),\ (1, 0.5),\ (3, 3.5)]$.
2. **Sample Covariance Matrix ($n-1 = 3$):**
   - $c_{xx} = \frac{(-3)^2 + (-1)^2 + 1^2 + 3^2}{3} = \frac{20}{3} = 6.6667$
   - $c_{yy} = \frac{(-3.5)^2 + (-0.5)^2 + 0.5^2 + 3.5^2}{3} = \frac{25}{3} = 8.3333$
   - $c_{xy} = \frac{10.5 + 0.5 + 0.5 + 10.5}{3} = \frac{22}{3} = 7.3333$
3. **Eigenvalues of $\Sigma = \begin{bmatrix} 6.6667 & 7.3333 \\ 7.3333 & 8.3333 \end{bmatrix}$:**
   - Trace $= 6.6667 + 8.3333 = 15.0000$; $\det = 6.6667 \times 8.3333 - 7.3333^2 = 1.7778$.
   - $\lambda = \frac{15 \pm \sqrt{15^2 - 4(1.7778)}}{2} = \frac{15 \pm 14.7611}{2} \implies \lambda_1 = 14.8805,\ \lambda_2 = 0.1195$.
4. **Explained Variance Ratio:**
   - $\text{PC}_1$: $14.8805 / 15.0 = \mathbf{99.20\%}$
   - $\text{PC}_2$: $0.1195 / 15.0 = \mathbf{0.80\%}$
   Dropping $\text{PC}_2$ reduces 2D to 1D while retaining **99.20%** of the variance!

## 7. Advantages, Disadvantages & Trade-Offs
- **Pros:** Removes multicollinearity (components are strictly orthogonal), compresses storage/compute, denoises minor variance, deterministic closed-form solution via SVD.
- **Cons:** **Loss of interpretability** (PCs are linear mixtures of all features), **unsupervised** (high-variance directions might be irrelevant noise with zero target signal!), **linear-only** (misses curved manifolds), and **sensitive to feature scaling**.

## 8. Comparison Table
| Method | Linear? | Supervised? | Preserves | Best Use Case |
| :--- | :---: | :---: | :--- | :--- |
| **PCA** | Yes | No | Global variance | Feature compression, denoising, decorrelation |
| **LDA** | Yes | **Yes** (uses $y$) | Class separability | Supervised dim. reduction ($k \le C - 1$) |
| **t-SNE** | No | No | Local neighborhoods | 2D/3D cluster visualization (not for downstream ML) |
| **UMAP** | No | Optional | Local + some global structure | Fast 2D/3D visualization & large-scale embeddings |

## 9. Real-World Usage
- **Genomics & Finance:** Compressing correlated SNP markers or yield-curve interest rates into 3 principal factors (level, slope, curvature).
- **Embeddings / Retrieval:** Compressing 1536-dim text embeddings down to 256-dim to slash vector-DB memory and search latency.

## 10. Common Misconceptions
1. **"PCA is a feature selection method."** — False! Feature selection keeps a subset of *original* columns; PCA is **feature extraction**—every PC is a linear combination of *all* original features, so you still have to collect all $p$ features at inference time!
2. **"Always apply PCA before tree models (XGBoost/Random Forest)."** — Usually hurts! Trees thrive on raw meaningful axis-aligned features; mixing them into diagonal PCs often degrades tree accuracy.
3. **"You don't need to standardize before PCA."** — False! Without scaling, a feature in millimeters (`variance = 10^8`) hijacks $\text{PC}_1$ completely.

## 11. Quick Revision
- PCA projects data onto **orthogonal** axes of **maximum variance** (minimum reconstruction error).
- **Must standardize** features ($\mu=0, \sigma=1$) before PCA unless all units are identical.
- Computed via **SVD** of centered $X$; eigenvalues $\lambda_i$ equal variance along $\text{PC}_i$.
- PCA is **unsupervised** and **linear**—high variance $\ne$ high predictive power for $y$.
- Fit PCA **only on training data** to prevent leakage.
- **1-Minute Spoken Interview Answer:** "PCA is an unsupervised linear dimensionality reduction technique that transforms correlated features into a smaller set of orthogonal principal components ordered by the variance they explain. Under the hood, after standardizing features to zero mean and unit variance, we compute the eigendecomposition of the covariance matrix—or more stably, the SVD of the centered data matrix—and project onto the top $k$ eigenvectors that retain, say, 95% of total variance. While PCA removes multicollinearity and speeds up downstream models, it is linear, unsupervised—meaning high-variance directions aren't guaranteed to predict $y$—and reduces feature interpretability."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why must you standardize features before running PCA?</summary>

- **Concise Answer (2–5 sentences):** PCA maximizes variance. If one feature is measured in millimeters (range $0$–$10,000$) and another in years (range $0$–$10$), the millimeter feature has millions of times larger variance purely due to units, causing $\text{PC}_1$ to align almost entirely with it. Standardizing to mean 0 and variance 1 gives every feature equal initial weight.
- **Go Deeper:** The one exception is when all features share the exact same physical unit and scale (e.g., pixel intensities $[0, 255]$ or embedding dimensions) and relative magnitude differences are meaningful.
- **Likely Follow-Up:** *What happens if you forget to center the data (mean = 0) before SVD?* — The first component points toward the data mean instead of the direction of maximum variance!
- **Common Trap:** Fitting `StandardScaler` + `PCA` on `X_train + X_test` together.
</details>

<details>
<summary>2. [Basic] How do you choose the number of principal components $k$?</summary>

- **Concise Answer (2–5 sentences):** The most common approach is setting a **cumulative explained variance threshold** (e.g., keep the smallest $k$ such that $\frac{\sum_{i=1}^k \lambda_i}{\sum_{j=1}^p \lambda_j} \ge 0.95$). Other methods include looking for an "elbow" in the Scree plot, or tuning $k$ directly via cross-validation on the downstream supervised task.
- **Go Deeper:** In scikit-learn, `PCA(n_components=0.95)` automatically selects the minimum $k$ explaining 95% of training variance.
- **Likely Follow-Up:** *If $p=100$ features and you keep $k=10$ PCs for 95% variance, do you need all 100 features at inference time?* — Yes! Each PC is a linear combination of all 100 original features.
- **Common Trap:** Confusing PCA with dropping 90 original columns—you still need all 100 inputs at serving time.
</details>

<details>
<summary>3. [Intermediate] Prove or explain why maximizing projected variance equals minimizing reconstruction error.</summary>

- **Concise Answer (2–5 sentences):** By the Pythagorean theorem on centered data, total squared norm $\sum \|x_i\|^2$ is constant and splits orthogonally into the squared norm along the $k$-dimensional subspace ($\sum \|P_k x_i\|^2$, the projected variance) plus the squared norm of the orthogonal residual ($\sum \|x_i - P_k x_i\|^2$, the reconstruction error). Therefore, maximizing projected variance simultaneously minimizes squared reconstruction error.
- **Go Deeper:** This duality is why PCA is equivalent to a linear single-layer Autoencoder trained with MSE loss!
- **Likely Follow-Up:** *How does a non-linear Autoencoder differ from PCA?* — With non-linear activations (ReLU/GELU), an Autoencoder learns curved manifolds rather than flat hyperplanes.
- **Common Trap:** Thinking PCA optimizes classification accuracy—it only optimizes L2 reconstruction / variance.
</details>

<details>
<summary>4. [Intermediate] When can PCA actually HURT a supervised ML model?</summary>

- **Concise Answer (2–5 sentences):** Because PCA is unsupervised, it discards low-variance directions—but sometimes the predictive signal for target $y$ lives in a low-variance component while high-variance directions are just noisy background! Additionally, PCA destroys individual feature interpretability and can hurt tree models by mixing clean axis-aligned features into oblique combinations.
- **Go Deeper:** A classic example: two classes separated by a tiny gap along $\text{PC}_2$ while spread widely along $\text{PC}_1$—keeping only $\text{PC}_1$ collapses both classes on top of each other!
- **Likely Follow-Up:** *What supervised linear alternative avoids this?* — **LDA (Linear Discriminant Analysis)** or **PLS (Partial Least Squares)**, which use $y$ to find directions maximizing class separation or covariance with $y$.
- **Common Trap:** Blindly inserting `PCA(0.95)` into every pipeline thinking dimensionality reduction always improves accuracy.
</details>

<details>
<summary>5. [Intermediate] Compare PCA vs. t-SNE vs. UMAP.</summary>

- **Concise Answer (2–5 sentences):** PCA is linear, deterministic, fast, preserves global variance/distances, and can project new unseen test points via $Z = X_{\text{new}} W$. t-SNE and UMAP are non-linear manifold methods that preserve local neighborhoods for 2D/3D cluster visualization; however, t-SNE is stochastic, slow ($O(n^2)$ or $O(n \log n)$), distorts global cluster sizes/distances, and cannot easily transform unseen test points.
- **Go Deeper:** UMAP is much faster than t-SNE, supports `.transform()` on new points, and better preserves global topology.
- **Likely Follow-Up:** *Should you feed t-SNE 2D coordinates into a classifier?* — Generally no; t-SNE optimizes visualization, not out-of-sample generalization, and distances between clusters aren't meaningful.
- **Common Trap:** Interpreting the gap size or cluster area in a t-SNE plot as true quantitative distance/variance.
</details>

<details>
<summary>6. [Intermediate] Why is SVD preferred over computing the covariance matrix $X^TX$ in PCA implementations?</summary>

- **Concise Answer (2–5 sentences):** Forming $X^TX$ explicitly squares the condition number of $X$, which loses numerical precision in floating-point arithmetic, and takes $O(np^2)$ memory/time even when $p \gg n$ (e.g., 100 images with 1,000,000 pixels). Truncated/randomized SVD operates directly on $X$ with better numerical stability and efficiency.
- **Go Deeper:** If $X = U \Sigma V^T$, the right singular vectors $V$ are the exact eigenvectors of $X^TX$, and the eigenvalues are $\lambda_i = \sigma_i^2 / (n-1)$.
- **Likely Follow-Up:** *How do you run PCA on 10 million rows that don't fit in RAM?* — **IncrementalPCA** (mini-batch SVD) or **Randomized PCA**.
- **Common Trap:** Trying to allocate a $100,000 \times 100,000$ covariance matrix in memory on high-dimensional text/image data.
</details>

<details>
<summary>7. [Advanced] What is Kernel PCA, and when would you use it?</summary>

- **Concise Answer (2–5 sentences):** Kernel PCA applies the kernel trick (e.g., RBF or polynomial kernel) to implicitly map non-linear data into a high-dimensional feature space and perform linear PCA there. It is useful when data lies on a non-linear manifold (like concentric circles) that linear PCA cannot unroll.
- **Go Deeper:** The trade-off is $O(n^2)$ memory and $O(n^3)$ time to compute and eigendecompose the $n \times n$ Gram matrix, limiting it to small-to-medium $n$.
- **Likely Follow-Up:** *What is a scalable alternative for non-linear dimensionality reduction?* — Deep Autoencoders or UMAP.
- **Common Trap:** Assuming Kernel PCA gives explicit feature loadings like linear PCA—it operates in dual space over sample similarities.
</details>

<details>
<summary>8. [Advanced] How does PCA handle missing values (`NaN`)?</summary>

- **Concise Answer (2–5 sentences):** Standard SVD-based PCA cannot accept `NaN`s and requires imputation beforehand. However, **Probabilistic PCA (PPCA)** via Expectation-Maximization (EM) or matrix-completion methods (Alternating Least Squares) can estimate principal components directly in the presence of missing entries.
- **Go Deeper:** In practice, if you impute with training column means before PCA, that's a reasonable baseline when missingness is low and MCAR.
- **Likely Follow-Up:** *Does PCA work on sparse matrices (like TF-IDF)?* — Standard PCA requires centering (`X - mean`), which destroys sparsity; use **`TruncatedSVD`** (LSA) without centering for sparse text matrices.
- **Common Trap:** Running `PCA()` on a sparse TF-IDF matrix and crashing RAM because centering turns it dense.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A PCA model on 5 features yields eigenvalues `[4.2, 2.1, 1.2, 0.3, 0.2]`. What is the explained variance ratio of $\text{PC}_1$, and how many components are needed to retain $\ge 90\%$ variance?

<details>
<summary>Solution 1</summary>

- Total variance $= 4.2 + 2.1 + 1.2 + 0.3 + 0.2 = 8.0$.
- $\text{PC}_1$ ratio $= 4.2 / 8.0 = 52.5\%$.
- Cumulative with 2 PCs: $(4.2 + 2.1)/8.0 = 6.3/8.0 = 78.75\%$.
- Cumulative with 3 PCs: $(6.3 + 1.2)/8.0 = 7.5/8.0 = 93.75\% \ge 90\%$.
- Answer: **3 components** needed.
</details>

**Problem 2:** You have a 50,000-column sparse TF-IDF matrix of customer reviews and want to reduce it to 100 dimensions. Should you use `PCA` or `TruncatedSVD`? Why?

<details>
<summary>Solution 2</summary>

Use **`TruncatedSVD`** (Latent Semantic Analysis). `PCA` subtracts the mean from every column, converting the sparse matrix into a dense $n \times 50,000$ matrix and blowing up RAM, whereas `TruncatedSVD` operates directly on sparse matrices without centering.
</details>

## 14. Further Reading
- [scikit-learn — Decomposing Signals in Components (PCA, TruncatedSVD)](https://scikit-learn.org/stable/modules/decomposition.html)
- [Jonathon Shlens — A Tutorial on Principal Component Analysis](https://arxiv.org/abs/1404.1100)

---
**Navigation:** [Previous: Handling Imbalanced Data](./03-imbalanced-data.md) | [Module Index](./README.md) | Next: —

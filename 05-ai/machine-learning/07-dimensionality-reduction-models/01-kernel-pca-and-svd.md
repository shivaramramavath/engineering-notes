# Kernel PCA & Truncated SVD — `kernel_pca`, `truncated_svd` (Model Card)

> Two essential extensions of PCA: `KernelPCA` unlocks non-linear manifolds via the kernel trick, while `TruncatedSVD` compresses large sparse matrices (TF-IDF, counts) without mean-centering.

| Metadata | Value |
| :--- | :--- |
| **Category** | Dimensionality Reduction (Non-linear Kernel / Linear Sparse) |
| **Level** | Intermediate |
| **Prerequisites** | [00-pca.md](./00-pca.md), [02-preprocessing-toolkit/10-text-preprocessing.md](../02-preprocessing-toolkit/10-text-preprocessing.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (verified in `E:\Learning\ML-scratch`) |
| **Library Baseline** | scikit-learn `1.9.1` (`KernelPCA`, `TruncatedSVD`) |

---

## Table of Contents
1. [What It Is](#1-what-it-is)
2. [When to Use (and When NOT to Use)](#2-when-to-use-and-when-not-to-use)
3. [Data It Needs (Inputs & Preprocessing)](#3-data-it-needs-inputs--preprocessing)
4. [How to Use It (Toolkit Call)](#4-how-to-use-it-toolkit-call)
5. [What It Produces (Outputs & Artifacts)](#5-what-it-produces-outputs--artifacts)
6. [Key Hyperparameters](#6-key-hyperparameters)
7. [Hand-Worked Numeric Example](#7-hand-worked-numeric-example)
8. [Evaluation & Diagnostics](#8-evaluation--diagnostics)
9. [Pitfalls & Failure Modes](#9-pitfalls--failure-modes)
10. [Comparison with Nearest Alternatives](#10-comparison-with-nearest-alternatives)
11. [Interview Questions](#11-interview-questions)
12. [Further Reading](#12-further-reading)

---

## 1. What It Is
- **Core Idea (`KernelPCA`):** Maps data $x \mapsto \phi(x)$ into a high-dimensional feature space and runs linear PCA there without ever computing $\phi(x)$ explicitly, using a kernel matrix $K_{ij} = k(x_i, x_j)$ (e.g., RBF or polynomial) centered in feature space ($\tilde{K}$).
- **Core Idea (`TruncatedSVD`):** Computes the rank-$k$ Singular Value Decomposition $X \approx U_k \Sigma_k V_k^\top$ **without subtracting column means**, preserving sparsity on CSR/CSC matrices. On TF-IDF text matrices, this is Latent Semantic Analysis (LSA).
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X1[Dense Scaled X] --> K[Centered Kernel Matrix K_tilde] --> KPCA[KernelPCA Top-k Eigenvectors]
    X2[Sparse Matrix e.g. TF-IDF] --> RSVD[Randomized SVD without Centering] --> TSVD[TruncatedSVD U_k Sigma_k]
```

- **Complexity:**
  - `KernelPCA`: Training $O(n^3)$ (or $O(n^2 k)$ with `arpack`/`randomized`), memory $O(n^2)$ for the kernel matrix; inference $O(n \cdot n_{\text{test}})$ (scales with training set size $n$).
  - `TruncatedSVD`: Training $O(\text{nnz}(X) \cdot k)$ with randomized SVD; inference $O(\text{nnz}(X_{\text{test}}) \cdot k)$; memory $O(p k)$.

---

## 2. When to Use (and When NOT to Use)
- **Use `KernelPCA` When:**
  - Data lies on a curved or concentric non-linear manifold (e.g., rings, spirals) and $n \lesssim 10{,}000$.
  - You need out-of-sample `.transform()` on a non-linear embedding (unlike `TSNE`).
- **Use `TruncatedSVD` When:**
  - Input is a large **sparse** matrix (TF-IDF, bag-of-words, user-item interactions) where centering would blow up RAM.
- **Avoid When:**
  - `KernelPCA` on $n > 20{,}000$ rows — $O(n^2)$ kernel matrix memory becomes prohibitive; use [`UMAP`](./03-umap.md) or an [Autoencoder](./05-autoencoder-pointer.md).
  - `TruncatedSVD` on unscaled dense tabular data with non-zero means — use [`PCA`](./00-pca.md) with `StandardScaler` instead.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`02-preprocessing-toolkit`](../02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md).

| Requirement | Detail | Toolkit Helper / Guidance |
| :--- | :--- | :--- |
| **Task Type** | Unsupervised dimensionality reduction | `kernel_pca`, `truncated_svd` |
| **Feature Types** | `KernelPCA`: dense numeric; `TruncatedSVD`: sparse or dense numeric | TF-IDF or numeric |
| **Minimum Data Size & Reason** | `KernelPCA`: $n \ge 50$, upper-bounded by $O(n^2)$ RAM; `TruncatedSVD`: any $n \ge k$ | — |
| **Feature Scaling** | `KernelPCA`: **Required** (RBF/poly kernels depend on distances); `TruncatedSVD`: **No** on sparse TF-IDF | `numeric_scaled` / `text_tfidf` |
| **Native `NaN` Handling** | Not supported — impute first | `SimpleImputer(strategy="median")` |
| **Native Categorical Handling** | Not supported — encode first | `OneHotEncoder` (`categorical_onehot`) |
| **Outlier Sensitivity** | `KernelPCA`: Moderate (RBF saturates for far points); `TruncatedSVD`: High (L2 norm) | Clip extremes on dense data |
| **Class Imbalance Sensitivity** | N/A (unsupervised) | — |
| **Multicollinearity Sensitivity** | `KernelPCA` & `TruncatedSVD` handle collinearity cleanly | — |
| **High-Dimensional Behavior ($p \gg n$)** | Both work well when $p \gg n$ (`KernelPCA` scales with $n$, `TruncatedSVD` scales with $\text{nnz}$) | — |
| **Needs Labels?** | No (unsupervised) | — |
| **Toolkit Recipe Name** | `numeric_scaled` (`KernelPCA`) / `text_tfidf` (`TruncatedSVD`) | `build_preprocessor(...)` |
| **Common Data Mistakes** | Calling `PCA` on sparse TF-IDF (crashes or densifies RAM), or forgetting `gamma` tuning in `KernelPCA` | Use `TruncatedSVD` for sparse |

---

## 4. How to Use It (Toolkit Call)
1. Choose `kernel_pca` for dense non-linear manifolds or `truncated_svd` for sparse/text matrices.
2. Preprocess dense inputs with `numeric_scaled` (`StandardScaler`) or text with `text_tfidf`.
3. Call `get_model("kernel_pca", kernel="rbf", gamma=0.5)` or `get_model("truncated_svd", n_components=2)`.
4. Fit on `X_train` only and transform `X_test`.
5. For `KernelPCA` inverse mapping, set `fit_inverse_transform=True` and tune `alpha`.

```python
from sklearn.datasets import load_iris
from ml_toolkit import get_model

X, _ = load_iris(return_X_y=True)
print("kpca:", get_model("kernel_pca").fit_transform(X).shape, "svd:", get_model("truncated_svd").fit(X).explained_variance_ratio_.round(4))
```

**Observed Output (scratch-verified):**
```text
kpca: (150, 2) svd: [0.5288 0.4485]
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Transform Output:** Dense `np.ndarray` of shape `(n_samples, n_components)`.
- **Fitted Attributes (`KernelPCA`):** `eigenvalues_`, `eigenvectors_`, `X_fit_` (stored training samples needed for `.transform()`), and `dual_coef_` (if `fit_inverse_transform=True`).
- **Fitted Attributes (`TruncatedSVD`):** `components_` (`V_k^T`), `explained_variance_`, `explained_variance_ratio_`, `singular_values_`.
- **Downstream Connection:** Pass reduced components to downstream estimators or [`13-postprocessing-toolkit`](../13-postprocessing-toolkit/README.md).

---

## 6. Key Hyperparameters

### `KernelPCA`
| Parameter | Meaning | Default (`registry_params.json`) | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `n_components` | Target dimensions | `None` (toolkit: `2`) | `2`–`50` | Retains more kernel eigenvectors | **1 (High)** |
| `kernel` | Kernel function | `'linear'` (toolkit: `'rbf'`) | `'rbf'`, `'poly'`, `'cosine'` | Controls non-linear geometry | **1 (High)** |
| `gamma` | RBF/poly/sigmoid kernel coefficient | `None` (`1/n_features`) | `1e-3`–`10.0` | Narrower locality; higher risk of overfitting | **1 (High)** |
| `degree` | Polynomial degree (when `kernel='poly'`) | `3` | `2`–`5` | Higher-order feature interactions | **2 (Medium)** |
| `fit_inverse_transform` | Learn pre-image ridge regression | `False` | `False`, `True` | Enables `.inverse_transform()` | **3 (Low)** |
| `alpha` | Ridge regularization for inverse transform | `1.0` | `1e-3`–`10.0` | Smoother, more regularized reconstruction | **3 (Low)** |

### `TruncatedSVD`
| Parameter | Meaning | Default (`registry_params.json`) | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `n_components` | Target dimensions | `2` | `2`–`300` (LSA: `100`–`300`) | Captures more variance/topics; slower | **1 (High)** |
| `algorithm` | SVD solver (`'randomized'` or `'arpack'`) | `'randomized'` | `'randomized'`, `'arpack'` | `'arpack'` is exact; `'randomized'` is faster | **2 (Medium)** |
| `n_iter` | Power iterations for `'randomized'` | `5` | `5`–`15` | More accurate singular vectors on flat spectra | **3 (Low)** |
| `n_oversamples` | Extra random vectors for `'randomized'` | `10` | `10`–`20` | Better approximation at slight memory cost | **4 (Low)** |

---

## 7. Hand-Worked Numeric Example
Consider two points $x_1 = [1, 0]^\top$, $x_2 = [0, 1]^\top$ under `KernelPCA` with RBF kernel $k(x, y) = \exp(-\gamma \|x - y\|^2)$ and $\gamma = 0.5$:
1. **Squared distance:** $\|x_1 - x_2\|^2 = (1-0)^2 + (0-1)^2 = 2$.
2. **Raw kernel matrix $K$:**
   $$K = \begin{bmatrix} 1 & e^{-0.5 \cdot 2} \\ e^{-0.5 \cdot 2} & 1 \end{bmatrix} = \begin{bmatrix} 1 & 0.3679 \\ 0.3679 & 1 \end{bmatrix}$$
3. **Centering in feature space** ($\tilde{K} = K - \mathbf{1}_n K - K \mathbf{1}_n + \mathbf{1}_n K \mathbf{1}_n$ where $\mathbf{1}_n = \frac{1}{2}\mathbf{1}\mathbf{1}^\top$):
   Each row/col mean is $(1 + 0.3679)/2 = 0.6839$, so:
   $$\tilde{K} = \begin{bmatrix} 0.3161 & -0.3161 \\ -0.3161 & 0.3161 \end{bmatrix}$$
4. **Eigenvalues:** $\lambda_1 = 0.6321$, $\lambda_2 = 0$. The 1D projection separates $x_1$ and $x_2$ symmetrically at $\pm \sqrt{0.6321 / 2} \approx \pm 0.562$.

---

## 8. Evaluation & Diagnostics
- **Primary Metrics:** `TruncatedSVD`: cumulative `explained_variance_ratio_`; `KernelPCA`: downstream CV score (since kernel eigenvalues live in RKHS, not original units) or reconstruction error when `fit_inverse_transform=True`.
- **Diagnostic Checks:** Verify `TruncatedSVD` component stability across `random_state` seeds; tune `gamma` in `KernelPCA` via downstream grid search (`../14-evaluation-toolkit/02-cross-validation-recipes.md`).

---

## 9. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **OOM with `KernelPCA`** | MemoryError on large datasets | $n \times n$ kernel matrix requires $8n^2$ bytes | Subsample, use `Nystroem` + `PCA`, or use `UMAP` |
| **Bad `gamma` in `KernelPCA`** | All points collapse or scatter randomly | Too small `gamma` $\to$ linear; too large `gamma` $\to$ identity kernel $K \approx I$ | Tune `gamma` on log scale (`1e-3` to `10`) |
| **Component 1 dominates `TruncatedSVD`** | First SVD axis tracks document length / row norm | Data is not centered, so PC1 points toward the data mean | L2-normalize rows (`TfidfVectorizer` does this by default) |
| **Expecting `.inverse_transform()` by default** | `NotFittedError` on `KernelPCA` | `fit_inverse_transform=False` by default | Set `fit_inverse_transform=True` |

---

## 10. Comparison with Nearest Alternatives

| Dimension | `KernelPCA` | `TruncatedSVD` | `PCA` | `TSNE` |
| :--- | :--- | :--- | :--- | :--- |
| **Linearity** | Non-linear | Linear | Linear | Non-linear |
| **Sparse Input Support** | Limited | **Yes (native)** | No | No |
| **Out-of-Sample `.transform()`** | Yes | Yes | Yes | **No** |
| **Memory Scaling** | $O(n^2)$ | $O(pk)$ | $O(pk)$ | $O(n)$ (Barnes-Hut) |

---

## 11. Interview Questions

<details>
<summary>1. [Basic] Why can't you pass a sparse TF-IDF matrix directly to `PCA` in scikit-learn?</summary>

- **Concise Answer:** `PCA` centers each feature by subtracting its mean, which turns all zeros into non-zeros and destroys sparsity, blowing up memory. `TruncatedSVD` skips centering and operates directly on sparse matrices.
- **Go Deeper:** In text mining, `TfidfVectorizer` + `TruncatedSVD` is known as Latent Semantic Analysis (LSA).
- **Common Trap:** Converting a 100k $\times$ 50k sparse matrix to `.toarray()` just to run `PCA`.
</details>

<details>
<summary>2. [Intermediate] Why does `KernelPCA` store `X_fit_` and take $O(n)$ per sample at inference time?</summary>

- **Concise Answer:** Because the projection axis in RKHS is expressed as a linear combination of mapped training points $\sum_i \alpha_i \phi(x_i)$. Transforming a new point $x_{\text{new}}$ requires evaluating $k(x_{\text{new}}, x_i)$ against all $n$ training points.
- **Go Deeper:** Unlike linear PCA (which stores a $p \times k$ matrix), `KernelPCA` is non-parametric in $n$.
- **Common Trap:** Assuming `KernelPCA.transform()` is $O(pk)$ like linear PCA.
</details>

<details>
<summary>3. [Intermediate] What happens to `KernelPCA` with an RBF kernel if `gamma` is set to a huge value (e.g., `1000`)?</summary>

- **Concise Answer:** $k(x_i, x_j) \approx 0$ for all $i \ne j$, so the kernel matrix approaches the identity matrix $I$. Every training point becomes orthogonal to every other point, destroying generalization.
- **Go Deeper:** New test points will have $k(x_{\text{new}}, x_i) \approx 0$ and project near the origin.
- **Common Trap:** Leaving `gamma=None` on unscaled features with huge magnitudes.
</details>

<details>
<summary>4. [Advanced] Why does `TruncatedSVD` on uncentered data have a lower `explained_variance_ratio_` on Iris than `PCA` in our scratch output (`0.5288` vs `0.9246`)?</summary>

- **Concise Answer:** Without mean-centering, the first singular vector aligns with the vector pointing from the origin to the data centroid, capturing the offset rather than variance around the mean.
- **Go Deeper:** `TruncatedSVD` reports the variance of the projected scores divided by total variance, while the first singular value is dominated by the mean shift.
- **Common Trap:** Comparing `TruncatedSVD` component 1 directly to `PCA` component 1 on uncentered dense data.
</details>

<details>
<summary>5. [Advanced] How does `KernelPCA` perform `inverse_transform` if the mapping $\phi(x)$ is infinite-dimensional (RBF)?</summary>

- **Concise Answer:** There is no exact analytical inverse (the "pre-image problem"). `KernelPCA` learns an approximate mapping from projected scores $Z$ back to input space $X$ using kernel ridge regression (`alpha`).
- **Go Deeper:** Requires `fit_inverse_transform=True` at fit time.
- **Common Trap:** Expecting exact reconstruction from `KernelPCA.inverse_transform`.
</details>

---

## 12. Further Reading
- [scikit-learn `KernelPCA` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.KernelPCA.html)
- [scikit-learn `TruncatedSVD` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.TruncatedSVD.html)

---

**Navigation:** [Prev: 00-pca.md](./00-pca.md) | [Module Index](./README.md) | [Next: 02-t-sne.md](./02-t-sne.md)

# t-SNE — `tsne` (Model Card)

> Non-linear manifold embedding that preserves local pairwise neighborhoods in 2D or 3D for exploratory visualization by minimizing KL divergence between high- and low-dimensional similarity distributions.

| Metadata | Value |
| :--- | :--- |
| **Category** | Dimensionality Reduction (Non-linear Manifold, Unsupervised) |
| **Level** | Intermediate |
| **Prerequisites** | [00-pca.md](./00-pca.md), [01-kernel-pca-and-svd.md](./01-kernel-pca-and-svd.md) |
| **Time to Read** | 20 minutes |
| **Status** | Complete (verified in `E:\Learning\ML-scratch`) |
| **Library Baseline** | scikit-learn `1.9.1` (`sklearn.manifold.TSNE`) |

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
- **Core Idea:** t-SNE converts Euclidean distances in high-dimensional space into conditional Gaussian probabilities $p_{j|i}$ (symmetrized to $p_{ij}$), and models similarities in 2D/3D using a heavy-tailed **Student-$t$ distribution with 1 degree of freedom** ($q_{ij} \propto (1 + \|y_i - y_j\|^2)^{-1}$). The heavy tail solves the "crowding problem" by giving moderately distant points extra room in 2D.
- **Mathematical Objective:** Minimize the Kullback–Leibler divergence via gradient descent:
  $$\mathcal{L} = \text{KL}(P \| Q) = \sum_{i \ne j} p_{ij} \log \frac{p_{ij}}{q_{ij}}$$
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X[Scaled X or Top-50 PCA] --> P[Gaussian Neighborhood Probs P_ij]
    P --> Init[PCA Init in 2D/3D]
    Init --> Opt[Gradient Descent on KL(P || Q) with Student-t Q_ij]
    Opt --> Y[2D/3D Embedding Y]
```

- **Complexity:** `method='barnes_hut'` takes $O(n \log n)$ time and $O(n)$ memory (for `n_components <= 3`); `method='exact'` takes $O(n^2)$ time and memory.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You want a 2D or 3D scatter plot to inspect local cluster structure, embeddings, or class separability.
  - Dataset size is small to medium ($n \lesssim 20{,}000$).
- **Avoid When:**
  - You need `.transform(X_test)` for out-of-sample inference — `TSNE` is **non-parametric** (`fit_transform` only; no `.transform()`).
  - You want to feed reduced features into a downstream classifier/clustering algorithm — use [`PCA`](./00-pca.md) or [`UMAP`](./03-umap.md) instead.
  - You need to interpret global inter-cluster distances or cluster sizes — t-SNE distorts both.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`02-preprocessing-toolkit`](../02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md).

| Requirement | Detail | Toolkit Helper / Guidance |
| :--- | :--- | :--- |
| **Task Type** | Unsupervised 2D/3D visualization (`dimred_no_transform`) | `model_key="tsne"` |
| **Feature Types** | Dense numeric (or precomputed distance matrix) | Numeric / PCA-compressed features |
| **Minimum Data Size & Reason** | $n > \text{perplexity}$ (typically $n \ge 30$–$100$); `perplexity` must be $< n$ | — |
| **Feature Scaling** | **Required** — uses Euclidean distance by default | `StandardScaler` (`numeric_scaled`) |
| **Native `NaN` Handling** | Not supported — raises `ValueError` | `SimpleImputer(strategy="median")` |
| **Native Categorical Handling** | Not supported — encode first | `OneHotEncoder` (`categorical_onehot`) |
| **Outlier Sensitivity** | Moderate — local Gaussian $\sigma_i$ adapts to local density | Clip extreme outliers |
| **Class Imbalance Sensitivity** | Low for local neighborhoods, though tiny classes may form small islands | — |
| **Multicollinearity Sensitivity** | Low, but high $p > 50$ slows distance computation and adds noise | Pre-reduce to 30–50 dims with `PCA` |
| **High-Dimensional Behavior ($p \gg n$)** | Suffers from distance concentration; always pre-reduce with `PCA` first | `PCA(n_components=50)` $\to$ `TSNE` |
| **Needs Labels?** | No (unsupervised; labels only used to color the resulting plot) | — |
| **Toolkit Recipe Name** | `numeric_scaled` | `build_preprocessor("numeric_scaled", roles)` |
| **Common Data Mistakes** | Setting `perplexity >= n_samples`, or running k-means on t-SNE coordinates | Check `perplexity < n`, visualize only |

---

## 4. How to Use It (Toolkit Call)
1. Standardize features with `numeric_scaled`; if $p > 50$, pre-reduce to 30–50 dimensions with `PCA` first.
2. Choose `perplexity` between `5` and `50` (strictly less than $n$; toolkit default is `5.0` for small test datasets).
3. Call `get_model("tsne", perplexity=30.0, random_state=42).fit_transform(X)`.
4. Plot the 2 columns colored by labels or metadata; never call `.transform()` (it does not exist).

```python
from sklearn.datasets import load_iris
from ml_toolkit import get_model

X, _ = load_iris(return_X_y=True)
print(get_model("tsne").fit_transform(X).shape)
```

**Observed Output (scratch-verified):**
```text
(150, 2)
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Transform Output:** `fit_transform(X)` returns `np.ndarray` of shape `(n_samples, n_components)` (typically 2 or 3). No `.transform()` or `.inverse_transform()` exists.
- **Fitted Attributes:**
  - `embedding_`: `(n_samples, n_components)` final coordinates.
  - `kl_divergence_`: final $\text{KL}(P \| Q)$ loss value (lower is better; useful for comparing multiple random seeds).
  - `n_iter_`: number of optimization iterations run.
- **Downstream Connection:** Use for visual inspection and error analysis (`../13-postprocessing-toolkit/10-error-analysis.md`), not as downstream model features.

---

## 6. Key Hyperparameters

| Parameter | Meaning | Default (`registry_params.json`) | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `perplexity` | Effective number of local neighbors | `30.0` (toolkit: `5.0`) | `5.0`–`50.0` | Shifts focus from very local to broader structure | **1 (High)** |
| `learning_rate` | Gradient descent step size | `'auto'` (`max(n/early_exag/4, 50)`) | `'auto'` or `10`–`1000` | Too high $\to$ uniform ball; too low $\to$ compressed cloud | **2 (Medium)** |
| `max_iter` | Maximum optimization iterations | `1000` | `500`–`2000` | Gives clusters more time to separate and stabilize | **2 (Medium)** |
| `early_exaggeration` | Multiplier on $P_{ij}$ in early iterations | `12.0` | `4.0`–`24.0` | Increases empty space between tight clusters | **3 (Low)** |
| `init` | Starting 2D layout (`'pca'` or `'random'`) | `'pca'` | `'pca'`, `'random'` | `'pca'` preserves global layout and improves reproducibility | **3 (Low)** |
| `angle` | Barnes-Hut speed/accuracy trade-off | `0.5` | `0.2`–`0.8` | Faster runtime at slight approximation cost | **4 (Low)** |

---

## 7. Hand-Worked Numeric Example
Suppose point $i$ has two neighbors $j, k$ at squared distances $d_{ij}^2 = 1$ and $d_{ik}^2 = 4$, with local bandwidth $2\sigma_i^2 = 2$:
1. **Unnormalized Gaussian similarities:**
   $$\exp(-1/2) \approx 0.6065, \quad \exp(-4/2) = e^{-2} \approx 0.1353$$
2. **Conditional probabilities:**
   $$p_{j|i} = \frac{0.6065}{0.6065 + 0.1353} = 0.8176, \quad p_{k|i} = 0.1824$$
3. **In 2D Student-$t$ space**, suppose current 2D squared distances are $\|y_i - y_j\|^2 = 1$ and $\|y_i - y_k\|^2 = 4$:
   $$(1 + 1)^{-1} = 0.50, \quad (1 + 4)^{-1} = 0.20 \implies q_{j|i} \approx 0.714, \; q_{k|i} \approx 0.286$$
   Because Student-$t$ has heavier tails than Gaussian, $q_{k|i} = 0.286 > p_{k|i} = 0.1824$, so the KL gradient pushes $y_k$ slightly farther away while pulling $y_j$ closer.

---

## 8. Evaluation & Diagnostics
- **Primary Metrics:** `kl_divergence_` (compare across runs with the same `perplexity`), and neighborhood preservation (**Trustworthiness** via `sklearn.manifold.trustworthiness(X, Y, n_neighbors=10)`).
- **Diagnostic Checks:** Always plot at 2–3 different `perplexity` values (e.g., `10`, `30`, `50`) to confirm clusters are real and not artifacts of one perplexity.

---

## 9. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Over-interpreting cluster sizes/distances** | Assuming two far-apart clusters are more different than close ones | t-SNE normalizes local density via $\sigma_i$, erasing global scale | Never infer cluster variance or inter-cluster distance from t-SNE |
| **Too-low perplexity** | Fake tiny "islands" appear in uniform noise | Small `perplexity` overfits local noise | Increase `perplexity` (e.g., `30`–`50`) and check stability |
| **Non-deterministic plots** | Layout changes every run | Non-convex optimization with random seed | Set `init='pca'` and fixed `random_state` |
| **Calling `.transform()`** | `AttributeError: 'TSNE' object has no attribute 'transform'` | t-SNE is non-parametric | Use `UMAP` or `PCA` if `.transform()` is needed |

---

## 10. Comparison with Nearest Alternatives

| Dimension | `TSNE` | `UMAP` | `PCA` |
| :--- | :--- | :--- | :--- |
| **Global Structure** | Poor | **Better** | **Best (linear)** |
| **Local Structure** | **Excellent** | **Excellent** | Limited (linear) |
| **Out-of-Sample `.transform()`** | No | **Yes** | **Yes** |
| **Speed on 100k rows** | Slow | **Fast** | **Fastest** |

---

## 11. Interview Questions

<details>
<summary>1. [Basic] Why does t-SNE use a Student-t distribution in 2D instead of a Gaussian?</summary>

- **Concise Answer:** To solve the **crowding problem**. Volume scales as $r^d$ in high dimensions, so a 2D area cannot fit all moderately distant neighbors at their true relative distances. The heavy-tailed Student-$t$ ($df=1$) lets moderately distant points sit farther apart in 2D without distorting local clusters.
- **Go Deeper:** In KL divergence $\sum p \log(p/q)$, $p_{ij}$ (Gaussian) decays exponentially while $q_{ij}$ (Cauchy/Student-$t$) decays polynomially.
- **Common Trap:** Thinking Student-$t$ is used in **both** high and low dimensions (Gaussian is used in high-D, Student-$t$ in low-D).
</details>

<details>
<summary>2. [Basic] Can you use t-SNE embeddings as input features for a production classifier?</summary>

- **Concise Answer:** No, because `TSNE` has no `.transform()` method to project new unseen test/production samples into the existing 2D space.
- **Go Deeper:** Even parametric t-SNE variants are rarely used as general feature extractors because t-SNE discards global metric structure.
- **Common Trap:** Fitting t-SNE on train+test combined and claiming it's valid for production.
</details>

<details>
<summary>3. [Intermediate] What does `perplexity` control, and what happens if it is too small or too large?</summary>

- **Concise Answer:** Perplexity ($\approx 2^{H(P_i)}$) controls the effective number of nearest neighbors each point considers. Too small creates artificial fragmented sub-clusters; too large merges distinct clusters together.
- **Go Deeper:** Typical useful range is `5` to `50`, and it must be strictly less than `n_samples`.
- **Common Trap:** Leaving `perplexity=30` when $n = 25$ (raises a `ValueError`).
</details>

<details>
<summary>4. [Intermediate] Why is it common practice to run PCA (e.g., to 50 dims) before t-SNE?</summary>

- **Concise Answer:** It speeds up pairwise distance computation, reduces high-dimensional noise, and mitigates the curse of dimensionality where Euclidean distances concentrate.
- **Go Deeper:** `init='pca'` also initializes the 2D layout deterministically from the top 2 PCs.
- **Common Trap:** Running t-SNE directly on 20,000 raw gene expression or TF-IDF features without PCA/SVD first.
</details>

<details>
<summary>5. [Advanced] Why are cluster sizes and distances between clusters in a t-SNE plot unreliable?</summary>

- **Concise Answer:** Each point $i$ adapts its own Gaussian bandwidth $\sigma_i$ to match the target `perplexity`, which equalizes local densities—expanding dense clusters and shrinking sparse ones.
- **Go Deeper:** Additionally, the KL gradient is asymmetric: it strongly penalizes putting nearby points far apart ($p_{ij}$ large, $q_{ij}$ small), but barely penalizes putting distant points at arbitrary separations.
- **Common Trap:** Running DBSCAN or k-means on t-SNE output and interpreting cluster tightness as real density.
</details>

---

## 12. Further Reading
- [scikit-learn `TSNE` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.manifold.TSNE.html)
- [How to Use t-SNE Effectively (Distill.pub)](https://distill.pub/2016/misread-tsne/)

---

**Navigation:** [Prev: 01-kernel-pca-and-svd.md](./01-kernel-pca-and-svd.md) | [Module Index](./README.md) | [Next: 03-umap.md](./03-umap.md)

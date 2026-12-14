# Autoencoders (Non-Linear Bottleneck Pointer) — Concept & Model Card

> Neural network architecture trained to reconstruct its input $X \approx \hat{X}$ through a low-dimensional **bottleneck** layer $z = f_{\text{enc}}(x)$, learning non-linear manifolds at scale. Full PyTorch implementations live in [Module 11: Neural Network Models](../11-neural-network-models/README.md).

| Metadata | Value |
| :--- | :--- |
| **Category** | Dimensionality Reduction (Non-linear Neural Bottleneck, Unsupervised) |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [00-pca.md](./00-pca.md), [11-neural-network-models](../11-neural-network-models/README.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete (conceptual pointer; PyTorch `2.14.1` baseline in Module 11) |
| **Library Baseline** | PyTorch `2.14.1` (see [Module 11](../11-neural-network-models/README.md)) |

---

## Table of Contents
1. [What It Is](#1-what-it-is)
2. [When to Use (and When NOT to Use)](#2-when-to-use-and-when-not-to-use)
3. [Data It Needs (Inputs & Preprocessing)](#3-data-it-needs-inputs--preprocessing)
4. [How to Use It (Module 11 Pointer)](#4-how-to-use-it-module-11-pointer)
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
- **Core Idea:** An autoencoder consists of an **encoder** $z = f_\theta(x) \in \mathbb{R}^k$ ($k < p$) and a **decoder** $\hat{x} = g_\phi(z) \in \mathbb{R}^p$ trained jointly to minimize reconstruction loss $\|x - \hat{x}\|_2^2$. Because $z$ has smaller dimension $k$ than $p$, the network cannot memorize the identity function and must compress shared structure into $z$.
- **Connection to PCA:** A **linear** autoencoder (no non-linear activations, MSE loss) spans the **exact same subspace** as [`PCA`](./00-pca.md)! Adding non-linear activations (ReLU, GELU, Tanh) lets the bottleneck bend to curved manifolds.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X[Input x in R^p] --> Enc[Encoder Layers + Non-linearity]
    Enc --> Z[Bottleneck Latent z in R^k]
    Z --> Dec[Decoder Layers + Non-linearity]
    Dec --> Xhat[Reconstruction x_hat in R^p]
```

- **Complexity:** Training $O(E \cdot n \cdot W)$ where $E$ is epochs and $W$ is total weights (mini-batch SGD scales linearly in $n$); inference $O(W_{\text{enc}})$ per sample; memory $O(W + B \cdot p)$ (does **not** build an $O(n^2)$ kernel matrix).

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Data is high-dimensional and non-linear (images, audio, spectrograms, large tabular datasets with $n > 50{,}000$) where `KernelPCA` runs out of memory.
  - You need a parametric encoder `.encode(X_new)` for fast out-of-sample inference, denoising, or anomaly detection via reconstruction error.
  - See [Module 11: Neural Network Models](../11-neural-network-models/README.md) for architecture recipes (MLP, Conv, Variational Autoencoder).
- **Avoid When:**
  - Dataset is small ($n < 5{,}000$) tabular data — `PCA`, `KernelPCA`, or `UMAP` will be faster, less prone to overfitting, and require far less tuning.
  - You only need a quick 2D exploratory scatter plot — use `TSNE` or `UMAP`.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`02-preprocessing-toolkit`](../02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md).

| Requirement | Detail | Toolkit Helper / Guidance |
| :--- | :--- | :--- |
| **Task Type** | Unsupervised / self-supervised representation learning | PyTorch (`../11-neural-network-models/README.md`) |
| **Feature Types** | Dense numeric, images, sequences | Numeric / tensors |
| **Minimum Data Size & Reason** | $n \ge 5{,}000$ preferred to avoid memorizing training samples | — |
| **Feature Scaling** | **Required** (`StandardScaler` for MSE loss; `[0, 1]` MinMax for BCE/sigmoid output) | `StandardScaler` (`numeric_scaled`) |
| **Native `NaN` Handling** | Not supported — impute before passing tensors | `SimpleImputer(strategy="median")` |
| **Native Categorical Handling** | Not supported natively — one-hot encode or use learned embeddings | `OneHotEncoder` (`categorical_onehot`) |
| **Outlier Sensitivity** | Moderate–High with MSE loss; use Huber/L1 loss for robustness | Clip extremes or use Huber loss |
| **Class Imbalance Sensitivity** | N/A (unsupervised), though rare modes may have higher reconstruction error | — |
| **Multicollinearity Sensitivity** | Handles collinearity well by compressing redundant features into $z$ | — |
| **High-Dimensional Behavior ($p \gg n$)** | Prone to overfitting without regularization (dropout, weight decay, denoising) | Add weight decay / bottleneck |
| **Needs Labels?** | No (self-supervised: target is $X$ itself) | — |
| **Toolkit Recipe Name** | `numeric_scaled` or `image_basic` | `build_preprocessor("numeric_scaled", roles)` |
| **Common Data Mistakes** | Over-parameterized bottleneck ($k \ge p$) with zero regularization (learns trivial identity copy) | Enforce $k \ll p$ or add noise/KL penalty |

---

## 4. How to Use It (Module 11 Pointer)
1. Preprocess tabular inputs with `build_preprocessor("numeric_scaled", roles)` (or normalize images to `[0, 1]` / `[-1, 1]`).
2. Design a symmetric encoder–decoder network in PyTorch (see [`../11-neural-network-models/README.md`](../11-neural-network-models/README.md)) with bottleneck width $k \ll p$.
3. Train with AdamW and MSE (or BCE) reconstruction loss, monitoring validation reconstruction loss for early stopping.
4. Extract latent representations $z = f_\theta(x)$ from the encoder for downstream tasks, or use $\|x - \hat{x}\|^2$ for anomaly scoring.

> *No code block is included here; full PyTorch `nn.Module` autoencoder implementations live in [`../11-neural-network-models/README.md`](../11-neural-network-models/README.md).*

---

## 5. What It Produces (Outputs & Artifacts)
- **Latent Embedding:** $Z = f_\theta(X)$ of shape `(n_samples, k)` from the bottleneck layer.
- **Reconstruction:** $\hat{X} = g_\phi(Z)$ of shape `(n_samples, p)`.
- **Anomaly Score:** Per-sample reconstruction error $e_i = \|x_i - \hat{x}_i\|_2^2$ (see [`../13-postprocessing-toolkit/07-anomaly-score-to-alert.md`](../13-postprocessing-toolkit/07-anomaly-score-to-alert.md)).

---

## 6. Key Hyperparameters

| Parameter | Meaning | Typical Default | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `latent_dim` ($k$) | Bottleneck dimension | `8`–`32` | `2`–`256` | Lower reconstruction error; less compression | **1 (High)** |
| `hidden_dims` | Encoder/decoder layer widths | `[128, 64]` | `[64]`–`[512, 256]` | Higher non-linear capacity; higher overfitting risk | **1 (High)** |
| `learning_rate` | Optimizer step size (AdamW) | `1e-3` | `1e-4`–`3e-3` | Faster initial descent; risk of unstable loss | **2 (Medium)** |
| `weight_decay` | L2 regularization on weights | `1e-4` | `0.0`–`1e-2` | Prevents memorization on smaller datasets | **2 (Medium)** |
| `noise_std` | Gaussian noise added to input (Denoising AE) | `0.0` | `0.05`–`0.3` | Forces robust manifold learning instead of identity copy | **3 (Low)** |

---

## 7. Hand-Worked Numeric Example
Consider a 1-hidden-layer **linear** autoencoder compressing $x = [2, 2]^\top \in \mathbb{R}^2$ to $k = 1$:
1. **Encoder** with weights $w_{\text{enc}} = [0.5, 0.5]$:
   $$z = w_{\text{enc}} x = 0.5(2) + 0.5(2) = 2.0$$
2. **Decoder** with weights $w_{\text{dec}} = [1.0, 1.0]^\top$:
   $$\hat{x} = w_{\text{dec}} z = \begin{bmatrix} 1.0 \\ 1.0 \end{bmatrix} \cdot 2.0 = \begin{bmatrix} 2.0 \\ 2.0 \end{bmatrix}$$
3. **MSE Reconstruction Loss:**
   $$\mathcal{L} = \frac{1}{2} \|x - \hat{x}\|_2^2 = 0$$
   If $x = [2, 0]^\top$, then $z = 1.0$ and $\hat{x} = [1, 1]^\top$, projecting onto the $45^\circ$ diagonal—just like 1D PCA! Adding `ReLU`/`Tanh` layers lets the bottleneck represent curved paths instead of straight lines.

---

## 8. Evaluation & Diagnostics
- **Primary Metrics:** Validation MSE/MAE reconstruction loss, and downstream task CV score using $z$ as features (`../14-evaluation-toolkit/00-metrics-by-task.md`).
- **Diagnostic Checks:** Plot train vs. validation reconstruction loss to catch memorization; inspect reconstructed samples $\hat{x}$ visually (for images) or per-feature $R^2$ (for tabular).

---

## 9. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Identity memorization** | Train & val MSE $\approx 0$, but $z$ is useless | Bottleneck too wide or network too deep without regularization | Shrink `latent_dim` ($k \ll p$), add noise (Denoising AE), or weight decay |
| **Posterior collapse (VAE)** | Latent $z$ ignored by decoder | KL term dominates early training | Use KL annealing or $\beta$-VAE (`beta < 1`) |
| **Scale mismatch at output** | Decoder saturates or clips values | Output activation (`sigmoid`) doesn't match input range (`StandardScaler`) | Use linear output with `StandardScaler`, or `sigmoid` with `[0, 1]` inputs |
| **Overkill on small tabular data** | Worse downstream score than PCA | Too few samples to fit non-linear weights | Fall back to `PCA` or `UMAP` |

---

## 10. Comparison with Nearest Alternatives

| Dimension | Autoencoder | `PCA` | `KernelPCA` | `UMAP` |
| :--- | :--- | :--- | :--- | :--- |
| **Non-linearity** | **Yes (arbitrary)** | No (linear) | Yes (fixed kernel) | Yes (manifold graph) |
| **Scalability ($n > 100\text{k}$)** | **Yes (mini-batch SGD)** | **Yes** | No ($O(n^2)$) | **Yes** |
| **Out-of-Sample `.transform()`** | **Yes ($O(1)$ forward pass)** | **Yes** | Slow ($O(n)$) | Yes |
| **Tuning Effort** | High | **Low** | Moderate | Moderate |

---

## 11. Interview Questions

<details>
<summary>1. [Basic] How does a linear autoencoder relate to PCA?</summary>

- **Concise Answer:** A single-bottleneck linear autoencoder trained with MSE loss learns weights that span the **exact same $k$-dimensional subspace** as the top $k$ principal components of PCA.
- **Go Deeper:** Unlike PCA, the learned basis vectors in a linear autoencoder are not necessarily orthogonal or ordered by variance unless explicit orthogonality/hierarchical constraints are added.
- **Common Trap:** Thinking a linear autoencoder can beat PCA on reconstruction error—PCA is the global optimum for rank-$k$ linear reconstruction.
</details>

<details>
<summary>2. [Intermediate] What happens if the bottleneck dimension $k \ge p$ in a standard autoencoder, and how do Denoising/Sparse Autoencoders prevent trivial copying?</summary>

- **Concise Answer:** Without constraints, an overcomplete autoencoder ($k \ge p$) can simply learn the identity function $g(f(x)) = x$ and extract no useful structure.
- **Go Deeper:** Denoising autoencoders corrupt the input ($x + \epsilon$) and train to reconstruct clean $x$; sparse autoencoders add an L1/KL sparsity penalty on $z$. Both force the model to capture the underlying data manifold even when $k \ge p$.
- **Common Trap:** Assuming any autoencoder with $k < p$ automatically generalizes—an overly deep encoder/decoder can still memorize a small training set.
</details>

<details>
<summary>3. [Intermediate] When would you choose an autoencoder over `KernelPCA` for non-linear dimensionality reduction?</summary>

- **Concise Answer:** Whenever $n$ is large ($> 20{,}000$ rows) or input is structured (images/audio), because `KernelPCA` requires $O(n^2)$ memory and $O(n)$ per test sample at inference, whereas an autoencoder trains in mini-batches and runs inference in $O(1)$ with respect to $n$.
- **Go Deeper:** Autoencoders can also use convolutional or transformer layers tailored to image/sequence inductive biases.
- **Common Trap:** Using an autoencoder on a 500-row tabular dataset where `KernelPCA` or `PCA` is much more sample-efficient.
</details>

<details>
<summary>4. [Advanced] What is the difference between a standard Autoencoder and a Variational Autoencoder (VAE)?</summary>

- **Concise Answer:** A standard autoencoder maps $x$ to a deterministic point $z$; a VAE maps $x$ to a distribution $q_\phi(z|x) = \mathcal{N}(\mu(x), \sigma^2(x))$ and regularizes it toward a prior $\mathcal{N}(0, I)$ via KL divergence, enabling smooth latent interpolation and sampling.
- **Go Deeper:** The reparameterization trick ($z = \mu + \sigma \odot \epsilon$) allows gradients to flow through stochastic sampling.
- **Common Trap:** Trying to generate realistic new samples by sampling random $z \sim \mathcal{N}(0, I)$ from a **standard** (non-variational) autoencoder—its latent space has unregularized gaps.
</details>

<details>
<summary>5. [Advanced] How can an autoencoder be used for unsupervised anomaly detection?</summary>

- **Concise Answer:** Train the autoencoder only on normal data. At inference, normal samples reconstruct with low MSE, while anomalies (which lie off the learned normal manifold) yield high reconstruction error $\|x - \hat{x}\|_2^2$.
- **Go Deeper:** Thresholds are calibrated on held-out validation reconstruction errors (e.g., 99th percentile).
- **Common Trap:** Training the autoencoder with anomalies mixed in and high capacity, allowing it to reconstruct anomalies well too.
</details>

---

## 12. Further Reading
- [Module 11: Neural Network Models](../11-neural-network-models/README.md)
- [PyTorch Tutorials](https://pytorch.org/tutorials/)

---

**Navigation:** [Prev: 04-lda-as-reduction.md](./04-lda-as-reduction.md) | [Module Index](./README.md) | [Next: Module 08](../08-anomaly-detection-models/README.md)

# CNN for Images (Model Card)

> A Convolutional Neural Network using spatial weight sharing (`Conv2d`), normalization (`BatchNorm2d`), downsampling (`MaxPool2d` / `AdaptiveAvgPool2d`), and residual connections for image classification and feature extraction.

| Metadata | Value |
| :--- | :--- |
| **Category** | Deep Learning — Computer Vision |
| **Level** | Intermediate |
| **Prerequisites** | [`00-training-loop-toolkit.md`](./00-training-loop-toolkit.md), [`01-mlp-for-tabular-data.md`](./01-mlp-for-tabular-data.md) |
| **Time to Read** | 20 minutes |
| **Status** | Complete (verified against `PyTorch 2.14.1+cpu`) |
| **Library Baseline** | `PyTorch 2.14.1+cpu` (`nn.Conv2d`, `nn.BatchNorm2d`, `nn.AdaptiveAvgPool2d`) |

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
- **Core Idea:** Instead of flattening an image into a huge vector, a `Conv2d` layer slides $C_{\text{out}}$ small learnable kernels ($k \times k \times C_{\text{in}}$) across height and width. Weight sharing gives **translation equivariance** and dramatically fewer parameters than an MLP. Stacking `Conv2d -> BatchNorm2d -> ReLU -> Pool` builds hierarchical features (edges $\to$ textures $\to$ parts $\to$ objects), followed by `AdaptiveAvgPool2d((1, 1))` and a `Linear` classifier head.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    I["Image Tensor (B, C, H, W)"] --> C1["Conv2d(k=3, pad=1) + BN + ReLU"]
    C1 --> P1["MaxPool2d / Stride-2 Downsample"]
    P1 --> C2["Deeper Conv / Residual Blocks"]
    C2 --> GAP["AdaptiveAvgPool2d(1, 1) + Flatten"]
    GAP --> FC["Linear(C_out, num_classes)"]
```

- **Hand-Worked Numeric Example (`Conv2d` Output Value & Shape):** Given a single-channel $4 \times 4$ input patch, $3 \times 3$ kernel $\mathbf{K} = \begin{bmatrix} 1 & 0 & -1 \\ 1 & 0 & -1 \\ 1 & 0 & -1 \end{bmatrix}$ (vertical edge detector), bias $b = 0$, `stride=1`, `padding=0`:
  1. Output spatial size: $\lfloor (4 + 2(0) - 3) / 1 \rfloor + 1 = 2 \implies 2 \times 2$ output map.
  2. If the top-left $3 \times 3$ window is $\begin{bmatrix} 10 & 10 & 0 \\ 10 & 10 & 0 \\ 10 & 10 & 0 \end{bmatrix}$, the dot product is $(10+10+10) - (0+0+0) = 30$, detecting a strong vertical edge.
- **Complexity:** Per conv layer $O(H_{\text{out}} W_{\text{out}} C_{\text{in}} C_{\text{out}} k^2)$ FLOPs; parameters $O(C_{\text{in}} C_{\text{out}} k^2)$ (independent of image resolution $H \times W$).

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Input has 2D/3D spatial grid structure (images, spectrograms, medical scans) where local patterns repeat across positions.
  - Training from scratch on small/domain-specific grids (e.g., $32 \times 32$ sprites or spectrograms) or fine-tuning a pretrained CNN backbone ([`05-transfer-learning-instructions.md`](./05-transfer-learning-instructions.md)).
- **Avoid When:**
  - Tabular data without spatial correlation — use GBDTs or [`01-mlp-for-tabular-data.md`](./01-mlp-for-tabular-data.md).
  - Small labeled image datasets ($< 5\text{k}$ images) — do **not** train a deep CNN from scratch; fine-tune a pretrained ResNet/ConvNeXt instead.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`../02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md); vision tensors use `NCHW` layout.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Image classification, object detection, segmentation, metric learning | `nn.CrossEntropyLoss` |
| **Feature Types** | `float32` 4D tensors `(B, C, H, W)` (e.g., `C=1` grayscale, `C=3` RGB) | `DataLoader` |
| **Min Data Size + Reason** | $\ge 10\text{k}$ images from scratch; $< 5\text{k}$ requires transfer learning + augmentation | — |
| **Scaling** | **Required** — scale `[0, 255]` uint8 to `[0, 1]` and normalize per channel (mean/std) | Channel normalization |
| **Native NaN** | Not supported — corrupted/empty images must be filtered or imputed before tensorizing | Dataset validation |
| **Native Categoricals** | Not applicable (images are continuous pixel grids) | — |
| **Outlier Sensitivity** | Moderate — extreme pixel spikes are stabilized by `BatchNorm2d` | Input clipping `[0, 1]` |
| **Class Imbalance Sensitivity** | High — use `WeightedRandomSampler` or class-weighted `CrossEntropyLoss` | `weight` parameter |
| **Multicollinearity Sensitivity** | Low — spatial filters naturally decorrelate RGB channels | — |
| **High-Dim Behavior** | Parameter count independent of $H \times W$, but activation memory scales as $O(B \cdot C \cdot H \cdot W)$ | `AdaptiveAvgPool2d` |
| **Needs Labels** | Yes (supervised) or self-supervised pairs | — |
| **Toolkit Recipe Name** | Custom `Dataset` returning `(C, H, W)` `float32` tensor + `int64` label | `nn_loop.py` |
| **Common Data Mistakes** | Passing `(B, H, W, C)` NHWC instead of `(B, C, H, W)` NCHW; forgetting `model.eval()` with `BatchNorm2d`; augmenting validation/test images | `permute(0, 3, 1, 2)` |

---

## 4. How to Use It (Toolkit Call)
1. Ensure image tensors are `float32` in `(B, C, H, W)` format and normalized per channel.
2. Build a CNN ending with `AdaptiveAvgPool2d((1, 1))` + `Flatten()` + `Linear` so it accepts arbitrary spatial sizes cleanly.
3. Train and evaluate via [`00-training-loop-toolkit.md`](./00-training-loop-toolkit.md).

```python
from nn_loop import seed_everything, train_epoch, eval_epoch
seed_everything(42)
model = nn.Sequential(nn.Conv2d(3, 16, 3, padding=1), nn.BatchNorm2d(16), nn.ReLU(), nn.AdaptiveAvgPool2d(1), nn.Flatten(), nn.Linear(16, 10))
loss = train_epoch(model, train_loader, nn.CrossEntropyLoss(), torch.optim.AdamW(model.parameters(), lr=1e-3))
val_loss, val_acc = eval_epoch(model, val_loader, nn.CrossEntropyLoss())
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** Class logits `(B, num_classes)` or spatial feature maps `(B, C_out, H', W')` before global pooling.
- **Learned Artifacts:** Convolutional filter banks (`weight` of shape `(C_out, C_in, k, k)`), `BatchNorm2d` running mean/var, and classifier head weights.
- **Calibration / Uncertainty:** Deep CNNs are often overconfident; apply temperature scaling on validation logits ([`../13-postprocessing-toolkit/02-probability-calibration.md`](../13-postprocessing-toolkit/02-probability-calibration.md)).

---

## 6. Key Hyperparameters
> Defaults verified against `PyTorch 2.14.1+cpu` (`nn.Conv2d`, `nn.BatchNorm2d`).

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `out_channels` | Number of learned feature maps per layer | Required | `16` $\to$ `32` $\to$ `64` $\to$ `128` | Richer representations; quadratic FLOP/param growth | **Tune first** |
| `kernel_size` | Spatial receptive field of each filter | Required | `3` (standard), `1` (bottleneck) | Larger local context; `3x3` stacked beats `7x7` | Medium |
| `stride` | Step size of filter across spatial grid | `1` | `1` or `2` (for downsampling) | Shrinks output $H, W$; loses fine spatial detail | Medium |
| `padding` | Zero-border added around input | `0` | `kernel_size // 2` (`1` for `k=3`) | Preserves spatial dimensions across layers | Low |
| `lr` (`AdamW`) | Optimizer learning rate | `0.001` | `1e-4` to `3e-3` | Faster convergence; diverges if too high | **Tune first** |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Top-1 / Top-5 Accuracy, Macro-F1 (for imbalanced classes), Log-loss; see [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:** Inspect per-class confusion matrix; visualize Grad-CAM / saliency maps to ensure the CNN focuses on the object rather than background artifacts.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Wrong channel order `(B, H, W, C)` | `RuntimeError` on channel count or garbage accuracy | NumPy/PIL images are HWC; PyTorch `Conv2d` expects NCHW | Permute `(0, 3, 1, 2)` in dataset transform |
| `BatchNorm2d` eval mismatch | High train acc, erratic val acc | Forgot `model.eval()` or small batch size | Use `eval_epoch` from `nn_loop.py` |
| Giant `Flatten()` $\to$ `Linear` | 90% of parameters in first FC layer, severe overfitting | Flattening `(512, 7, 7)` directly to `Linear(25088, 4096)` | Use `AdaptiveAvgPool2d((1, 1))` before `Linear` |
| Augmentation leakage | Inflated or noisy validation loss | Random flips/crops applied to `val_loader` | Deterministic resize + normalize only on val/test |

---

## 9. Comparison with Nearest Alternatives

| Dimension | CNN (ResNet/ConvNeXt) | Vision Transformer (ViT) | Tabular MLP on Flattened Pixels |
| :--- | :--- | :--- | :--- |
| **Inductive Bias** | Strong (locality + translation equivariance) | Weak (global self-attention) | None (ignores 2D topology) |
| **Data Efficiency** | **Best on small–medium datasets** | Needs large pretraining ($> 100\text{k}$–$1\text{M}$) | Poor on raw images |
| **Resolution Flexibility** | High (with `AdaptiveAvgPool2d`) | Fixed patch grid (unless interpolated) | Fixed input size |
| **Parameter Efficiency** | High (weight sharing) | Moderate | Very low |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why do CNNs use weight sharing instead of fully connected layers on images?</summary>

- **Concise Answer:** A fully connected layer on a $224 \times 224 \times 3$ image ($150{,}528$ inputs) with $1{,}000$ hidden units requires $150\text{M}$ parameters in the first layer alone and cannot generalize a feature learned at top-left to bottom-right. `Conv2d` reuses small $3 \times 3$ kernels everywhere, cutting parameters by orders of magnitude and encoding translation equivariance.
- **Common Trap:** Saying CNNs are translation *invariant* — `Conv2d` is translation *equivariant*; pooling/global average pooling provides approximate invariance.
</details>

<details>
<summary>2. [Basic] What is the output spatial size formula for <code>Conv2d</code>?</summary>

- **Concise Answer:** $H_{\text{out}} = \left\lfloor \frac{H_{\text{in}} + 2p - d(k - 1) - 1}{s} \right\rfloor + 1$, where $p$ is padding, $d$ is dilation (default 1), $k$ is kernel size, and $s$ is stride.
- **Common Trap:** Forgetting `padding=1` when using `kernel_size=3, stride=1`, which shrinks the feature map by 2 pixels per layer.
</details>

<details>
<summary>3. [Intermediate] Why are two stacked <code>3x3</code> convolutions preferred over one <code>5x5</code> convolution?</summary>

- **Concise Answer:** Two `3x3` layers have the same $5 \times 5$ effective receptive field, use fewer parameters ($2 \times 9 C^2 = 18 C^2$ vs. $25 C^2$), and insert an extra non-linearity (`ReLU`) between them for richer feature composition.
- **Common Trap:** Ignoring that receptive field grows linearly with depth while parameters grow quadratically with kernel size.
</details>

<details>
<summary>4. [Intermediate] Why do residual (skip) connections $\mathbf{y} = F(\mathbf{x}) + \mathbf{x}$ enable very deep CNNs?</summary>

- **Concise Answer:** Skip connections create an unimpeded identity highway for gradients during backpropagation ($\frac{\partial \mathcal{L}}{\partial \mathbf{x}} = \frac{\partial \mathcal{L}}{\partial \mathbf{y}}(1 + \frac{\partial F}{\partial \mathbf{x}})$), preventing vanishing gradients and letting layers learn small residual refinements rather than full identity mappings.
- **Common Trap:** Thinking skip connections only help forward accuracy without affecting gradient flow.
</details>

<details>
<summary>5. [Advanced] Why do modern CNNs replace large <code>Flatten + Linear</code> heads with <code>AdaptiveAvgPool2d(1)</code>?</summary>

- **Concise Answer:** Global average pooling averages each channel across $H \times W$ into a single scalar, eliminating millions of overfitting-prone FC parameters, enforcing spatial invariance, and decoupling the network from a fixed input resolution.
- **Common Trap:** Using `AdaptiveAvgPool2d(1)` for tasks that require exact spatial coordinates (like bounding-box regression or dense segmentation) without keeping spatial heads.
</details>

---

## 11. Further Reading
- [PyTorch `Conv2d` Documentation](https://pytorch.org/docs/stable/generated/torch.nn.Conv2d.html)
- [Transfer Learning Instructions](./05-transfer-learning-instructions.md)

---

**Navigation:** [Prev: 01 — MLP for Tabular Data](./01-mlp-for-tabular-data.md) | [Module Index](./README.md) | [Next: 03 — RNN, LSTM, and GRU for Sequences](./03-rnn-lstm-gru-for-sequences.md)

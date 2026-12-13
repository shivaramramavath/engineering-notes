# BatchNorm, Dropout & Weight Initialisation

> **Summary:** Proper weight initialisation prevents signal explosion/vanishing at step zero, normalisation layers (BatchNorm/LayerNorm) stabilise activation distributions during training, and Dropout regularises networks by randomly zeroing activations.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [Backpropagation](./02-backpropagation.md), [Regularisation (L1 & L2)](../05-optimisation/03-regularisation-l1-l2.md) |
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

Three foundational techniques that make deep neural networks trainable and generalisable:
1. **Weight Initialisation (Xavier/Glorot, He/Kaiming):** Sets initial weight variance so activations and gradients neither explode nor vanish at the start of training.
2. **Normalisation Layers (BatchNorm, LayerNorm, RMSNorm):** Rescale intermediate layer activations to zero mean and unit variance, followed by learnable scale ($\gamma$) and shift ($\beta$) parameters.
3. **Dropout:** Randomly zeroes each neuron's activation with probability $p$ during training (and scales remaining ones by $1/(1-p)$) to prevent co-adaptation and reduce overfitting.

---

## 2. Why It Exists

1. **Symmetry Breaking & Signal Preservation:** If all weights start at $0$, every neuron in a layer computes the exact same output and receives the exact same gradient (**symmetry problem**). If weights are too large or too small, variance compounds exponentially across depth.
2. **Smooth Loss Landscapes:** Normalisation keeps activations in the healthy, non-saturated regime of activations and smooths the loss surface, allowing much higher learning rates.
3. **Co-Adaptation Prevention:** Dense layers can memorise training noise by relying on brittle combinations of specific neurons; Dropout forces redundant representations.

---

## 3. Intuition & Analogy

- **Weight Initialisation:** Setting the right microphone gain on a 20-stage audio chain—too low and the voice fades to silence by stage 20; too high and it clips into static.
- **BatchNorm / LayerNorm:** An automatic volume leveller between every stage so each layer always receives a clean, predictable signal range, no matter how the previous layer's weights shift.
- **Dropout:** Like a sports team practising when random players are benched each drill—no player can slack off or rely solely on one star teammate; everyone learns to contribute independently.

---

## 4. How It Works

```mermaid
flowchart LR
    W["Init Weights (Xavier / He)"] --> F["Linear / Conv Layer"]
    F --> N["Norm (BatchNorm / LayerNorm)"]
    N --> A["Activation (ReLU / GELU)"]
    A --> D["Dropout (train only: mask & scale 1/(1-p))"]
```

### Key Equations

1. **Weight Initialisation** (zero-mean Gaussian or Uniform with variance $\text{Var}(W)$):
   - **Xavier / Glorot Init** (for **Sigmoid / Tanh / Linear**):
     ```text
     Var(W) = 1 / n_in   (or 2 / (n_in + n_out))
     ```
   - **He / Kaiming Init** (for **ReLU / Leaky ReLU**, which zeroes half the activations):
     ```text
     Var(W) = 2 / n_in
     ```
2. **Batch Normalisation (BatchNorm):** Normalises across the **batch** (and spatial $H, W$ for CNNs) per channel:
   ```text
   mu_B = (1/m) * sum(x_i)
   sigma_B^2 = (1/m) * sum((x_i - mu_B)^2)
   x_hat_i = (x_i - mu_B) / sqrt(sigma_B^2 + eps)
   y_i = gamma * x_hat_i + beta
   ```
   - *Train mode:* Uses current mini-batch $\mu_B, \sigma_B^2$ and updates running averages.
   - *Eval mode:* Uses frozen running mean/variance so predictions are deterministic for single samples!
3. **Layer Normalisation (LayerNorm):** Normalises across the **feature dimension** $d$ for each single sample/token independently (same behaviour in train and eval!).
4. **Inverted Dropout (keep prob $1 - p$):**
   - *Train:* $y = \frac{1}{1 - p} (m \odot x)$ where $m_i \sim \text{Bernoulli}(1 - p)$.
   - *Eval:* $y = x$ (identity—no scaling needed at test time!).

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Symmetry Breaking** | Initialising weights randomly so neurons in the same layer learn distinct features rather than identical copies. |
| **Xavier / Glorot Init** | Variance $2/(n_{\text{in}} + n_{\text{out}})$; preserves variance for symmetric activations (Tanh/Sigmoid). |
| **He / Kaiming Init** | Variance $2/n_{\text{in}}$; accounts for ReLU halving activation variance. |
| **BatchNorm** | Normalises across the batch dimension per feature/channel; requires `model.eval()` at inference. |
| **LayerNorm / RMSNorm** | Normalises across features per token; standard in Transformers/RNNs; batch-size independent. |
| **Inverted Dropout** | Scales surviving activations by $1/(1-p)$ during training so inference requires no scaling. |
| **Internal Covariate Shift** | Historical motivation for BatchNorm (stabilising layer input distributions); modern research shows BatchNorm primarily smooths the loss landscape. |

---

## 6. Worked Example / Numerical

**1. BatchNorm Forward Pass (1 feature across a mini-batch of 4 samples):**
Input batch $x = [2, 4, 6, 8]$, learnable $\gamma = 2.0, \beta = 1.0, \epsilon = 0$:
- Batch mean: $\mu_B = (2 + 4 + 6 + 8) / 4 = \mathbf{5.0}$.
- Deviations: $[-3, -1, +1, +3]$, squared: $[9, 1, 1, 9]$.
- Batch variance: $\sigma_B^2 = (9 + 1 + 1 + 9) / 4 = 20 / 4 = \mathbf{5.0}$, so $\sigma_B = \sqrt{5} \approx 2.236$.
- Normalised $\hat{x}$: $[-3/2.236, -1/2.236, +1/2.236, +3/2.236] \approx [-1.342, -0.447, +0.447, +1.342]$.
- Scale & shift ($y = 2\hat{x} + 1$):
  ```text
  y = [-1.683, 0.106, 1.894, 3.683]
  ```

**2. Inverted Dropout ($p = 0.2$, so keep prob $= 0.8$):**
Suppose activation $x = [4.0, 2.0, 8.0, 6.0]$ and random mask $m = [1, 0, 1, 1]$:
- Scale factor $= 1 / (1 - 0.2) = 1.25$.
- Train output: $1.25 \times [4.0, 0.0, 8.0, 6.0] = \mathbf{[5.0, 0.0, 10.0, 7.5]}$.
- Eval output: $\mathbf{[4.0, 2.0, 8.0, 6.0]}$ (expected value matches training: $0.8 \times 1.25 x = x$).

**3. He Initialisation Standard Deviation:**
For a ReLU layer with $n_{\text{in}} = 512$:
- $\text{Var}(W) = 2 / 512 = 1 / 256 \implies \text{std}(W) = \sqrt{1/256} = 1/16 = \mathbf{0.0625}$.

---

## 7. Advantages, Disadvantages & Trade-Offs

- **BatchNorm:**
  - *Pros:* Allows higher learning rates, acts as mild regulariser via batch noise, standard in CNNs.
  - *Cons:* Breaks down for tiny batch sizes ($B \le 4$), variable-length sequences, and distributed multi-GPU setups (unless using `SyncBatchNorm`); different train/eval behaviour is a common source of bugs.
- **LayerNorm / RMSNorm:**
  - *Pros:* Identical train/eval behaviour, works with $B=1$ and variable lengths, standard in Transformers.
  - *Cons:* Slightly less effective than BatchNorm on standard 2D CNN image benchmarks.
- **Dropout:**
  - *Pros:* Strong, cheap regulariser against overfitting; approximates an exponential ensemble of subnetworks.
  - *Cons:* Slows convergence (often $2\times$ more epochs needed); mostly redundant in BatchNorm-heavy CNNs or huge-data LLM pre-training.

---

## 8. Comparison Table

| Normalisation | Normalises Across | Batch-Size Dependent? | Train $\ne$ Eval? | Typical Domain |
| :--- | :--- | :---: | :---: | :--- |
| **BatchNorm** | $(N, H, W)$ per channel $C$ | Yes | Yes (running stats) | CNNs, ResNets, Tabular |
| **LayerNorm** | $(C, \dots)$ per sample/token | No | No | Transformers, RNNs |
| **RMSNorm** | $(C)$ per token (no mean-centering) | No | No | Modern LLMs (Llama, Mistral) |
| **GroupNorm** | Groups of channels per sample | No | No | Object detection / small-batch vision |

---

## 9. Real-World Usage

- **CNNs (ResNet, YOLO):** `Conv2d(bias=False) -> BatchNorm2d -> ReLU` (bias is omitted because BatchNorm's mean subtraction cancels it out and $\beta$ replaces it!).
- **LLMs (Llama 3, GPT):** **RMSNorm** or **LayerNorm** in Pre-LN placement; **He/scaled init** (often $\text{std} = 0.02$ or $1/\sqrt{d}$ with residual projection scaling $1/\sqrt{2L}$); Dropout $= 0.0$ during massive pre-training, $0.05\text{--}0.1$ during small-dataset fine-tuning.
- **Small-Batch Vision (Mask R-CNN, Diffusion U-Nets):** **GroupNorm** (e.g., 32 groups) because high-res images force batch size $= 1\text{--}2$ per GPU.

---

## 10. Common Misconceptions

1. **"You can initialise all neural network weights to `0`."**
   - *Correction:* Zero initialisation causes complete **symmetry**: every hidden neuron computes the exact same value and receives the exact same gradient forever, reducing the layer to 1 effective neuron. (Biases *can* be initialised to 0, though!)
2. **"Forgetting `model.eval()` only affects Dropout."**
   - *Correction:* It also breaks **BatchNorm**! In train mode, `BatchNorm` uses the current batch's stats—so evaluating 1 image (`B=1`) gives $\sigma_B^2 = 0$ or wildly noisy estimates.
3. **"BatchNorm and LayerNorm have no learnable parameters."**
   - *Correction:* Both have learnable scale $\gamma$ and shift $\beta$ ($2C$ parameters) so the network can undo normalisation if needed.

---

## 11. Quick Revision

- **Zero weight init** fails due to symmetry; **Xavier** ($\text{Var}=2/(n_{\text{in}}+n_{\text{out}})$) fits Tanh/Sigmoid, **He** ($\text{Var}=2/n_{\text{in}}$) fits ReLU.
- **BatchNorm** normalises across the batch per channel; uses running stats at `eval()`.
- **LayerNorm** normalises across features per token; batch-independent; standard in Transformers (or **RMSNorm** in LLMs).
- **Inverted Dropout** zeroes activations with prob $p$ and scales by $1/(1-p)$ during training; disabled during `eval()`.
- Always call `model.eval()` and `with torch.no_grad():` at inference!
- **1-Minute Spoken Interview Answer:** *"To train deep networks stably, we need proper initialisation, normalisation, and regularisation. Weight initialisation breaks symmetry and preserves signal variance—Xavier for Tanh/Sigmoid and He initialisation (2/n_in) for ReLU to account for zeroing negative values. Normalisation layers like BatchNorm in CNNs and LayerNorm or RMSNorm in Transformers keep activations well-scaled and smooth the loss landscape, though BatchNorm depends on batch size and uses running averages at inference. Finally, Inverted Dropout randomly zeroes activations during training and scales survivors by 1/(1-p) to prevent neuron co-adaptation without changing inference."*

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What happens if you initialise all weights in a neural network to zero?</summary>

- **Concise Answer (2–5 sentences):** Every neuron in a hidden layer receives the exact same weighted sum and produces the exact same activation. During backpropagation, every neuron receives the exact same gradient and makes the exact same weight update, so all neurons remain identical clones forever (**symmetry problem**). Random initialisation (Xavier/He) is required to break symmetry.
- **Go Deeper:** Biases *can* safely be initialised to $0$ because the random weights already break symmetry between neurons.
- **Likely Follow-Up:** *What if you initialise weights to a large constant like $10$ instead of $0$?* Still completely symmetric, *plus* immediate activation saturation/exploding gradients!
- **Common Trap:** Saying "zero init makes all gradients zero"—for hidden layers with biases or output errors, gradients aren't necessarily zero, they are just *identical* across all hidden units.
</details>

<details>
<summary>2. [Basic] Why does He (Kaiming) initialisation use $2 / n_{\text{in}}$ instead of $1 / n_{\text{in}}$?</summary>

- **Concise Answer (2–5 sentences):** Xavier initialisation ($1 / n_{\text{in}}$) assumes activations are roughly linear around $0$ (like Tanh), preserving variance from layer to layer. However, ReLU sets all negative pre-activations to $0$, cutting the variance of the output in **half** at every layer. Multiplying the weight variance by $2$ ($\text{Var}(W) = 2 / n_{\text{in}}$) compensates for this halving and keeps signal variance constant across deep ReLU networks.
- **Go Deeper:** Without the factor of $2$, a 30-layer ReLU network's activations shrink by $(1/2)^{15}$ and vanish before training even starts.
- **Likely Follow-Up:** *What if you use Leaky ReLU with slope $\alpha$?* PyTorch's `kaiming_normal_` uses $\frac{2}{(1 + \alpha^2) n_{\text{in}}}$.
- **Common Trap:** Using Xavier init for deep ReLU CNNs and wondering why deep layers don't train.
</details>

<details>
<summary>3. [Basic] What does `model.eval()` actually change in PyTorch?</summary>

- **Concise Answer (2–5 sentences):** `model.eval()` switches stateful layers from training behaviour to inference behaviour: specifically, **Dropout** layers are turned off (becoming identity), and **BatchNorm** layers stop using current mini-batch statistics and instead use the frozen running mean and variance accumulated during training. Note that `model.eval()` does **not** disable gradient tracking—you still need `torch.no_grad()` to save memory!
- **Go Deeper:** Forgetting `model.eval()` during validation causes noisy accuracy and makes single-sample inference fail or behave erratically.
- **Likely Follow-Up:** *Does `model.eval()` affect LayerNorm or Linear layers?* No—LayerNorm and Linear behave identically in train and eval modes.
- **Common Trap:** Thinking `model.eval()` disables autograd (`requires_grad`)—that is `torch.no_grad()`'s job.
</details>

<details>
<summary>4. [Intermediate] Compare BatchNorm, LayerNorm, and GroupNorm.</summary>

- **Concise Answer (2–5 sentences):** **BatchNorm** normalises across the batch and spatial dimensions per channel—great for CNNs with moderate/large batches, but fails with tiny batches ($B=1\text{--}2$) or variable-length sequences. **LayerNorm** normalises across the feature dimension per individual sample/token, making it batch-independent and ideal for Transformers/RNNs. **GroupNorm** splits channels into $G$ groups and normalises within each group per sample, bridging the two for small-batch vision tasks.
- **Go Deeper:** When $G = 1$, GroupNorm equals LayerNorm; when $G = C$, GroupNorm equals **InstanceNorm** (used in style transfer).
- **Likely Follow-Up:** *Why omit `bias=True` in a Conv2d immediately before BatchNorm2d?* BatchNorm subtracts the batch mean, which cancels any constant bias added by Conv2d, while BatchNorm's own $\beta$ parameter provides the shift.
- **Common Trap:** Using BatchNorm in a Transformer or with batch size 1 during training.
</details>

<details>
<summary>5. [Intermediate] How does Inverted Dropout work, and why do we scale by $1/(1-p)$?</summary>

- **Concise Answer (2–5 sentences):** During training, Dropout randomly zeroes each activation with probability $p$ (keeping it with probability $1 - p$). Without scaling, the expected sum of activations at test time (when all neurons are active) would be $1/(1-p)$ times larger than during training. **Inverted Dropout** scales surviving activations by $1/(1-p)$ *during training* so their expected value matches test time, leaving the inference pass completely untouched.
- **Go Deeper:** Dropout can be viewed as training an exponential ensemble of $2^n$ weight-sharing subnetworks and averaging them at test time.
- **Likely Follow-Up:** *Should you put Dropout before or after BatchNorm?* Avoid putting Dropout *before* BatchNorm—Dropout changes activation variance during training but not test time, causing a variance shift in BatchNorm's running stats!
- **Common Trap:** Scaling activations by $(1-p)$ at test time *on top of* Inverted Dropout (which double-scales), or putting Dropout right before BatchNorm.
</details>

<details>
<summary>6. [Intermediate] Why did the original BatchNorm paper's "Internal Covariate Shift" explanation get revised?</summary>

- **Concise Answer (2–5 sentences):** Ioffe & Szegedy (2015) originally hypothesised that BatchNorm helps by reducing "Internal Covariate Shift" (the changing distribution of layer inputs as earlier weights update). Later research (Santurkar et al., 2018) showed that BatchNorm actually works primarily because it **smooths the optimisation landscape** (reducing the Lipschitz constant of the loss and gradients), allowing much larger learning rates without divergence.
- **Go Deeper:** Even if you deliberately inject covariate shift noise *after* BatchNorm, networks with BatchNorm still train faster than unnormalised networks!
- **Likely Follow-Up:** *Does LayerNorm also smooth the loss landscape?* Yes, normalisation in general bounds gradient norms and improves conditioning.
- **Common Trap:** Treating "Internal Covariate Shift" as the sole proven mechanism without mentioning loss-landscape smoothing.
</details>

<details>
<summary>7. [Advanced] What is `SyncBatchNorm` and when is it needed?</summary>

- **Concise Answer (2–5 sentences):** In multi-GPU Distributed Data Parallel (DDP) training, each GPU processes a small local micro-batch (e.g., 4 images per GPU across 8 GPUs = global batch 32). Standard `BatchNorm` only computes $\mu_B, \sigma_B^2$ over each GPU's local 4 images, yielding noisy estimates. `SyncBatchNorm` performs an `all_reduce` across all GPUs to compute exact global mean and variance over all 32 images.
- **Go Deeper:** The trade-off is extra inter-GPU communication latency at every BatchNorm layer, so it is mainly used in high-resolution detection/segmentation where per-GPU batch size is tiny.
- **Likely Follow-Up:** *Do Transformers need `SyncLayerNorm`?* No—LayerNorm is computed per token independently, so it never needs cross-GPU synchronisation!
- **Common Trap:** Assuming PyTorch `DDP` automatically synchronises BatchNorm stats across GPUs—it does not unless you explicitly convert the model with `convert_sync_batchnorm`.
</details>

<details>
<summary>8. [Advanced] Why do modern LLMs scale the weights of residual output projections by $1/\sqrt{2L}$?</summary>

- **Concise Answer (2–5 sentences):** In a Pre-LN Transformer with $L$ layers (each having an Attention and an FFN residual branch, so $2L$ residual additions), the variance of the residual stream grows linearly as $O(L)$ if every sublayer outputs unit-variance tensors. Scaling the output projection ($W_O$ and $W_{\text{down}}$) initialisation std by $1/\sqrt{2L}$ keeps the residual stream variance bounded at $O(1)$ regardless of depth, stabilising very deep models (e.g., 80+ layers).
- **Go Deeper:** This technique was popularised in GPT-2/GPT-3 initialisation schemes.
- **Likely Follow-Up:** *What happens if you don't scale residual projections in a 100-layer Pre-LN Transformer?* Deep layers' activations grow large, diluting the relative contribution of each new residual block and causing early training instability.
- **Common Trap:** Applying $1/\sqrt{2L}$ scaling to *all* weights instead of only the residual-branch output projections.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Compute the BatchNorm output (with $\gamma = 1, \beta = 0, \epsilon = 0$) for the 1D batch $x = [10, 20, 30]$.
- **Solution:**
  - $\mu_B = (10 + 20 + 30) / 3 = 20$.
  - Deviations: $[-10, 0, +10]$.
  - $\sigma_B^2 = (100 + 0 + 100) / 3 = 200 / 3 \approx 66.67 \implies \sigma_B = \sqrt{200/3} \approx 8.165$.
  - $\hat{x} = [-10/8.165, 0, +10/8.165] \approx \mathbf{[-1.225, 0.0, +1.225]}$.

**Problem 2:** You are initialising a `nn.Linear(1024, 256)` layer followed by ReLU. Using He initialisation ($\text{Var}(W) = 2 / n_{\text{in}}$), what is the standard deviation of the initial weights?
- **Solution:**
  - $\text{Var}(W) = 2 / 1024 = 1 / 512 \approx 0.001953$.
  - $\text{std}(W) = \sqrt{1/512} \approx \mathbf{0.0442}$.

---

## 14. Further Reading
- [Delving Deep into Rectifiers: He Initialisation (He et al., 2015)](https://arxiv.org/abs/1502.01852)
- [Batch Normalization (Ioffe & Szegedy, 2015)](https://arxiv.org/abs/1502.03167)
- [Dropout: A Simple Way to Prevent Neural Networks from Overfitting (Srivastava et al., 2014)](https://jmlr.org/papers/v15/srivastava14a.html)
- [Root Mean Square Layer Normalization — RMSNorm (Zhang & Sennrich, 2019)](https://arxiv.org/abs/1910.07467)

---
**Navigation:** [Previous: Transformers & Attention Basics](./05-transformers-and-attention-basics.md) | [Module Index](./README.md) | [Next: —](#)

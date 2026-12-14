# Transfer Learning Instructions (Model Card)

> Practical protocol for adapting pretrained vision and NLP backbones to small-to-medium target datasets via feature extraction (frozen backbone), gradual unfreezing, and differential learning rates.

| Metadata | Value |
| :--- | :--- |
| **Category** | Deep Learning — Transfer Learning & Fine-Tuning |
| **Level** | Intermediate |
| **Prerequisites** | [`00-training-loop-toolkit.md`](./00-training-loop-toolkit.md), [`02-cnn-for-images.md`](./02-cnn-for-images.md), [`04-transformer-text-classifier-overview.md`](./04-transformer-text-classifier-overview.md) |
| **Time to Read** | 20 minutes |
| **Status** | Complete (verified against `PyTorch 2.14.1+cpu` for `requires_grad` & parameter groups) |
| **Library Baseline** | `PyTorch 2.14.1+cpu` (`requires_grad`, `torch.optim.AdamW` param groups) |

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
- **Core Idea:** Instead of initializing weights randomly, transfer learning reuses a backbone trained on millions of examples (e.g., ImageNet for vision, web corpora for NLP) and replaces only the final classification head. You then choose one of two regimes:
  1. **Linear Probing (Feature Extraction):** Freeze backbone (`p.requires_grad = False`), train only the new head (`lr=1e-3`). Fast, low overfitting risk.
  2. **Differential Fine-Tuning:** Unfreeze top blocks (or full backbone) with a small backbone LR ($\eta_{\text{backbone}} = 1\text{e-}5\text{–}5\text{e-}5$) and a larger head LR ($\eta_{\text{head}} = 10\times \eta_{\text{backbone}}$).
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    B["Pretrained Backbone (requires_grad=False)"] --> H["New Linear Head (requires_grad=True)"]
    H --> S1["Stage 1: Linear Probe (lr=1e-3, 3-5 epochs)"]
    S1 --> S2["Stage 2: Unfreeze Top Blocks (backbone lr=3e-5, head lr=3e-4)"]
    S2 --> E["EarlyStopping.restore_best (nn_loop.py)"]
```

- **Hand-Worked Numeric Example (Parameter Freeze & Differential LR):** Suppose a backbone has $11{,}000{,}000$ parameters and a new binary head `Linear(512, 2)` has $512 \times 2 + 2 = 1{,}026$ parameters:
  1. **Stage 1 (Frozen Backbone):** Trainable parameters $= 1{,}026$ ($0.009\%$ of model). With $\eta_{\text{head}} = 10^{-3}$, optimizer memory and step time drop dramatically while the head aligns with pretrained features.
  2. **Stage 2 (Unfrozen):** Backbone step uses $\Delta \theta_{\text{bb}} = -3 \times 10^{-5} \cdot \hat{m}_t / \sqrt{\hat{v}_t}$; head uses $\Delta \theta_{\text{head}} = -3 \times 10^{-4} \cdot \hat{m}_t / \sqrt{\hat{v}_t}$ ($10\times$ larger), adapting high-level features without erasing low-level filters.
- **Complexity:** Linear probing is $O(\text{head params})$ optimizer state and no backward pass through frozen layers; full fine-tuning is full-network forward + backward memory.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Target dataset has $100\text{–}50{,}000$ labeled images or texts—almost always beats training from scratch.
  - Pretraining domain shares low/mid-level structure with target domain (natural images, documents, audio spectrograms).
- **Avoid When:**
  - Tabular numeric/categorical data — pretrained vision/language backbones do not apply; use GBDTs or tabular MLPs.
  - Extreme domain mismatch with massive labeled data ($> 500\text{k}$ samples), e.g., multi-channel radar/scientific grids where ImageNet RGB statistics are irrelevant.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing must match the **exact normalization/tokenization** used during pretraining.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Classification, regression, retrieval, or embedding extraction | `nn.CrossEntropyLoss` |
| **Feature Types** | Pretrained-compatible image tensors `(B, 3, H, W)` or tokenizer `input_ids` | Pretrained transform / tokenizer |
| **Min Data Size + Reason** | Works with as few as $50\text{–}200$ examples per class (linear probe); $1\text{k}+$ for full fine-tuning | — |
| **Scaling** | **Must match pretraining stats** (e.g., ImageNet mean `(0.485, 0.456, 0.406)`, std `(0.229, 0.224, 0.225)`) | Exact backbone normalization |
| **Native NaN** | Not supported — clean corrupted images or null texts before preprocessing | Input validation |
| **Native Categoricals** | Text tokens use the exact pretrained vocabulary; do not rebuild vocab | Pretrained tokenizer |
| **Outlier Sensitivity** | Moderate — unnormalized inputs break pretrained `BatchNorm` / `LayerNorm` statistics | Exact normalization |
| **Class Imbalance Sensitivity** | Moderate — linear probe is easy to combine with class weights or sklearn `LogisticRegression` on frozen embeddings | Class weights |
| **Multicollinearity Sensitivity** | Low — pretrained representations are well-conditioned | — |
| **High-Dim Behavior** | Embedding extraction lets you cache features once on disk and train a fast linear/MLP head | Feature caching |
| **Needs Labels** | Yes (for target head) | — |
| **Toolkit Recipe Name** | Pretrained normalization + `nn_loop.py` (`EarlyStopping`) | `nn_loop.py` |
| **Common Data Mistakes** | Using `[0, 1]` scaling when backbone expects ImageNet mean/std; leaving `BatchNorm` in `train()` mode on tiny batches; fine-tuning with `lr=1e-3` | Match pretraining transform |

---

## 4. How to Use It (Toolkit Call)
1. Freeze backbone parameters (`p.requires_grad = False`) and replace the final `.fc` / `.classifier` head for your `num_classes`.
2. Train only the head for 3–5 epochs with `lr=1e-3` via `train_epoch` ([`00-training-loop-toolkit.md`](./00-training-loop-toolkit.md)).
3. Optionally unfreeze top backbone blocks and fine-tune with differential `AdamW` parameter groups (`1e-5`–`5e-5` backbone, `1e-4`–`3e-4` head) and `EarlyStopping`.

```python
from nn_loop import seed_everything, train_epoch, eval_epoch
seed_everything(42)
for p in backbone.parameters(): p.requires_grad = False
opt = torch.optim.AdamW([{"params": backbone.parameters(), "lr": 3e-5}, {"params": head.parameters(), "lr": 3e-4}])
loss = train_epoch(model, train_loader, nn.CrossEntropyLoss(), opt)
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** Target-domain logits `(B, num_classes)` or frozen feature embeddings `(B, D)` for downstream similarity search / linear probing.
- **Learned Artifacts:** Updated `head.state_dict()` (and optionally fine-tuned top backbone blocks).
- **Calibration / Uncertainty:** Fine-tuned models can become overconfident on small target datasets; calibrate on validation logits ([`../13-postprocessing-toolkit/02-probability-calibration.md`](../13-postprocessing-toolkit/02-probability-calibration.md)).

---

## 6. Key Hyperparameters
> Defaults verified against `PyTorch 2.14.1+cpu` (`torch.optim.AdamW`).

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `backbone lr` | Learning rate for unfrozen pretrained layers | `0.001` | `1e-5` to `5e-5` | Faster adaptation; **catastrophic forgetting** if too high | **Tune first** |
| `head lr` | Learning rate for randomly initialized new head | `0.001` | `3e-4` to `1e-3` | Faster head alignment | **Tune first** |
| `unfreeze_depth` | Number of top blocks unfrozen in Stage 2 | `0` (probe) | `0` (probe) to all blocks | More task specialization; higher overfitting risk | **Tune first** |
| `weight_decay` | Decoupled L2 regularization in `AdamW` | `0.01` | `1e-4` to `1e-2` | Prevents drifting far from pretrained weights | Medium |
| `patience` (`EarlyStopping`) | Epochs without val improvement before stopping | `5` | `3` to `7` | Stops before small target dataset memorizes | Medium |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Macro-F1 / Top-1 Accuracy / ROC-AUC; see [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:** Always compare Stage 2 (unfrozen) against Stage 1 (linear probe) on the validation set—if Stage 2 does not beat Stage 1, keep the backbone frozen.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Catastrophic forgetting | Validation accuracy collapses below random in epoch 1 | Unfrozen backbone trained with `lr=1e-3` or uninitialized head gradients | Probe head first, then unfreeze with `lr <= 5e-5` |
| Preprocessing mismatch | Poor accuracy even on easy classes | Wrong ImageNet mean/std or RGB vs. BGR channel order | Copy exact pretraining transform |
| `BatchNorm` drift on small batches | Noisy validation loss during fine-tuning | Updating `BatchNorm` running stats with `batch_size < 16` | Keep frozen `BatchNorm` layers in `.eval()` mode |
| Fine-tuning when probing suffices | Overfitting on 300-sample dataset | Unfreezing 25M+ parameters on tiny $N$ | Extract embeddings once and fit `logistic_regression` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Linear Probe (Frozen Backbone) | Differential Fine-Tuning | Training from Scratch |
| :--- | :--- | :--- | :--- |
| **Data Needed** | **Smallest ($50\text{–}1\text{k}$)** | Medium ($1\text{k}\text{–}50\text{k}$) | Large ($50\text{k}\text{–}1\text{M}+$) |
| **Overfitting Risk** | **Lowest** | Moderate (needs small LR + early stopping) | Highest |
| **Compute Cost** | **Lowest** (can cache embeddings) | Moderate–High | Highest |
| **Peak Domain Adaptation** | Limited by pretrained features | **Highest** | High only at massive $N$ |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why should you train the new classification head before unfreezing the pretrained backbone?</summary>

- **Concise Answer:** A newly initialized head has random weights and produces large, noisy gradients in the first few steps. If the backbone is unfrozen immediately, those random gradients propagate backward and corrupt the carefully learned pretrained weights.
- **Common Trap:** Unfreezing all layers at epoch 0 with `lr=1e-3`.
</details>

<details>
<summary>2. [Basic] When is frozen feature extraction (linear probing) better than full fine-tuning?</summary>

- **Concise Answer:** When the target dataset is very small ($< 1{,}000$ samples), compute is constrained, or the target classes are close to the pretraining distribution. Freezing prevents overfitting and lets you cache embeddings for fast iteration.
- **Common Trap:** Assuming full fine-tuning always beats linear probing regardless of dataset size.
</details>

<details>
<summary>3. [Intermediate] Why use differential learning rates across layers during fine-tuning?</summary>

- **Concise Answer:** Early layers learn general features (edges, basic syntax) that transfer across tasks and should change slowly (`1e-5`), whereas top layers and the new head encode task-specific semantics and need larger updates (`1e-4`–`1e-3`).
- **Common Trap:** Applying a single learning rate to both `backbone` and `head`.
</details>

<details>
<summary>4. [Intermediate] What happens if you forget to match the pretraining image normalization?</summary>

- **Concise Answer:** Pretrained `BatchNorm`/`LayerNorm` and first-layer weights expect inputs centered around the pretraining mean and variance (e.g., ImageNet RGB mean/std). Passing raw `[0, 255]` or BGR images shifts activations out of distribution and degrades accuracy.
- **Common Trap:** Scaling images to `[-1, 1]` when the checkpoint was trained with ImageNet mean/std.
</details>

<details>
<summary>5. [Advanced] How should <code>BatchNorm</code> layers be handled when fine-tuning a CNN with a small batch size (e.g., 4 or 8)?</summary>

- **Concise Answer:** Keep pretrained `BatchNorm` layers in `.eval()` mode (and optionally freeze their affine parameters) so they use their accurate ImageNet running mean/variance rather than noisy batch statistics estimated from 4–8 images.
- **Common Trap:** Calling `model.train()` globally and unintentionally corrupting `BatchNorm` running stats on small batches.
</details>

---

## 11. Further Reading
- [PyTorch Transfer Learning Tutorial](https://pytorch.org/tutorials/beginner/transfer_learning_tutorial.html)
- [Shared Training Loop (`nn_loop.py`)](./00-training-loop-toolkit.md)

---

**Navigation:** [Prev: 04 — Transformer Text Classifier Overview](./04-transformer-text-classifier-overview.md) | [Module Index](./README.md) | [Next: Module 12 — Reinforcement Learning Models](../12-reinforcement-learning-models/README.md)

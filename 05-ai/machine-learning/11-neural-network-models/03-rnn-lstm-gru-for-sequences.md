# RNN, LSTM, and GRU for Sequences (Model Card)

> Recurrent neural networks (`RNN`, `LSTM`, `GRU`) that process variable-length ordered sequences step by step using hidden-state memory and gating to mitigate vanishing gradients.

| Metadata | Value |
| :--- | :--- |
| **Category** | Deep Learning — Sequence Modeling |
| **Level** | Intermediate |
| **Prerequisites** | [`00-training-loop-toolkit.md`](./00-training-loop-toolkit.md), [`01-mlp-for-tabular-data.md`](./01-mlp-for-tabular-data.md) |
| **Time to Read** | 20 minutes |
| **Status** | Complete (verified against `PyTorch 2.14.1+cpu`) |
| **Library Baseline** | `PyTorch 2.14.1+cpu` (`nn.RNN`, `nn.LSTM`, `nn.GRU`) |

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
- **Core Idea:** A recurrent layer updates a hidden state $\mathbf{h}_t$ at each time step $t = 1, \dots, T$ using the current input $\mathbf{x}_t$ and previous state $\mathbf{h}_{t-1}$. Vanilla `RNN` suffers from vanishing/exploding gradients over long horizons; `LSTM` (input, forget, output gates + cell state $\mathbf{c}_t$) and `GRU` (update and reset gates) create additive gradient highways so long-range dependencies survive backpropagation through time (BPTT):
  $$\mathbf{c}_t = \mathbf{f}_t \odot \mathbf{c}_{t-1} + \mathbf{i}_t \odot \tilde{\mathbf{c}}_t, \quad \mathbf{h}_t = \mathbf{o}_t \odot \tanh(\mathbf{c}_t)$$
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X["Sequence (B, T, D)"] --> R["GRU / LSTM (batch_first=True)"]
    R -->|"Final state h_T or Masked Mean Pool"| P["Pooled Vector (B, H)"]
    P --> L["Linear Head -> Logits / Forecast"]
    L -->|"BPTT + clip_grad_norm_ (nn_loop.py)"| R
```

- **Hand-Worked Numeric Example (1-Step Scalar Vanilla RNN):** Let $h_0 = 0.0$, input weight $w_x = 1.0$, recurrent weight $w_h = 0.5$, bias $b = 0.0$, $\tanh$ activation, and sequence $[x_1, x_2] = [1.0, 0.5]$:
  1. Step $t=1$: $h_1 = \tanh(1.0 \cdot 1.0 + 0.5 \cdot 0.0) = \tanh(1.0) \approx 0.762$.
  2. Step $t=2$: $h_2 = \tanh(1.0 \cdot 0.5 + 0.5 \cdot 0.762) = \tanh(0.881) \approx 0.707$.
- **Complexity:** Training/Inference $O(T \cdot B \cdot H(D + H))$ sequential across $T$ (cannot parallelize across time steps inside a single layer); Memory $O(T \cdot B \cdot H)$ for BPTT activations.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Streaming/online time-series or sensor signals where $O(1)$ per-step inference state is needed without re-attending to the entire history.
  - Short-to-medium sequences ($T \le 500$) with strong local/temporal ordering (multivariate forecasting, ECG/IMU classification).
- **Avoid When:**
  - Long text documents or sequences ($T > 1{,}000$) where parallelizable self-attention wins — use [`04-transformer-text-classifier-overview.md`](./04-transformer-text-classifier-overview.md).
  - Classical tabular lag-feature forecasting with strong calendar/exogenous signals — benchmark `hist_gbc` / `lgbm_regressor` first.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`../02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md).

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Sequence classification, sequence-to-sequence tagging, time-series forecasting | `nn.CrossEntropyLoss` / `nn.MSELoss` |
| **Feature Types** | `float32` 3D tensor `(B, T, D)` (`batch_first=True`) or `int64` token IDs `(B, T)` + `nn.Embedding` | `DataLoader` |
| **Min Data Size + Reason** | Prefer $\ge 1{,}000$ sequences; recurrent models overfit short series without regularization | — |
| **Scaling** | **Strictly required** for continuous time series (fit `StandardScaler` on train timestamps only) | `numeric_scaled` |
| **Native NaN** | Not supported — forward-fill/interpolate or mask missing time steps before batching | Imputation + mask feature |
| **Native Categoricals** | Not native — embed discrete tokens with `nn.Embedding(..., padding_idx=0)` | `nn.Embedding` |
| **Outlier Sensitivity** | High — spikes cause exploding BPTT gradients | Clipping + `max_grad_norm=1.0` |
| **Class Imbalance Sensitivity** | Moderate–High — use class weights or focal/threshold tuning | `CrossEntropyLoss(weight=...)` |
| **Multicollinearity Sensitivity** | Low — hidden projections combine correlated sensor channels | — |
| **High-Dim Behavior** | Scales as $O(D \cdot H)$; project high-$D$ inputs with `Linear(D, emb)` first | `nn.Linear` |
| **Needs Labels** | Yes (sequence-level or per-step targets) | — |
| **Toolkit Recipe Name** | Windowed `(B, T, D)` `float32` tensor + `nn_loop.py` (`max_grad_norm=1.0`) | `nn_loop.py` |
| **Common Data Mistakes** | Forgetting `batch_first=True` (default is `(T, B, D)`); leaking future targets into scaling/windows; taking `h_T` over `<PAD>` tokens | `pack_padded_sequence` / masking |

---

## 4. How to Use It (Toolkit Call)
1. Format inputs as `(B, T, D)` (`batch_first=True`) and scale continuous channels using train-split statistics only.
2. Wrap `nn.GRU` / `nn.LSTM` (Note: `nn.GRU` returns `(output, h_n)`; take `output[:, -1, :]` or masked mean over time before `Linear`).
3. Train with `train_epoch(..., max_grad_norm=1.0)` from [`00-training-loop-toolkit.md`](./00-training-loop-toolkit.md) to prevent exploding gradients.

```python
from nn_loop import seed_everything, train_epoch, eval_epoch
seed_everything(42)
class SeqNet(nn.Module): ...  # nn.GRU(8, 32, batch_first=True) -> last step -> nn.Linear(32, 2)
loss = train_epoch(model, train_loader, nn.CrossEntropyLoss(), torch.optim.AdamW(model.parameters(), lr=1e-3), max_grad_norm=1.0)
val_loss, val_acc = eval_epoch(model, val_loader, nn.CrossEntropyLoss())
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** Sequence-level logits `(B, C)` / forecast `(B, horizon)` or per-step outputs `(B, T, C)`.
- **Learned Artifacts:** `model.state_dict()` containing input-hidden (`weight_ih_l*`) and hidden-hidden (`weight_hh_l*`) gate matrices.
- **Calibration / Uncertainty:** For forecasting intervals, output quantile heads (pinball loss) or MC-Dropout across multiple forward passes.

---

## 6. Key Hyperparameters
> Defaults verified against `PyTorch 2.14.1+cpu` (`nn.GRU`, `nn.LSTM`).

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `hidden_size` | Width of recurrent hidden state $H$ | Required | `32` to `256` | Higher memory capacity; quadratic $O(H^2)$ cost | **Tune first** |
| `num_layers` | Stacked recurrent layers | `1` | `1` to `3` | Deeper temporal hierarchy; harder to optimize | Medium |
| `bidirectional` | Process sequence forward and backward | `False` | `False` (causal) / `True` (offline) | Doubles output size `2*H`; **illegal for causal forecasting** | Medium |
| `dropout` | Dropout between stacked layers (`num_layers > 1`) | `0.0` | `0.1` to `0.4` | Reduces overfitting in multi-layer RNNs | Medium |
| `batch_first` | Input/output shape `(B, T, D)` vs `(T, B, D)` | `False` | Always set `True` | Aligns with `DataLoader` batch dimension | **Set first** |
| `max_grad_norm` (`nn_loop`) | Global gradient norm clip | `1.0` | `0.5` to `2.0` | Prevents BPTT gradient explosions | **Tune first** |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Accuracy / Macro-F1 (sequence classification) or MAE / RMSE / sMAPE (forecasting); see [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:** Verify temporal split (no future-to-past leakage); monitor gradient norms if loss spikes to `NaN`.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| `batch_first=False` mismatch | Shape error or silent batch/time mixing | PyTorch defaults to `(T, B, D)` | Always pass `batch_first=True` |
| Exploding BPTT gradients | Loss jumps to `NaN` mid-epoch | Repeated multiplication by `weight_hh` | Keep `max_grad_norm=1.0` in `train_epoch` |
| Padding corruption | Accuracy drops on variable-length sequences | `output[:, -1, :]` reads `<PAD>` tokens | Use `pack_padded_sequence` or gather last non-pad index |
| Bidirectional leakage | Unrealistic offline accuracy, fails in production | `bidirectional=True` peeks at future steps | Never use `bidirectional=True` for causal forecasting |

---

## 9. Comparison with Nearest Alternatives

| Dimension | `GRU` | `LSTM` | Transformer Encoder |
| :--- | :--- | :--- | :--- |
| **Gates & State** | 2 gates, 1 state ($\mathbf{h}_t$) | 3 gates, 2 states ($\mathbf{h}_t, \mathbf{c}_t$) | Self-attention (no recurrent state) |
| **Parameters / Speed** | ~25% fewer params, faster | Slightly slower, stronger on long counting | **Parallel across time $T$** |
| **Long-Range ($T > 500$)** | Degrades | Degrades slower than RNN | **Strongest** ($O(T^2)$ memory) |
| **Streaming $O(1)$ Step** | Native | Native | Requires KV-cache |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why do LSTMs and GRUs solve the vanishing gradient problem better than vanilla RNNs?</summary>

- **Concise Answer:** Vanilla RNNs multiply gradients by $\mathbf{W}_{hh}^\top \text{diag}(1 - \tanh^2(\cdot))$ at every step, causing exponential decay. LSTMs add a cell state $\mathbf{c}_t = \mathbf{f}_t \odot \mathbf{c}_{t-1} + \dots$ whose gradient path is gated elementwise by $\mathbf{f}_t \approx 1$ when remembering, preserving gradients over many steps.
- **Common Trap:** Claiming LSTMs completely eliminate exploding gradients—gradient clipping is still required.
</details>

<details>
<summary>2. [Basic] When should you choose <code>GRU</code> over <code>LSTM</code>?</summary>

- **Concise Answer:** `GRU` merges the cell and hidden states and uses two gates (reset, update) instead of three, giving ~25% fewer parameters and faster CPU/GPU training with comparable accuracy on most small-to-medium sequence tasks.
- **Common Trap:** Assuming `LSTM` is always more accurate; empirically they tie on most datasets, and `GRU` overfits less on small data.
</details>

<details>
<summary>3. [Intermediate] Why is <code>bidirectional=True</code> invalid for real-time forecasting?</summary>

- **Concise Answer:** A bidirectional RNN runs a backward pass from $t=T$ down to $t=1$, meaning the representation at step $t$ depends on future inputs $x_{t+1}, \dots, x_T$ that are unavailable at prediction time.
- **Common Trap:** Using `bidirectional=True` on offline sequence classification (where it is valid and helpful) and accidentally copying it into a causal forecasting model.
</details>

<details>
<summary>4. [Intermediate] How do you handle variable-length padded sequences in PyTorch RNNs?</summary>

- **Concise Answer:** Either wrap the padded tensor with `nn.utils.rnn.pack_padded_sequence(x, lengths, batch_first=True, enforce_sorted=False)` before the RNN (so `<PAD>` steps are skipped), or apply a boolean mask over `output` when pooling.
- **Common Trap:** Taking `output[:, -1, :]` when sequences are right-padded with zeros, which feeds `<PAD>` states into the classifier.
</details>

<details>
<summary>5. [Advanced] Why did Transformers replace RNNs/LSTMs for large-scale NLP?</summary>

- **Concise Answer:** RNNs are inherently sequential ($O(T)$ dependent steps), preventing parallelization across tokens during training and bottlenecking long-range context through a fixed-size vector $\mathbf{h}_t$. Transformers compute all token-to-token interactions in parallel in $O(1)$ sequential depth.
- **Common Trap:** Ignoring that RNNs/state-space models still have an inference memory advantage ($O(1)$ state vs. $O(T)$ KV-cache) for ultra-long streaming.
</details>

---

## 11. Further Reading
- [PyTorch `LSTM` Documentation](https://pytorch.org/docs/stable/generated/torch.nn.LSTM.html)
- [PyTorch `GRU` Documentation](https://pytorch.org/docs/stable/generated/torch.nn.GRU.html)

---

**Navigation:** [Prev: 02 — CNN for Images](./02-cnn-for-images.md) | [Module Index](./README.md) | [Next: 04 — Transformer Text Classifier Overview](./04-transformer-text-classifier-overview.md)

# Transformer Text Classifier Overview (Model Card)

> Encoder-style Transformer architecture (subword tokenization, positional encoding, multi-head self-attention, `[CLS]` or attention-masked mean pooling) for NLP text classification.

| Metadata | Value |
| :--- | :--- |
| **Category** | Deep Learning — NLP / Self-Attention |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [`00-training-loop-toolkit.md`](./00-training-loop-toolkit.md), [`03-rnn-lstm-gru-for-sequences.md`](./03-rnn-lstm-gru-for-sequences.md) |
| **Time to Read** | 20 minutes |
| **Status** | Complete (verified against `PyTorch 2.14.1+cpu` for `nn.TransformerEncoder`) |
| **Library Baseline** | `PyTorch 2.14.1+cpu` (`nn.TransformerEncoder`, `nn.TransformerEncoderLayer`) |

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
- **Core Idea:** A Transformer encoder maps token IDs $\mathbf{t} \in \mathbb{Z}^T$ to token embeddings plus positional encodings, then applies $L$ layers of **Multi-Head Self-Attention** + Feedforward (`FFN`) with residual connections and `LayerNorm`. Every token attends directly to every other non-padded token in parallel:
  $$\text{Attention}(\mathbf{Q}, \mathbf{K}, \mathbf{V}) = \text{softmax}\!\left(\frac{\mathbf{Q}\mathbf{K}^\top}{\sqrt{d_k}} + \mathbf{M}_{\text{pad}}\right)\mathbf{V}$$
  Finally, the sequence representation is pooled (`[CLS]` token or attention-masked mean pooling) and passed to a `Linear(d_model, num_classes)` head.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    T["Token IDs (B, T) + Pad Mask"] --> E["Token + Positional Embedding"]
    E --> TE["TransformerEncoder (L Layers, H Heads)"]
    TE --> P["Masked Mean Pool / CLS Token"]
    P --> H["Linear(d_model, num_classes)"]
    H -->|"AdamW + Warmup + nn_loop.py"| TE
```

- **Hand-Worked Numeric Example (Scaled Dot-Product Attention for 2 Tokens):** Suppose $d_k = 4$ ($\sqrt{d_k} = 2$), query $\mathbf{q}_1 = [1, 0, 1, 0]^\top$, keys $\mathbf{k}_1 = [1, 0, 1, 0]^\top, \mathbf{k}_2 = [0, 1, 0, 1]^\top$, values $\mathbf{v}_1 = [2, 0]^\top, \mathbf{v}_2 = [0, 4]^\top$:
  1. Raw scores: $s_{11} = \mathbf{q}_1 \cdot \mathbf{k}_1 = 2$, $s_{12} = \mathbf{q}_1 \cdot \mathbf{k}_2 = 0$.
  2. Scale by $\sqrt{d_k} = 2$: $[2/2, 0/2] = [1.0, 0.0]$.
  3. Softmax weights: $\alpha_{11} = \frac{e^1}{e^1 + e^0} \approx 0.731$, $\alpha_{12} \approx 0.269$.
  4. Output: $0.731 \cdot [2, 0]^\top + 0.269 \cdot [0, 4]^\top = [1.462, 1.076]^\top$.
- **Complexity:** Self-attention is $O(T^2 \cdot d_{\text{model}})$ time and memory per layer; `FFN` is $O(T \cdot d_{\text{model}}^2)$.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Text classification (sentiment, intent, spam, routing, moderation) where word order, negation, and long-range context matter.
  - Fine-tuning a pretrained encoder (e.g., DistilBERT/RoBERTa/DeBERTa) when labeled data is $< 50\text{k}$ — see [`05-transfer-learning-instructions.md`](./05-transfer-learning-instructions.md).
- **Avoid When:**
  - Simple keyword/topic classification where TF-IDF + `logistic_regression` achieves 95%+ of the accuracy at $1000\times$ lower latency and cost.
  - Ultra-long documents ($T > 4{,}096$ tokens) without chunking or long-context attention, due to $O(T^2)$ attention memory.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`../02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md).

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Binary, multiclass, or multilabel text classification | `nn.CrossEntropyLoss` / `BCEWithLogitsLoss` |
| **Feature Types** | `int64` token IDs `(B, T)` + boolean `src_key_padding_mask` `(B, T)` | Tokenizer + `DataLoader` |
| **Min Data Size + Reason** | $\ge 50\text{k}$ if training from scratch; $200\text{–}2{,}000$ if fine-tuning a pretrained encoder | — |
| **Scaling** | Not applicable to discrete token IDs; `LayerNorm` normalizes internal embeddings | `nn.LayerNorm` |
| **Native NaN** | Not supported — replace missing/null strings with `""` before tokenization | String cleaning |
| **Native Categoricals** | Text tokens are mapped via vocabulary/BPE/WordPiece lookup table | `nn.Embedding` |
| **Outlier Sensitivity** | Moderate — very long texts must be truncated (`max_length`) or chunked | Truncation |
| **Class Imbalance Sensitivity** | Moderate–High — pass class `weight` to `CrossEntropyLoss` or tune thresholds | Class weights / threshold tuning |
| **Multicollinearity Sensitivity** | Low — self-attention contextualizes correlated n-grams | — |
| **High-Dim Behavior** | Vocabulary size $V$ only affects `Embedding(V, d_model)`; sequence length $T$ drives $O(T^2)$ cost | `max_length` cap |
| **Needs Labels** | Yes (supervised) | — |
| **Toolkit Recipe Name** | Tokenized `(input_ids, label)` batches + `nn_loop.py` | `nn_loop.py` |
| **Common Data Mistakes** | Omitting `src_key_padding_mask` (attending to `<PAD>` tokens); training a 6-layer Transformer from scratch on 1,000 rows; omitting LR warmup | `src_key_padding_mask` + TF-IDF baseline |

---

## 4. How to Use It (Toolkit Call)
1. Benchmark TF-IDF + `logistic_regression` first as your fast linear baseline.
2. Tokenize text to fixed/padded `(B, T)` `int64` tensors (`batch_first=True`) and pass `src_key_padding_mask` (`True` at `<PAD>` positions).
3. Train and evaluate via [`00-training-loop-toolkit.md`](./00-training-loop-toolkit.md).

```python
from nn_loop import seed_everything, train_epoch, eval_epoch
seed_everything(42)
enc_layer = nn.TransformerEncoderLayer(d_model=64, nhead=4, dim_feedforward=128, batch_first=True)
loss = train_epoch(model, train_loader, nn.CrossEntropyLoss(), torch.optim.AdamW(model.parameters(), lr=3e-4), max_grad_norm=1.0)
val_loss, val_acc = eval_epoch(model, val_loader, nn.CrossEntropyLoss())
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** Class logits `(B, num_classes)` (or independent sigmoid logits for multilabel).
- **Learned Artifacts:** Token/positional embeddings, multi-head `Q/K/V/O` projection weights, `FFN` weights, and classification head.
- **Calibration / Uncertainty:** Fine-tuned Transformers are frequently overconfident; calibrate logits with temperature scaling ([`../13-postprocessing-toolkit/02-probability-calibration.md`](../13-postprocessing-toolkit/02-probability-calibration.md)).

---

## 6. Key Hyperparameters
> Defaults verified against `PyTorch 2.14.1+cpu` (`nn.TransformerEncoderLayer`).

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `d_model` | Token embedding and hidden width | Required | `64`–`256` (scratch), `768` (base) | Higher capacity; $O(d^2)$ compute/memory | **Tune first** |
| `nhead` | Number of parallel attention heads (`d_model % nhead == 0`) | Required | `4` to `12` | Attends to multiple syntactic/semantic subspaces | Medium |
| `dim_feedforward` | Inner width of position-wise FFN | `2048` | `2 * d_model` to `4 * d_model` | More non-linear capacity per token | Medium |
| `dropout` | Dropout on attention weights and FFN | `0.1` | `0.1` to `0.3` | Reduces overfitting on small text datasets | **Tune first** |
| `batch_first` | Tensor layout `(B, T, d_model)` | `False` | Always set `True` | Matches `DataLoader` batch dimension | **Set first** |
| `lr` (`AdamW`) | Learning rate (use `1e-5`–`5e-5` when fine-tuning) | `0.001` | `1e-4`–`5e-4` (scratch), `2e-5` (fine-tune) | Too high destabilizes attention softmax | **Tune first** |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Macro-F1, ROC-AUC, PR-AUC (for rare classes), Log-loss; see [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:** Compare against TF-IDF + Logistic Regression; inspect error slices by sequence length and out-of-vocabulary rate.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Training from scratch on $< 10\text{k}$ texts | Worse than TF-IDF, rapid overfitting | Transformers lack strong local inductive bias | Fine-tune pretrained encoder or use TF-IDF + linear model |
| Missing `src_key_padding_mask` | Short sentences degraded by `<PAD>` attention | Attention spreads probability mass onto padding | Pass `src_key_padding_mask=(input_ids == pad_id)` |
| Mean pooling without mask | Padding tokens dilute pooled vector | Averaging over `T` includes zero/pad embeddings | Mask out `<PAD>` positions before dividing by true length |
| High LR on pretrained weights | Catastrophic forgetting in epoch 1 | `lr=1e-3` destroys pretrained representations | Use `lr=2e-5`–`5e-5` with linear warmup |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Transformer Classifier | `GRU` / `LSTM` | TF-IDF + `LogisticRegression` |
| :--- | :--- | :--- | :--- |
| **Negation & Context** | **Best** (global self-attention) | Good (sequential) | Poor (bag of n-grams) |
| **Training Parallelism** | **Full across tokens** | Sequential across $T$ | Instantaneous |
| **Small Data ($< 2\text{k}$)** | Needs pretrained backbone | Moderate | **Strong baseline** |
| **Serving Latency** | Highest (needs GPU/ONNX/quantization) | Moderate | **Sub-millisecond CPU** |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why do we divide dot-product attention scores by $\sqrt{d_k}$?</summary>

- **Concise Answer:** When $d_k$ is large, the dot product $\mathbf{q}\cdot\mathbf{k}$ has variance proportional to $d_k$. Large-magnitude logits push `softmax` into flat saturation regions with near-zero gradients; dividing by $\sqrt{d_k}$ restores unit variance.
- **Common Trap:** Thinking $\sqrt{d_k}$ is a learned parameter—it is a fixed constant based on head dimension.
</details>

<details>
<summary>2. [Basic] Why do Transformers need positional encodings while RNNs do not?</summary>

- **Concise Answer:** Self-attention is permutation-equivariant (a set operation): without positional encodings, `"dog bites man"` and `"man bites dog"` produce identical representations. RNNs encode order implicitly via sequential recurrence.
- **Common Trap:** Forgetting that positional encodings are added to token embeddings, not concatenated (usually).
</details>

<details>
<summary>3. [Intermediate] What is the difference between an Encoder (BERT-style) and a Decoder (GPT-style) Transformer for classification?</summary>

- **Concise Answer:** An Encoder uses bidirectional self-attention (no causal mask), allowing every token to attend to both left and right context—ideal for text classification. A Decoder uses a triangular causal mask so token $t$ only attends to $\le t$ for autoregressive generation.
- **Common Trap:** Using a causal mask inside a text classifier when the full document is already available at inference time.
</details>

<details>
<summary>4. [Intermediate] Why is masked mean pooling often better than <code>[CLS]</code> pooling when fine-tuning?</summary>

- **Concise Answer:** Unless the backbone was specifically pretrained with a strong sentence-level objective on `[CLS]`, averaging all non-padding token representations aggregates information across the entire sequence with shorter gradient paths.
- **Common Trap:** Averaging across all `T` positions without masking out `<PAD>` tokens.
</details>

<details>
<summary>5. [Advanced] Why does self-attention scale quadratically $O(T^2)$ with sequence length, and how do you handle 10k-token documents?</summary>

- **Concise Answer:** Every query token computes a score against every key token, forming a $T \times T$ attention matrix per head and layer. For long documents, truncate if signal is early, chunk into overlapping windows and pool chunk logits, or use sliding-window/linear attention architectures.
- **Common Trap:** Trying to feed 8,192 tokens into a standard 512-token encoder without chunking or FlashAttention.
</details>

---

## 11. Further Reading
- [PyTorch `TransformerEncoderLayer` Documentation](https://pytorch.org/docs/stable/generated/torch.nn.TransformerEncoderLayer.html)
- [Transfer Learning Instructions](./05-transfer-learning-instructions.md)

---

**Navigation:** [Prev: 03 — RNN, LSTM, and GRU for Sequences](./03-rnn-lstm-gru-for-sequences.md) | [Module Index](./README.md) | [Next: 05 — Transfer Learning Instructions](./05-transfer-learning-instructions.md)

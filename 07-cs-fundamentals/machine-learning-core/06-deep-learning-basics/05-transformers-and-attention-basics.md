# Transformers & Attention Basics

> **Summary:** The Transformer architecture replaces recurrence with scaled dot-product self-attention, enabling parallel sequence processing and direct $O(1)$ path-length interactions between any two tokens.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [RNN & LSTM Basics](./04-rnn-lstm-basics.md) |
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

Introduced in *"Attention Is All You Need"* (Vaswani et al., 2017), the **Transformer** is a sequence-to-sequence architecture built entirely on **Self-Attention** and position-wise **Feed-Forward Networks (FFNs)**, without recurrence or convolutions. Each token computes **Query ($Q$)**, **Key ($K$)**, and **Value ($V$)** projections to dynamically attend to relevant tokens anywhere in the context.

---

## 2. Why It Exists

1. **Parallelisation:** RNNs process tokens sequentially ($O(T)$ steps), bottlenecking GPU training. Transformers process all $T$ tokens in parallel during training ($O(1)$ sequential depth per layer).
2. **Long-Range Dependencies:** In an RNN, information from token 1 to token 1,000 must survive 999 recurrent steps. In Self-Attention, every token connects directly to every other token in $1$ step.
3. **Scaling Laws:** Transformers scale predictably with data, parameters, and compute—forming the backbone of modern LLMs (GPT, Claude, Llama, Gemini) and Vision Transformers (ViT).

---

## 3. Intuition & Analogy

Think of **Self-Attention** as a smart database/library lookup inside a sentence like *"The animal didn't cross the street because **it** was too tired"*:
- Every token creates three vectors:
  - **Query ($Q$):** *"What am I looking for?"* (The pronoun **"it"** asks: *"Which noun am I referring to?"*)
  - **Key ($K$):** *"What do I advertise about myself?"* (**"animal"** advertises *"singular living noun"*; **"street"** advertises *"inanimate place"*.)
  - **Value ($V$):** *"What information do I actually carry if selected?"*
- By taking the dot product $Q \cdot K^T$, **"it"** scores high compatibility with **"animal"** and low compatibility with **"street"**, then blends the **Values ($V$)** according to those Softmax attention weights.

---

## 4. How It Works

```mermaid
flowchart TD
    X["Input Embeddings + Positional Encoding"] --> LN1["LayerNorm (Pre-LN)"]
    LN1 --> MHA["Multi-Head Self-Attention (Q, K, V)"]
    MHA --> R1["+ Residual Connection"]
    X --> R1
    R1 --> LN2["LayerNorm"]
    LN2 --> FFN["Position-wise FFN (MLP)"]
    FFN --> R2["+ Residual Connection"]
    R1 --> R2
```

### Scaled Dot-Product Attention Formula
Given $Q \in \mathbb{R}^{T \times d_k}$, $K \in \mathbb{R}^{T \times d_k}$, $V \in \mathbb{R}^{T \times d_v}$:
```text
Attention(Q, K, V) = softmax( (Q @ K^T) / sqrt(d_k) + Mask ) @ V
```
- **Why divide by $\sqrt{d_k}$?** If $q, k$ have zero mean and unit variance, their dot product $q \cdot k$ has variance $d_k$. For large $d_k$ (e.g., $128$), large dot products push Softmax into saturation where gradients vanish; dividing by $\sqrt{d_k}$ restores unit variance!
- **Causal Masking (Decoder-only LLMs):** Sets upper-triangular entries ($j > i$) of $QK^T / \sqrt{d_k}$ to $-\infty$ before Softmax so token $i$ cannot attend to future tokens.
- **Multi-Head Attention (MHA):** Splits $d_{\text{model}}$ into $h$ heads ($d_k = d_{\text{model}}/h$), allowing the model to attend simultaneously to syntax, coreference, and positional relationships across different subspaces.
- **Positional Encodings:** Because attention is permutation-equivariant, position information must be injected via Sinusoidal encodings, learned embeddings, or **RoPE (Rotary Position Embedding)**.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Query, Key, Value ($Q, K, V$)** | Linear projections of token embeddings used to compute attention scores ($QK^T$) and aggregate outputs ($V$). |
| **Scaled Dot-Product Attention** | $\text{softmax}(QK^T / \sqrt{d_k})V$; scaling prevents Softmax saturation. |
| **Multi-Head Attention** | Running $h$ independent attention heads in parallel and concatenating their outputs. |
| **Causal / Look-Ahead Mask** | $-\infty$ mask on future positions ($j > i$) ensuring autoregressive generation does not cheat. |
| **Positional Encoding / RoPE** | Injecting token order into a permutation-equivariant attention layer (RoPE rotates $Q, K$ by position-dependent angles). |
| **KV Cache** | Caching past $K$ and $V$ tensors during autoregressive decoding to avoid recomputing them at every new token. |
| **Encoder / Decoder** | Encoder uses bidirectional attention (BERT); Decoder uses causal masked attention (GPT/Llama); Encoder-Decoder uses both + cross-attention (T5). |

---

## 6. Worked Example / Numerical

Compute **Scaled Dot-Product Attention** for 2 tokens ($T = 2$) with $d_k = d_v = 4$ (so $\sqrt{d_k} = \sqrt{4} = 2$):
- $Q = \begin{bmatrix} 2 & 0 & 2 & 0 \\ 0 & 2 & 0 & 2 \end{bmatrix}$, $K = \begin{bmatrix} 2 & 0 & 2 & 0 \\ 0 & 2 & 0 & 2 \end{bmatrix}$, $V = \begin{bmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \end{bmatrix}$.

**Step 1: Raw Scores $QK^T$:**
- $(1,1): 2(2)+0+2(2)+0 = 8$
- $(1,2): 0$
- $(2,1): 0$
- $(2,2): 0+2(2)+0+2(2) = 8$
```text
QK^T = [[8, 0],
        [0, 8]]
```

**Step 2: Scale by $\sqrt{d_k} = 2$:**
```text
Scores = [[4, 0],
          [0, 4]]
```

**Step 3: Row-wise Softmax** ($e^4 \approx 54.598, e^0 = 1$, sum $= 55.598$):
- Row 1: $[54.598/55.598, 1/55.598] \approx [0.9820, 0.0180]$.
- Row 2: $[0.0180, 0.9820]$.

**Step 4: Multiply by $V$:**
- Output $= \begin{bmatrix} 0.9820 & 0.0180 & 0 & 0 \\ 0.0180 & 0.9820 & 0 & 0 \end{bmatrix}$ (each token attends 98.2% to its own value!).

---

## 7. Advantages, Disadvantages & Trade-Offs

- **Advantages:**
  - Full sequence parallelism during training.
  - Direct $O(1)$ path length between any pair of tokens.
  - Highly expressive multi-head representations; scales cleanly to 100B+ parameters.
- **Disadvantages:**
  - **Quadratic Complexity $O(T^2 d)$:** Computing the $T \times T$ attention matrix becomes a major compute and memory bottleneck at very long context lengths (e.g., 128k+ tokens).
  - **KV Cache Memory at Inference:** Storing past $K, V$ for long contexts and large batches dominates inference VRAM.
  - **No Built-In Order:** Requires explicit positional encodings (sinusoidal, RoPE, ALiBi) to break permutation symmetry.

---

## 8. Comparison Table

| Transformer Variant | Attention Mask | Typical Architecture | Strengths | Examples |
| :--- | :--- | :--- | :--- | :--- |
| **Encoder-Only** | Bidirectional (unmasked) | Self-attention + FFN | Deep contextual embeddings, classification, NER | BERT, RoBERTa |
| **Decoder-Only** | Causal (lower-triangular) | Masked self-attention + FFN | Autoregressive generation, in-context learning, scaling | GPT-4, Llama 3, Claude |
| **Encoder-Decoder** | Bidirectional Enc + Causal Dec + Cross-Attn | Enc + Dec | Translation, structured seq2seq | T5, BART, Whisper |

---

## 9. Real-World Usage

- **Large Language Models (LLMs):** Decoder-only Transformers with **Pre-LN (RMSNorm)**, **RoPE**, **SwiGLU**, and **Grouped-Query Attention (GQA)** to shrink KV cache size.
- **FlashAttention:** IO-aware exact attention algorithm that tiles $Q, K, V$ inside GPU SRAM to avoid materialising the $T \times T$ matrix in slower HBM, giving $2\text{--}4\times$ speedups and $O(T)$ memory!
- **Multimodal & Vision:** ViT (image patches as tokens), CLIP, and Diffusion Transformers (DiT).

---

## 10. Common Misconceptions

1. **"Self-attention has $O(T^2)$ *parameter* count."**
   - *Correction:* Parameters are only in the $W_Q, W_K, W_V, W_O$ projection matrices ($4 d_{\text{model}}^2$), which are **independent of sequence length $T$**! It is the *compute* and *attention-map memory* that scale as $O(T^2)$.
2. **"Transformers inherently know token order."**
   - *Correction:* Without positional encodings, self-attention is a **set** operation—permuting the input tokens produces the exact same permuted outputs.
3. **"Pre-LN and Post-LN are identical."**
   - *Correction:* Original Vaswani (2017) used **Post-LN** (`LN(x + Sublayer(x))`), which often requires careful warmup to avoid instability. Modern LLMs use **Pre-LN** (`x + Sublayer(LN(x))`) because it preserves an uninterrupted residual gradient highway.

---

## 11. Quick Revision

- **Self-Attention** computes $\text{softmax}(QK^T / \sqrt{d_k})V$; dividing by $\sqrt{d_k}$ keeps dot-product variance at $1$ and prevents Softmax saturation.
- **Multi-Head Attention** runs $h$ smaller attention heads in parallel to capture diverse syntactic/semantic relationships.
- **Positional Encodings** (Sinusoidal, RoPE) are mandatory because self-attention is otherwise permutation-equivariant.
- **Causal Masking** ($-\infty$ above diagonal) prevents decoder tokens from seeing future tokens.
- **Complexity:** $O(T^2 d)$ compute/memory during training; **KV Cache** makes autoregressive decoding $O(T)$ per generated token instead of $O(T^2)$.
- **1-Minute Spoken Interview Answer:** *"A Transformer replaces sequential recurrence with scaled dot-product self-attention, computing Query, Key, and Value projections for every token in parallel. Attention weights come from Softmax of $QK^T$ scaled by $\sqrt{d_k}$—scaling prevents large dot products from saturating Softmax gradients. Multi-head attention runs several heads in parallel across subspaces, positional encodings like RoPE inject token order, and causal masking prevents decoder-only LLMs from looking ahead. While attention scales quadratically in sequence length, techniques like FlashAttention and Grouped-Query Attention make it practical for long-context LLMs."*

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why do we divide $QK^T$ by $\sqrt{d_k}$ in Scaled Dot-Product Attention?</summary>

- **Concise Answer (2–5 sentences):** If elements of $q$ and $k$ are independent random variables with mean $0$ and variance $1$, their dot product $\sum_{i=1}^{d_k} q_i k_i$ has mean $0$ and variance $d_k$. When $d_k$ is large (e.g., 64 or 128), dot products take large positive/negative values, pushing Softmax into flat regions where gradients vanish. Dividing by $\sqrt{d_k}$ normalises the variance back to $1$, keeping gradients healthy.
- **Go Deeper:** Standard deviation scales as $\sqrt{d_k}$, so dividing by $\sqrt{d_k}$ scales variance by $1/d_k$, yielding unit variance.
- **Likely Follow-Up:** *What happens if $d_k$ is very small (e.g., 2)?* Scaling matters much less, though keeping $\sqrt{d_k}$ is still standard.
- **Common Trap:** Saying $\sqrt{d_k}$ is to keep values in $[0, 1]$—Softmax already normalises to $(0, 1)$; scaling is strictly to control variance *before* Softmax.
</details>

<details>
<summary>2. [Basic] Why do Transformers need Positional Encodings?</summary>

- **Concise Answer (2–5 sentences):** Unlike RNNs (which process tokens sequentially) or CNNs (which use ordered spatial kernels), self-attention computes pairwise dot products across all tokens simultaneously. Without positional information, self-attention is permutation-equivariant—shuffling a sentence's words would yield the exact same representations in a shuffled order. Positional encodings inject sequence order into token representations.
- **Go Deeper:** Modern LLMs prefer **RoPE (Rotary Position Embedding)**, which encodes *relative* distance between tokens $m$ and $n$ directly into the $Q \cdot K^T$ dot product via rotation matrices, generalising better to longer contexts than absolute learned embeddings.
- **Likely Follow-Up:** *Does RoPE add positional vectors to embeddings at the input like Sinusoidal PE?* No—RoPE applies a position-dependent rotation to $Q$ and $K$ inside every attention layer.
- **Common Trap:** Thinking causal masking alone tells the model exact token distances (it only tells which tokens are before/after, though causal masks do leak some positional info implicitly).
</details>

<details>
<summary>3. [Basic] What is the difference between Encoder-only, Decoder-only, and Encoder-Decoder Transformers?</summary>

- **Concise Answer (2–5 sentences):** **Encoder-only** models (BERT) use unmasked bidirectional attention so every token sees both left and right context—ideal for classification, NER, and embeddings. **Decoder-only** models (GPT, Llama) apply a causal mask so tokens only attend to past tokens—ideal for autoregressive generation and general-purpose LLMs. **Encoder-Decoder** models (T5) encode the input bidirectionally and use cross-attention in a causal decoder for tasks like translation.
- **Go Deeper:** Decoder-only models won the LLM race largely because every token in a training batch produces a next-token loss signal (100% token efficiency) and they have simpler, uniform scaling.
- **Likely Follow-Up:** *What is Cross-Attention?* Attention where Queries ($Q$) come from the decoder, while Keys ($K$) and Values ($V$) come from the encoder's output.
- **Common Trap:** Confusing Self-Attention ($Q, K, V$ from the same sequence) with Cross-Attention ($Q$ from target, $K, V$ from source).
</details>

<details>
<summary>4. [Intermediate] What is the KV Cache and how does it speed up LLM inference?</summary>

- **Concise Answer (2–5 sentences):** During autoregressive generation, each new token $t$ only needs to compute its own $q_t, k_t, v_t$ and attend to all previous keys $K_{1:t}$ and values $V_{1:t}$. Without caching, generating $T$ tokens would recompute $K, V$ for all prior tokens at every step ($O(T^2)$ work per token, $O(T^3)$ total). A **KV Cache** stores past $K, V$ tensors in VRAM, reducing each new token's attention work to $O(T)$—at the cost of $O(T)$ memory.
- **Go Deeper:** Note that KV Cache is only used during **inference**, not training (during training all tokens are already present in parallel).
- **Likely Follow-Up:** *How do Multi-Query Attention (MQA) and Grouped-Query Attention (GQA) help?* They share $K, V$ heads across multiple $Q$ heads, slashing KV cache VRAM by $4\text{--}8\times$ so larger batches/contexts fit on GPU.
- **Common Trap:** Thinking KV Cache caches *Queries ($Q$)*—only $K$ and $V$ from past tokens are needed; $Q$ is only needed for the current token.
</details>

<details>
<summary>5. [Intermediate] Why does Multi-Head Attention split $d_{\text{model}}$ into $h$ heads instead of using one big head?</summary>

- **Concise Answer (2–5 sentences):** A single attention head computes one Softmax distribution per token, forcing it to average together all types of relationships (syntactic subject-verb links, coreference, local neighbours). Splitting into $h$ heads of dimension $d_k = d_{\text{model}}/h$ lets each head learn a distinct projection subspace and attend to different positions simultaneously, with roughly the same total FLOPs as one full-dimension head.
- **Go Deeper:** The concatenated head outputs are mixed back together via a learned output projection $W_O \in \mathbb{R}^{d_{\text{model}} \times d_{\text{model}}}$.
- **Likely Follow-Up:** *Does increasing the number of heads while keeping $d_{\text{model}}$ fixed increase parameter count?* No—$4 d_{\text{model}}^2$ parameters stays constant!
- **Common Trap:** Assuming 8 heads means $8\times$ more parameters than 1 head of size $d_{\text{model}}$.
</details>

<details>
<summary>6. [Intermediate] Why does a Transformer use LayerNorm instead of BatchNorm?</summary>

- **Concise Answer (2–5 sentences):** BatchNorm normalises across the batch dimension per feature, which breaks down on variable-length sequences (due to padding), small micro-batches in large models, and token-by-token autoregressive decoding. LayerNorm normalises across the feature dimension ($d_{\text{model}}$) independently for each token, making it completely independent of batch size and sequence length.
- **Go Deeper:** Many modern LLMs (Llama, Mistral) use **RMSNorm**, which drops the mean-centering step of LayerNorm and only divides by root-mean-square, saving ~10–15% norm overhead with identical accuracy.
- **Likely Follow-Up:** *Where is LayerNorm placed in modern Transformers (Pre-LN vs Post-LN)?* **Pre-LN** (normalising *before* Attention/FFN) is standard because it eliminates gradient spikes and often removes the need for heavy warmup.
- **Common Trap:** Saying BatchNorm cannot be used in NLP at all—it just performs poorly compared to LayerNorm/RMSNorm on variable-length sequence tasks.
</details>

<details>
<summary>7. [Advanced] What is FlashAttention and how does it reduce memory without approximation?</summary>

- **Concise Answer (2–5 sentences):** Standard attention materialises the full $T \times T$ attention matrix in slow GPU High-Bandwidth Memory (HBM), costing $O(T^2)$ memory and heavy memory-bandwidth I/O. **FlashAttention** (Dao et al., 2022) tiles $Q, K, V$ into small blocks that fit inside fast on-chip GPU SRAM and computes exact Softmax incrementally using **online softmax** rescaling. It never writes the $T \times T$ matrix to HBM, reducing memory from $O(T^2)$ to $O(T)$ and achieving $2\text{--}4\times$ wall-clock speedup with **zero approximation**.
- **Go Deeper:** During the backward pass, FlashAttention recomputes the $T \times T$ attention blocks on the fly in SRAM from the saved output and Softmax normalisation statistics (log-sum-exp), trading tiny extra FLOPs for huge HBM savings.
- **Likely Follow-Up:** *Does FlashAttention change the $O(T^2)$ FLOP count?* No, FLOPs remain $O(T^2 d)$—it speeds up training because standard attention is **memory-bandwidth bound**, not compute bound!
- **Common Trap:** Thinking FlashAttention is a sparse or approximate attention method—it is mathematically **exact**.
</details>

<details>
<summary>8. [Advanced] Compare `Prefill` and `Decode` phases of LLM inference.</summary>

- **Concise Answer (2–5 sentences):** In the **Prefill** phase, the entire user prompt of length $T_{\text{in}}$ is processed in parallel to populate the KV cache and emit the first output token; it is **compute-bound** (large matrix-matrix multiplications). In the **Decode** phase, tokens are generated one by one autoregressively; each step only multiplies a single token vector against the weights and KV cache, making it **memory-bandwidth bound** (dominated by loading weights and KV cache from HBM).
- **Go Deeper:** This is why Time-To-First-Token (TTFT) depends on prompt length and FLOPs, while Inter-Token Latency (ITL / tokens per sec) depends on GPU memory bandwidth and batch size.
- **Likely Follow-Up:** *How does Speculative Decoding speed up the memory-bandwidth-bound Decode phase?* A tiny fast draft model proposes $k$ tokens, and the large target model verifies all $k$ in a single parallel forward pass!
- **Common Trap:** Assuming both prefill and decode are compute-bound.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A Transformer layer has $d_{\text{model}} = 512$, $h = 8$ heads, and an FFN hidden dimension of $4 d_{\text{model}} = 2048$ (no biases). Calculate the parameter count for (a) Multi-Head Attention ($W_Q, W_K, W_V, W_O$) and (b) FFN ($W_1, W_2$).
- **Solution:**
  - (a) MHA: $4 \times (512 \times 512) = 4 \times 262,144 = \mathbf{1,048,576}$ (~1.05M).
  - (b) FFN: $(512 \times 2048) + (2048 \times 512) = 2 \times 1,048,576 = \mathbf{2,097,152}$ (~2.10M — twice as many parameters as MHA!).

**Problem 2:** Compute the attention weights for query $q = [1, 1]$ and keys $k_1 = [1, 1], k_2 = [-1, -1]$ with $d_k = 2$ (use $\sqrt{2} \approx 1.414$).
- **Solution:**
  - Raw dot products: $q \cdot k_1 = 2$, $q \cdot k_2 = -2$.
  - Scaled: $[2/1.414, -2/1.414] \approx [1.414, -1.414]$.
  - Softmax: $e^{1.414} \approx 4.112$, $e^{-1.414} \approx 0.243$, sum $= 4.355$.
  - Weights: $[4.112/4.355, 0.243/4.355] \approx \mathbf{[0.944, 0.056]}$.

---

## 14. Further Reading
- [Attention Is All You Need (Vaswani et al., 2017)](https://arxiv.org/abs/1706.03762)
- [The Illustrated Transformer (Jay Alammar)](https://jalammar.github.io/illustrated-transformer/)
- [FlashAttention: Fast and Memory-Efficient Exact Attention (Dao et al., 2022)](https://arxiv.org/abs/2205.14135)

---
**Navigation:** [Previous: RNN & LSTM Basics](./04-rnn-lstm-basics.md) | [Module Index](./README.md) | [Next: BatchNorm, Dropout & Initialisation](./06-batch-norm-dropout-and-initialisation.md)

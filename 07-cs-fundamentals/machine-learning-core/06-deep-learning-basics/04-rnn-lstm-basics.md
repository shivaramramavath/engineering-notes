# RNN & LSTM Basics

> **Summary:** Recurrent Neural Networks process variable-length sequences step by step using a shared hidden state, while LSTMs add a gated cell state highway to mitigate vanishing gradients over long contexts.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [Backpropagation](./02-backpropagation.md) |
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

- **Recurrent Neural Network (RNN):** A neural network that processes sequential data $x_1, x_2, \dots, x_T$ one step at a time, maintaining a **hidden state** $h_t$ that summarises past inputs and shares the exact same weights across every time step.
- **Long Short-Term Memory (LSTM, Hochreiter & Schmidhuber, 1997):** An RNN variant that introduces a separate **cell state** $C_t$ regulated by three multiplicative gates (**forget**, **input**, **output**) to preserve long-range information across many time steps.

---

## 2. Why It Exists

1. **Variable-Length Sequences:** MLPs and standard CNNs expect fixed-size inputs; sentences, audio, and time series vary in length.
2. **Temporal Ordering & Memory:** Meaning depends on order ("dog bites man" $\ne$ "man bites dog"), and predictions at step $t$ depend on context from steps $1 \dots t-1$.
3. **Why LSTM Replaced Vanilla RNN:** Vanilla RNNs suffer from severe **vanishing/exploding gradients** during Backpropagation Through Time (BPTT) because $h_t = \tanh(W_{hh} h_{t-1} + W_{xh} x_t)$ repeatedly multiplies gradients by $W_{hh}^T$ and $\tanh'$, causing memory to decay after ~10–20 steps.

---

## 3. Intuition & Analogy

- **Vanilla RNN** is like reading a novel where, after every page, you rewrite your entire mental summary from scratch on a tiny sticky note. By page 100, details from page 5 have been overwritten and blurred.
- **LSTM** gives you a **notebook (cell state $C_t$)** alongside your **short-term sticky note (hidden state $h_t$)** and three tools:
  1. **Forget gate ($f_t$):** An eraser—decides which old facts in the notebook are no longer relevant (e.g., "the old character left the scene").
  2. **Input gate ($i_t$):** A pen—decides which new facts from the current page to write into the notebook.
  3. **Output gate ($o_t$):** A highlighter—decides which parts of the notebook to copy onto the current sticky note $h_t$ for immediate prediction.

---

## 4. How It Works

```mermaid
flowchart LR
    Cprev["Cell State C_{t-1}"] -->|"x f_t (Forget)"| Add["+"]
    Add -->|"New Cell State C_t"| Cnext["C_t"]
    Hprev["Hidden h_{t-1} + Input x_t"] --> F["Forget Gate f_t (sigmoid)"] -->|"to x"| Cprev
    Hprev --> I["Input Gate i_t (sigmoid) * Candidate g_t (tanh)"] --> Add
    Hprev --> O["Output Gate o_t (sigmoid)"]
    Cnext -->|"tanh"| Mult["x"]
    O --> Mult
    Mult --> Hnext["Hidden State h_t"]
```

### Equations
- **Vanilla RNN:**
  ```text
  h_t = tanh(W_hh * h_{t-1} + W_xh * x_t + b_h)
  ```
- **LSTM (all 4 linear projections concatenate $[h_{t-1}, x_t]$ of size $H + D$):**
  ```text
  f_t = sigmoid(W_f * [h_{t-1}, x_t] + b_f)     # Forget gate in (0, 1)
  i_t = sigmoid(W_i * [h_{t-1}, x_t] + b_i)     # Input gate in (0, 1)
  g_t = tanh(W_g * [h_{t-1}, x_t] + b_g)        # Candidate state in (-1, 1)
  o_t = sigmoid(W_o * [h_{t-1}, x_t] + b_o)     # Output gate in (0, 1)

  C_t = f_t * C_{t-1} + i_t * g_t               # Additive cell state update!
  h_t = o_t * tanh(C_t)
  ```
- **GRU (Gated Recurrent Unit):** Simplifies LSTM to 2 gates (**reset** $r_t$, **update** $z_t$) and merges $C_t, h_t$ into a single hidden state (~25% fewer parameters than LSTM).

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Hidden State ($h_t$)** | Short-term recurrent vector passed from step $t-1$ to $t$ and used for output predictions. |
| **Cell State ($C_t$)** | LSTM's long-term memory highway updated additively ($C_t = f_t \odot C_{t-1} + i_t \odot g_t$). |
| **BPTT** | Backpropagation Through Time: unrolling the recurrent loop across $T$ steps and summing gradients for shared weights. |
| **Truncated BPTT** | Splitting long sequences into chunks of length $K$ (detaching $h_t$ between chunks) to bound memory and compute. |
| **Bidirectional RNN** | Runs two RNNs—left-to-right and right-to-left—concatenating $\overrightarrow{h_t}$ and $\overleftarrow{h_t}$ (requires full sequence upfront). |
| **GRU** | Gated Recurrent Unit; lighter 2-gate alternative to LSTM without a separate cell state. |

---

## 6. Worked Example / Numerical

**1. Parameter Count of an LSTM Layer:**
Input dimension $D = 128$, hidden dimension $H = 256$ (single layer, unidirectional, with biases).
- An LSTM has **4** gate/candidate projections ($f, i, g, o$), each taking $[h_{t-1}, x_t]$ of size $H + D = 256 + 128 = 384$ and outputting $H = 256$.
- Parameters per gate: $(D + H) \cdot H + H = 384 \times 256 + 256 = 98,304 + 256 = 98,560$.
- Total parameters $= 4 \times 98,560 = \mathbf{394,240}$ parameters!
  *(Formula: $4 \times ((D + H)H + H)$).*

**2. Single-Step Scalar LSTM Cell Update:**
Suppose $C_{t-1} = 2.0$, $f_t = 0.8$, $i_t = 0.5$, $g_t = 0.6$, $o_t = 0.9$:
- $C_t = (0.8)(2.0) + (0.5)(0.6) = 1.6 + 0.3 = \mathbf{1.9}$.
- $\tanh(1.9) \approx 0.9562$.
- $h_t = 0.9 \times 0.9562 \approx \mathbf{0.8606}$.

---

## 7. Advantages, Disadvantages & Trade-Offs

- **Advantages (RNN/LSTM/GRU):**
  - $O(1)$ memory per step during streaming inference (fixed hidden state size, unlike Transformer's growing KV cache).
  - Naturally models sequential order without positional encodings.
- **Disadvantages:**
  - **No Parallelism Across Time:** Step $t$ must wait for $h_{t-1}$, creating a severe GPU bottleneck on long sequences compared to Transformers.
  - **Information Bottleneck:** Entire prefix history must be compressed into a fixed-size vector $h_t$; long-range retrieval (>500–1000 tokens) degrades compared to self-attention.

---

## 8. Comparison Table

| Architecture | Gates | States | Params vs. Vanilla RNN | Parallelisable Across Time? | Long-Range Memory |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Vanilla RNN** | $0$ | $h_t$ | $1\times$ | No | Poor (~10–20 steps) |
| **GRU** | $2$ ($r, z$) | $h_t$ | $3\times$ | No | Good (~100–300 steps) |
| **LSTM** | $3$ ($f, i, o$) | $h_t, C_t$ | $4\times$ | No | Good (~100–500 steps) |
| **Transformer** | N/A (Attention) | All $K, V$ tokens | N/A | **Yes (during training)** | **Excellent** (direct $O(1)$ path) |

---

## 9. Real-World Usage

- **Where Transformers Replaced LSTMs:** NLP, translation, document summarisation, and LLMs—because Transformers parallelise across GPUs and attend directly across thousands of tokens.
- **Where RNNs/LSTMs Still Shine:** Low-power edge/embedded streaming audio (wake-word detection, real-time speech enhancement), lightweight IoT/sensor time-series forecasting, and robotics control loops with strict $O(1)$ memory and latency constraints.

---

## 10. Common Misconceptions

1. **"LSTMs completely solve the vanishing gradient problem."**
   - *Correction:* LSTMs *mitigate* vanishing gradients over moderate horizons via the additive cell state, but gradients can still vanish or explode over thousands of steps—and **gradient clipping** is still essential for exploding gradients.
2. **"Bidirectional LSTMs can be used for autoregressive text generation."**
   - *Correction:* A bidirectional model reads future tokens ($t+1 \dots T$), which leaks future answers if used for causal next-token prediction; use unidirectional/causal models for autoregressive generation.
3. **"LSTMs have 3x the parameters of a vanilla RNN."**
   - *Correction:* LSTMs have **4x** the parameters (3 gates + 1 candidate state); GRUs have **3x**.

---

## 11. Quick Revision

- **RNNs** share weights across time steps and pass a hidden state $h_t$, enabling variable-length sequence processing.
- **Vanilla RNNs** suffer from vanishing/exploding gradients during BPTT due to repeated matrix multiplication by $W_{hh}$ and $\tanh'$.
- **LSTMs** add a **cell state $C_t$** with additive updates ($C_t = f_t \odot C_{t-1} + i_t \odot g_t$) and 3 sigmoid gates (forget, input, output), giving $4\times$ the parameters of a vanilla RNN.
- **GRU** merges $C_t$ and $h_t$ using 2 gates ($3\times$ parameters), often matching LSTM accuracy with less compute.
- **Transformers** largely replaced LSTMs in NLP because RNNs cannot parallelise across sequence length during training.
- **1-Minute Spoken Interview Answer:** *"An RNN processes sequences step by step using shared weights and a recurrent hidden state, but vanilla RNNs suffer from vanishing gradients during Backpropagation Through Time because gradients are repeatedly multiplied by the recurrent weight matrix. LSTMs solve this by introducing a separate cell state updated additively via forget and input gates, creating an uninterrupted gradient highway similar to ResNet skip connections. While LSTMs and GRUs still work well for low-memory streaming time-series and edge audio, Transformers have largely replaced them in NLP because Transformers parallelise across all tokens during training and avoid the fixed-size hidden-state bottleneck."*

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why do Vanilla RNNs struggle with long-range dependencies?</summary>

- **Concise Answer (2–5 sentences):** During Backpropagation Through Time (BPTT), the gradient from step $T$ back to step $1$ is multiplied by the recurrent weight matrix $W_{hh}^T$ and $\tanh'$ at every intermediate step. If the largest singular value of $W_{hh}$ is $< 1$ (or $\tanh$ saturates), gradients shrink exponentially to zero (**vanishing gradients**), so early inputs get no learning signal. If $> 1$, gradients blow up (**exploding gradients**).
- **Go Deeper:** Even without vanishing gradients, compressing an entire history into one fixed-size vector $h_t$ creates an information bottleneck.
- **Likely Follow-Up:** *How do we handle exploding gradients in RNNs/LSTMs?* **Gradient clipping** (capping $\|\nabla\|_2$ at a threshold like $1.0$ or $5.0$).
- **Common Trap:** Thinking gradient clipping fixes *vanishing* gradients—it only fixes *exploding* gradients.
</details>

<details>
<summary>2. [Basic] How does an LSTM's cell state solve the vanishing gradient problem?</summary>

- **Concise Answer (2–5 sentences):** Instead of overwriting the state through a matrix multiply and $\tanh$ at every step, the LSTM updates its cell state additively: $C_t = f_t \odot C_{t-1} + i_t \odot g_t$. When differentiating $\frac{\partial C_t}{\partial C_{t-1}}$, you get the forget gate $f_t$ directly (no $W_{hh}$ multiplication or $\tanh'$!). If the forget gate stays near $1$, gradients flow backward across many steps almost unchanged.
- **Go Deeper:** Initialising the forget gate bias $b_f$ to $+1.0$ (Jozefowicz et al., 2015) encourages $f_t \approx 0.73$ at the start of training so memory isn't wiped prematurely.
- **Likely Follow-Up:** *Why does LSTM use Sigmoid for gates and Tanh for candidate/output?* Sigmoid outputs $(0, 1)$ to act as a soft percentage switch (0 = forget, 1 = keep), while Tanh outputs $(-1, 1)$ to allow both positive and negative state updates without unbounded growth.
- **Common Trap:** Saying LSTMs have *no* vanishing gradients at all—they still degrade over very long sequences ($>1000$ steps) compared to Attention.
</details>

<details>
<summary>3. [Basic] Compare LSTM and GRU. When would you choose one over the other?</summary>

- **Concise Answer (2–5 sentences):** LSTM has 3 gates (forget, input, output) and two separate states ($C_t, h_t$), whereas GRU combines them into 2 gates (reset, update) and a single hidden state $h_t$, using ~25% fewer parameters. They achieve very similar accuracy on most tasks; choose GRU when training data or compute/memory is tighter, and LSTM when you have larger datasets and need slightly finer control over memory exposure.
- **Go Deeper:** Empirical studies (Chung et al., 2014) found neither consistently dominates across all tasks—it is a standard hyperparameter choice.
- **Likely Follow-Up:** *How many parameter matrices does a GRU have compared to a vanilla RNN?* $3\times$ (vs. $4\times$ for LSTM).
- **Common Trap:** Claiming GRU is always faster or always worse than LSTM.
</details>

<details>
<summary>4. [Intermediate] Why are Transformers much faster to train than LSTMs on modern GPUs?</summary>

- **Concise Answer (2–5 sentences):** In an LSTM, computing $h_t$ strictly depends on $h_{t-1}$, forcing sequential execution across all $T$ tokens ($O(T)$ sequential steps) and leaving GPU cores underutilised. A Transformer uses self-attention to compute relationships between all $T$ tokens simultaneously via parallel matrix multiplications ($O(1)$ sequential depth per layer), fully saturating GPU Tensor Cores.
- **Go Deeper:** Note the flip side at inference: autoregressive generation is still sequential token-by-token for both, and Transformers' KV cache grows as $O(T)$ memory per token while RNNs stay $O(1)$ memory!
- **Likely Follow-Up:** *What modern architectures try to combine Transformer training parallelism with RNN $O(1)$ inference memory?* State Space Models (**Mamba / S4**) and linear-attention RNNs (**RWKV**).
- **Common Trap:** Saying Transformers have lower asymptotic complexity per token—self-attention is $O(T^2 d)$ vs. RNN's $O(T d^2)$, so for very long $T$, attention is actually more FLOPs, just vastly more *parallelisable*.
</details>

<details>
<summary>5. [Intermediate] What is Truncated Backpropagation Through Time (TBPTT)? </summary>

- **Concise Answer (2–5 sentences):** Full BPTT on a 10,000-step sequence requires storing all 10,000 hidden activations in memory and waiting 10,000 steps before a single weight update. Truncated BPTT splits the sequence into fixed chunks (e.g., $K = 100$ steps), runs forward/backward within each chunk to update weights, and passes the final hidden state $h_K$ forward to the next chunk with `.detach()` so gradients stop at the chunk boundary.
- **Go Deeper:** TBPTT trades off learning dependencies longer than $K$ steps for bounded VRAM and faster weight updates.
- **Likely Follow-Up:** *Why must you `.detach()` the hidden state between chunks?* Otherwise PyTorch keeps the computational graph from previous chunks alive, causing memory leaks and crashing on backward pass.
- **Common Trap:** Resetting $h$ to zero at every chunk boundary instead of carrying $h.\text{detach}()$ forward—zeroing loses state continuity.
</details>

<details>
<summary>6. [Intermediate] Explain Bidirectional RNNs/LSTMs and when you CANNOT use them.</summary>

- **Concise Answer (2–5 sentences):** A Bidirectional LSTM runs one LSTM forward ($1 \to T$) and a second independent LSTM backward ($T \to 1$), concatenating $\overrightarrow{h_t}$ and $\overleftarrow{h_t}$ at each step so representations capture both past and future context. You **cannot** use them for real-time streaming (where future inputs haven't arrived yet) or autoregressive next-token language modelling (where seeing future tokens leaks the target).
- **Go Deeper:** Bidirectional LSTMs were standard for Named Entity Recognition (NER), POS tagging, and seq2seq encoders before BERT.
- **Likely Follow-Up:** *What is the output dimension of a bidirectional LSTM with `hidden_size=256`?* $2 \times 256 = 512$.
- **Common Trap:** Using a bidirectional LSTM in a stock-price or causal next-word predictor and accidentally leaking future data.
</details>

<details>
<summary>7. [Advanced] How do you handle variable-length sequences in a mini-batch for RNNs?</summary>

- **Concise Answer (2–5 sentences):** Sequences in a batch are padded with a special `<PAD>` token to match the longest sequence in that batch. To prevent `<PAD>` tokens from corrupting hidden states and loss calculations, we use `pack_padded_sequence` (which skips padded steps inside the RNN loop) and mask out `<PAD>` positions when computing Cross-Entropy loss (`ignore_index=pad_id`).
- **Go Deeper:** Grouping sequences of similar lengths into the same batch (**bucketing**) minimises wasted padding computation.
- **Likely Follow-Up:** *Why is packing even more important for Bidirectional LSTMs?* Without packing, the backward pass starts from trailing `<PAD>` tokens, polluting $\overleftarrow{h_t}$ with pad representations.
- **Common Trap:** Computing loss over `<PAD>` tokens, which teaches the model to over-predict padding.
</details>

<details>
<summary>8. [Advanced] What was Seq2Seq with Bahdanau/Luong Attention, and how did it bridge LSTMs to Transformers?</summary>

- **Concise Answer (2–5 sentences):** Classic Seq2Seq (Sutskever et al., 2014) compressed the entire source sentence into a single final encoder hidden state $h_T$, creating a severe bottleneck for long sentences. Bahdanau (2015) and Luong (2015) added an **attention mechanism** allowing the decoder at each step to compute a weighted average over *all* encoder hidden states $h_1 \dots h_T$. Transformers (Vaswani et al., 2017) took this to its logical conclusion: removing the recurrence entirely and using self-attention everywhere.
- **Go Deeper:** Teacher forcing is used during Seq2Seq training (feeding the ground-truth previous token instead of the model's own prediction) to stabilise and speed up training.
- **Likely Follow-Up:** *What is Exposure Bias in Teacher Forcing?* During training the decoder sees true prefixes, but at inference it sees its own noisy predictions, causing errors to compound.
- **Common Trap:** Thinking attention was invented in the 2017 Transformer paper—it was invented earlier for RNN Seq2Seq machine translation.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Compute the total number of parameters in a 1-layer **Bidirectional** LSTM with input size $D = 64$, hidden size $H = 128$ (with bias).
- **Solution:**
  - One direction: $4 \times ((64 + 128) \times 128 + 128) = 4 \times (192 \times 128 + 128) = 4 \times (24,576 + 128) = 4 \times 24,704 = 98,816$.
  - Bidirectional ($2$ directions): $2 \times 98,816 = \mathbf{197,632}$ parameters.

**Problem 2:** Compare sequential operations needed to relate token $1$ to token $512$ in (a) an LSTM vs. (b) a 1-layer Transformer Self-Attention.
- **Solution:**
  - (a) LSTM: $O(T) = \mathbf{511}$ sequential steps (path length grows linearly with distance).
  - (b) Self-Attention: $O(1) = \mathbf{1}$ direct dot-product interaction between token $1$ and token $512$.

---

## 14. Further Reading
- [Understanding LSTM Networks (Chris Olah)](https://colah.github.io/posts/2015-08-Understanding-LSTMs/)
- [The Unreasonable Effectiveness of Recurrent Neural Networks (Andrej Karpathy)](https://karpathy.github.io/2015/05/21/rnn-effectiveness/)
- [PyTorch `nn.LSTM` Documentation](https://pytorch.org/docs/stable/generated/torch.nn.LSTM.html)

---
**Navigation:** [Previous: CNN Basics](./03-cnn-basics.md) | [Module Index](./README.md) | [Next: Transformers & Attention Basics](./05-transformers-and-attention-basics.md)

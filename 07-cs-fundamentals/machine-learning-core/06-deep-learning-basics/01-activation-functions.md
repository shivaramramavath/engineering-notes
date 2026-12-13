# Activation Functions

> **Summary:** Activation functions introduce non-linearity into neural networks, enabling them to learn complex mappings while controlling gradient flow and output ranges.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Beginner |
| **Prerequisites** | [Perceptron & MLP](./00-perceptron-and-mlp.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–25 min |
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

An **activation function** $\sigma(z)$ is a (typically non-linear) function applied element-wise to a neuron's pre-activation $z = Wx + b$ (or across a vector of logits in the case of Softmax) to produce the neuron's output $a = \sigma(z)$.

---

## 2. Why It Exists

1. **Non-Linearity:** Without non-linear activations, stacked linear layers collapse into a single linear matrix multiplication.
2. **Gradient Flow:** Differentiable activations with healthy derivatives (like ReLU/GELU) allow gradients to propagate backward through dozens or hundreds of layers without vanishing.
3. **Output Formatting:** Output-layer activations constrain predictions to valid ranges—$(0, 1)$ probabilities via Sigmoid/Softmax, or $(-1, 1)$ via Tanh.

---

## 3. Intuition & Analogy

Think of neurons as microphones in an audio mixer:
- **Linear (no activation):** Just passes the signal straight through; stacking 10 mixers is no different from 1 mixer.
- **Sigmoid / Tanh:** Like an analog volume knob that softly saturates at max/min—if you turn it way too high or way too low, turning it further makes almost no audible difference (vanishing gradient).
- **ReLU:** Like a noise gate—any signal below 0 is muted, and anything above 0 passes through at full clarity without distortion or saturation.

---

## 4. How It Works

```mermaid
flowchart LR
    Z["Pre-activation z = Wx + b"] --> A{"Activation Function"}
    A -->|"Hidden Layers"| H["ReLU / Leaky ReLU / GELU / SiLU"]
    A -->|"Binary Output"| B["Sigmoid -> (0, 1)"]
    A -->|"Multi-class Output"| C["Softmax -> Probabilities sum to 1"]
```

### Key Formulas & Derivatives

1. **Sigmoid:**
   ```text
   sigma(z) = 1 / (1 + exp(-z))        Range: (0, 1)
   sigma'(z) = sigma(z) * (1 - sigma(z))   Max derivative = 0.25 at z = 0
   ```
2. **Tanh:**
   ```text
   tanh(z) = (exp(z) - exp(-z)) / (exp(z) + exp(-z))   Range: (-1, 1), zero-centred
   tanh'(z) = 1 - tanh(z)^2                            Max derivative = 1.0 at z = 0
   ```
3. **ReLU (Rectified Linear Unit):**
   ```text
   ReLU(z) = max(0, z)                 Range: [0, +inf)
   ReLU'(z) = 1 if z > 0 else 0
   ```
4. **Leaky ReLU ($\alpha = 0.01$):**
   ```text
   LeakyReLU(z) = z if z > 0 else alpha * z
   ```
5. **GELU (Gaussian Error Linear Unit):** Smooth probabilistic gating used in BERT/GPT:
   ```text
   GELU(z) = z * Phi(z)   (where Phi is the standard normal CDF)
   ```
6. **SiLU / Swish & SwiGLU:**
   ```text
   SiLU(z) = z * sigmoid(z)
   SwiGLU(x) = (SiLU(xW_1) * (xW_2)) W_3   (gated variant in Llama/PaLM)
   ```
7. **Softmax (for $C$ classes):**
   ```text
   softmax(z_i) = exp(z_i) / sum_{j=1..C} exp(z_j)
   ```

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Vanishing Gradient** | Gradients shrink exponentially toward zero as they backpropagate through saturated activations (like Sigmoid/Tanh). |
| **Saturation** | Flat regions of an activation where $\sigma'(z) \approx 0$ for large $|z|$. |
| **Dying ReLU** | Phenomenon where a ReLU neuron's weights shift so $z < 0$ for all inputs, making its output and gradient permanently $0$. |
| **Zero-Centred** | Activation whose outputs have both positive and negative values centred around 0 (e.g., Tanh), preventing zig-zagging weight updates. |
| **Softmax** | Normalises a vector of real logits into a valid probability distribution summing to $1$. |
| **SwiGLU** | Gated linear unit using SiLU/Swish; standard in modern LLMs (e.g., Llama). |

---

## 6. Worked Example / Numerical

**1. Sigmoid & Derivative at $z = 0$ and $z = 5$:**
- At $z = 0$: $\sigma(0) = \frac{1}{1 + e^0} = 0.5$. Derivative $= 0.5 \times (1 - 0.5) = \mathbf{0.25}$.
- At $z = 5$: $\sigma(5) = \frac{1}{1 + e^{-5}} \approx 0.9933$. Derivative $= 0.9933 \times 0.0067 \approx \mathbf{0.0066}$ (nearly vanished!).

**2. Softmax with Numerical Stability (Log-Sum-Exp Trick):**
Given logits $z = [1.0, 2.0, 3.0]$:
- Subtract $m = \max(z) = 3.0 \implies z' = [-2.0, -1.0, 0.0]$.
- Exponentials: $e^{-2} \approx 0.1353$, $e^{-1} \approx 0.3679$, $e^0 = 1.0$.
- Sum $= 0.1353 + 0.3679 + 1.0 = 1.5032$.
- Probabilities:
  - $p_1 = 0.1353 / 1.5032 \approx \mathbf{0.0900}$
  - $p_2 = 0.3679 / 1.5032 \approx \mathbf{0.2447}$
  - $p_3 = 1.0000 / 1.5032 \approx \mathbf{0.6652}$
  - Sum $\approx 1.000$.

---

## 7. Advantages, Disadvantages & Trade-Offs

- **Sigmoid:** Great for binary output probabilities, terrible in deep hidden layers (max gradient $0.25$ causes rapid vanishing gradients + non-zero-centred outputs).
- **Tanh:** Zero-centred and stronger gradient ($1.0$ at $0$) than Sigmoid, still saturates for large $|z|$; common in RNN/LSTM gates.
- **ReLU:** Fast (`max(0, z)`), non-saturating for $z > 0$, induces sparsity; suffers from **Dying ReLU** if learning rate is too high.
- **Leaky ReLU / PReLU:** Fixes Dying ReLU by keeping slope $\alpha$ for $z < 0$; slightly more compute/hyperparameter.
- **GELU / SiLU / SwiGLU:** Smooth at $0$, empirically superior in Transformers/LLMs, slightly more expensive than ReLU (exponentials/erf) and SwiGLU uses 3 weight matrices instead of 2 (usually with $2/3$ hidden width to match parameter count).

---

## 8. Comparison Table

| Activation | Output Range | Zero-Centred? | Vanishing Grad Risk | Dying Neuron Risk | Primary Use |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Sigmoid** | $(0, 1)$ | No | High | No | Binary output, LSTM gates |
| **Tanh** | $(-1, 1)$ | Yes | High | No | RNN/LSTM hidden states |
| **ReLU** | $[0, \infty)$ | No | Low (for $z>0$) | Yes | CNNs, classic MLPs |
| **Leaky ReLU** | $(-\infty, \infty)$ | Approx | Low | No | GANs, deep CNNs |
| **GELU** | $[-0.17, \infty)$ | Approx | Very Low | No | BERT, GPT, ViT |
| **SwiGLU** | $(-\infty, \infty)$ | Approx | Very Low | No | Modern LLMs (Llama, Mistral) |
| **Softmax** | $(0, 1)^C, \sum=1$ | N/A | N/A (paired w/ CE) | No | Multi-class output |

---

## 9. Real-World Usage

- **Computer Vision (CNNs):** **ReLU** or **SiLU** (EfficientNet, YOLOv8).
- **Transformers & LLMs:** **GELU** (GPT-2/3, BERT, ViT) and **SwiGLU** (Llama, PaLM, Gemma).
- **Output Layers:** Linear (regression), **Sigmoid** (binary or multi-label classification where classes are *not* mutually exclusive), **Softmax** (single-label multi-class classification).

---

## 10. Common Misconceptions

1. **"Softmax should be used for multi-label classification (e.g., an image can have both a dog AND a car)."**
   - *Correction:* Softmax forces probabilities to sum to $1$ (mutually exclusive classes). Multi-label classification requires independent **Sigmoid** outputs per class!
2. **"ReLU is differentiable everywhere."**
   - *Correction:* ReLU has a kink at $z = 0$ where left and right derivatives disagree ($0$ vs $1$); frameworks define the subgradient at $0$ to be $0$ (or $1$).
3. **"Sigmoid and Softmax are completely unrelated."**
   - *Correction:* For $C = 2$ classes, Softmax reduces mathematically to Sigmoid on the logit difference $z_1 - z_2$.

---

## 11. Quick Revision

- Activations add **non-linearity** so deep networks don't collapse into linear models.
- **Sigmoid** $(0,1)$ has max derivative $0.25$ $\implies$ vanishing gradients in deep nets; use only at binary/multi-label outputs or gates.
- **Tanh** $(-1,1)$ is zero-centred with max derivative $1.0$, still saturates at extremes.
- **ReLU** $\max(0,z)$ solves positive-side saturation and is fast, but can suffer **Dying ReLU** (fixed by **Leaky ReLU**).
- **GELU** and **SwiGLU** are smooth modern defaults in Transformers and LLMs.
- **Softmax** normalises logits into a probability distribution; subtract $\max(z)$ first for numerical stability.
- **1-Minute Spoken Interview Answer:** *"Activation functions introduce non-linearity so stacked layers can learn complex functions instead of collapsing into a single linear matrix multiplication. Historically, Sigmoid and Tanh caused vanishing gradients in deep networks because their derivatives shrink toward zero when inputs saturate—Sigmoid's derivative is at most 0.25. ReLU fixed this for positive inputs with a constant gradient of 1 and fast computation, though it can suffer from dying neurons if gradients push pre-activations permanently negative. Today, ReLU and SiLU dominate vision, GELU and SwiGLU dominate Transformers, and Sigmoid or Softmax are reserved for output probability layers."*

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why did ReLU largely replace Sigmoid and Tanh in hidden layers of deep networks?</summary>

- **Concise Answer (2–5 sentences):** Sigmoid and Tanh saturate for large positive or negative inputs, causing their derivatives to approach zero; multiplying many small derivatives (<0.25 for Sigmoid) during backpropagation causes vanishing gradients. ReLU has a constant derivative of $1$ for all $z > 0$, preserving gradient magnitude across deep layers. It is also computationally cheaper (`max(0, z)` vs. `exp`) and induces sparse activations.
- **Go Deeper:** Even with 10 layers of Sigmoid at optimal $z=0$, the gradient is attenuated by $(0.25)^{10} \approx 9.5 \times 10^{-7}$.
- **Likely Follow-Up:** *Is ReLU completely free of gradient problems?* No—it can suffer from Dying ReLU on the negative side and exploding activations if weights aren't properly initialised (He/Kaiming init).
- **Common Trap:** Saying ReLU never has vanishing gradients—if all inputs to a ReLU are negative, its gradient is literally zero!
</details>

<details>
<summary>2. [Basic] What is the "Dying ReLU" problem and how do you fix it?</summary>

- **Concise Answer (2–5 sentences):** If a large negative gradient step pushes a neuron's weights/bias such that $z = w^T x + b < 0$ for every sample in the training set, ReLU outputs $0$ and its local gradient is $0$. Because the gradient is $0$, the weights never update again and the neuron is permanently "dead." Fixes include lowering the learning rate, using **Leaky ReLU** / **ELU** / **GELU** (which have non-zero slopes for $z < 0$), and using He initialisation.
- **Go Deeper:** In practice, having 10%–20% dead ReLUs can act like natural sparsity, but 50%+ dead neurons severely hurts capacity.
- **Likely Follow-Up:** *What slope does Leaky ReLU typically use?* $\alpha = 0.01$ (or $\alpha = 0.2$ in GANs).
- **Common Trap:** Confusing Dying ReLU (permanent zero gradient for $z < 0$) with Sigmoid saturation (tiny non-zero gradient for large $|z|$).
</details>

<details>
<summary>3. [Basic] When should you use Sigmoid vs. Softmax in the output layer?</summary>

- **Concise Answer (2–5 sentences):** Use **Sigmoid** for binary classification (1 output) or **multi-label** classification (multiple independent outputs where an item can belong to several classes at once, e.g., tags on a photo). Use **Softmax** for **multi-class** single-label classification where classes are mutually exclusive and probabilities must sum to $1$.
- **Go Deeper:** For binary classification, 1 output with Sigmoid + BCE is mathematically equivalent to 2 outputs with Softmax + CCE.
- **Likely Follow-Up:** *What loss pairs with multi-label Sigmoid?* `BCEWithLogitsLoss` applied independently to each class logit.
- **Common Trap:** Using Softmax for multi-label tagging, which forces classes to compete and sum to 1.
</details>

<details>
<summary>4. [Intermediate] Why is Tanh preferred over Sigmoid in RNN/LSTM hidden states?</summary>

- **Concise Answer (2–5 sentences):** Tanh outputs values in $(-1, 1)$ that are **zero-centred**, whereas Sigmoid outputs strictly positive values in $(0, 1)$. Strictly positive activations force all incoming weight gradients in the next layer to have the same sign, causing inefficient zig-zagging during gradient descent. Additionally, Tanh's maximum derivative is $1.0$ (vs. $0.25$ for Sigmoid), allowing stronger gradient flow.
- **Go Deeper:** In LSTMs, Sigmoid is still used for the **gates** (forget, input, output) because gates need to act as multipliers in $[0, 1]$ (0 = block, 1 = pass), while Tanh scales the candidate state in $[-1, 1]$.
- **Likely Follow-Up:** *Does BatchNorm/LayerNorm reduce the zero-centring issue?* Yes, normalisation re-centres activations, making non-zero-centred activations like ReLU much easier to train.
- **Common Trap:** Saying Tanh doesn't suffer from vanishing gradients—it still saturates for $|z| > 3$.
</details>

<details>
<summary>5. [Intermediate] How does Softmax temperature $\tau$ affect the output distribution?</summary>

- **Concise Answer (2–5 sentences):** Temperature-scaled Softmax computes $\text{softmax}(z_i / \tau)$. When $\tau \to 0^+$, differences between logits are amplified and the distribution sharpens toward a one-hot `argmax` (greedy/confident). When $\tau \to \infty$, logits are compressed toward zero and the distribution flattens toward uniform (high entropy/randomness).
- **Go Deeper:** Temperature is used in LLM decoding (controlling creativity/diversity) and Knowledge Distillation (softening teacher probabilities to reveal dark knowledge).
- **Likely Follow-Up:** *Does changing temperature $\tau > 0$ change which class has the highest probability?* No, division by a positive scalar is monotonic, so the `argmax` class stays the same.
- **Common Trap:** Thinking temperature is used during standard supervised training—it is usually $\tau = 1$ during training and tuned at inference or distillation.
</details>

<details>
<summary>6. [Intermediate] What is GELU and why is it preferred over ReLU in Transformers?</summary>

- **Concise Answer (2–5 sentences):** GELU (Gaussian Error Linear Unit) weights inputs by their Gaussian cumulative probability: $z \cdot \Phi(z)$. Unlike ReLU's hard corner at $0$, GELU is smooth and differentiable everywhere and allows a small negative dip near zero, avoiding hard dying neurons while providing smoother optimisation landscapes in deep attention networks.
- **Go Deeper:** A fast approximation is $0.5 z (1 + \tanh(\sqrt{2/\pi}(z + 0.044715 z^3)))$.
- **Likely Follow-Up:** *What replaced GELU in Llama-family LLMs?* **SwiGLU**, which combines SiLU ($z\sigma(z)$) with a multiplicative gate.
- **Common Trap:** Thinking GELU is linear for $z > 0$—it asymptotically approaches $z$ as $z \to +\infty$, and smoothly curves near $0$.
</details>

<details>
<summary>7. [Advanced] Why do SwiGLU FFN layers in LLMs use $2/3$ of the standard $4d_{\text{model}}$ hidden dimension?</summary>

- **Concise Answer (2–5 sentences):** A standard Transformer FFN has 2 weight matrices ($W_{\text{up}}: d \to 4d$ and $W_{\text{down}}: 4d \to d$), totalling $8d^2$ parameters. SwiGLU uses 3 matrices ($W_{\text{gate}}, W_{\text{up}}, W_{\text{down}}$) because of the element-wise gated product. Reducing the intermediate hidden dimension from $4d$ to $\frac{2}{3}(4d) = \frac{8}{3}d$ keeps the parameter count at $3 \times (d \times \frac{8}{3}d) = 8d^2$, matching standard FFNs while improving perplexity.
- **Go Deeper:** Often rounded up to a multiple of 128 or 256 for GPU Tensor Core efficiency.
- **Likely Follow-Up:** *Why do gated activations (GLU/SwiGLU) perform better?* Multiplicative gating allows the network to dynamically modulate features based on context, increasing expressivity per parameter.
- **Common Trap:** Using SwiGLU with $4d$ hidden size without realising it increases FFN parameters by $50\%$.
</details>

<details>
<summary>8. [Advanced] Explain the Jacobian of Softmax and why it simplifies cleanly with Cross-Entropy.</summary>

- **Concise Answer (2–5 sentences):** Because every Softmax output $p_i$ depends on all logits $z_j$, its Jacobian is a $C \times C$ matrix with $\frac{\partial p_i}{\partial z_j} = p_i(\delta_{ij} - p_j)$. When combined with Categorical Cross-Entropy $\mathcal{L} = -\sum_k y_k \log p_k$, the chain rule collapses all cross-terms so that $\frac{\partial \mathcal{L}}{\partial z_j} = p_j - y_j$.
- **Go Deeper:** This $(p - y)$ gradient is bounded in $[-1, 1]$ and proportional to the prediction error, making optimisation well-behaved.
- **Likely Follow-Up:** *What happens if you detach or apply MSE to Softmax outputs?* The clean cancellation disappears and the gradient includes $p_i(1-p_i)$ terms that can vanish.
- **Common Trap:** Treating Softmax as an element-wise activation like ReLU—it is a vector-valued function coupling all logits.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Compute $\text{ReLU}(z)$, $\text{LeakyReLU}_{0.1}(z)$, and $\text{Tanh}(z)$ (approximate sign/range) for $z = [-2.0, 0.0, 3.0]$.
- **Solution:**
  - $\text{ReLU}$: $[0.0, 0.0, 3.0]$.
  - $\text{LeakyReLU}_{0.1}$: $[-0.2, 0.0, 3.0]$.
  - $\text{Tanh}$: $[-0.964, 0.0, +0.995]$.

**Problem 2:** A 3-class classifier produces logits $z = [1000, 1000, 999]$. Compute the Softmax probabilities using the log-sum-exp trick ($e^{-1} \approx 0.3679$).
- **Solution:**
  - Subtract $\max(z) = 1000$: $z' = [0, 0, -1]$.
  - Exponentials: $[1, 1, 0.3679]$, sum $= 2.3679$.
  - $p = [0.4223, 0.4223, 0.1554]$ (without subtracting $1000$, `exp(1000)` would overflow to `NaN` in FP32!).

---

## 14. Further Reading
- [PyTorch Non-linear Activations Documentation](https://pytorch.org/docs/stable/nn.html#non-linear-activations-weighted-sum-nonlinearity)
- [Gaussian Error Linear Units (GELUs) — Hendrycks & Gimpel (2016)](https://arxiv.org/abs/1606.08415)
- [GLU Variants Improve Transformer (Shazeer, 2020)](https://arxiv.org/abs/2002.05202)

---
**Navigation:** [Previous: Perceptron & MLP](./00-perceptron-and-mlp.md) | [Module Index](./README.md) | [Next: Backpropagation](./02-backpropagation.md)

# Backpropagation

> **Summary:** Backpropagation is the reverse-mode automatic differentiation algorithm that efficiently computes the gradient of a scalar loss with respect to every weight in a neural network by applying the chain rule backward from output to input.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [Activation Functions](./01-activation-functions.md), [Gradient Descent Variants](../05-optimisation/01-gradient-descent-variants.md) |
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

**Backpropagation** (short for *backward propagation of errors*) is an algorithm for computing $\nabla_\theta \mathcal{L}$—the gradient of a scalar loss function $\mathcal{L}$ with respect to all parameters $\theta$ in a computational graph. It is a specific instance of **reverse-mode automatic differentiation (autodiff)**, reusing intermediate derivatives from output layers backward to input layers via the calculus **chain rule**.

---

## 2. Why It Exists

1. **Avoids Redundant Computation:** Naively computing finite differences $(\mathcal{L}(\theta + \epsilon e_i) - \mathcal{L}(\theta))/\epsilon$ for $P$ parameters requires $P+1$ forward passes ($O(P)$ passes—impossible for a 7B-parameter network). Backpropagation computes *all* $P$ partial derivatives in **one forward pass + one backward pass** ($O(1)$ passes).
2. **Exact Gradients:** Unlike numerical finite differences (which suffer from truncation and floating-point round-off errors), backpropagation computes exact analytical derivatives up to machine precision.
3. **Credit Assignment:** Tells every weight in early layers whether increasing it would raise or lower the final loss, and by how much.

---

## 3. Intuition & Analogy

Imagine a relay assembly line where 5 workers transform raw dough into a finished pizza, and a food critic scores the final pizza:
- **Forward pass:** Dough passes from Worker 1 $\to$ 2 $\to$ 3 $\to$ 4 $\to$ 5 $\to$ Critic's error score. Each worker writes down what ingredients they used (caching intermediate activations).
- **Backward pass:** The critic tells Worker 5 (oven temperature), "Too burnt!" Worker 5 adjusts the oven and tells Worker 4 (sauce thickness), "Because the oven runs hot, your thin sauce made it burn faster—make it thicker." Each worker multiplies the **upstream blame** arriving from the right by their **local sensitivity** and passes the blame left to the previous worker.

---

## 4. How It Works

```mermaid
flowchart LR
    X["Input x"] -->|"Forward: z = Wx + b"| Z["Pre-activation z"]
    Z -->|"Forward: a = sigma(z)"| A["Activation a"]
    A -->|"Forward: L(y, a)"| L["Scalar Loss L"]
    L -->|"Backward: dL/da"| DA["Upstream Grad dL/da"]
    DA -->|"Multiply by sigma'(z)"| DZ["dL/dz = dL/da * sigma'(z)"]
    DZ -->|"dL/dW = dL/dz * x^T"| DW["Param Grads dL/dW, dL/db"]
    DZ -->|"dL/dx = W^T * dL/dz"| DX["Pass Downstream dL/dx"]
```

### Core Backward Equations for Layer $l$
Given $z^{(l)} = W^{(l)} a^{(l-1)} + b^{(l)}$ and $a^{(l)} = \sigma(z^{(l)})$:
1. **Error signal at layer $l$** ($\delta^{(l)} = \frac{\partial \mathcal{L}}{\partial z^{(l)}}$):
   ```text
   delta^(l) = ( (W^(l+1))^T * delta^(l+1) ) * sigma'(z^(l))   (element-wise *)
   ```
2. **Parameter gradients:**
   ```text
   dL / dW^(l) = delta^(l) * (a^(l-1))^T
   dL / db^(l) = delta^(l)
   ```
3. **Input gradient** (passed to layer $l-1$):
   ```text
   dL / da^(l-1) = (W^(l))^T * delta^(l)
   ```

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Computational Graph** | Directed Acyclic Graph (DAG) of operations where nodes are tensors/ops and edges represent data dependencies. |
| **Chain Rule** | Calculus rule: $\frac{\partial \mathcal{L}}{\partial x} = \frac{\partial \mathcal{L}}{\partial z} \cdot \frac{\partial z}{\partial x}$. |
| **Reverse-Mode Autodiff** | Differentiates a scalar output w.r.t. many inputs in one backward sweep; optimal when $\text{outputs} \ll \text{inputs}$. |
| **Upstream vs. Local Gradient** | Upstream gradient = $\frac{\partial \mathcal{L}}{\partial \text{out}}$ arriving from later layers; Local gradient = $\frac{\partial \text{out}}{\partial \text{in}}$ of the current node. |
| **Activation Checkpointing** | Memory-saving technique that discards intermediate activations during forward pass and recomputes them during backward pass. |
| **Gradient Clipping** | Capping gradient norm $\|\nabla \mathcal{L}\|_2 \le \tau$ to prevent exploding gradients from destabilising updates. |

---

## 6. Worked Example / Numerical

Consider a tiny 1-input, 1-hidden-neuron, 1-output network with **no biases**:
- $x = 2.0$, target $y = 1.0$.
- $w_1 = 0.5$, hidden activation = ReLU: $h = \text{ReLU}(w_1 x)$.
- $w_2 = 1.5$, output $\hat{y} = w_2 h$.
- Loss $\mathcal{L} = \frac{1}{2}(\hat{y} - y)^2$.

**1. Forward Pass:**
- $z_1 = w_1 x = 0.5 \times 2.0 = 1.0$.
- $h = \text{ReLU}(1.0) = 1.0$ (since $z_1 > 0$, $\text{ReLU}'(1.0) = 1$).
- $\hat{y} = w_2 h = 1.5 \times 1.0 = 1.5$.
- $\mathcal{L} = \frac{1}{2}(1.5 - 1.0)^2 = 0.5 \times 0.25 = \mathbf{0.125}$.

**2. Backward Pass:**
- $\frac{\partial \mathcal{L}}{\partial \hat{y}} = \hat{y} - y = 1.5 - 1.0 = \mathbf{0.5}$.
- $\frac{\partial \mathcal{L}}{\partial w_2} = \frac{\partial \mathcal{L}}{\partial \hat{y}} \cdot h = 0.5 \times 1.0 = \mathbf{0.5}$.
- $\frac{\partial \mathcal{L}}{\partial h} = \frac{\partial \mathcal{L}}{\partial \hat{y}} \cdot w_2 = 0.5 \times 1.5 = 0.75$.
- $\frac{\partial \mathcal{L}}{\partial z_1} = \frac{\partial \mathcal{L}}{\partial h} \cdot \text{ReLU}'(z_1) = 0.75 \times 1 = 0.75$.
- $\frac{\partial \mathcal{L}}{\partial w_1} = \frac{\partial \mathcal{L}}{\partial z_1} \cdot x = 0.75 \times 2.0 = \mathbf{1.5}$.

**3. One SGD Step ($\eta = 0.1$):**
- $w_1^{\text{new}} = 0.5 - 0.1(1.5) = 0.35$.
- $w_2^{\text{new}} = 1.5 - 0.1(0.5) = 1.45$.
- Check new prediction: $z_1 = 0.35 \times 2.0 = 0.70$, $\hat{y} = 1.45 \times 0.70 = 1.015$ (much closer to $y=1.0$; new loss $= 0.0001125$!).

---

## 7. Advantages, Disadvantages & Trade-Offs

- **Advantages:**
  - Computes exact gradients for millions/billions of parameters in $O(\text{forward pass})$ time.
  - Modular: every layer only needs to implement `forward()` and `backward()` locally.
- **Disadvantages:**
  - **High Activation Memory:** Must store intermediate activations from the forward pass until the backward pass reaches that layer (a major VRAM bottleneck in LLMs/CNNs).
  - **Vanishing / Exploding Gradients:** Multiplying many Jacobians across deep layers can shrink gradients to $0$ or blow them up to `NaN`.
  - **Sequential Backward Dependency:** Layer $l-1$ cannot update until layer $l$ finishes its backward pass.

---

## 8. Comparison Table

| Differentiation Method | Passes for $P$ Params, $1$ Loss | Exact? | Memory Cost | Use Case |
| :--- | :---: | :---: | :---: | :--- |
| **Reverse-Mode Autodiff (Backprop)** | $1$ forward + $1$ backward | Yes | High (caches activations) | Neural network training |
| **Forward-Mode Autodiff** | $P$ forward passes | Yes | Low | Few inputs, many outputs (Jacobian-vector products) |
| **Numerical Finite Differences** | $P + 1$ forward passes | No (step-size error) | Low | Unit-testing custom `backward()` (`gradcheck`) |
| **Symbolic Differentiation** | N/A (expression tree) | Yes | Expression swell | Computer algebra systems |

---

## 9. Real-World Usage

- **Autograd Engines (PyTorch `autograd`, JAX `grad`):** Dynamically or statically build a DAG during the forward pass and execute reverse-mode autodiff when `.backward()` is called.
- **Gradient Checkpointing (`torch.utils.checkpoint`):** Trades ~30% extra compute (recomputing forward activations on the fly) to cut activation VRAM by up to $O(\sqrt{L})$ or more when training deep Transformers.
- **Gradient Accumulation:** Runs multiple micro-batches through `forward()` + `backward()` (summing `.grad` tensors) before calling `optimizer.step()`, simulating large batch sizes on limited GPU memory.

---

## 10. Common Misconceptions

1. **"Backpropagation is an optimiser (like Adam or SGD)."**
   - *Correction:* Backpropagation only **computes** the gradients ($\nabla_\theta \mathcal{L}$). The **optimiser** (SGD, AdamW) uses those gradients to **update** the weights.
2. **"PyTorch's `loss.backward()` updates the model weights."**
   - *Correction:* `loss.backward()` only populates `.grad` attributes on parameters. `optimizer.step()` updates weights, and `optimizer.zero_grad()` clears accumulated gradients before the next step.
3. **"Forward-mode and reverse-mode autodiff have the same cost."**
   - *Correction:* Reverse-mode is $O(1)$ in input/parameter count when there is 1 scalar loss; forward-mode is $O(P)$ in parameter count.

---

## 11. Quick Revision

- **Backpropagation** = reverse-mode automatic differentiation using the chain rule.
- Computes all parameter gradients in **1 forward + 1 backward pass**, regardless of parameter count.
- **Forward pass** caches intermediate activations; **backward pass** multiplies upstream gradients by local derivatives.
- Backprop *computes* gradients; **optimisers** (SGD/AdamW) *apply* updates.
- **Vanishing/exploding gradients** occur when repeated Jacobian products shrink ($<1$) or grow ($>1$) exponentially; mitigated by ReLU, Residual connections, LayerNorm/BatchNorm, and gradient clipping.
- **1-Minute Spoken Interview Answer:** *"Backpropagation is reverse-mode automatic differentiation that computes the gradient of a scalar loss with respect to every weight in one forward pass and one backward pass. During the forward pass, we compute predictions and cache intermediate activations. During the backward pass, we apply the chain rule from the loss backward: each layer multiplies the incoming upstream gradient by its local derivative to compute both its parameter gradients and the gradient to pass further downstream. Importantly, backprop only computes gradients—an optimiser like SGD or AdamW actually updates the weights."*

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between Backpropagation and Gradient Descent?</summary>

- **Concise Answer (2–5 sentences):** Backpropagation is the algorithm that computes the gradient of the loss with respect to all model parameters using the chain rule. Gradient Descent is the optimisation algorithm that uses those computed gradients to update the parameters ($\theta \leftarrow \theta - \eta \nabla \mathcal{L}$). You can pair backpropagation with different optimisers (SGD, Momentum, AdamW).
- **Go Deeper:** In PyTorch, `loss.backward()` is backpropagation, while `optimizer.step()` is gradient descent.
- **Likely Follow-Up:** *Why do we need `optimizer.zero_grad()` in PyTorch?* Because PyTorch accumulates (adds) gradients into `.grad` by default (useful for gradient accumulation across micro-batches).
- **Common Trap:** Saying "backpropagation updates the weights."
</details>

<details>
<summary>2. [Basic] Why does training a neural network use much more GPU memory than inference?</summary>

- **Concise Answer (2–5 sentences):** During inference (`torch.no_grad()`), intermediate layer activations can be discarded immediately after the next layer consumes them. During training, backpropagation needs those intermediate activations to compute local gradients (e.g., $a^{(l-1)}$ for $\frac{\partial \mathcal{L}}{\partial W^{(l)}}$), so all activations must stay cached in VRAM until the backward pass finishes—plus memory for gradients and optimiser states.
- **Go Deeper:** With large batch sizes and long sequences, activation memory often exceeds weight memory.
- **Likely Follow-Up:** *How can we reduce activation memory during training?* Using **activation checkpointing** (recomputing activations during backward) or **mixed precision (FP16/BF16)**.
- **Common Trap:** Thinking training memory is just $2\times$ model weights.
</details>

<details>
<summary>3. [Intermediate] Explain vanishing and exploding gradients during backpropagation.</summary>

- **Concise Answer (2–5 sentences):** By the chain rule, the gradient at an early layer is a product of $L$ Jacobian matrices and activation derivatives across all subsequent layers. If these factors consistently have norms $< 1$ (e.g., Sigmoid derivatives $\le 0.25$ or small weights), the product shrinks exponentially toward zero (**vanishing gradients**), stalling early-layer learning. If they consistently exceed $1$ (large weights or unnormalised RNNs), the product grows exponentially to `NaN` (**exploding gradients**).
- **Go Deeper:** Mitigations for vanishing gradients: ReLU/GELU, **Residual/Skip connections** ($x + F(x)$ adds an identity path with gradient $1$), BatchNorm/LayerNorm, and He/Xavier initialisation. Mitigations for exploding gradients: **gradient clipping**, weight decay, and normalisation.
- **Likely Follow-Up:** *How does gradient clipping work?* Norm clipping rescales the entire gradient vector $g \leftarrow g \cdot \frac{\tau}{\|g\|_2}$ whenever $\|g\|_2 > \tau$, preserving direction while bounding step size.
- **Common Trap:** Using gradient clipping to fix *vanishing* gradients—clipping only caps *exploding* gradients.
</details>

<details>
<summary>4. [Intermediate] Why do we use Reverse-Mode Autodiff instead of Forward-Mode Autodiff or Finite Differences?</summary>

- **Concise Answer (2–5 sentences):** Neural network training has millions of input parameters ($P$) and a single scalar output ($\mathcal{L}$). Reverse-mode autodiff computes $\frac{\partial \mathcal{L}}{\partial \theta_i}$ for all $P$ parameters in a single backward pass ($O(1)$ passes). Forward-mode autodiff and finite differences require $O(P)$ forward passes—one per parameter—which is computationally infeasible when $P$ is in the millions or billions.
- **Go Deeper:** Finite differences also suffer from floating-point cancellation if $\epsilon$ is too small and truncation error if $\epsilon$ is too large, though they remain useful for unit-testing custom backward kernels (`torch.autograd.gradcheck`).
- **Likely Follow-Up:** *When is Forward-Mode Autodiff actually faster?* When the number of inputs is tiny and the number of outputs is huge (e.g., computing directional derivatives or $1 \to 10^6$ Jacobians).
- **Common Trap:** Thinking autodiff is the same as symbolic differentiation—symbolic differentiation expands closed-form formulas and suffers from expression swell, whereas autodiff evaluates numerical values alongside the graph.
</details>

<details>
<summary>5. [Intermediate] How do Residual (Skip) Connections help backpropagation?</summary>

- **Concise Answer (2–5 sentences):** A residual block computes $y = F(x) + x$. During backpropagation, $\frac{\partial \mathcal{L}}{\partial x} = \frac{\partial \mathcal{L}}{\partial y} \left(\frac{\partial F(x)}{\partial x} + I\right)$. The $+I$ term creates an unobstructed "gradient highway" that passes the upstream gradient directly back to earlier layers without being multiplied down through dozens of weight matrices and activations.
- **Go Deeper:** Even if $\frac{\partial F}{\partial x}$ is tiny, the $+I$ term ensures the gradient does not vanish, enabling 100+ layer ResNets and deep Transformers.
- **Likely Follow-Up:** *Do skip connections change the forward pass capacity?* They bias layers toward learning residual perturbations around the identity mapping, which is much easier to optimise in deep nets.
- **Common Trap:** Thinking skip connections concatenate tensors (that's DenseNet/U-Net)—ResNet/Transformer residual connections **add** ($x + F(x)$).
</details>

<details>
<summary>6. [Intermediate] What happens during backpropagation through a `max(a, b)` or `ReLU` node?</summary>

- **Concise Answer (2–5 sentences):** A `max(a, b)` gate acts as a **gradient router**: during the forward pass it outputs whichever input was larger, and during the backward pass it routes $100\%$ of the upstream gradient to that winning input and $0$ to the other(s). Similarly, `ReLU(z) = max(0, z)` passes the upstream gradient unchanged if $z > 0$ and blocks it ($0$) if $z \le 0$.
- **Go Deeper:** In MaxPooling (e.g., $2 \times 2$), only the single maximum pixel in each window receives the gradient during the backward pass.
- **Likely Follow-Up:** *What happens if two inputs to `max` are exactly equal?* Frameworks typically split the gradient or assign it to the first index by convention.
- **Common Trap:** Thinking `max` is non-differentiable so backprop cannot handle it—piecewise subgradients work seamlessly in practice.
</details>

<details>
<summary>7. [Advanced] Explain Activation Checkpointing (Gradient Checkpointing) and its compute-memory trade-off.</summary>

- **Concise Answer (2–5 sentences):** Normally, backprop caches all $L$ layer activations in VRAM, costing $O(L)$ memory. Activation checkpointing only saves activations at selected "checkpoint" boundaries (e.g., every $\sqrt{L}$ layers or each Transformer block) and discards intermediate activations inside each block. During the backward pass, when a block's gradients are needed, its forward pass is recomputed from the nearest checkpoint, trading ~1 extra forward pass (~33% more compute) for dramatic memory savings ($O(\sqrt{L})$).
- **Go Deeper:** In LLM training, checkpointing each Transformer block is standard when fitting long context lengths into GPU VRAM.
- **Likely Follow-Up:** *Does activation checkpointing change the mathematical gradients or model accuracy?* No—provided dropout RNG states are preserved across recomputation, the gradients are bit-for-bit identical.
- **Common Trap:** Forgetting that dropout inside a checkpointed block must replay the exact same random mask during recomputation.
</details>

<details>
<summary>8. [Advanced] What is `detach()` / `stop_gradient` and when is it used?</summary>

- **Concise Answer (2–5 sentences):** `detach()` (PyTorch) or `stop_gradient` (JAX/TF) returns a tensor with the same numerical value but disconnected from the computational graph, treating it as a constant during backpropagation so zero gradient flows through it. It is essential in GANs (freezing generator outputs while training the discriminator), Reinforcement Learning target networks (DQN/actor-critic), and metric logging.
- **Go Deeper:** Unlike `with torch.no_grad():` (which disables graph tracking for an entire block), `.detach()` selectively cuts an edge in an active graph.
- **Likely Follow-Up:** *What happens if you forget `.detach()` when logging training loss into a Python list?* You retain the entire computational graph in memory across batches, causing an Out-Of-Memory (OOM) leak!
- **Common Trap:** Using `loss` instead of `loss.item()` or `loss.detach()` when accumulating metrics.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Given $f(x, y) = (x + y) \cdot \sigma(y)$ at $x = 1, y = 0$ (where $\sigma(0) = 0.5, \sigma'(0) = 0.25$), compute $\frac{\partial f}{\partial x}$ and $\frac{\partial f}{\partial y}$ via backprop.
- **Solution:**
  - Let $u = x + y = 1 + 0 = 1$, and $v = \sigma(y) = 0.5$, so $f = u \cdot v = 0.5$.
  - Backward from $f$: $\frac{\partial f}{\partial u} = v = 0.5$, $\frac{\partial f}{\partial v} = u = 1.0$.
  - $\frac{\partial f}{\partial x} = \frac{\partial f}{\partial u} \cdot 1 = \mathbf{0.5}$.
  - $\frac{\partial f}{\partial y} = \frac{\partial f}{\partial u} \cdot 1 + \frac{\partial f}{\partial v} \cdot \sigma'(0) = 0.5 + 1.0(0.25) = \mathbf{0.75}$.

**Problem 2:** In a 20-layer network with Sigmoid activations where every layer has $\sigma'(z) \le 0.25$ and weights have norm $\le 1$, give an upper bound on how much a unit gradient shrinks from layer 20 back to layer 1.
- **Solution:**
  - At most $(0.25)^{20} = (2^{-2})^{20} = 2^{-40} \approx \mathbf{9.09 \times 10^{-13}}$ — effectively vanished!

---

## 14. Further Reading
- [CS231n: Backpropagation, Intuitions (Stanford)](https://cs231n.github.io/optimization-2/)
- [Calculus on Computational Graphs: Backpropagation (Chris Olah)](https://colah.github.io/posts/2015-08-Backprop/)
- [PyTorch Autograd Mechanics](https://pytorch.org/docs/stable/notes/autograd.html)

---
**Navigation:** [Previous: Activation Functions](./01-activation-functions.md) | [Module Index](./README.md) | [Next: CNN Basics](./03-cnn-basics.md)

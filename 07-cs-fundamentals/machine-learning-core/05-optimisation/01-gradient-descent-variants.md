# Gradient Descent Variants

> **Summary:** Gradient descent variants iteratively update model parameters in the opposite direction of the loss gradient, trading off batch size, momentum, and adaptive per-parameter scaling for speed and stability.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Beginner |
| **Prerequisites** | [Loss Functions](./00-loss-functions.md) |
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

**Gradient Descent (GD)** is a first-order iterative optimisation algorithm that minimises a differentiable cost function $J(\theta)$ by moving parameters $\theta$ opposite to the gradient $\nabla_\theta J(\theta)$:

```text
theta_{t+1} = theta_t - eta * grad(J(theta_t))
```

where $\eta > 0$ is the **learning rate**. **Variants** differ in (1) how many samples are used per gradient estimate (**Batch**, **Stochastic**, **Mini-batch**) and (2) how past gradients are accumulated to accelerate convergence or adapt step sizes (**Momentum**, **RMSProp**, **Adam**, **AdamW**).

---

## 2. Why It Exists

1. **No Closed-Form Solution:** Neural networks and logistic regression have non-linear objectives with no analytical $\theta^* = (X^T X)^{-1} X^T y$ solution.
2. **Scalability:** Computing the exact gradient over 100 million samples for every single step is prohibitively slow and memory-bound; mini-batching gives noisy but fast updates.
3. **Ravines & Saddle Points:** In high-dimensional non-convex landscapes, gradients oscillate wildly across steep valleys while crawling along flat directions. Momentum and adaptive optimisers smooth oscillations and scale step sizes per parameter.

---

## 3. Intuition & Analogy

Imagine walking down a foggy mountain valley to reach the lowest lake:
- **Batch GD:** Survey the slope of the *entire* mountain range before taking one careful step. Accurate, but painfully slow.
- **Stochastic GD (SGD):** Look at the slope under one foot and immediately jump. Fast and noisy—can bounce out of shallow potholes (local minima), but zig-zags heavily.
- **SGD + Momentum:** Roll a heavy bowling ball down the hill. It builds speed along consistent downhill slopes and dampens side-to-side zig-zagging.
- **Adam:** A smart hiker who tracks both momentum (direction) and terrain roughness per axis (adaptive step size)—taking smaller steps on steep, jittery cliffs and larger steps on flat plateaus.

---

## 4. How It Works

```mermaid
flowchart TD
    G["Compute Mini-Batch Gradient g_t"] --> M["Update 1st Moment m_t (Momentum)"]
    G --> V["Update 2nd Moment v_t (Squared Grad EMA)"]
    M --> BC1["Bias Correction: m_hat = m_t / (1 - beta1^t)"]
    V --> BC2["Bias Correction: v_hat = v_t / (1 - beta2^t)"]
    BC1 --> U["Update: theta = theta - eta * m_hat / (sqrt(v_hat) + eps)"]
    BC2 --> U
```

### Update Equations

1. **SGD with Momentum ($\beta \approx 0.9$):**
   ```text
   v_t = beta * v_{t-1} + g_t
   theta_{t+1} = theta_t - eta * v_t
   ```
2. **RMSProp ($\beta \approx 0.99$):** Scales step size inversely by the root of exponentially weighted squared gradients:
   ```text
   s_t = beta * s_{t-1} + (1 - beta) * (g_t)^2
   theta_{t+1} = theta_t - (eta / (sqrt(s_t) + eps)) * g_t
   ```
3. **Adam ($\beta_1 = 0.9, \beta_2 = 0.999, \epsilon = 10^{-8}$):** Combines Momentum ($m_t$) and RMSProp ($v_t$) with bias correction for $m_0 = v_0 = 0$:
   ```text
   m_t = beta1 * m_{t-1} + (1 - beta1) * g_t
   v_t = beta2 * v_{t-1} + (1 - beta2) * (g_t)^2
   m_hat = m_t / (1 - beta1^t)
   v_hat = v_t / (1 - beta2^t)
   theta_{t+1} = theta_t - eta * m_hat / (sqrt(v_hat) + eps)
   ```
4. **AdamW (Decoupled Weight Decay):** Applies weight decay $\lambda \theta_t$ directly to parameters *outside* the adaptive $1/\sqrt{\hat{v}_t}$ scaling:
   ```text
   theta_{t+1} = theta_t - eta * (m_hat / (sqrt(v_hat) + eps) + lambda * theta_t)
   ```

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Batch Gradient Descent** | Computes gradient over all $N$ training examples per update. |
| **Stochastic GD (SGD)** | Computes gradient on a single randomly sampled example ($B = 1$) per update. |
| **Mini-Batch GD** | Computes gradient on a small batch of $B$ examples (e.g., 32–512), balancing GPU parallelism and gradient noise. |
| **Momentum** | Exponentially weighted moving average of past gradients to accelerate along consistent directions and dampen oscillations. |
| **Adaptive Learning Rate** | Scaling each parameter's step size individually based on its historical gradient magnitudes (e.g., AdaGrad, RMSProp, Adam). |
| **Bias Correction** | Dividing $m_t$ and $v_t$ by $(1 - \beta^t)$ in Adam so early steps are not biased toward zero. |
| **Decoupled Weight Decay** | Applying L2 shrinkage directly to weights in AdamW rather than adding $\lambda\theta$ to the gradient before adaptive scaling. |

---

## 6. Worked Example / Numerical

Minimise $J(\theta) = \theta^2$ starting at $\theta_0 = 4.0$, with $\eta = 0.1$, $\beta_1 = 0.9$, $\beta_2 = 0.999$, $\epsilon = 10^{-8}$.
The gradient is $g(\theta) = 2\theta$.

**1. Vanilla SGD (Step 1):**
- $g_0 = 2(4.0) = 8.0$
- $\theta_1 = 4.0 - 0.1 \times 8.0 = 3.2$

**2. Adam (Step 1, $t = 1$, $m_0 = 0, v_0 = 0$):**
- $g_1 = 8.0$
- $m_1 = 0.9(0) + 0.1(8.0) = 0.8$
- $v_1 = 0.999(0) + 0.001(8.0^2) = 0.064$
- Bias correction:
  - $\hat{m}_1 = 0.8 / (1 - 0.9^1) = 0.8 / 0.1 = 8.0$
  - $\hat{v}_1 = 0.064 / (1 - 0.999^1) = 0.064 / 0.001 = 64.0$
- Update:
  ```text
  theta_1 = 4.0 - 0.1 * (8.0 / (sqrt(64.0) + 1e-8))
          = 4.0 - 0.1 * (8.0 / 8.0)
          = 4.0 - 0.1 = 3.9
  ```
Notice how Adam's first step size is bounded by $\approx \eta = 0.1$ regardless of how large the gradient $8.0$ was!

---

## 7. Advantages, Disadvantages & Trade-Offs

- **Batch GD:**
  - *Pros:* Smooth, deterministic convergence; guaranteed descent on convex functions with proper $\eta$.
  - *Cons:* Cannot fit large datasets in memory; painfully slow per step; can get stuck in sharp local minima.
- **Mini-Batch SGD + Momentum:**
  - *Pros:* Low memory overhead (no $v_t$ state); often generalises slightly better than Adam on computer vision tasks (ResNets) when paired with cosine/step schedules.
  - *Cons:* Sensitive to learning rate and feature scaling; requires more tuning on sparse or transformer workloads.
- **Adam / AdamW:**
  - *Pros:* Fast convergence with minimal LR tuning; handles sparse gradients and varying scales across layers (standard for Transformers/LLMs).
  - *Cons:* Requires $2\times$ extra optimiser state memory ($m_t$ and $v_t$ per parameter); standard Adam (with L2 in loss) has suboptimal regularisation compared to AdamW.

---

## 8. Comparison Table

| Optimiser | Batch / Step | Extra State Memory | Step Scaling | Best Suited For |
| :--- | :--- | :---: | :--- | :--- |
| **Batch GD** | Full dataset $N$ | $0$ | Global $\eta$ | Small convex problems |
| **Mini-Batch SGD** | $B$ samples | $0$ | Global $\eta$ | Simple baselines |
| **SGD + Momentum** | $B$ samples | $1\times$ ($v_t$) | Global $\eta$ + velocity | CNNs / Vision (with LR schedule) |
| **AdaGrad** | $B$ samples | $1\times$ ($\sum g^2$) | Per-param (monotonically shrinks) | Sparse features (NLP/recsys), short runs |
| **RMSProp** | $B$ samples | $1\times$ (EMA $g^2$) | Per-param (forgets old grads) | RNNs, non-stationary targets |
| **Adam / AdamW** | $B$ samples | $2\times$ ($m_t, v_t$) | Per-param + momentum | Transformers, LLMs, general DL |

---

## 9. Real-World Usage

- **LLM & Transformer Pre-training / Fine-Tuning:** **AdamW** is the default standard because attention/embedding layers have vastly different gradient scales.
- **Image Classification (ResNets, ConvNets):** **SGD with Momentum (0.9)** + Weight Decay + Cosine Annealing often achieves slightly higher test accuracy than Adam.
- **Large-Scale Distributed Training:** **LARS / LAMB** adapt Adam/Momentum for huge batch sizes (e.g., 32k) by scaling learning rates layer-wise.

---

## 10. Common Misconceptions

1. **"SGD literally means batch size = 1 in PyTorch/TensorFlow."**
   - *Correction:* In practice, `optim.SGD` implements **mini-batch** gradient descent; true $B=1$ is rarely used due to lack of vectorisation.
2. **"Adam always beats SGD."**
   - *Correction:* Adam converges faster early on, but well-tuned SGD+Momentum frequently generalises better on vision benchmarks.
3. **"L2 regularisation and Weight Decay are identical in Adam."**
   - *Correction:* In vanilla SGD they are equivalent, but in Adam adding $\lambda\theta$ to the gradient gets divided by $\sqrt{\hat{v}_t}$, weakening regularisation on parameters with large gradients. **AdamW** fixes this by decoupling weight decay.
4. **"AdaGrad's learning rate decays in a good way for deep learning."**
   - *Correction:* AdaGrad sums *all* past squared gradients forever, causing the effective learning rate to shrink to near zero and stop learning prematurely in deep networks.

---

## 11. Quick Revision

- **Batch vs. Mini-Batch vs. SGD:** Trade-off between gradient accuracy and hardware parallelism/speed; mini-batch ($32\text{--}512$) is the practical sweet spot.
- **Momentum** smooths zig-zags in steep ravines and accelerates along consistent valleys.
- **RMSProp** fixes AdaGrad's monotonically shrinking step size by using an exponential moving average (EMA) of squared gradients.
- **Adam** = Momentum ($m_t$) + RMSProp ($v_t$) + Bias Correction.
- **AdamW** decouples weight decay from the adaptive gradient scaling, improving generalisation.
- **1-Minute Spoken Interview Answer:** *"Gradient descent minimises a loss by stepping opposite the gradient. Full-batch GD is too slow for large datasets, so we use mini-batch SGD for hardware parallelism and helpful gradient noise. To handle ill-conditioned loss surfaces with steep ravines and flat plateaus, we add Momentum to smooth oscillations, or use adaptive optimisers like Adam, which tracks both an exponential moving average of gradients and squared gradients with bias correction. In modern deep learning, AdamW is the default for Transformers because it decouples weight decay from adaptive scaling, while SGD with Momentum remains popular in vision for strong generalisation."*

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Compare Batch, Stochastic, and Mini-Batch Gradient Descent.</summary>

- **Concise Answer (2–5 sentences):** Batch GD uses the entire dataset per update, giving exact gradients but poor scalability. Stochastic GD uses one sample per update, making steps fast and noisy, which helps escape shallow local minima but prevents exact convergence and wastes GPU parallelism. Mini-batch GD uses $B$ samples (e.g., 32–256), combining vectorised hardware speed with enough noise for regularisation.
- **Go Deeper:** Mini-batch gradient variance scales as $1/B$; larger batches allow larger learning rates up to a critical batch size.
- **Likely Follow-Up:** *What happens if batch size is too large?* Generalisation can degrade (sharp minima) and you need careful LR warmup/scaling.
- **Common Trap:** Confusing an **epoch** (one pass over the full dataset) with an **iteration/step** (one mini-batch update).
</details>

<details>
<summary>2. [Basic] How does Momentum improve upon vanilla SGD?</summary>

- **Concise Answer (2–5 sentences):** Momentum maintains an exponentially weighted moving average of past gradients: $v_t = \beta v_{t-1} + g_t$. In directions where the gradient keeps switching sign (steep ravine walls), positive and negative components cancel out, dampening oscillations. In directions where the gradient points consistently downhill, velocity accumulates, accelerating convergence and helping roll through small local bumps.
- **Go Deeper:** Nesterov Accelerated Gradient (NAG) evaluates the gradient at the "lookahead" position $\theta_t - \eta\beta v_{t-1}$, providing anticipation that further reduces overshoot.
- **Likely Follow-Up:** *What is a typical value for $\beta$?* Usually $0.9$ (roughly averaging the last $1/(1-0.9) = 10$ gradients).
- **Common Trap:** Thinking Momentum changes the optimal minimum—it only changes the trajectory to get there faster.
</details>

<details>
<summary>3. [Intermediate] Why did RMSProp replace AdaGrad for deep neural networks?</summary>

- **Concise Answer (2–5 sentences):** AdaGrad accumulates the sum of *all* historical squared gradients in the denominator, which grows monotonically without bound. In deep learning with many iterations, this drives the effective learning rate toward zero and prematurely halts training. RMSProp replaces the cumulative sum with an exponential moving average, forgetting distant gradients so the learning rate can recover.
- **Go Deeper:** AdaGrad remains useful for convex problems with sparse features (e.g., bag-of-words), where rare features need larger steps while frequent features settle quickly.
- **Likely Follow-Up:** *How does Adam build on RMSProp?* Adam adds a first-moment (momentum) EMA and bias correction on top of RMSProp's second-moment EMA.
- **Common Trap:** Forgetting the $\epsilon$ (e.g., $10^{-8}$) in the denominator to prevent division by zero.
</details>

<details>
<summary>4. [Intermediate] Why does Adam need bias correction ($\hat{m}_t, \hat{v}_t$)?</summary>

- **Concise Answer (2–5 sentences):** Adam initialises both moment estimates $m_0$ and $v_0$ to zero. When $\beta_2 = 0.999$, $v_1 = 0.001 g_1^2$ is heavily biased toward zero during early steps, which would make $1/\sqrt{v_1}$ artificially huge and cause unstable initial updates. Dividing by $(1 - \beta^t)$ rescales the early estimates to be unbiased; as $t \to \infty$, $(1 - \beta^t) \to 1$ and the correction vanishes.
- **Go Deeper:** At $t=1$ with $\beta_1 = 0.9$, $(1 - 0.9^1) = 0.1$, exactly cancelling the $(1 - \beta_1)$ factor on $g_1$.
- **Likely Follow-Up:** *Does RMSProp usually include bias correction?* Standard RMSProp does not, though implementations like PyTorch's `Adam` always include it.
- **Common Trap:** Saying bias correction is for statistical bias in the data—it is strictly for zero-initialisation bias of the moving averages.
</details>

<details>
<summary>5. [Intermediate] What is the difference between Adam and AdamW?</summary>

- **Concise Answer (2–5 sentences):** In standard Adam with L2 regularisation, the penalty $\lambda\theta$ is added to the loss gradient *before* dividing by $\sqrt{\hat{v}_t}$. As a result, weights with large historical gradients get less regularisation than weights with small gradients. AdamW decouples weight decay from the gradient update, applying $-\eta\lambda\theta_t$ directly to the parameters so every weight decays uniformly.
- **Go Deeper:** Loshchilov & Hutter (2019) showed AdamW consistently improves generalisation in Transformers and CNNs compared to L2-regularised Adam.
- **Likely Follow-Up:** *Are L2 regularisation and weight decay different in vanilla SGD?* No, in plain SGD without adaptive scaling they are mathematically identical.
- **Common Trap:** Using `weight_decay` in `optim.Adam` expecting decoupled decay—in PyTorch you must explicitly use `optim.AdamW`.
</details>

<details>
<summary>6. [Intermediate] Why is gradient descent guaranteed to find the global minimum for Linear/Logistic Regression, but not for Neural Networks?</summary>

- **Concise Answer (2–5 sentences):** Linear regression with MSE and logistic regression with Cross-Entropy have **convex** cost surfaces, meaning any local minimum is also the global minimum. Deep neural networks have non-linear activations and weight symmetries that create a **non-convex** landscape with many saddle points and local minima. Thus, gradient descent is only guaranteed to converge to a stationary point (local minimum or saddle point).
- **Go Deeper:** In very high dimensions, saddle points (where some curvatures curve up and others curve down) are far more common than true local minima; mini-batch noise helps escape saddle points.
- **Likely Follow-Up:** *Do local minima ruin deep learning?* Empirically, most local minima in over-parameterised networks have loss values very close to the global minimum.
- **Common Trap:** Claiming SGD "always finds the global minimum."
</details>

<details>
<summary>7. [Advanced] What are the memory costs of training a model with Adam compared to SGD?</summary>

- **Concise Answer (2–5 sentences):** For a model with $P$ parameters in FP32 (4 bytes each), weights take $4P$ bytes and gradients take $4P$ bytes. Vanilla SGD needs $0$ extra optimiser state (or $4P$ with momentum), whereas Adam/AdamW must store two FP32 moments ($m_t$ and $v_t$) per parameter, adding $8P$ bytes. In mixed-precision (FP16/BF16) LLM training, Adam states + FP32 master weights typically dominate GPU VRAM.
- **Go Deeper:** For a 7B-parameter model in mixed precision: FP16 weights (14 GB) + FP16 grads (14 GB) + FP32 master weights (28 GB) + FP32 $m_t, v_t$ (56 GB) = 112 GB before activations!
- **Likely Follow-Up:** *How do practitioners reduce Adam's memory footprint?* Using 8-bit Adam (bitsandbytes), Adafactor (factorised second moments), or ZeRO optimiser state sharding.
- **Common Trap:** Forgetting that optimiser states are usually kept in FP32 even during FP16/BF16 mixed-precision training.
</details>

<details>
<summary>8. [Advanced] What happens if you increase the mini-batch size by $k\times$ without adjusting the learning rate?</summary>

- **Concise Answer (2–5 sentences):** Increasing batch size reduces gradient variance by $k\times$ and reduces the number of parameter updates per epoch by $k\times$, which often slows convergence per epoch and can trap the model in sharper minima that generalise worse. Under the **linear scaling rule**, increasing batch size by $k$ is paired with scaling the learning rate by $k$ (for SGD) or $\sqrt{k}$ (often for Adam), combined with learning rate warmup.
- **Go Deeper:** Linear scaling breaks down beyond a "critical batch size" where gradient noise becomes too small to benefit from larger steps.
- **Likely Follow-Up:** *Why is warmup needed when scaling learning rate with large batches?* Large initial steps with uncalibrated early gradients can cause divergence in the first few iterations.
- **Common Trap:** Assuming larger batch sizes always train faster in wall-clock *to target accuracy*—beyond a point, extra compute gives diminishing returns.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Perform 2 steps of SGD with Momentum ($\eta = 0.1, \beta = 0.9, v_0 = 0$) on $J(\theta) = \theta^2$ starting at $\theta_0 = 5.0$.
- **Solution:**
  - Step 1: $g_1 = 2(5.0) = 10.0$. $v_1 = 0.9(0) + 10.0 = 10.0$. $\theta_1 = 5.0 - 0.1(10.0) = 4.0$.
  - Step 2: $g_2 = 2(4.0) = 8.0$. $v_2 = 0.9(10.0) + 8.0 = 17.0$. $\theta_2 = 4.0 - 0.1(17.0) = 2.3$.

**Problem 2:** Calculate the optimiser state memory (in GB, $1\text{ GB} = 10^9$ bytes) for AdamW in FP32 on a 1B-parameter model ($P = 10^9$).
- **Solution:**
  - $m_t$: $10^9 \times 4\text{ B} = 4\text{ GB}$.
  - $v_t$: $10^9 \times 4\text{ B} = 4\text{ GB}$.
  - Total optimiser state = **8 GB** (excluding weights, gradients, and activations).

---

## 14. Further Reading
- [An Overview of Gradient Descent Optimization Algorithms (Sebastian Ruder)](https://ruder.io/optimizing-gradient-descent/)
- [Adam: A Method for Stochastic Optimization (Kingma & Ba, 2014)](https://arxiv.org/abs/1412.6980)
- [Decoupled Weight Decay Regularization — AdamW (Loshchilov & Hutter, 2017)](https://arxiv.org/abs/1711.05101)
- [PyTorch `torch.optim` Documentation](https://pytorch.org/docs/stable/optim.html)

---
**Navigation:** [Previous: Loss Functions](./00-loss-functions.md) | [Module Index](./README.md) | [Next: Learning Rate & Schedules](./02-learning-rate-and-schedules.md)

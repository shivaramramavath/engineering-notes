# Learning Rate & Schedules

> **Summary:** The learning rate controls the step size of parameter updates, while learning rate schedules dynamically adjust it during training to balance fast early exploration with stable late convergence.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [Gradient Descent Variants](./01-gradient-descent-variants.md) |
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

The **learning rate** ($\eta$) is a scalar hyperparameter that scales the gradient step in $\theta_{t+1} = \theta_t - \eta_t \nabla J(\theta_t)$. A **learning rate schedule** defines $\eta_t$ as a function of the training step/epoch $t$ (or validation metric) instead of keeping $\eta$ constant throughout training.

---

## 2. Why It Exists

1. **Single Constant $\eta$ Is Suboptimal:**
   - Too large $\implies$ loss oscillates wildly or diverges (`NaN`).
   - Too small $\implies$ training crawls and gets stuck in suboptimal plateaus.
   - Even a "good" constant $\eta$ is too big near the end of training, causing parameters to bounce around the minimum instead of settling into it.
2. **Early-Training Instability:** At step $0$, weights are random and gradients (as well as Adam's early $v_t$ estimates) can be huge or poorly calibrated. **Warmup** prevents early divergence.
3. **Escaping Sharp Minima:** Cyclical or cosine-with-restarts schedules periodically raise $\eta$ to help jump out of narrow, poorly generalising minima.

---

## 3. Intuition & Analogy

Think of parking a car in a tight garage:
- When you are **100 metres away** on the open road, you drive fast (high learning rate) to cover distance quickly.
- As you **approach the garage door**, you ease off the gas (decay).
- In the **last 50 centimetres**, you tap the brakes and creep forward millimetre by millimetre (tiny final $\eta$) so you don't overshoot into the back wall.
- **Warmup** is like letting the engine warm up and checking your mirrors for the first 3 seconds before hitting the accelerator.

---

## 4. How It Works

```mermaid
flowchart LR
    S["Step 0..T_warmup"] -->|"Linear Warmup: 0 -> eta_max"| P["Peak LR eta_max"]
    P -->|"Cosine / Step / Linear Decay"| F["Min LR eta_min at Step T_max"]
```

### Common Schedule Equations

1. **Linear Warmup ($t \le T_w$):**
   ```text
   eta_t = eta_max * (t / T_w)
   ```
2. **Step Decay:** Multiply $\eta$ by factor $\gamma < 1$ (e.g., $0.1$) every $k$ epochs:
   ```text
   eta_t = eta_0 * gamma^(floor(epoch / k))
   ```
3. **Exponential Decay:**
   ```text
   eta_t = eta_0 * exp(-k * t)
   ```
4. **Cosine Annealing ($T_w < t \le T$):** Smoothly decays from $\eta_{\max}$ to $\eta_{\min}$ following half a cosine wave:
   ```text
   progress = (t - T_w) / (T - T_w)
   eta_t = eta_min + 0.5 * (eta_max - eta_min) * (1 + cos(pi * progress))
   ```
5. **ReduceLROnPlateau:** Monitors validation loss; if no improvement for `patience` epochs, multiplies $\eta$ by `factor` (e.g., $0.5$ or $0.1$).
6. **1cycle Policy:** Warm up from $\eta_{\max}/25 \to \eta_{\max}$ over ~30% of steps, then cosine-decay to $\eta_{\max}/10^4$ while inversely cycling momentum.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Learning Rate ($\eta$)** | Step-size multiplier applied to parameter updates. |
| **Warmup** | Gradually increasing $\eta$ from near-zero to $\eta_{\max}$ over the first few percent of training steps. |
| **Cosine Annealing** | Smoothly decaying $\eta$ along a cosine curve, spending more steps near $\eta_{\max}$ and $\eta_{\min}$. |
| **Warm Restarts (SGDR)** | Periodically resetting $\eta$ back to $\eta_{\max}$ to escape sharp local minima. |
| **LR Range Test** | Sweeping $\eta$ exponentially from tiny to large over one short run to find the steepest loss drop before divergence. |
| **ReduceLROnPlateau** | Adaptive schedule triggered by validation metric stagnation rather than a fixed step count. |

---

## 6. Worked Example / Numerical

Suppose we train for $T = 1000$ total steps with:
- Linear warmup for $T_w = 100$ steps from $0$ to $\eta_{\max} = 10^{-3}$.
- Cosine decay from $t = 100$ to $t = 1000$ down to $\eta_{\min} = 10^{-4}$.

**Compute $\eta_t$ at key steps:**
1. **At $t = 50$ (mid-warmup):**
   ```text
   eta_50 = 1e-3 * (50 / 100) = 5.0e-4
   ```
2. **At $t = 100$ (end of warmup / peak):**
   ```text
   eta_100 = 1e-3
   ```
3. **At $t = 550$ (halfway through cosine decay, progress $= (550 - 100) / (1000 - 100) = 450 / 900 = 0.5$):**
   - $\cos(\pi \times 0.5) = \cos(\pi/2) = 0$.
   ```text
   eta_550 = 1e-4 + 0.5 * (1e-3 - 1e-4) * (1 + 0)
           = 1e-4 + 0.5 * 9e-4
           = 5.5e-4
   ```
4. **At $t = 1000$ (end of training, progress $= 1.0$, $\cos(\pi) = -1$):**
   ```text
   eta_1000 = 1e-4 + 0.5 * (9e-4) * (1 - 1) = 1.0e-4
   ```

---

## 7. Advantages, Disadvantages & Trade-Offs

- **Constant LR:** Simple, zero schedule hyperparameters, but rarely achieves optimal final loss.
- **Step Decay:** Easy to interpret; sharp drops often produce sudden validation accuracy jumps, but requires guessing the exact milestone epochs.
- **Cosine Annealing + Warmup:** Smooth, only requires total step budget $T$ and warmup ratio; standard in Transformers/LLMs, but requires knowing $T$ upfront.
- **ReduceLROnPlateau:** Works well when training duration is unknown, but reacts *after* stagnation and can be noisy if validation batches are small.

---

## 8. Comparison Table

| Schedule | Needs Total Steps $T$? | Smoothness | Primary Strength | Typical Domain |
| :--- | :---: | :--- | :--- | :--- |
| **Constant** | No | Flat | Simplicity / debugging | Baselines |
| **Step Decay** | Yes (milestones) | Piecewise | Sharp convergence boosts | Classic CNNs |
| **Cosine + Warmup** | Yes | Smooth | Stable early + strong final loss | Transformers, LLMs, ViTs |
| **1cycle** | Yes | Smooth | Fast convergence ("super-convergence") | Tabular/Vision fixed-budget |
| **ReduceLROnPlateau** | No | Step-wise | Data-driven adaptation | General supervised ML |

---

## 9. Real-World Usage

- **LLM Pre-training:** Linear warmup (1%–5% of steps) followed by **Cosine Decay** down to $10\%$ of $\eta_{\max}$ (e.g., $3 \times 10^{-4} \to 3 \times 10^{-5}$), or **WSD (Warmup-Stable-Decay)** for continual training without a fixed horizon.
- **Fine-Tuning Pre-trained Models:** Much smaller learning rate (e.g., $10^{-5}\text{--}5\times 10^{-5}$) than pre-training, often with **discriminative learning rates** (lower $\eta$ for early layers, higher $\eta$ for newly initialised classification heads).
- **Finding $\eta_{\max}$:** Running an **LR Range Test** (Leslie Smith) for 1 epoch—picking $\eta_{\max}$ roughly $10\times$ below the point where loss explodes.

---

## 10. Common Misconceptions

1. **"Adam doesn't need a learning rate schedule because it's adaptive."**
   - *Correction:* Adam adapts per-parameter *relative* scales, but the global step-size multiplier $\eta_t$ still strongly governs final generalisation; almost all SOTA Transformer runs use Warmup + Cosine/Linear decay with AdamW.
2. **"Stepping the LR scheduler once per epoch vs. once per batch doesn't matter."**
   - *Correction:* Warmup and Cosine schedules are usually stepped **per batch/iteration**; calling `scheduler.step()` per epoch when it was configured for total steps causes the LR to barely move.
3. **"Higher learning rate is always faster."**
   - *Correction:* Above the stability threshold ($2/\lambda_{\max}$ of the Hessian), gradient descent diverges exponentially.

---

## 11. Quick Revision

- Learning rate $\eta$ is the single most impactful hyperparameter in deep learning.
- **Too high** $\implies$ divergence/oscillation; **too low** $\implies$ slow convergence/stuck in plateaus.
- **Warmup** stabilises early steps when weights are random and Adam's $v_t$ has high variance.
- **Cosine Annealing** smoothly decays $\eta$ from $\eta_{\max}$ to $\eta_{\min}$ and is the standard for modern Transformers.
- **ReduceLROnPlateau** decays $\eta$ reactively when validation loss stops improving.
- **1-Minute Spoken Interview Answer:** *"The learning rate controls how big a step we take opposite the gradient. Keeping it constant is suboptimal because we need large steps early to explore quickly and tiny steps late to settle into a minimum without bouncing. In practice, we pair a short linear warmup—to prevent early instability when gradients and Adam's second-moment estimates are noisy—with a cosine decay schedule down to about 10% of the peak learning rate, or use ReduceLROnPlateau when the total training horizon isn't fixed."*

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What happens if the learning rate is too high vs. too low?</summary>

- **Concise Answer (2–5 sentences):** If the learning rate is too high, updates overshoot the minimum, causing the loss to oscillate violently or diverge to `NaN`. If it is too low, training progresses painfully slowly, wastes compute, and may stall on flat plateaus or poor local minima before the budget ends.
- **Go Deeper:** For a quadratic $J(\theta) = \frac{1}{2} a \theta^2$, gradient descent diverges whenever $\eta > 2/a$ (where $a$ is the maximum curvature/eigenvalue of the Hessian).
- **Likely Follow-Up:** *How do you diagnose a learning rate that is slightly too high vs. way too high?* Way too high produces `NaN` immediately; slightly too high produces a noisy, plateaued loss curve that drops sharply as soon as you decay $\eta$.
- **Common Trap:** Blaming the model architecture when the loss explodes on step 10—almost always a learning rate or data-scaling issue.
</details>

<details>
<summary>2. [Basic] Why do we use Learning Rate Warmup?</summary>

- **Concise Answer (2–5 sentences):** At initialisation, weights are random and predictions are far from targets, producing large, erratic gradients. Additionally, adaptive optimisers like Adam have noisy second-moment estimates $v_t$ during the first few steps, and large batch sizes amplify initial step sizes. Linearly ramping $\eta$ from near zero to $\eta_{\max}$ lets gradients and Adam statistics stabilise before taking full-size steps.
- **Go Deeper:** In Transformers, LayerNorm gradients and attention softmax outputs can be particularly sensitive at step 0, making warmup essential for deep architectures.
- **Likely Follow-Up:** *How long should warmup be?* Typically 1%–5% of total training steps (or a few hundred to a couple thousand steps).
- **Common Trap:** Thinking warmup is only needed for SGD—it is arguably *more* critical for AdamW on Transformers.
</details>

<details>
<summary>3. [Intermediate] Explain Cosine Annealing and how it differs from Step Decay.</summary>

- **Concise Answer (2–5 sentences):** Cosine annealing decays the learning rate smoothly from $\eta_{\max}$ to $\eta_{\min}$ following half a cosine curve over $T$ steps. Unlike Step Decay, which drops $\eta$ abruptly at fixed milestones, Cosine Annealing spends more time at high learning rates early for exploration, decays steadily through the middle, and lingers near $\eta_{\min}$ at the end for fine-grained convergence without abrupt shocks.
- **Go Deeper:** Cosine Annealing with Warm Restarts (SGDR) resets $\eta$ back to $\eta_{\max}$ periodically to escape sharp minima and can even be used to collect snapshot ensembles.
- **Likely Follow-Up:** *Why decay to $0.1 \eta_{\max}$ instead of $0$ in LLMs?* Decaying all the way to $0$ wastes the final steps where weights barely move; keeping $\eta_{\min} \approx 0.1 \eta_{\max}$ maintains useful fine-tuning until the final step.
- **Common Trap:** Forgetting that Cosine Annealing requires knowing the total number of steps $T$ in advance.
</details>

<details>
<summary>4. [Intermediate] What is the Learning Rate Range Test (LR Finder)?</summary>

- **Concise Answer (2–5 sentences):** Proposed by Leslie Smith, the LR Range Test trains the model for a short run (e.g., 1 epoch) while exponentially increasing $\eta$ from a very small value (e.g., $10^{-7}$) to a large value (e.g., $10$). You plot loss versus $\log(\eta)$ and look for the region where loss decreases most steeply. You then pick $\eta_{\max}$ roughly one order of magnitude below the point where the loss starts shooting up.
- **Go Deeper:** Always restore the model weights and optimiser state after running the LR finder—it is purely a diagnostic probe.
- **Likely Follow-Up:** *Should you pick the exact minimum of the loss curve?* No, at the minimum the loss is already about to diverge; picking the steepest downward slope is safer.
- **Common Trap:** Running the LR finder with a tiny batch size and applying the result to a much larger batch size without rescaling.
</details>

<details>
<summary>5. [Intermediate] When should you use `ReduceLROnPlateau` instead of Cosine Annealing?</summary>

- **Concise Answer (2–5 sentences):** Use `ReduceLROnPlateau` when you do not know in advance how many epochs training will take (e.g., using early stopping on an unfamiliar tabular or vision dataset). Unlike Cosine Annealing, which follows a rigid step-based curve, `ReduceLROnPlateau` adapts dynamically to validation loss stagnation. However, it is reactive and requires a reliable validation set.
- **Go Deeper:** If `patience` is too small (e.g., 1–2 epochs), random validation noise can trigger premature learning-rate drops.
- **Likely Follow-Up:** *Why is `ReduceLROnPlateau` rare in LLM pre-training?* LLM pre-training runs on massive token budgets with fixed step horizons where validation happens infrequently and cosine/WSD schedules are more predictable.
- **Common Trap:** Passing *training* loss instead of *validation* loss to `ReduceLROnPlateau`, which can keep $\eta$ high even while overfitting.
</details>

<details>
<summary>6. [Intermediate] How should learning rate change when fine-tuning a pre-trained model vs. training from scratch?</summary>

- **Concise Answer (2–5 sentences):** Fine-tuning requires a much smaller learning rate (typically $10\times$ to $100\times$ smaller, e.g., $10^{-5}$ instead of $10^{-3}$) because the pre-trained weights already encode rich representations. A large learning rate would cause "catastrophic forgetting" by overwriting useful features with noisy gradients from the newly initialised task head. Often, practitioners use **discriminative learning rates** or freeze the backbone briefly before unfreezing.
- **Go Deeper:** With discriminative LRs, the classification head might use $10^{-3}$ while the pre-trained transformer layers use $2\times 10^{-5}$.
- **Likely Follow-Up:** *What is LoRA's typical learning rate compared to full fine-tuning?* LoRA adapters are randomly initialised low-rank matrices, so they typically use a higher LR (e.g., $10^{-4}\text{--}3\times 10^{-4}$) than full fine-tuning.
- **Common Trap:** Using the pre-training peak LR during fine-tuning and destroying pre-trained representations in the first epoch.
</details>

<details>
<summary>7. [Advanced] What is the 1cycle policy and why is it said to achieve "super-convergence"?</summary>

- **Concise Answer (2–5 sentences):** The 1cycle policy ramps $\eta$ up from a low value to $\eta_{\max}$ over the first ~30% of training, then anneals it down well below the initial value for the remaining ~70%, while simultaneously cycling momentum in the opposite direction (high $\to$ low $\to$ high). The high-LR phase acts as regularisation that prevents the model from settling into narrow, sharp minima, allowing much larger peak learning rates and faster convergence.
- **Go Deeper:** Inverse momentum cycling avoids overshooting when $\eta$ is at its peak and accelerates movement when $\eta$ is small.
- **Likely Follow-Up:** *What happens if you stop 1cycle halfway through?* The model is still at a high LR and has not converged; 1cycle only works if you complete the full cycle.
- **Common Trap:** Combining 1cycle with heavy weight decay or dropout without re-tuning, since the high LR already provides strong regularisation.
</details>

<details>
<summary>8. [Advanced] What is the Warmup-Stable-Decay (WSD) schedule used in modern LLM training?</summary>

- **Concise Answer (2–5 sentences):** Cosine annealing locks you into a fixed total step count $T$: if you decide to train longer after seeing the loss curve, the LR has already decayed to $\eta_{\min}$. WSD solves this by warming up, holding $\eta$ constant at $\eta_{\max}$ during a long "stable" phase, and only applying a short cooldown decay at the end. You can save checkpoints during the stable phase and branch off with a decay phase whenever you want to evaluate or stop.
- **Go Deeper:** WSD (used in models like MiniCPM and Llama-style continual pre-training) decouples training horizon decisions from schedule tuning.
- **Likely Follow-Up:** *Does the stable phase have higher loss than a cosine curve at the same step?* Yes, during the stable phase the loss is slightly higher, but it drops sharply as soon as the cooldown decay is applied, matching cosine performance.
- **Common Trap:** Assuming cosine decay is the only way to train large foundation models.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A model starts with $\eta_0 = 0.1$ and uses Step Decay with $\gamma = 0.2$ every $15$ epochs. What is $\eta$ at epoch $35$ (0-indexed)?
- **Solution:**
  - $\lfloor 35 / 15 \rfloor = 2$ decays.
  - $\eta_{35} = 0.1 \times (0.2)^2 = 0.1 \times 0.04 = 0.004$.

**Problem 2:** You are training with batch size $64$ and $\eta = 0.01$. You scale up to 8 GPUs with total batch size $512$ ($8\times$ larger). Under the linear scaling rule for SGD, what peak learning rate should you try, and what should you pair it with?
- **Solution:**
  - Linear scaling: $\eta_{\text{new}} = 8 \times 0.01 = 0.08$.
  - Pair it with **linear warmup** over the first few epochs/steps to prevent early divergence.

---

## 14. Further Reading
- [PyTorch `lr_scheduler` Documentation](https://pytorch.org/docs/stable/optim.html#how-to-adjust-learning-rate)
- [Cyclical Learning Rates for Training Neural Networks (Leslie Smith, 2017)](https://arxiv.org/abs/1506.01186)
- [SGDR: Stochastic Gradient Descent with Warm Restarts (Loshchilov & Hutter, 2016)](https://arxiv.org/abs/1608.03983)
- [Super-Convergence: Very Fast Training of Neural Networks Using Large Learning Rates (Smith & Topin, 2018)](https://arxiv.org/abs/1708.07120)

---
**Navigation:** [Previous: Gradient Descent Variants](./01-gradient-descent-variants.md) | [Module Index](./README.md) | [Next: Regularisation (L1 & L2)](./03-regularisation-l1-l2.md)

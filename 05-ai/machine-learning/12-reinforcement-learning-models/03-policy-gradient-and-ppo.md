# Policy Gradient and PPO (Model Card)

> On-policy actor-critic methods—from vanilla REINFORCE to Proximal Policy Optimization (PPO) with Generalized Advantage Estimation (GAE) and a clipped surrogate objective.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reinforcement Learning — Policy Gradient / Actor-Critic |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [`00-environments-and-gymnasium.md`](./00-environments-and-gymnasium.md), [`02-dqn.md`](./02-dqn.md) |
| **Time to Read** | 25 minutes |
| **Status** | Draft (`unverified: stable-baselines3 2.10.0 not installed locally`) |
| **Library Baseline** | `Stable-Baselines3 2.10.0` (`unverified` locally) / `PyTorch 2.14.1+cpu` |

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
- **Core Idea:**
  1. **REINFORCE:** Directly optimizes a parameterized stochastic policy $\pi_\theta(a \mid s)$ via $\nabla_\theta J(\theta) = \mathbb{E}[\nabla_\theta \log \pi_\theta(a_t \mid s_t)\, (G_t - b(s_t))]$, where subtracting a baseline $b(s_t) \approx V_\phi(s_t)$ reduces variance without adding bias.
  2. **GAE (Generalized Advantage Estimation):** Smoothly trades off bias and variance of the advantage $\hat{A}_t$ using $\lambda \in [0, 1]$:
     $$\delta_t = r_t + \gamma (1 - \text{term}_t) V_\phi(s_{t+1}) - V_\phi(s_t), \quad \hat{A}_t = \sum_{l=0}^{\infty} (\gamma \lambda)^l \delta_{t+l}$$
  3. **PPO Clipped Surrogate Objective:** Collects an on-policy rollout of $T$ steps, then performs $K$ mini-batch epochs while preventing destructive policy jumps via probability ratio $r_t(\theta) = \frac{\pi_\theta(a_t \mid s_t)}{\pi_{\theta_{\text{old}}}(a_t \mid s_t)}$:
     $$L^{\text{CLIP}}(\theta) = \mathbb{E}_t\!\left[\min\!\Big(r_t(\theta)\hat{A}_t,\; \text{clip}(r_t(\theta),\, 1-\epsilon,\, 1+\epsilon)\hat{A}_t\Big)\right]$$
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    R["Collect On-Policy Rollout (N_env x T steps)"] --> GAE["Compute GAE Advantages A_t & Returns"]
    GAE -->|"K Epochs of Mini-Batches"| PPO["Actor: Clipped Surrogate + Entropy"]
    GAE -->|"K Epochs of Mini-Batches"| CRIT["Critic: Value MSE Loss"]
    PPO --> U["AdamW + clip_grad_norm_"]
    CRIT --> U
```

- **Hand-Worked Numeric Example (PPO Clipping):** Suppose $\epsilon = 0.2$ (clip range $[0.8, 1.2]$) and normalized advantage $\hat{A}_t = +2.0$ (good action):
  1. If the new policy increases action probability so $r_t(\theta) = 1.5 > 1.2$:
     - Unclipped term: $1.5 \times 2.0 = 3.0$.
     - Clipped term: $\text{clip}(1.5, 0.8, 1.2) \times 2.0 = 1.2 \times 2.0 = 2.4$.
     - $\min(3.0, 2.4) = 2.4$ — gradient w.r.t. $\theta$ becomes **zero**, stopping further probability increase beyond $1.2\times$.
  2. Conversely, if $\hat{A}_t = -2.0$ (bad action) and $r_t(\theta) = 0.5 < 0.8$:
     - Unclipped: $0.5 \times (-2.0) = -1.0$; Clipped: $0.8 \times (-2.0) = -1.6$; $\min(-1.0, -1.6) = -1.6$ — stops shrinking probability below $0.8\times$.
- **Complexity:** On-policy rollout $O(N_{\text{env}} \cdot T)$ + $K$ epochs over $N_{\text{env}} \cdot T$ samples; no large replay buffer memory.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Default go-to algorithm for **both** continuous (`Box`) and discrete (`Discrete`) control tasks, robotics, and RLHF fine-tuning.
  - Fast parallel simulators are available (vectorized envs make on-policy rollouts cheap).
- **Avoid When:**
  - Environment steps are extremely expensive (real-world robotics, slow physics) and sample efficiency is paramount — prefer off-policy **SAC** (continuous) or **DQN** (discrete).

---

## 3. Data It Needs (Inputs & Preprocessing)

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Continuous or discrete MDP control (on-policy actor-critic) | `PPO("MlpPolicy", env)` |
| **Feature Types** | `float32` observations `(B, D)` or images `(B, C, H, W)` | `VecNormalize` / CNN |
| **Min Data Size + Reason** | Needs `n_steps * n_envs` (e.g., `2048` steps) per policy update | Vectorized envs |
| **Scaling** | **Strongly recommended** — normalize observations & rewards (`VecNormalize`) for continuous control | `VecNormalize` |
| **Native NaN** | Not supported — `NaN` in obs/rewards breaks `Normal`/`Categorical` log-probs | Assert finite |
| **Native Categoricals** | Discrete actions use `Categorical(logits=...)`; continuous use `Normal(mu, sigma)` | Policy distribution |
| **Outlier Sensitivity** | Moderate — advantage normalization `(A - mean) / (std + 1e-8)` stabilizes updates | Advantage norm |
| **Class Imbalance Sensitivity** | Rare positive rewards need sufficient entropy (`ent_coef > 0`) to avoid premature collapse | `ent_coef` |
| **Multicollinearity Sensitivity** | Low — actor/critic MLPs combine correlated state dims | — |
| **High-Dim Behavior** | Scales cleanly to high-dim continuous actions (`Box(shape=(20,))`) where DQN fails | Diagonal Gaussian |
| **Needs Labels** | No supervised labels; uses GAE advantages & empirical returns | — |
| **Toolkit Recipe Name** | `PPO("MlpPolicy", env)` (`unverified: stable-baselines3 not installed locally`) | `stable-baselines3 2.10.0` |
| **Common Data Mistakes** | Reusing old rollout buffers across updates; forgetting to normalize observations in MuJoCo-style tasks; evaluating stochastically instead of `deterministic=True` | `deterministic=True` |

---

## 4. How to Use It (Toolkit Call)
> **Note:** `Stable-Baselines3 2.10.0` is not installed in the local scratch environment; live execution is marked `unverified: stable-baselines3 not installed locally`.

1. Wrap the Gymnasium environment (use `VecNormalize` for continuous control).
2. Train `PPO("MlpPolicy", env, verbose=1)` for `total_timesteps`.
3. Evaluate with `deterministic=True` across multiple seeds ([`04-evaluating-and-saving-policies.md`](./04-evaluating-and-saving-policies.md)).

```python
# unverified: stable-baselines3 2.10.0 not installed locally
from stable_baselines3 import PPO
model = PPO("MlpPolicy", "CartPole-v1", learning_rate=3e-4, n_steps=2048, clip_range=0.2, seed=42)
model.learn(total_timesteps=50_000)
model.save("ppo_cartpole")
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Actor ($\pi_\theta$):** Outputs action distribution parameters (logits for discrete, mean $\mu(s)$ and $\log \sigma$ for continuous); `predict(obs, deterministic=True)` returns mode/mean action.
- **Critic ($V_\phi$):** Scalar state-value estimate used during training for GAE; not required at inference.

---

## 6. Key Hyperparameters
> Defaults from `Stable-Baselines3 2.10.0` `PPO` (`unverified` locally).

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `learning_rate` | Optimizer step size | `3e-4` | `1e-4` to `1e-3` | Faster learning; policy collapse if too large | **Tune first** |
| `clip_range` ($\epsilon$) | PPO surrogate ratio clip `[1-eps, 1+eps]` | `0.2` | `0.1` to `0.3` | Allows larger policy steps per update | **Tune first** |
| `n_steps` | Rollout steps per env before update | `2048` | `128` to `4096` | Lower advantage variance; fewer updates per budget | Medium |
| `gae_lambda` ($\lambda$) | GAE bias-variance trade-off | `0.95` | `0.90` to `0.99` | Lower bias, higher variance (approaches Monte Carlo) | Medium |
| `ent_coef` | Entropy bonus weight in loss | `0.0` | `0.0` to `0.05` | Encourages exploration; slows final convergence | Medium |
| `n_epochs` | Passes over rollout buffer per update | `10` | `3` to `15` | More sample reuse; risks violating trust region | Low |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Deterministic eval return mean & std across $\ge 5$ training seeds; see [`04-evaluating-and-saving-policies.md`](./04-evaluating-and-saving-policies.md).
- **Diagnostic Checks:** Monitor `approx_kl` (should stay $\le 0.02\text{–}0.05$), `clip_fraction` (healthy: `0.05`–`0.25`), `explained_variance` of critic (should rise toward `1.0`), and policy `entropy`.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Policy collapse mid-training | Return peaks then crashes to minimum | `approx_kl` spikes from high LR or too many `n_epochs` | Lower `learning_rate`, set `target_kl=0.02`, or reduce `n_epochs` |
| Premature entropy collapse | Policy becomes deterministic too early on suboptimal action | `ent_coef=0.0` on hard exploration task | Add `ent_coef=0.01` |
| Unnormalized `VecNormalize` stats at eval | Trained policy fails completely on eval env | Eval env uses raw obs instead of training running mean/var | Save & load `VecNormalize` stats with `training=False` |
| Tiny `batch_size` / `n_steps` mismatch | `n_steps * n_envs` not divisible by `batch_size` | Remainder mini-batch has noisy advantage norm | Choose `batch_size` dividing `n_steps * n_envs` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | PPO (On-Policy) | REINFORCE | SAC (Off-Policy Continuous) |
| :--- | :--- | :--- | :--- |
| **Action Space** | Discrete & Continuous | Discrete & Continuous | Continuous |
| **Sample Efficiency** | Moderate (on-policy) | Lowest (high variance) | **Highest** (replay buffer) |
| **Stability & Tuning** | **Most reliable default** | Unstable without baseline | Sensitive to `tau` / `alpha` |
| **Parallelism** | **Scales linearly with `n_envs`** | Scales with `n_envs` | Harder to parallelize |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does REINFORCE subtract a baseline $b(s_t)$ from the return $G_t$?</summary>

- **Concise Answer:** Subtracting any state-dependent baseline $b(s_t)$ leaves the expected policy gradient **unbiased** ($\mathbb{E}_{a \sim \pi}[\nabla_\theta \log \pi(a \mid s)\, b(s)] = b(s)\nabla_\theta \sum_a \pi(a \mid s) = 0$) while dramatically reducing gradient variance. Using $V_\phi(s_t)$ centers updates around zero: actions better than average get positive weight, worse get negative.
- **Common Trap:** Thinking the baseline must be constant—any function of $s_t$ alone (not $a_t$) is unbiased.
</details>

<details>
<summary>2. [Basic] What does PPO's <code>clip_range</code> ($\epsilon = 0.2$) actually do?</summary>

- **Concise Answer:** It clips the probability ratio $r_t(\theta) = \pi_\theta(a_t \mid s_t) / \pi_{\theta_{\text{old}}}(a_t \mid s_t)$ to $[1-\epsilon, 1+\epsilon]$ inside a pessimistic `min`, zeroing out the gradient whenever a single update tries to change an action's probability by more than $\pm 20\%$.
- **Common Trap:** Thinking PPO clips the reward or the advantage—it clips the *importance-sampling probability ratio*.
</details>

<details>
<summary>3. [Intermediate] How does GAE ($\lambda$) unify 1-step TD and Monte Carlo returns?</summary>

- **Concise Answer:** GAE computes an exponentially weighted average of $k$-step advantage estimators with decay $\lambda$. When $\lambda = 0$, $\hat{A}_t = \delta_t$ (1-step TD: low variance, critic-biased); when $\lambda = 1$, $\hat{A}_t = G_t - V(s_t)$ (Monte Carlo: unbiased, high variance). Typical $\lambda = 0.95$ balances both.
- **Common Trap:** Forgetting that `terminated` vs. `truncated` affects $\delta_t = r_t + \gamma(1 - \text{term}_t)V(s_{t+1}) - V(s_t)$.
</details>

<details>
<summary>4. [Intermediate] Why is PPO preferred over TRPO in practice?</summary>

- **Concise Answer:** TRPO enforces a hard KL-divergence constraint using second-order Fisher-vector products and conjugate gradients, which is complex and incompatible with shared actor-critic architectures or dropout. PPO achieves a similar trust-region effect using only first-order SGD on a simple clipped surrogate loss.
- **Common Trap:** Claiming PPO strictly guarantees KL $\le \delta$ at every step—clipping is a soft heuristic, which is why monitoring `approx_kl` is still good practice.
</details>

<details>
<summary>5. [Advanced] Why do we normalize advantages per mini-batch in PPO, and what can go wrong if <code>batch_size</code> is too small?</summary>

- **Concise Answer:** Advantage normalization `(A - mean) / (std + 1e-8)` keeps policy gradient magnitudes invariant to reward scaling across tasks. However, if `batch_size` is tiny (e.g., 8) or all advantages in a mini-batch are nearly identical, dividing by a noisy `std` amplifies noise.
- **Common Trap:** Normalizing advantages globally across episodes of wildly different lengths without checking `std` stability.
</details>

---

## 11. Further Reading
- [Schulman et al. (2017), *Proximal Policy Optimization Algorithms*](https://arxiv.org/abs/1707.06347)
- [Stable-Baselines3 `PPO` Documentation](https://stable-baselines3.readthedocs.io/en/master/modules/ppo.html)

---

**Navigation:** [Prev: 02 — Deep Q-Network (DQN)](./02-dqn.md) | [Module Index](./README.md) | [Next: 04 — Evaluating and Saving Policies](./04-evaluating-and-saving-policies.md)

# Deep Q-Network (DQN) (Model Card)

> Off-policy deep value-based RL algorithm that approximates $Q(s, a; \theta)$ with a neural network, stabilized by an **experience replay buffer** and a **frozen/slowly updated target network**.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reinforcement Learning — Deep Value-Based |
| **Level** | Intermediate |
| **Prerequisites** | [`01-q-learning.md`](./01-q-learning.md), [`../11-neural-network-models/00-training-loop-toolkit.md`](../11-neural-network-models/00-training-loop-toolkit.md) |
| **Time to Read** | 20 minutes |
| **Status** | Complete (verified PyTorch `2.14.1+cpu` Huber loss & target update math; `SB3 2.10.0` `unverified` locally) |
| **Library Baseline** | `PyTorch 2.14.1+cpu` / `Stable-Baselines3 2.10.0` (`unverified` locally) |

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
- **Core Idea:** Replacing a Q-table with a neural network $Q_\theta(s, a)$ fails naively because consecutive transitions are correlated (violating i.i.d. SGD) and the bootstrap target moves on every gradient step (chasing a moving target). DQN fixes both:
  1. **Experience Replay Buffer:** Stores $(s, a, r, s', \text{term})$ transitions in a ring buffer (`deque`) and samples random mini-batches to break temporal correlation.
  2. **Target Network $Q_{\theta^-}$:** Holds a delayed copy of weights $\theta^-$ (hard-copied every $C$ steps or Polyak-averaged $\theta^- \leftarrow \tau\theta + (1-\tau)\theta^-$) to compute stable TD targets:
     $$y = r + \gamma (1 - \text{term}) \max_{a'} Q_{\theta^-}(s', a'), \quad \mathcal{L}(\theta) = \text{SmoothL1Loss}\big(Q_\theta(s, a),\, y\big)$$
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    E["Env Transition (s,a,r,s',term)"] --> RB["Replay Buffer (Ring Buffer)"]
    RB -->|"Random Mini-Batch"| Q["Online Q_theta(s,a)"]
    RB -->|"Next State s'"| QT["Target Q_theta-(s',a') (no_grad)"]
    QT --> L["Huber / SmoothL1 Loss"]
    Q --> L
    L -->|"AdamW + clip_grad_norm_"| Q
    Q -.->|"Hard copy every C steps / Polyak tau"| QT
```

- **Hand-Worked Numeric Example (DQN Target & Huber Loss):** Suppose batch size $1$, $\gamma = 0.99$, $r = 1.0$, $\text{term} = 0$, online prediction $Q_\theta(s, a) = 4.0$, and target network predicts $Q_{\theta^-}(s', \cdot) = [3.0, 5.0]$:
  1. Target value: $y = 1.0 + 0.99 \times \max(3.0, 5.0) = 1.0 + 4.95 = 5.95$.
  2. TD error: $\delta = 4.0 - 5.95 = -1.95$.
  3. Huber loss ($\beta = 1.0$, since $|\delta| = 1.95 \ge 1.0$): $\mathcal{L} = |\delta| - 0.5 = 1.95 - 0.5 = 1.45$ (linear in $|\delta|$ rather than quadratic $\frac{1}{2}(1.95)^2 = 1.901$, preventing gradient spikes).
- **Complexity:** $O(B \cdot \text{net\_flops})$ per gradient step; replay buffer memory $O(N_{\text{buf}} \cdot \text{obs\_dim})$ (or $N_{\text{buf}} \cdot 4 \times 84 \times 84$ uint8 for Atari).

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Discrete action space ($|\mathcal{A}| \le 50$) with continuous or image observations (e.g., CartPole, LunarLander, Atari).
  - Sample efficiency matters more than wall-clock speed (replay buffer reuses every transition multiple times).
- **Avoid When:**
  - Continuous action spaces (`Box` actions) — DQN cannot take $\max_{a'}$ over $\mathbb{R}^d$; use PPO or SAC.
  - Very fast parallel simulators (IsaacGym/vectorized envs) where on-policy PPO trains faster in wall-clock time.

---

## 3. Data It Needs (Inputs & Preprocessing)

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Discrete-action MDP control | `nn.SmoothL1Loss` |
| **Feature Types** | `float32` state vectors `(B, D)` or `uint8`/`float32` stacked image frames `(B, 4, H, W)` | Replay buffer |
| **Min Data Size + Reason** | Warm up replay buffer (`learning_starts >= 1{,}000` transitions) before first gradient step | `ReplayBuffer` |
| **Scaling** | Normalize vector observations and clip/scale rewards (e.g., `[-1, 1]` in Atari) | Obs/reward normalization |
| **Native NaN** | Not supported — `NaN` in replay buffer poisons all future mini-batches | Assert finite |
| **Native Categoricals** | Action $a$ is `int64` index gathered via `q_values.gather(1, a.unsqueeze(1))` | `torch.gather` |
| **Outlier Sensitivity** | Moderate — `SmoothL1Loss` (Huber) + `clip_grad_norm_` protect against TD spikes | `nn.SmoothL1Loss` |
| **Class Imbalance Sensitivity** | Rare high-reward transitions can be prioritized via Prioritized Experience Replay (PER) | PER (optional) |
| **Multicollinearity Sensitivity** | Low — neural network mixes correlated state dimensions | — |
| **High-Dim Behavior** | Works well on visual inputs with a CNN encoder + `uint8` replay storage | CNN backbone |
| **Needs Labels** | No supervised labels; uses bootstrapped TD targets | — |
| **Toolkit Recipe Name** | `nn.SmoothL1Loss` + `torch.no_grad()` target network | `PyTorch 2.14.1` |
| **Common Data Mistakes** | Sampling from replay before `learning_starts`; forgetting `.detach()` / `no_grad()` on target net; normalizing `uint8` images to `float32` inside the buffer (4x RAM) | `uint8` storage |

---

## 4. How to Use It (Toolkit Call)
1. Store `(s, a, r, s_next, terminated)` in a fixed-capacity replay buffer and collect `learning_starts` steps before updating.
2. Compute `q_sa = q_net(s).gather(1, a.unsqueeze(1)).squeeze(1)` and target `y` under `torch.no_grad()` using `target_net`.
3. Optimize `nn.SmoothL1Loss()(q_sa, y)` with `clip_grad_norm_` and periodically sync `target_net.load_state_dict(q_net.state_dict())`.

```python
with torch.no_grad():
    next_q = target_net(s_next).max(dim=1).values
    td_target = r + gamma * (1.0 - terminated) * next_q
loss = nn.SmoothL1Loss()(q_net(s).gather(1, a.unsqueeze(1)).squeeze(1), td_target)
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** Vector of action values $Q_\theta(s, \cdot) \in \mathbb{R}^{|\mathcal{A}|}$; greedy action is `argmax(dim=-1)`.
- **Learned Artifacts:** `q_net.state_dict()` (saved for deployment; `target_net` and replay buffer are training-only).

---

## 6. Key Hyperparameters
> Defaults aligned with `Stable-Baselines3 2.10.0` `DQN` (`unverified` locally).

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `learning_rate` | Optimizer step size for `q_net` | `1e-4` | `5e-5` to `5e-4` | Faster learning; Q-value divergence if too high | **Tune first** |
| `buffer_size` | Replay buffer capacity | `1_000_000` | `50_000` to `1_000_000` | Less catastrophic forgetting; higher RAM | Medium |
| `target_update_interval` | Steps between hard target copies (if `tau=1.0`) | `10_000` | `500` to `10_000` | More stable targets; slower value propagation | **Tune first** |
| `exploration_fraction` | Fraction of training for $\epsilon$ decay | `0.1` | `0.1` to `0.5` | More exploration; slower convergence to greedy | Medium |
| `batch_size` | Mini-batch size sampled from replay | `32` | `32` to `256` | Lower gradient variance; slower step | Low |
| `gamma` | Discount factor | `0.99` | `0.95` to `0.999` | Longer horizon; harder TD bootstrapping | Medium |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Deterministic ($\epsilon=0$ or `0.01`) evaluation return across 10–30 episodes and 3+ seeds; see [`04-evaluating-and-saving-policies.md`](./04-evaluating-and-saving-policies.md).
- **Diagnostic Checks:** Monitor mean predicted $Q$-value (if $Q$ explodes to $10^4+$ while returns stay flat, you have deadly-triad divergence) and TD loss.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Deadly triad divergence | $Q$-values explode to $\pm\infty$ | Off-policy + bootstrapping + neural function approx | Use target network, `SmoothL1Loss`, `clip_grad_norm_`, and Double DQN |
| Overestimation bias | Policy chooses suboptimal risky actions | $\max_{a'} Q_{\theta^-}(s', a')$ overestimates noisy values | Use Double DQN: `target_net(s').gather(1, q_net(s').argmax(1, keepdim=True))` |
| Buffer RAM OOM on images | Process killed on `buffer_size=1M` | Storing `float32` `(4, 84, 84)` instead of `uint8` | Store `uint8` in buffer and divide by `255.0` on sampled batch |
| Too-frequent target updates | Oscillating loss and unstable policy | `target_update_interval=1` removes target stability | Keep `target_update_interval >= 500` or Polyak `tau=0.005` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | DQN / Double DQN | Tabular Q-Learning | PPO (Actor-Critic) |
| :--- | :--- | :--- | :--- |
| **Action Space** | Discrete only | Discrete only | **Discrete & Continuous** |
| **Sample Efficiency** | **High** (off-policy replay) | Low–Moderate | Lower (on-policy) |
| **Training Stability** | Moderate (deadly triad risk) | High | **High** (clipped objective) |
| **Hyperparameter Sensitivity** | Moderate–High | Low | Moderate |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does DQN need an experience replay buffer?</summary>

- **Concise Answer:** Consecutive transitions $(s_t, a_t, r_t, s_{t+1})$ from an episode are strongly correlated, violating the i.i.d. assumption of SGD and causing the network to overfit the current trajectory while forgetting earlier states. Sampling random mini-batches from a replay buffer decorrelates updates and reuses each transition multiple times.
- **Common Trap:** Thinking replay buffers work with on-policy algorithms like PPO—replaying old transitions violates on-policy importance sampling unless corrected.
</details>

<details>
<summary>2. [Basic] Why does DQN use a separate target network $Q_{\theta^-}$?</summary>

- **Concise Answer:** If the same weights $\theta$ produce both the prediction $Q_\theta(s, a)$ and the target $r + \gamma \max_{a'} Q_\theta(s', a')$, every gradient step shifts the target at the same time, creating feedback loops and oscillations. Freezing $\theta^-$ for $C$ steps turns TD learning into a sequence of stable supervised regression problems.
- **Common Trap:** Backpropagating gradients through `target_net`—always wrap target computation in `torch.no_grad()`.
</details>

<details>
<summary>3. [Intermediate] What is Double DQN and what problem does it solve?</summary>

- **Concise Answer:** Standard DQN uses `target_net` to both select and evaluate the best next action, causing positive maximization bias. Double DQN selects the action with the online network $a^* = \arg\max_{a'} Q_\theta(s', a')$ and evaluates it with the target network $Q_{\theta^-}(s', a^*)$, reducing overestimation.
- **Common Trap:** Confusing Double DQN with Dueling DQN (which splits $Q(s, a) = V(s) + A(s, a) - \bar{A}(s)$ in the network architecture).
</details>

<details>
<summary>4. [Intermediate] Why does DQN use Huber loss (<code>SmoothL1Loss</code>) instead of MSE?</summary>

- **Concise Answer:** Occasional large TD errors (e.g., from rare high rewards or early bootstrapping) produce quadratic gradients under MSE that can destabilize weights. Huber loss behaves like MSE for $|\delta| < 1$ and like L1 (constant gradient magnitude) for $|\delta| \ge 1$.
- **Common Trap:** Using MSE without gradient clipping on unclipped reward environments.
</details>

<details>
<summary>5. [Advanced] What is the "deadly triad" in reinforcement learning?</summary>

- **Concise Answer:** Sutton & Barto's deadly triad is the combination of (1) **function approximation** (neural nets), (2) **bootstrapping** (TD targets using $Q(s')$), and (3) **off-policy training** (replay buffer / $\max_{a'}$). When all three are present, value estimates can diverge even on simple MDPs—requiring target networks, gradient clipping, and Double/Dueling stabilizers.
- **Common Trap:** Assuming any deep RL algorithm is guaranteed to converge like supervised SGD.
</details>

---

## 11. Further Reading
- [Mnih et al. (2015), *Human-level control through deep reinforcement learning*](https://www.nature.com/articles/nature14236)
- [Stable-Baselines3 `DQN` Documentation](https://stable-baselines3.readthedocs.io/en/master/modules/dqn.html)

---

**Navigation:** [Prev: 01 — Tabular Q-Learning](./01-q-learning.md) | [Module Index](./README.md) | [Next: 03 — Policy Gradient and PPO](./03-policy-gradient-and-ppo.md)

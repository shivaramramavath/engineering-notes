# Environments and Gymnasium (Model Card)

> The standard Markov Decision Process (MDP) interaction contract (`reset`, `step`, `observation_space`, `action_space`) using Gymnasium `1.4.0` for reproducible RL training and evaluation.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reinforcement Learning — Environment Interface |
| **Level** | Beginner / Intermediate |
| **Prerequisites** | [`../00-setup/README.md`](../00-setup/README.md), [`../01-foundations/README.md`](../01-foundations/README.md) |
| **Time to Read** | 15 minutes |
| **Status** | Draft (`unverified: gymnasium 1.4.0 not installed locally`) |
| **Library Baseline** | `Gymnasium 1.4.0` (upstream; `unverified` in local scratch env) |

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
- **Core Idea:** Reinforcement learning models sequential decision-making as a **Markov Decision Process (MDP)** $(\mathcal{S}, \mathcal{A}, P, R, \gamma)$. At step $t$, the agent observes state $s_t$, picks action $a_t \sim \pi(\cdot \mid s_t)$, and the environment returns `(next_obs, reward, terminated, truncated, info)`. Distinguishing `terminated` (true MDP terminal state, e.g., pole fell or goal reached, bootstrap value $= 0$) from `truncated` (time-limit cutoff, bootstrap value $= V(s_{t+1})$) is essential for unbiased TD targets.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    A["Agent Policy pi(a|s)"] -->|"action a_t"| E["Gymnasium Env.step(a_t)"]
    E -->|"obs_{t+1}, reward r_t, terminated, truncated"| A
```

- **Hand-Worked Numeric Example (Discounted Return $G_t$):** Suppose an episode lasts 3 steps with rewards $r_0 = 1.0, r_1 = 0.0, r_2 = 10.0$ and discount factor $\gamma = 0.9$:
  1. $G_2 = r_2 = 10.0$.
  2. $G_1 = r_1 + \gamma G_2 = 0.0 + 0.9(10.0) = 9.0$.
  3. $G_0 = r_0 + \gamma G_1 = 1.0 + 0.9(9.0) = 9.1$.
- **Complexity:** Step overhead $O(1)$ per env step (Python loop); vectorized `gym.vector.SyncVectorEnv` / `AsyncVectorEnv` parallelizes $N_{\text{env}}$ rollouts.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Sequential decisions where actions change future states and rewards are delayed (control, routing, scheduling, games).
  - Benchmarking RL algorithms against standard `Discrete` or `Box` spaces.
- **Avoid When:**
  - Actions do not affect future observations — use contextual bandits or supervised learning.
  - You have a static labeled dataset without an interactive simulator or offline-RL dynamics model.

---

## 3. Data It Needs (Inputs & Preprocessing)

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Sequential decision-making / MDP control | `gym.Env` |
| **Feature Types** | `Discrete(n)` (integer IDs), `Box(low, high, shape)` (continuous tensors), `Dict` | `observation_space` |
| **Min Data Size + Reason** | Interactive rollouts ($10^4\text{–}10^7$ env steps depending on algorithm & horizon) | — |
| **Scaling** | Normalize `Box` observations with running mean/std (`NormalizeObservation` wrapper) | `gym.wrappers` |
| **Native NaN** | Not valid — `NaN` in observations or rewards crashes policy gradients | Assert finite values |
| **Native Categoricals** | `Discrete` / `MultiDiscrete` action and observation spaces | One-hot / `nn.Embedding` |
| **Outlier Sensitivity** | High — unbounded rewards destabilize value targets; clip rewards or normalize | `NormalizeReward` / clip |
| **Class Imbalance Sensitivity** | Sparse rewards ($r=0$ almost everywhere) act like extreme imbalance; use shaping or HER | Reward shaping |
| **Multicollinearity Sensitivity** | Low for neural policies, though redundant state dims slow exploration | — |
| **High-Dim Behavior** | Image observations `(H, W, C)` require frame stacking + CNN feature extractor | `FrameStackObservation` |
| **Needs Labels** | No supervised labels; uses scalar `reward` signal + `terminated` flag | — |
| **Toolkit Recipe Name** | `gym.make(env_id)` + wrappers (live execution `unverified` locally) | `gymnasium 1.4.0` |
| **Common Data Mistakes** | Treating `truncated=True` as `terminated=True` (zeroing bootstrap value at timeout); forgetting `env.reset(seed=...)` | `done = terminated or truncated` |

---

## 4. How to Use It (Toolkit Call)
> **Note:** `Gymnasium 1.4.0` is not installed in the local scratch environment; live execution is marked `unverified: gymnasium not installed locally`.

1. Instantiate the environment with `gym.make("CartPole-v1")` and seed via `env.reset(seed=42)`.
2. Loop over steps: sample `action`, call `env.step(action)`, and reset when `terminated or truncated`.
3. Wrap with `RecordEpisodeStatistics` / `NormalizeObservation` when training neural policies.

```python
# unverified: gymnasium 1.4.0 not installed locally
import gymnasium as gym
env = gym.make("CartPole-v1")
obs, info = env.reset(seed=42)
obs, reward, terminated, truncated, info = env.step(env.action_space.sample())
```

---

## 5. What It Produces (Outputs & Artifacts)
- **`reset(seed)`:** Returns `(obs, info)` where `obs` matches `env.observation_space`.
- **`step(action)`:** Returns `(obs, reward, terminated, truncated, info)` 5-tuple (`Gymnasium >= 0.26` API).
- **Episode Statistics:** `info["episode"]` (when wrapped with `RecordEpisodeStatistics`) logs episodic return `r` and length `l`.

---

## 6. Key Hyperparameters
> Defaults from `Gymnasium 1.4.0` API specification (`unverified` locally).

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `max_episode_steps` | Time limit before `truncated=True` | Env-specific (`500` CartPole) | `100` to `10{,}000` | Longer horizons, higher return variance | Medium |
| `seed` (`env.reset`) | PRNG seed for initial state & dynamics | `None` | Fixed per eval seed | Ensures reproducible trajectories | **Set first** |
| `gamma` (discount) | Future reward discount factor $\gamma$ | `0.99` | `0.95` to `0.999` | Longer planning horizon; higher variance | **Tune first** |
| `num_envs` (vectorized) | Parallel environment instances | `1` | `4` to `64` | Higher throughput, decorrelated batches | Medium |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Mean & IQR episodic return over $\ge 10\text{–}30$ deterministic eval episodes across multiple seeds; see [`04-evaluating-and-saving-policies.md`](./04-evaluating-and-saving-policies.md).
- **Diagnostic Checks:** Verify `observation_space.contains(obs)`, check reward scale, and confirm `terminated` vs. `truncated` handling.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Conflating `terminated` & `truncated` | Value function underestimates near episode timeout | Bootstrapping $0$ when `truncated=True` | Only zero bootstrap on `terminated=True` |
| Unseeded `env.reset()` | Non-reproducible evaluations | Random initial states across runs | Pass explicit `seed` list to eval `reset(seed=s)` |
| Reward hacking | Agent maximizes proxy reward while failing true task | Poorly designed shaped reward | Keep sparse/true task metric in eval; audit trajectories |
| Missing action clipping | `AssertionError` or NaN dynamics in `Box` envs | Policy outputs slightly outside `[low, high]` | Use `ClipAction` wrapper or `tanh` squashing |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Gymnasium (`1.4.0`) | PettingZoo (Multi-Agent) | Offline RL Dataset (D4RL) |
| :--- | :--- | :--- | :--- |
| **Agents** | Single agent | Multi-agent (AEC / Parallel) | Logged trajectories (no live env) |
| **Interaction** | Online `reset`/`step` | Turn-based or simultaneous | Static replay buffer |
| **Use Case** | Standard single-agent RL | Cooperative/competitive games | Safe training when simulator unavailable |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What is the difference between <code>terminated</code> and <code>truncated</code> in Gymnasium?</summary>

- **Concise Answer:** `terminated=True` means the MDP reached a true terminal state (goal or failure) where future return is strictly `0`. `truncated=True` means an artificial time limit (`max_episode_steps`) was hit, so the episode stopped even though the state still has non-zero future value $V(s')$.
- **Common Trap:** Combining `done = terminated or truncated` and multiplying the TD target by `(1 - done)`, which biases the value function near the time horizon.
</details>

<details>
<summary>2. [Basic] What is the Markov property in an MDP?</summary>

- **Concise Answer:** The future state and reward depend only on the current state and action, not on the earlier history: $P(s_{t+1}, r_t \mid s_t, a_t) = P(s_{t+1}, r_t \mid s_0, a_0, \dots, s_t, a_t)$.
- **Common Trap:** Feeding a single static video frame to an agent when velocity matters—stacking frames or using an RNN restores the Markov property.
</details>

<details>
<summary>3. [Intermediate] Why does the discount factor $\gamma \in [0, 1)$ matter mathematically and practically?</summary>

- **Concise Answer:** Mathematically, $\gamma < 1$ guarantees finite infinite-horizon returns and makes the Bellman operator a $\gamma$-contraction. Practically, $\gamma$ sets the effective planning horizon ($\approx \frac{1}{1-\gamma}$ steps) and trades off far-sightedness against variance.
- **Common Trap:** Setting $\gamma = 1.0$ in continuing (non-episodic) tasks, causing divergent value estimates.
</details>

<details>
<summary>4. [Intermediate] Why use vectorized environments (<code>SyncVectorEnv</code> / <code>AsyncVectorEnv</code>)?</summary>

- **Concise Answer:** Running $N$ environments in parallel batches observations for faster neural network forward passes, collects diverse uncorrelated transitions per step, and improves wall-clock throughput.
- **Common Trap:** Assuming `AsyncVectorEnv` is always faster—for tiny envs like `CartPole`, IPC overhead makes `SyncVectorEnv` faster.
</details>

<details>
<summary>5. [Advanced] What is reward shaping, and how can potential-based shaping avoid changing the optimal policy?</summary>

- **Concise Answer:** Adding arbitrary intermediate rewards can create unintended shortcuts ("reward hacking"). Ng et al. proved that shaping $F(s, a, s') = \gamma \Phi(s') - \Phi(s)$ (difference of a state potential $\Phi$) leaves the set of optimal policies invariant.
- **Common Trap:** Giving $+1$ per step for moving toward a goal without a potential difference, causing the agent to oscillate back and forth to farm reward.
</details>

---

## 11. Further Reading
- [Gymnasium Official Documentation](https://gymnasium.farama.org/)

---

**Navigation:** [Prev: Module 12 Index](./README.md) | [Module Index](./README.md) | [Next: 01 — Tabular Q-Learning](./01-q-learning.md)

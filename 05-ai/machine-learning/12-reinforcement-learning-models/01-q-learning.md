# Tabular Q-Learning (Model Card)

> Off-policy, model-free temporal-difference control algorithm that learns the optimal action-value table $Q^*(s, a)$ via Bellman optimality updates on discrete state-action spaces.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reinforcement Learning — Value-Based (Tabular) |
| **Level** | Beginner / Intermediate |
| **Prerequisites** | [`00-environments-and-gymnasium.md`](./00-environments-and-gymnasium.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete (verified algorithmic math) |
| **Library Baseline** | `NumPy 2.4.6` / `Python 3.14.0` (tabular dict/array) |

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
- **Core Idea:** Q-Learning estimates $Q(s, a) = \mathbb{E}[G_t \mid S_t=s, A_t=a]$ directly in a lookup table of shape `(n_states, n_actions)`. Because it is **off-policy**, it updates $Q(s_t, a_t)$ toward the greedy optimal future value $\max_{a'} Q(s_{t+1}, a')$ regardless of the exploratory action ($\epsilon$-greedy) taken:
  $$Q(s_t, a_t) \leftarrow Q(s_t, a_t) + \alpha \Big[ r_t + \gamma (1 - \text{term}) \max_{a'} Q(s_{t+1}, a') - Q(s_t, a_t) \Big]$$
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    S["State s_t"] -->|"eps-greedy from Q[s_t]"| A["Action a_t"]
    A --> E["Env -> r_t, s_{t+1}, term"]
    E --> T["TD Target: r_t + gamma * max_a' Q[s_{t+1}, a']"]
    T --> U["Update Q[s_t, a_t] += alpha * (Target - Q[s_t, a_t])"]
```

- **Hand-Worked Numeric Example (Single Q-Update):** Suppose $Q(s_0, a_1) = 2.0$, learning rate $\alpha = 0.5$, discount $\gamma = 0.9$, reward $r_0 = 1.0$, non-terminal (`term=0`), and next state $s_1$ has values $Q(s_1, \cdot) = [3.0, 5.0]$:
  1. Greedy next value: $\max_{a'} Q(s_1, a') = \max(3.0, 5.0) = 5.0$.
  2. TD target: $y = 1.0 + 0.9 \times 5.0 = 5.5$.
  3. TD error: $\delta = 5.5 - 2.0 = 3.5$.
  4. Updated Q-value: $Q(s_0, a_1) \leftarrow 2.0 + 0.5 \times 3.5 = 3.75$.
- **Complexity:** $O(|\mathcal{A}|)$ per step for $\max_{a'}$; Memory $O(|\mathcal{S}| \cdot |\mathcal{A}|)$.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Discrete, small state and action spaces ($|\mathcal{S}| \cdot |\mathcal{A}| \le 10^6$), such as gridworlds, FrozenLake, CliffWalking, or discretized inventory/queueing control.
  - You want guaranteed convergence (under tabular Robbins-Monro step sizes and infinite exploration) without neural-network instability.
- **Avoid When:**
  - Continuous or high-dimensional observations (images, robotics) — use [`02-dqn.md`](./02-dqn.md) or [`03-policy-gradient-and-ppo.md`](./03-policy-gradient-and-ppo.md).
  - Continuous action spaces ($\max_{a'}$ cannot be enumerated) — use PPO/SAC.

---

## 3. Data It Needs (Inputs & Preprocessing)

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Discrete-state, discrete-action MDP control | Q-table (`np.ndarray`) |
| **Feature Types** | Integer state ID $s \in \{0, \dots, |\mathcal{S}|-1\}$ and action ID $a \in \{0, \dots, |\mathcal{A}|-1\}$ | Discretizer / bin ID |
| **Min Data Size + Reason** | Needs enough episodes to visit every $(s, a)$ pair repeatedly | $\epsilon$-greedy exploration |
| **Scaling** | Not applicable to discrete state IDs; bin continuous states before indexing | `np.digitize` |
| **Native NaN** | Not supported — state IDs and rewards must be finite | Input validation |
| **Native Categoricals** | Native — states and actions are discrete integer indices | — |
| **Outlier Sensitivity** | Moderate — single huge reward spikes Q-values; keep $\alpha$ moderate | Clip rewards / $\alpha$ |
| **Class Imbalance Sensitivity** | Rare goal states require sufficient $\epsilon$ exploration to propagate values backward | Optimistic init / $\epsilon$ decay |
| **Multicollinearity Sensitivity** | Not applicable (exact lookup table) | — |
| **High-Dim Behavior** | **Curse of dimensionality** — table size grows exponentially in state variables | Switch to DQN |
| **Needs Labels** | No supervised labels; uses `(s, a, r, s', terminated)` transitions | — |
| **Toolkit Recipe Name** | `np.zeros((n_states, n_actions))` + Bellman update | `NumPy` |
| **Common Data Mistakes** | Using `done` instead of `terminated` in TD target; decaying $\epsilon$ to `0` before reaching the goal | `1 - int(terminated)` |

---

## 4. How to Use It (Toolkit Call)
1. Initialize `Q = np.zeros((n_states, n_actions))` (or small optimistic constants).
2. Select actions with $\epsilon$-greedy (`rand < eps` $\to$ random, else `argmax(Q[s])`), decaying $\epsilon$ over episodes.
3. Apply the Bellman TD update after each transition `(s, a, r, s_next, terminated)`.

```python
Q = np.zeros((n_states, n_actions), dtype=np.float64)
td_target = r + gamma * (1 - int(terminated)) * np.max(Q[s_next])
Q[s, a] += alpha * (td_target - Q[s, a])
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Learned Artifact:** `Q` table of shape `(n_states, n_actions)` estimating expected discounted return for each state-action pair.
- **Greedy Policy:** Deterministic policy $\pi^*(s) = \arg\max_a Q(s, a)$ used at evaluation time ($\epsilon = 0$).

---

## 6. Key Hyperparameters

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `alpha` | Learning rate for TD updates | — | `0.05` to `0.5` | Faster adaptation; noisy oscillation in stochastic envs | **Tune first** |
| `gamma` | Discount factor for future rewards | `0.99` | `0.90` to `0.999` | Values distant rewards more; slower convergence | **Tune first** |
| `epsilon` (schedule) | Exploration probability ($\epsilon$-greedy) | `1.0` $\to$ `0.05` | Decay over 50%–80% of episodes | More exploration; lower training return until decayed | **Tune first** |
| `Q_init` | Initial table values | `0.0` | `0.0` (or optimistic $> 0$) | Optimistic init encourages visiting untried $(s, a)$ | Low |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Greedy ($\epsilon=0$) episodic return and success rate over 100 evaluation episodes.
- **Diagnostic Checks:** Track rolling TD error $|\delta|$ and fraction of states visited; if policy never reaches goal, $\epsilon$ decayed too fast.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Maximization bias | Q-values systematically overestimate true return | $\max_{a'} Q(s', a')$ picks noisy positive errors | Use Double Q-Learning (two tables $Q_A, Q_B$) |
| Fast $\epsilon$ decay | Agent stuck in suboptimal local loop | $\epsilon \to 0$ before discovering sparse goal | Decay $\epsilon$ linearly/exponentially over 70%+ of budget |
| Curse of dimensionality | Out of memory or unvisited states | Binning 6+ continuous variables into a table | Switch to function approximation ([`02-dqn.md`](./02-dqn.md)) |
| Stochastic env with large $\alpha$ | Q-values oscillate endlessly | $\alpha = 0.5$ overwrites previous samples | Lower $\alpha \le 0.1$ or decay $\alpha$ |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Q-Learning (Off-Policy) | SARSA (On-Policy) | DQN (Neural) |
| :--- | :--- | :--- | :--- |
| **Update Target** | $\max_{a'} Q(s', a')$ | $Q(s', a')$ (actual next action) | $\max_{a'} Q_{\text{target}}(s', a')$ |
| **Behavior Around Cliffs** | Learns optimal risky edge path | Learns safer path accounting for $\epsilon$ | Same off-policy bias |
| **State Space** | Small discrete only | Small discrete only | **Continuous / high-dim** |
| **Stability** | Guaranteed (tabular) | Guaranteed (tabular) | Needs replay + target net |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why is Q-Learning called "off-policy" while SARSA is "on-policy"?</summary>

- **Concise Answer:** Q-Learning updates toward the greedy target policy $\max_{a'} Q(s', a')$ even when the behavior policy selects exploratory random actions ($\epsilon$-greedy). SARSA updates toward $Q(s', a')$ using the actual action $a'$ chosen by the current behavior policy.
- **Common Trap:** Thinking "off-policy" means training without interacting with an environment (that is *offline* RL).
</details>

<details>
<summary>2. [Basic] Write the Bellman optimality equation for $Q^*(s, a)$.</summary>

- **Concise Answer:** $Q^*(s, a) = \mathbb{E}_{s', r}\!\left[r + \gamma \max_{a'} Q^*(s', a') \mid s, a\right]$.
- **Common Trap:** Confusing $V^*(s) = \max_a Q^*(s, a)$ with $Q^*(s, a)$.
</details>

<details>
<summary>3. [Intermediate] What is maximization bias in Q-Learning, and how does Double Q-Learning fix it?</summary>

- **Concise Answer:** Because $\mathbb{E}[\max_a X_a] \ge \max_a \mathbb{E}[X_a]$ (Jensen's inequality), taking $\max_{a'} Q(s', a')$ over noisy estimates systematically overestimates values. Double Q-Learning decouples action selection and evaluation using two tables: $r + \gamma Q_B(s', \arg\max_{a'} Q_A(s', a'))$.
- **Common Trap:** Thinking a smaller learning rate eliminates maximization bias—it reduces variance but the positive bias remains.
</details>

<details>
<summary>4. [Intermediate] In CliffWalking, why does SARSA outperform Q-Learning during training while Q-Learning finds the shorter path?</summary>

- **Concise Answer:** Q-Learning learns the optimal path right along the cliff edge because it assumes greedy behavior at evaluation; during training, $\epsilon$-greedy random actions occasionally step off the cliff. SARSA accounts for its own $\epsilon$ exploration and learns a safer path away from the cliff.
- **Common Trap:** Conflating online training return (where SARSA wins) with greedy evaluation return (where Q-Learning wins).
</details>

<details>
<summary>5. [Advanced] Under what conditions is tabular Q-Learning guaranteed to converge to $Q^*$?</summary>

- **Concise Answer:** All $(s, a)$ pairs must be visited infinitely often, and the step sizes $\alpha_t(s, a)$ must satisfy the Robbins-Monro conditions: $\sum_t \alpha_t = \infty$ and $\sum_t \alpha_t^2 < \infty$ (e.g., $\alpha_t = 1/t$).
- **Common Trap:** Using a constant $\alpha = 0.1$ and expecting exact convergence in a stochastic MDP (constant $\alpha$ converges to a neighborhood of $Q^*$).
</details>

---

## 11. Further Reading
- [Sutton & Barto, *Reinforcement Learning: An Introduction* (Ch. 6: TD Learning)](http://incompleteideas.net/book/the-book-2nd.html)

---

**Navigation:** [Prev: 00 — Environments and Gymnasium](./00-environments-and-gymnasium.md) | [Module Index](./README.md) | [Next: 02 — Deep Q-Network (DQN)](./02-dqn.md)

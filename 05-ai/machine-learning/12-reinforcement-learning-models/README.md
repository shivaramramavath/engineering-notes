# Module 12: Reinforcement Learning Models

> Foundations and core algorithms of sequential decision-making—from Gymnasium MDP interfaces and tabular Q-Learning to DQN, PPO, and rigorous policy evaluation.

---

## Module Map

| # | Note | Core Algorithm / Topic | Verification Status |
| :--- | :--- | :--- | :--- |
| 00 | [Environments and Gymnasium](./00-environments-and-gymnasium.md) | MDP loop (`reset`, `step`, `terminated`, `truncated`), spaces | `unverified: gymnasium 1.4.0 not installed locally` |
| 01 | [Tabular Q-Learning](./01-q-learning.md) | Bellman optimality, TD(0) Q-table update, $\epsilon$-greedy | Complete (algorithmic math + NumPy/Python) |
| 02 | [Deep Q-Network (DQN)](./02-dqn.md) | Experience replay, target network, Huber loss | Complete (PyTorch `2.14.1+cpu` / RL theory) |
| 03 | [Policy Gradient and PPO](./03-policy-gradient-and-ppo.md) | REINFORCE, GAE, PPO clipped surrogate objective | `unverified: stable-baselines3 2.10.0 not installed locally` |
| 04 | [Evaluating and Saving Policies](./04-evaluating-and-saving-policies.md) | Deterministic eval rollouts, reward variance, seed sensitivity | Complete (`PyTorch 2.14.1+cpu` / `SB3` unverified locally) |

---

## How to Read This Module

- **MDP Contract First:** Start with [`00-environments-and-gymnasium.md`](./00-environments-and-gymnasium.md) to understand `terminated` vs. `truncated`, observation/action spaces, and reward shaping risks.
- **Value-Based vs. Policy-Gradient:** Read [`01-q-learning.md`](./01-q-learning.md) $\to$ [`02-dqn.md`](./02-dqn.md) for discrete-action value methods, then [`03-policy-gradient-and-ppo.md`](./03-policy-gradient-and-ppo.md) for continuous/high-dimensional actor-critic methods.
- **Rigorous Evaluation:** RL has notorious seed variance; always follow [`04-evaluating-and-saving-policies.md`](./04-evaluating-and-saving-policies.md) before claiming a policy works.

---

**Navigation:** [Prev: 05 — Transfer Learning Instructions](../11-neural-network-models/05-transfer-learning-instructions.md) | [Track Index](../README.md) | [Next: 00 — Environments and Gymnasium](./00-environments-and-gymnasium.md)

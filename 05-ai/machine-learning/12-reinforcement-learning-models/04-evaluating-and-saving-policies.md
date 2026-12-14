# Evaluating and Saving Policies (Model Card)

> Rigorous protocol for evaluating RL policies (deterministic rollouts, multi-seed IQR/mean reporting, reward variance diagnostics) and safely persisting policy weights + normalization statistics.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reinforcement Learning — Evaluation & Persistence |
| **Level** | Intermediate |
| **Prerequisites** | [`00-environments-and-gymnasium.md`](./00-environments-and-gymnasium.md), [`03-policy-gradient-and-ppo.md`](./03-policy-gradient-and-ppo.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete (`PyTorch 2.14.1+cpu` `state_dict` verified; `SB3`/`Gymnasium` snippets `unverified` locally) |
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
- **Core Idea:** Unlike supervised learning where a fixed test set gives deterministic metrics, RL training is highly sensitive to random seeds (environment resets, weight init, exploration noise) and online training returns include exploratory noise ($\epsilon$-greedy or stochastic sampling). Reliable RL evaluation requires:
  1. **Separate Deterministic Evaluation:** Run $M \ge 10\text{–}30$ episodes with `deterministic=True` (or $\epsilon = 0$) on a **separate** seeded `eval_env` without training wrappers that mutate state (freeze `VecNormalize.training = False`).
  2. **Multi-Seed Reporting:** Train across $S \ge 3\text{–}5$ independent seeds and report **mean $\pm$ std** or **Interquartile Mean (IQM)** + 95% stratified bootstrap CIs (Agarwal et al.).
  3. **Atomic Artifact Saving:** Save both policy weights (`state_dict` / `.zip`) and any observation normalization stats (`running_mean`, `running_var`).
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    T["Train across S >= 3 Seeds"] --> C["Periodic Deterministic Eval (M >= 10 Episodes)"]
    C --> B["Save Best Checkpoint + Obs Normalizer Stats"]
    B --> R["Aggregate Across Seeds: Mean, Std, IQM"]
```

- **Hand-Worked Numeric Example (Seed Sensitivity & IQM):** Suppose 4 training seeds produce final deterministic mean returns $[195, 200, 198, 45]$ (seed 4 suffered policy collapse):
  1. **Mean $\pm$ Std:** $\bar{x} = \frac{195+200+198+45}{4} = 159.5$, sample std $s = 76.3$ — heavily skewed by the single collapsed seed.
  2. **IQM (middle 50% after sorting $[45, 195, 198, 200]$):** Drops the bottom 25% ($45$) and top 25% ($200$), averaging $[195, 198] \implies \text{IQM} = 196.5$, while still flagging the $1/4$ collapse rate separately!
- **Complexity:** Evaluation cost $O(M \cdot H_{\text{ep}})$ steps per checkpoint; negligible compared to training.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Comparing two RL algorithms, reward functions, or hyperparameter configs—never compare single-seed curves.
  - Exporting a trained policy for production inference or reproducibility audits.
- **Avoid When:**
  - Using evaluation episodes to tune hyperparameters repeatedly on the exact same small seed set — keep a held-out evaluation seed set for final reporting.

---

## 3. Data It Needs (Inputs & Preprocessing)

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Policy evaluation, checkpoint selection, model serialization | `evaluate_policy` / `torch.save` |
| **Feature Types** | Episodic returns `(S, M)` array + observation normalizer stats | `NumPy` |
| **Min Data Size + Reason** | $\ge 3\text{–}5$ training seeds $\times$ $\ge 10\text{–}30$ eval episodes to bound variance | Multi-seed harness |
| **Scaling** | **Freeze** observation normalizer (`training=False`, `norm_reward=False`) during eval | `VecNormalize` |
| **Native NaN** | Not valid — `NaN` returns indicate environment/policy numerical failure | Assert finite |
| **Native Categoricals** | Discrete actions evaluated via `argmax` (`deterministic=True`) | `deterministic=True` |
| **Outlier Sensitivity** | High — a single failed/collapsed seed skews raw mean; report IQM + min/max | IQM / median |
| **Class Imbalance Sensitivity** | Rare failure modes (1% crash rate) need $M \ge 100$ episodes to measure accurately | Large $M$ for safety |
| **Multicollinearity Sensitivity** | Not applicable | — |
| **High-Dim Behavior** | Save `state_dict()` (not pickled whole `nn.Module` objects) for version portability | `torch.save(model.state_dict())` |
| **Needs Labels** | Uses true unshaped task reward (never shaped training reward) | Raw task metric |
| **Toolkit Recipe Name** | `torch.save(policy.state_dict(), path)` + `deterministic=True` eval | `PyTorch 2.14.1` |
| **Common Data Mistakes** | Evaluating with `norm_reward=True`; reporting the single best seed ("cherry-picking"); forgetting to save `VecNormalize` stats alongside weights | Freeze stats + multi-seed |

---

## 4. How to Use It (Toolkit Call)
1. Save PyTorch policy weights with `torch.save(policy.state_dict(), "policy.pt")` (or `model.save(...)` + `vec_env.save(...)` in SB3).
2. Run deterministic evaluation episodes (`model.eval()` + `torch.no_grad()`) on a separate `eval_env` with fixed eval seeds and unshaped rewards.
3. Aggregate episodic returns across $\ge 3$ training seeds (report Mean, Std, and IQM).

```python
torch.save({"policy": policy.state_dict(), "obs_mean": obs_mean, "obs_std": obs_std}, "policy_ckpt.pt")
# SB3 (unverified locally): mean_r, std_r = evaluate_policy(model, eval_env, n_eval_episodes=20, deterministic=True)
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Evaluation Report:** `mean_reward`, `std_reward`, `IQM`, `min`/`max` return, and mean episode length across seeds.
- **Deployment Artifact:** Portable `state_dict` checkpoint bundled with preprocessing/normalization statistics (`obs_mean`, `obs_std`) and environment version metadata.

---

## 6. Key Hyperparameters

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `n_eval_episodes` | Episodes per evaluation checkpoint | `10` | `10` to `50` (`100+` for rare failures) | Tighter return estimate; slower eval | **Tune first** |
| `n_seeds` | Independent training runs per config | — | `3` to `10` | Reliable statistical comparison across algorithms | **Tune first** |
| `deterministic` | Pick mode/mean action vs. sample | `True` | `True` (usually), `False` (rock-paper-scissors) | Removes exploration noise at eval | **Set first** |
| `eval_freq` | Training steps between eval checkpoints | — | `1%`–`5%` of `total_timesteps` | Finer best-checkpoint selection; higher eval overhead | Medium |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Mean $\pm$ Std and IQM of **unshaped** episodic return; success rate (binary goal reached).
- **Diagnostic Checks:** Plot all individual seed curves (faint lines) behind the mean/IQM curve so collapsed seeds are never hidden.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Cherry-picking best seed | Paper/notebook result cannot be reproduced | High RL variance; reporting max of 5 seeds | Report all seeds + IQM |
| Evaluating on shaped reward | High eval score while failing actual task | `eval_env` includes training reward-shaping bonuses | Evaluate on raw sparse/business metric |
| Missing `VecNormalize` stats | Loaded policy acts randomly in production | Saved weights without `obs_mean` / `obs_std` | Bundle normalizer stats in checkpoint |
| `torch.save(model)` pickling | `AttributeError` after refactoring class path | Pickling full Python object instead of `state_dict` | Always save `model.state_dict()` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Deterministic Multi-Seed Eval | Single-Seed Training Curve | Online Rollout Mean |
| :--- | :--- | :--- | :--- |
| **Includes Exploration Noise** | No (`deterministic=True`) | Yes | Yes |
| **Detects Seed Collapse** | **Yes** | No | No |
| **Valid for Algorithm Comparison** | **Yes** | No (statistically invalid) | No |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why should you evaluate an RL policy with <code>deterministic=True</code> instead of reading the training reward curve?</summary>

- **Concise Answer:** During training, the agent intentionally injects exploration noise ($\epsilon$-greedy or sampling from a stochastic Gaussian/Categorical policy), which depresses returns and mixes in shaped rewards. Deterministic evaluation disables exploration noise and measures true deployed policy performance on unshaped rewards.
- **Common Trap:** Using `deterministic=True` in zero-sum imperfect-information games (like Poker or Rock-Paper-Scissors), where an optimal Nash equilibrium policy must be stochastic.
</details>

<details>
<summary>2. [Basic] Why is a single random seed insufficient to claim one RL algorithm beats another?</summary>

- **Concise Answer:** Deep RL has high variance from weight initialization, initial environment states, and early exploration luck—two seeds of the *same* algorithm can differ by 2x in final return. At least 3–5 seeds (or 10+ for benchmarks) are needed to separate real algorithmic gains from noise.
- **Common Trap:** Tuning hyperparameters on 1 seed and reporting that same seed's curve.
</details>

<details>
<summary>3. [Intermediate] What is Interquartile Mean (IQM) and why is it preferred in RL benchmarks?</summary>

- **Concise Answer:** IQM discards the bottom 25% and top 25% of seed/episode scores and averages the middle 50%. It is robust to single-seed catastrophic failures (unlike the raw mean) while remaining more statistically efficient than the median.
- **Common Trap:** Using IQM to hide a 40% seed failure rate—always report failure/collapse rate alongside IQM.
</details>

<details>
<summary>4. [Intermediate] What must be saved alongside a trained PPO policy's weights if <code>VecNormalize</code> was used?</summary>

- **Concise Answer:** You must save the running observation mean and variance (`obs_rms.mean`, `obs_rms.var`, `clip_obs`) and load them at inference with `training=False` and `norm_reward=False`. Without them, raw observations are completely out of distribution for the policy network.
- **Common Trap:** Leaving `training=True` on `VecNormalize` during evaluation, which leaks evaluation observations into the running statistics.
</details>

<details>
<summary>5. [Advanced] Why does saving <code>model.state_dict()</code> beat <code>torch.save(model)</code> for long-term policy persistence?</summary>

- **Concise Answer:** `torch.save(model)` uses Python `pickle` to serialize the entire class definition and module path, breaking whenever files are moved or refactored. `state_dict()` saves only a plain dictionary of parameter tensors, which loads cleanly into any matching architecture.
- **Common Trap:** Calling `torch.load(..., weights_only=False)` on untrusted checkpoints, which exposes arbitrary code execution via pickle.
</details>

---

## 11. Further Reading
- [Agarwal et al. (2021), *Deep Reinforcement Learning at the Edge of the Statistical Precipice*](https://arxiv.org/abs/2108.13264)
- [Stable-Baselines3 Evaluation Helper](https://stable-baselines3.readthedocs.io/en/master/common/evaluation.html)

---

**Navigation:** [Prev: 03 — Policy Gradient and PPO](./03-policy-gradient-and-ppo.md) | [Module Index](./README.md) | [Next: Module 13 — Postprocessing Toolkit](../13-postprocessing-toolkit/README.md)

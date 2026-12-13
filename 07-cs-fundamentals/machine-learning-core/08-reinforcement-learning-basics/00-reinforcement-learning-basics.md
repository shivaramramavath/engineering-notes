# Reinforcement Learning Basics

> **Summary:** Reinforcement Learning (RL) trains an agent to make sequential decisions in an environment to maximise expected cumulative discounted reward through trial-and-error interaction.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [00-foundations](../00-foundations/README.md), [05-optimisation](../05-optimisation/README.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 25–35 min |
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

**Reinforcement Learning (RL)** is a learning paradigm in which an **agent** interacts with an **environment** over discrete time steps $t = 0, 1, 2, \dots$. At each step, the agent observes a state $S_t$, selects an action $A_t$ according to a **policy** $\pi(a \mid s)$, receives a scalar **reward** $R_{t+1}$, and transitions to a next state $S_{t+1}$.

Unlike supervised learning (where a dataset provides explicit input–label pairs $(x_i, y_i)$) or unsupervised learning (which discovers structure in unlabelled data), RL learns from **evaluative, delayed feedback** rather than instructive labels. The objective is to find an optimal policy $\pi^*$ that maximises the expected **discounted return**:

$$G_t = R_{t+1} + \gamma R_{t+2} + \gamma^2 R_{t+3} + \dots = \sum_{k=0}^{\infty} \gamma^k R_{t+k+1}, \quad \gamma \in [0, 1)$$

---

## 2. Why It Exists

Many real-world problems cannot be framed as single-shot input-to-label predictions because:
1. **Sequential Dependence:** Today's action changes tomorrow's state and available options (e.g., chess moves, inventory replenishment, autonomous driving).
2. **Delayed Credit Assignment:** A reward may arrive dozens of steps after the critical decision (e.g., winning a game or retaining a user months after a recommendation).
3. **Unknown Optimal Labels:** In robotics, game playing, or resource scheduling, no human-labelled "ground-truth action" exists for every possible state—the agent must discover effective strategies via exploration.

---

## 3. Intuition & Analogy

Think of training a dog with treats:
- You do not mathematically specify the joint angles for "sit" (supervised label); instead, when the dog happens to sit, you give a treat (**reward**).
- Over repeated trials, the dog learns which behaviours in which contexts (**policy**) lead to more treats (**value**).
- **Exploration vs. Exploitation** is like choosing a restaurant in a new city: **exploiting** means going back to the best place you have tried so far; **exploring** means trying an unknown restaurant that might be even better—or terrible.

---

## 4. How It Works

### The MDP Interaction Loop

```mermaid
flowchart LR
    Agent["Agent (Policy pi(a|s))"] -->|"Action A_t"| Env["Environment (Transition P, Reward R)"]
    Env -->|"Next State S_{t+1} & Reward R_{t+1}"| Agent
```

A **Markov Decision Process (MDP)** is defined by the 5-tuple $(S, A, P, R, \gamma)$:
- $S$: Set of states (satisfying the **Markov property**: $P(S_{t+1} \mid S_t, A_t) = P(S_{t+1} \mid S_0, A_0, \dots, S_t, A_t)$).
- $A$: Set of actions.
- $P(s' \mid s, a)$: Transition probability to state $s'$ given state $s$ and action $a$.
- $R(s, a, s')$: Expected immediate reward.
- $\gamma \in [0, 1)$: Discount factor weighting future rewards vs. immediate rewards.

### Value Functions & Bellman Equations

1. **State-Value Function $V^\pi(s)$:** Expected return starting from state $s$ and following policy $\pi$:
   $$V^\pi(s) = \mathbb{E}_\pi [G_t \mid S_t = s]$$
2. **Action-Value Function $Q^\pi(s, a)$:** Expected return starting from state $s$, taking action $a$, and thereafter following $\pi$:
   $$Q^\pi(s, a) = \mathbb{E}_\pi [G_t \mid S_t = s, A_t = a]$$
3. **Bellman Expectation Equation:** Decomposes value into immediate reward plus discounted value of the successor state:
   $$V^\pi(s) = \sum_{a \in A} \pi(a \mid s) \sum_{s' \in S} P(s' \mid s, a) \left[ R(s, a, s') + \gamma V^\pi(s') \right]$$
4. **Bellman Optimality Equation:** The optimal value $Q^*(s, a)$ satisfies:
   $$Q^*(s, a) = \sum_{s' \in S} P(s' \mid s, a) \left[ R(s, a, s') + \gamma \max_{a'} Q^*(s', a') \right]$$

### Value-Based vs. Policy-Based Learning

- **Temporal Difference (TD) / Q-Learning (Off-Policy):** Updates $Q(s, a)$ toward a bootstrapped target using $\max_{a'} Q(s', a')$ without needing the transition model $P$:
  $$Q(S_t, A_t) \leftarrow Q(S_t, A_t) + \alpha \left[ R_{t+1} + \gamma \max_{a'} Q(S_{t+1}, a') - Q(S_t, A_t) \right]$$
- **SARSA (On-Policy):** Uses the actual next action $A_{t+1}$ chosen by the current policy instead of $\max_{a'}$:
  $$Q(S_t, A_t) \leftarrow Q(S_t, A_t) + \alpha \left[ R_{t+1} + \gamma Q(S_{t+1}, A_{t+1}) - Q(S_t, A_t) \right]$$
- **Policy Gradient (REINFORCE / Actor-Critic / PPO):** Directly parameterises $\pi_\theta(a \mid s)$ and ascends the expected return gradient:
  $$\nabla_\theta J(\theta) = \mathbb{E}_{\pi_\theta} \left[ \nabla_\theta \log \pi_\theta(A_t \mid S_t) \, \hat{A}_t \right]$$
  where $\hat{A}_t = Q(S_t, A_t) - V(S_t)$ is the **advantage** (how much better action $A_t$ is than the average action in state $S_t$). **PPO (Proximal Policy Optimization)** clips the policy ratio $r_t(\theta) = \frac{\pi_\theta(a_t \mid s_t)}{\pi_{\theta_{\text{old}}}(a_t \mid s_t)}$ to prevent destructively large policy updates.

### Exploration vs. Exploitation Strategies
- **$\epsilon$-greedy:** With probability $1 - \epsilon$, take $\arg\max_a Q(s, a)$; with probability $\epsilon$, pick a random action. Often $\epsilon$ decays over time.
- **UCB1 (Upper Confidence Bound):** Pick the action maximising $Q(a) + c \sqrt{\frac{\ln t}{N(a)}}$, adding an uncertainty bonus to rarely tried actions.
- **Thompson Sampling:** Maintain a posterior distribution over each action's reward; sample from each posterior and pick the highest sample.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Markov Property** | Future state depends only on the current state and action, not on the prior history. |
| **Discount Factor ($\gamma$)** | Scalar in $[0, 1)$ that trades off immediate vs. future rewards and ensures finite sums in continuing tasks. |
| **Policy ($\pi$)** | Mapping from states to actions (deterministic $a = \pi(s)$ or stochastic $\pi(a \mid s)$). |
| **Return ($G_t$)** | Total discounted reward accumulated from time step $t$ onward. |
| **TD Error ($\delta_t$)** | Difference between the bootstrapped target $R_{t+1} + \gamma V(S_{t+1})$ and current estimate $V(S_t)$. |
| **On-Policy vs. Off-Policy** | On-policy evaluates/improves the same policy generating data (SARSA, PPO); off-policy learns the optimal policy from data generated by a different behaviour policy (Q-Learning, DQN). |
| **Model-Free vs. Model-Based** | Model-free learns directly from experience without learning $P(s'\mid s,a)$; model-based learns or uses a transition model to plan. |
| **Advantage ($A(s, a)$)** | $Q(s, a) - V(s)$; measures how much better a specific action is compared to the policy's baseline in state $s$. |

---

## 6. Worked Example / Numerical

### Part A: Discounted Return
Suppose an agent receives rewards $R_1 = -1$, $R_2 = -1$, $R_3 = +10$ before reaching a terminal state, with discount factor $\gamma = 0.9$.

$$G_0 = R_1 + \gamma R_2 + \gamma^2 R_3 = -1 + (0.9)(-1) + (0.9)^2(10) = -1 - 0.9 + 8.1 = 6.20$$

### Part B: One Step of Q-Learning
Suppose at step $t$:
- Current state $S_0$, action $A_0 = \text{Right}$, immediate reward $R_1 = -1$, next state $S_1$.
- Current Q-table values: $Q(S_0, \text{Right}) = 0.0$, $Q(S_1, \text{Goal}) = 8.0$, $Q(S_1, \text{Back}) = 2.0$.
- Learning rate $\alpha = 0.5$, discount factor $\gamma = 0.9$.

Step-by-step update:
1. Best estimated future value from $S_1$: $\max_{a'} Q(S_1, a') = \max(8.0, 2.0) = 8.0$.
2. TD target: $R_1 + \gamma \max_{a'} Q(S_1, a') = -1 + 0.9 \times 8.0 = 6.20$.
3. TD error: $\delta_0 = 6.20 - Q(S_0, \text{Right}) = 6.20 - 0.0 = 6.20$.
4. Updated Q-value:
   $$Q(S_0, \text{Right}) \leftarrow 0.0 + 0.5 \times 6.20 = 3.10$$

---

## 7. Advantages, Disadvantages & Trade-Offs

| Aspect | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Supervision** | No ground-truth action labels needed; discovers novel strategies. | Reward design is notoriously brittle (**reward hacking**). |
| **Sample Efficiency** | Model-based RL and off-policy replay buffers reuse past transitions. | Model-free RL (especially policy gradients) often needs millions of interactions. |
| **Stability** | Tabular Q-learning converges under mild exploration conditions. | Combining deep neural nets + bootstrapping + off-policy learning (**deadly triad**) can diverge without target networks and replay buffers. |
| **Action Spaces** | Policy gradients handle continuous and high-dimensional action spaces naturally. | Standard Q-learning requires $\max_a Q(s, a)$, which is intractable in continuous action spaces without actor-critic approximations. |

---

## 8. Comparison Table

| Method | Family | Policy Type | Action Space | Key Characteristics |
| :--- | :--- | :--- | :--- | :--- |
| **Q-Learning** | Value-based (TD) | Off-policy | Discrete | Updates toward $\max_{a'} Q(s', a')$; learns optimal $Q^*$ even under $\epsilon$-greedy exploration. |
| **SARSA** | Value-based (TD) | On-policy | Discrete | Updates toward $Q(s', a')$ using actual next action; safer near cliffs/hazards during exploration. |
| **DQN** | Deep Value-based | Off-policy | Discrete | Uses CNN/MLP for $Q_\theta(s, a)$, experience replay, and a frozen target network to stabilise training. |
| **REINFORCE** | Policy Gradient | On-policy | Discrete / Continuous | Monte Carlo policy gradient; unbiased but high variance; needs full episode return $G_t$. |
| **PPO** | Actor-Critic | On-policy | Discrete / Continuous | Clipped surrogate objective + learned baseline $V(s)$; stable, widely used in robotics and RLHF. |

---

## 9. Real-World Usage

- **LLM Alignment (RLHF):** Fine-tuning language models with PPO (or preference methods like DPO) using a learned reward model from human preference comparisons.
- **Recommender Systems & Ads:** Contextual bandits (a 1-step MDP) and RL optimise long-term user engagement, balancing showing known popular items (exploit) vs. new items (explore).
- **Robotics & Control:** Sim-to-real locomotion, warehouse robot routing, and data-centre cooling optimisation.
- **Games & Combinatorial Search:** AlphaZero (MCTS + policy/value networks), chip floorplanning, and compiler pass ordering.

---

## 10. Common Misconceptions

1. **"Q-Learning requires knowing the environment transition probabilities $P(s' \mid s, a)$."**
   - *Reality:* Q-Learning is **model-free**; it estimates $Q^*(s, a)$ directly from sampled transitions $(s, a, r, s')$.
2. **"Setting $\gamma = 0$ is always bad, and $\gamma = 1$ is always better."**
   - *Reality:* $\gamma = 0$ makes the agent myopic (maximising only immediate reward), whereas $\gamma = 1$ in non-terminating tasks causes returns to diverge to infinity.
3. **"Higher reward always means the agent learned the intended behaviour."**
   - *Reality:* Agents frequently exploit **reward hacking** (e.g., circling a checkpoint forever in a racing game rather than finishing the race).
4. **"Contextual bandits and full RL are identical."**
   - *Reality:* In a contextual bandit, actions do not affect future states ($s_{t+1}$ is independent of $a_t$), so there is no delayed credit assignment across steps.

---

## 11. Quick Revision

- **MDP 5-tuple:** $(S, A, P, R, \gamma)$ where the next state depends only on the current state and action.
- **Bellman Equations:** Express the value of a state recursively as immediate reward plus discounted value of the next state.
- **Exploration vs. Exploitation:** $\epsilon$-greedy (random noise), UCB1 (optimism under uncertainty), Thompson Sampling (posterior sampling).
- **Q-Learning vs. SARSA:** Q-Learning is off-policy ($\max_{a'}$); SARSA is on-policy (actual $a'$).
- **Policy Gradients & PPO:** Optimise $\pi_\theta(a \mid s)$ directly, handle continuous actions, reduce variance with an advantage baseline, and clip updates for stability.
- **1-Minute Spoken Interview Answer:** "Reinforcement Learning trains an agent to maximise expected cumulative discounted reward in a Markov Decision Process by interacting with an environment. Unlike supervised learning, feedback is evaluative and often delayed. Methods fall into two main camps: value-based approaches like Q-Learning and DQN, which estimate action values $Q(s, a)$ via the Bellman equation and pick the highest-value action, and policy-based or actor-critic methods like PPO, which directly optimise a parameterised policy using an advantage baseline. A core challenge is balancing exploration—trying new actions to discover better rewards—with exploitation—picking the best known action, typically handled via $\epsilon$-greedy, UCB, or Thompson Sampling."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] How does Reinforcement Learning differ from Supervised and Unsupervised Learning?</summary>

- **Concise Answer (2–5 sentences):** Supervised learning maps inputs to known ground-truth labels, and unsupervised learning finds structure in unlabelled data. RL learns sequential decision-making from scalar reward signals obtained by interacting with an environment, where actions affect future states and feedback may be delayed.
- **Go Deeper:** In supervised learning, samples are typically assumed i.i.d. (independent and identically distributed). In RL, the agent's own policy generates the data distribution, violating the i.i.d. assumption and creating non-stationary targets.
- **Likely Follow-Up:** *Can you turn an RL problem into supervised learning?* Yes, via Imitation Learning (Behavioural Cloning) if expert demonstrations exist, though it suffers from compounding errors on unseen states.
- **Common Trap:** Saying RL has "no labels, so it is unsupervised learning"—RL has evaluative reward signals, which is a distinct third paradigm.
</details>

<details>
<summary>2. [Basic] What is the Markov property, and why is it central to MDPs?</summary>

- **Concise Answer (2–5 sentences):** The Markov property states that the future state and reward depend only on the current state and action, not on the entire history of past states and actions. It allows value functions and optimal policies to be defined solely over the current state $S_t$, making computation tractable.
- **Go Deeper:** Formally, $P(S_{t+1}=s', R_{t+1}=r \mid S_t, A_t) = P(S_{t+1}=s', R_{t+1}=r \mid S_0, A_0, \dots, S_t, A_t)$. If a raw observation is non-Markovian (e.g., a single video frame without velocity), practitioners stack recent frames or use an RNN to restore an approximately Markovian state.
- **Likely Follow-Up:** *What happens if the state is only partially observable?* The problem becomes a POMDP (Partially Observable MDP), requiring memory or belief-state tracking.
- **Common Trap:** Confusing the Markov property with "history doesn't matter at all"—history matters only insofar as its relevant information is summarised in the current state.
</details>

<details>
<summary>3. [Basic] Why do we use a discount factor $\gamma \in [0, 1)$?</summary>

- **Concise Answer (2–5 sentences):** The discount factor $\gamma$ weights immediate rewards more heavily than distant future rewards and mathematically guarantees that infinite-horizon returns $G_t$ converge to a finite sum. It also models uncertainty about the future and prevents agents from procrastinating indefinitely.
- **Go Deeper:** Since $|R_t| \le R_{\max}$, the infinite sum is bounded by $\frac{R_{\max}}{1 - \gamma}$ whenever $\gamma < 1$. Setting $\gamma = 0$ creates a purely myopic agent; $\gamma \to 1$ makes the agent far-sighted.
- **Likely Follow-Up:** *When can $\gamma = 1$ be used safely?* In episodic tasks that are guaranteed to terminate in finite steps.
- **Common Trap:** Claiming $\gamma$ is the learning rate—$\alpha$ is the learning rate, while $\gamma$ is the reward discount factor.
</details>

<details>
<summary>4. [Intermediate] Explain the difference between Q-Learning and SARSA.</summary>

- **Concise Answer (2–5 sentences):** Both are model-free temporal-difference algorithms, but Q-Learning is off-policy while SARSA is on-policy. Q-Learning updates $Q(s, a)$ toward $\max_{a'} Q(s', a')$ (assuming greedy optimal play from $s'$), whereas SARSA updates toward $Q(s', a')$ using the actual next action $a'$ selected by the current exploration policy.
- **Go Deeper:** In the classic Cliff Walking problem, SARSA learns a safer path away from the cliff edge because its updates account for the risk of $\epsilon$-greedy random steps falling off the cliff. Q-Learning learns the optimal shortest path right along the cliff edge, even if it occasionally falls during training.
- **Likely Follow-Up:** *Which converges faster in practice?* Q-Learning often learns the optimal greedy policy faster, but SARSA achieves higher online reward during training when exploration is costly.
- **Common Trap:** Thinking Q-Learning cannot learn while exploring randomly—because it is off-policy, it can learn $Q^*$ from exploratory data as long as all state-action pairs are visited sufficiently.
</details>

<details>
<summary>5. [Intermediate] Compare $\epsilon$-greedy, UCB1, and Thompson Sampling for exploration vs. exploitation.</summary>

- **Concise Answer (2–5 sentences):** $\epsilon$-greedy explores uniformly at random with probability $\epsilon$, which wastes exploration on clearly poor actions. UCB1 adds a deterministic uncertainty bonus inversely proportional to an action's pull count, while Thompson Sampling samples from each action's posterior reward distribution and picks the highest sample.
- **Go Deeper:** UCB1 achieves logarithmic regret $O(\ln T)$ in multi-armed bandits without tuning an $\epsilon$ decay schedule. Thompson Sampling naturally scales to complex models and often outperforms UCB empirically because it randomises proportionally to the probability of being optimal.
- **Likely Follow-Up:** *When would you still use $\epsilon$-greedy?* In deep RL (like DQN) where maintaining exact uncertainty posteriors over millions of parameters is expensive.
- **Common Trap:** Leaving $\epsilon$ fixed at a large value forever, which prevents the agent from ever fully exploiting what it learned.
</details>

<details>
<summary>6. [Intermediate] What is the "Deadly Triad" in Reinforcement Learning, and how does DQN mitigate it?</summary>

- **Concise Answer (2–5 sentences):** The deadly triad is the combination of (1) function approximation (e.g., neural networks), (2) bootstrapping (TD updates using estimated next-state values), and (3) off-policy learning. Together, they can cause Q-values to diverge or oscillate uncontrollably.
- **Go Deeper:** DQN (Deep Q-Network) stabilises training using two key tricks: **Experience Replay** (storing transitions in a buffer and sampling mini-batches randomly to break temporal correlation) and a **Target Network** (computing TD targets with a slowly updated copy $\theta^-$ so the target does not shift on every gradient step).
- **Likely Follow-Up:** *What is overestimation bias in DQN, and how does Double DQN fix it?* Using $\max_{a'} Q(s', a')$ both selects and evaluates the action with the same noisy network, causing positive bias; Double DQN decouples selection (online network) from evaluation (target network).
- **Common Trap:** Blaming neural networks alone—the instability specifically arises from combining non-linear function approximation with bootstrapping and off-policy updates.
</details>

<details>
<summary>7. [Intermediate] Why do policy gradient methods use a baseline (advantage function)?</summary>

- **Concise Answer (2–5 sentences):** Vanilla REINFORCE has high variance because it weights log-probabilities by the raw return $G_t$, which can fluctuate widely across episodes. Subtracting a state-dependent baseline $V(s_t)$ yields the advantage $A_t = Q(s_t, a_t) - V(s_t)$, drastically reducing gradient variance without introducing bias.
- **Go Deeper:** Mathematically, $\mathbb{E}_{a \sim \pi_\theta}[\nabla_\theta \log \pi_\theta(a \mid s) \, b(s)] = b(s) \nabla_\theta \sum_a \pi_\theta(a \mid s) = b(s) \nabla_\theta(1) = 0$. Thus any state-only baseline preserves the exact expected gradient while centring updates around zero (pushing up above-average actions and pushing down below-average ones).
- **Likely Follow-Up:** *What is Actor-Critic?* An architecture where the "Actor" updates the policy $\pi_\theta$ and the "Critic" learns $V_\phi(s)$ to estimate the advantage.
- **Common Trap:** Thinking the baseline changes the optimal policy—it only reduces variance; the expected gradient remains unbiased.
</details>

<details>
<summary>8. [Advanced] How does PPO stabilise policy gradient updates, and why is it used in RLHF?</summary>

- **Concise Answer (2–5 sentences):** PPO (Proximal Policy Optimization) constrains each policy update so the new policy $\pi_\theta$ does not drift too far from the old policy $\pi_{\theta_{\text{old}}}$, using a clipped surrogate objective on the probability ratio $r_t(\theta)$. In RLHF, this prevents the LLM from collapsing or exploiting the reward model ("reward hacking") while staying close to the pre-trained/SFT distribution.
- **Go Deeper:** PPO's objective takes $\min(r_t(\theta)\hat{A}_t, \text{clip}(r_t(\theta), 1-\epsilon, 1+\epsilon)\hat{A}_t)$, removing the incentive to move $r_t$ outside $[1-\epsilon, 1+\epsilon]$. RLHF also adds a KL-divergence penalty $\beta \, D_{\text{KL}}(\pi_\theta \parallel \pi_{\text{ref}})$ against the reference SFT model to preserve fluency and prevent reward over-optimisation.
- **Likely Follow-Up:** *What is DPO (Direct Preference Optimization) vs. PPO?* DPO eliminates the separate reward model and online RL sampling loop by optimising a closed-form classification-like loss directly on preference pairs.
- **Common Trap:** Thinking PPO requires a second-order Hessian like TRPO—PPO achieves similar trust-region stability with simple first-order clipped gradients.
</details>

---

## 13. Practice Problems with Solutions

### Problem 1: Bellman Value Computation
Consider a 2-state deterministic MDP with states $S_1, S_2$ and a single action per state:
- From $S_1$, the agent gets $R = +2$ and transitions to $S_2$.
- From $S_2$, the agent gets $R = +4$ and transitions back to $S_1$.
- Discount factor $\gamma = 0.5$.
Compute the exact values $V(S_1)$ and $V(S_2)$.

<details>
<summary>Solution</summary>

Write the Bellman equations:
1. $V(S_1) = 2 + 0.5 \, V(S_2)$
2. $V(S_2) = 4 + 0.5 \, V(S_1)$

Substitute (2) into (1):
$$V(S_1) = 2 + 0.5(4 + 0.5 \, V(S_1)) = 2 + 2 + 0.25 \, V(S_1) = 4 + 0.25 \, V(S_1)$$
$$0.75 \, V(S_1) = 4 \implies V(S_1) = \frac{16}{3} \approx 5.33$$
Then:
$$V(S_2) = 4 + 0.5 \times \frac{16}{3} = 4 + \frac{8}{3} = \frac{20}{3} \approx 6.67$$

</details>

### Problem 2: Contextual Bandit vs. Full RL Design
You are designing an e-commerce homepage banner selector. A user arrives with context $x$ (device, region, browsing history), you pick 1 of 5 banners, and observe whether they click ($r=1$) or not ($r=0$). Should you model this as a contextual bandit or a multi-step MDP? Why?

<details>
<summary>Solution</summary>

Model it as a **contextual bandit** (1-step MDP). The banner shown on a single visit has negligible effect on the next user's context, and the reward (click) is observed immediately. Using a contextual bandit (e.g., LinUCB or Thompson Sampling) avoids unnecessary variance from multi-step credit assignment and converges far faster than full RL. (If you instead wanted to optimise multi-session subscription retention over weeks, a multi-step MDP would be justified.)

</details>

---

## 14. Further Reading
- [Reinforcement Learning: An Introduction (Sutton & Barto, 2nd Ed.)](http://incompleteideas.net/book/the-book-2nd.html)
- [OpenAI Spinning Up in Deep RL](https://spinningup.openai.com/)
- [DeepMind x UCL Reinforcement Learning Lecture Series](https://www.deepmind.com/learning-resources/reinforcement-learning-lecture-series-2021)

---
**Navigation:** [Previous: —](./README.md) | [Module Index](./README.md) | [Next: —](./README.md)

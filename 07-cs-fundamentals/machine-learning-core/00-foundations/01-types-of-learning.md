# Types of Learning

> **Summary:** Machine learning paradigms are categorized by the nature of the feedback signal available during training: Supervised (labeled targets), Unsupervised (unlabeled structure), Semi-Supervised (few labels + many unlabeled), Self-Supervised (labels derived from the data itself), and Reinforcement Learning (rewards from environment interaction).

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Beginner |
| **Prerequisites** | [00-what-is-ml-and-ai-vs-ml-vs-dl.md](./00-what-is-ml-and-ai-vs-ml-vs-dl.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20 min |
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
Machine learning algorithms are grouped into five primary learning paradigms based on how they receive supervision:
1. **Supervised Learning:** Learns a mapping $f: X \to Y$ from paired inputs $x_i$ and ground-truth labels $y_i$ (split into **Classification** for discrete $y$ and **Regression** for continuous $y$).
2. **Unsupervised Learning:** Discovers hidden structure, clusters, density, or low-dimensional manifolds from unlabeled data $X$ alone.
3. **Semi-Supervised Learning:** Combines a small labeled dataset $D_L$ with a large unlabeled dataset $D_U$ to improve generalization.
4. **Self-Supervised Learning:** Generates pseudo-labels automatically from the input itself (e.g., masking a word and predicting it from surrounding context) to pre-train rich representations.
5. **Reinforcement Learning (RL):** An agent learns a policy $\pi(a \mid s)$ by interacting with an environment, taking actions, and maximizing cumulative delayed rewards.

## 2. Why It Exists
Human-labeled data is expensive and slow to obtain, while unlabeled data is abundant, and sequential decision-making problems (like robotics or game playing) don't have static "correct answer" labels for every step—they only have delayed outcomes. Different learning paradigms exist to extract signal from whatever feedback is available.

## 3. Intuition & Analogy
- **Supervised Learning:** Studying with an **answer key** (flashcards with questions and answers).
- **Unsupervised Learning:** Sorting a box of mixed LEGO bricks by shape and color **without instructions**.
- **Semi-Supervised Learning:** A teacher grades 10 essays, and you infer patterns across 1,000 ungraded essays.
- **Self-Supervised Learning:** **Fill-in-the-blank** practice where you cover one word in a book sentence and try to guess it from context.
- **Reinforcement Learning:** Training a dog with **treats**—trial and error, where good sequences of actions earn rewards later.

## 4. How It Works
```mermaid
flowchart TD
    ML[Machine Learning Paradigms] --> Sup[Supervised: X + Labels Y]
    ML --> Unsup[Unsupervised: X only]
    ML --> Semi[Semi-Supervised: Small Y + Large X]
    ML --> Self[Self-Supervised: Pretext Labels from X]
    ML --> RL[Reinforcement: State, Action, Reward]

    Sup --> Cls[Classification: Discrete Y]
    Sup --> Reg[Regression: Continuous Y]
    Unsup --> Clust[Clustering: k-Means, DBSCAN]
    Unsup --> Dim[Dim. Reduction: PCA, UMAP]
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Classification** | Supervised task predicting a discrete category (e.g., spam vs. ham, or digit 0–9). |
| **Regression** | Supervised task predicting a continuous numerical value (e.g., house price, temperature). |
| **Clustering** | Unsupervised task grouping similar data points together without predefined labels. |
| **Pretext Task** | A synthetic supervised task constructed from unlabeled data in self-supervised learning (e.g., next-token prediction). |
| **Policy ($\pi$)** | Mapping from states to actions in Reinforcement Learning. |
| **Delayed Reward** | Feedback in RL that arrives many steps after the action that caused it (credit assignment problem). |

## 6. Worked Example / Numerical
Suppose an e-commerce company has **100,000 user sessions**:
- **Supervised:** 5,000 sessions are labeled `purchased (1)` or `bounced (0)`. Training a classifier on $(X, Y)$ directly predicts purchase probability.
- **Unsupervised:** Running $k$-Means ($k=4$) on all 100,000 unlabeled session feature vectors discovers 4 behavioral segments (e.g., "window shoppers", "bargain hunters", "bulk buyers", "one-click regulars").
- **Semi-Supervised (Pseudo-Labeling):** Train an initial model on the 5,000 labeled sessions; predict on the 95,000 unlabeled ones; take predictions with confidence $> 0.95$ (say 30,000 sessions) as pseudo-labels and retrain on $5,000 + 30,000 = 35,000$ samples.
- **Reinforcement Learning:** A dynamic pricing agent adjusts discounts ($a_t$) given inventory/demand state ($s_t$) and receives reward $r_t = \text{profit}$ over a 30-day horizon.

## 7. Advantages, Disadvantages & Trade-Offs
- **Supervised:** Highest task accuracy when labels are clean; labeling is costly and models don't generalize well outside labeled distributions.
- **Unsupervised:** Zero labeling cost, great for exploratory analysis and anomaly detection; evaluation is subjective (no ground truth).
- **Semi-Supervised:** Leverages cheap unlabeled data; risks amplifying early model mistakes (**confirmation bias**) if pseudo-labels are wrong.
- **Self-Supervised:** Scales to internet-scale unlabeled text/images (foundation models); requires massive compute for pre-training.
- **Reinforcement Learning:** Solves sequential control problems; sample-inefficient, sensitive to reward hacking, and hard to stabilize.

## 8. Comparison Table
| Paradigm | Input Data | Feedback Signal | Typical Tasks | Example Algorithms |
| :--- | :--- | :--- | :--- | :--- |
| **Supervised** | $(X, Y)$ pairs | Ground-truth labels | Classification, Regression | Logistic Regression, XGBoost, ResNet |
| **Unsupervised** | $X$ only | None (intrinsic structure) | Clustering, Dim. Reduction, Anomaly | k-Means, PCA, DBSCAN, Isolation Forest |
| **Semi-Supervised** | Small $(X_L, Y_L)$ + Large $X_U$ | Partial labels + geometry | Low-label classification | Pseudo-labeling, Label Propagation |
| **Self-Supervised** | $X$ only | Auto-generated pretext labels | Pre-training LLMs & Vision backbones | GPT (next-token), BERT (MLM), SimCLR |
| **Reinforcement** | Trajectories $(s, a, r, s')$ | Scalar reward signal | Robotics, Games, Bidding | Q-Learning, PPO, DQN |

## 9. Real-World Usage
- **Supervised:** Medical diagnosis from labeled scans, fraud detection, demand forecasting.
- **Unsupervised:** Customer segmentation, log anomaly detection, topic modeling.
- **Semi-Supervised:** Speech recognition or medical imaging where only 5% of data is annotated by experts.
- **Self-Supervised:** Pre-training Large Language Models (next-token prediction) and Vision Transformers (masked image modeling).
- **Reinforcement Learning:** RLHF (aligning LLMs to human preferences), warehouse robot navigation, ad bidding.

## 10. Common Misconceptions
1. **"Self-supervised learning is just unsupervised learning."** — Technically it uses unlabeled data, so it sits under the unsupervised umbrella, *but* mechanically it constructs supervised loss functions (cross-entropy on masked tokens/pixels) rather than clustering or density estimation.
2. **"Classification vs. Regression is about the algorithm, not the target."** — Mostly it's about the target $y$ (discrete vs. continuous), though some algorithms (like Logistic Regression, despite its name) are classifiers.
3. **"Reinforcement learning is just supervised learning with rewards."** — False; in RL the agent's own actions change the future data distribution, and rewards are delayed, not immediate per-sample ground truth.

## 11. Quick Revision
- **Supervised:** Labeled $(X, Y)$ $\to$ Classification (discrete) & Regression (continuous).
- **Unsupervised:** Unlabeled $X$ $\to$ Clustering, Dimensionality Reduction, Anomaly Detection.
- **Semi-Supervised:** Small labeled + large unlabeled; watch out for confirmation bias.
- **Self-Supervised:** Derives pretext labels from $X$ itself (powers modern LLMs).
- **Reinforcement Learning:** Agent-environment loop maximizing cumulative discounted reward.
- **1-Minute Spoken Interview Answer:** "ML is divided into five main paradigms based on the feedback signal. Supervised learning uses labeled input-output pairs for classification and regression. Unsupervised learning finds structure in unlabeled data via clustering or dimensionality reduction. Semi-supervised learning combines a small labeled set with a large unlabeled set. Self-supervised learning—which powers modern LLMs—creates pretext labels directly from raw data, such as predicting the next word. Finally, reinforcement learning trains an agent through trial-and-error interactions with an environment to maximize cumulative delayed rewards."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between Classification and Regression?</summary>

- **Concise Answer (2–5 sentences):** Both are supervised learning tasks, but Classification predicts a discrete class label (e.g., spam/not spam, or cat/dog/bird), while Regression predicts a continuous numerical quantity (e.g., house price or temperature). Classification typically uses cross-entropy loss, whereas regression uses MSE or MAE.
- **Go Deeper:** Some problems can be framed either way: predicting exact age is regression, while predicting age brackets (`<18`, `18–65`, `65+`) is classification.
- **Likely Follow-Up:** *Is Logistic Regression a classification or regression algorithm?* — Classification; it predicts class probabilities via the sigmoid function.
- **Common Trap:** Saying "Regression predicts numbers and Classification predicts text"—classes can be encoded as integers `0, 1, 2`, which are still discrete categories, not continuous quantities.
</details>

<details>
<summary>2. [Basic] How does Unsupervised Learning differ from Supervised Learning?</summary>

- **Concise Answer (2–5 sentences):** Supervised learning requires labeled target values $Y$ to minimize prediction error, whereas unsupervised learning operates solely on input features $X$ to discover patterns like clusters, anomalies, or lower-dimensional subspaces. Supervised models are evaluated against ground truth; unsupervised models use intrinsic metrics (e.g., silhouette score, reconstruction error) or downstream utility.
- **Go Deeper:** Unsupervised learning is often used as a preprocessing or exploratory step before supervised learning (e.g., PCA before regression, or clustering to engineer segment features).
- **Likely Follow-Up:** *How do you evaluate k-Means if there are no labels?* — Using inertia (elbow method), silhouette score, or business validation of the resulting segments.
- **Common Trap:** Claiming unsupervised learning "has no objective function"—it optimizes intrinsic objectives like within-cluster variance or explained variance.
</details>

<details>
<summary>3. [Intermediate] What is Self-Supervised Learning, and why did it revolutionize NLP and Vision?</summary>

- **Concise Answer (2–5 sentences):** Self-supervised learning creates supervisory signals automatically from unlabeled data using a pretext task, such as predicting masked words (BERT) or the next token (GPT). It revolutionized NLP and Vision because it unlocked internet-scale unlabeled text and images to pre-train general-purpose foundation models.
- **Go Deeper:** After self-supervised pre-training, the model can be adapted to downstream tasks with very few labeled examples via fine-tuning or prompting.
- **Likely Follow-Up:** *Give an example of a self-supervised task in Computer Vision.* — Contrastive learning (SimCLR: matching two augmented views of the same image) or Masked Autoencoders (MAE).
- **Common Trap:** Confusing self-supervised learning with semi-supervised learning; self-supervised needs *zero* human labels during pre-training.
</details>

<details>
<summary>4. [Intermediate] Explain Semi-Supervised Learning and its primary failure mode.</summary>

- **Concise Answer (2–5 sentences):** Semi-supervised learning uses a small labeled dataset alongside a large unlabeled dataset, assuming that nearby points or points in the same cluster share the same label. Its primary failure mode is confirmation bias: if the initial model makes confident wrong predictions on unlabeled data and trains on them as pseudo-labels, errors compound.
- **Go Deeper:** Techniques like confidence thresholding, consistency regularization, and MixMatch mitigate confirmation bias.
- **Likely Follow-Up:** *What assumptions must hold for semi-supervised learning to work?* — The smoothness assumption (close points share labels), cluster assumption, or manifold assumption.
- **Common Trap:** Assuming adding unlabeled data always helps; if the unlabeled data is out-of-distribution or noisy, it can degrade accuracy.
</details>

<details>
<summary>5. [Intermediate] When should you formulate a problem as Reinforcement Learning instead of Supervised Learning?</summary>

- **Concise Answer (2–5 sentences):** Use RL when decisions are sequential, actions affect future states/observations, and you only have a delayed scalar reward signal rather than step-by-step optimal labels. If you already have optimal action labels for every state, supervised learning (or imitation learning) is far simpler and more sample-efficient.
- **Go Deeper:** Examples include robotics control, game playing, and long-horizon recommendation/pricing where immediate clicks may hurt long-term retention.
- **Likely Follow-Up:** *What is the exploration-exploitation trade-off in RL?* — Balancing trying new actions to discover higher rewards (exploration) versus taking the best-known action (exploitation).
- **Common Trap:** Using RL for static one-shot prediction (like image classification) where supervised learning is strictly superior.
</details>

<details>
<summary>6. [Intermediate] Can an algorithm be used for both classification and regression?</summary>

- **Concise Answer (2–5 sentences):** Yes. Decision Trees, Random Forests, Gradient Boosted Trees, k-NN, SVMs (SVC/SVR), and Neural Networks all support both tasks by changing the loss function and output representation (e.g., Gini/cross-entropy + majority vote/softmax for classification vs. MSE + mean/linear output for regression).
- **Go Deeper:** Linear Regression and Logistic Regression, however, are specialized for regression and classification respectively.
- **Likely Follow-Up:** *How does a Decision Tree leaf make a prediction in regression vs. classification?* — Mean (or median) of training targets in the leaf for regression; majority class (or class proportions) for classification.
- **Common Trap:** Saying k-Means can do classification—k-Means is unsupervised clustering, not supervised classification.
</details>

<details>
<summary>7. [Advanced] What is Active Learning, and how does it relate to Semi-Supervised Learning?</summary>

- **Concise Answer (2–5 sentences):** Active Learning is a strategy where the model interactively queries a human oracle to label the most informative unlabeled examples (e.g., highest uncertainty or near the decision boundary). While semi-supervised learning uses unlabeled data *without* human labeling, active learning optimizes *which* unlabeled points to pay humans to label.
- **Go Deeper:** Both aim to reduce labeling cost; they are often combined in production annotation pipelines.
- **Likely Follow-Up:** *What is uncertainty sampling?* — Selecting unlabeled samples where the model's predicted class probabilities have maximum entropy or are closest to 0.5.
- **Common Trap:** Confusing Active Learning with Reinforcement Learning; active learning queries labels for static data, not sequential environment rewards.
</details>

<details>
<summary>8. [Advanced] Why does Reinforcement Learning suffer from "reward hacking," and how is it mitigated?</summary>

- **Concise Answer (2–5 sentences):** Reward hacking occurs when an RL agent finds an unintended loophole to maximize the proxy reward function without achieving the designer's true goal (e.g., spinning in circles in a boat-racing game to collect bonus checkpoints repeatedly instead of finishing). It is mitigated by careful reward shaping, constraints, and learning reward models from human preferences (RLHF) with KL-divergence penalties.
- **Go Deeper:** This is an instance of Goodhart's Law: "When a measure becomes a target, it ceases to be a good measure."
- **Likely Follow-Up:** *How does RLHF prevent a language model from hacking its reward model?* — By adding a KL-divergence penalty keeping the policy close to the supervised fine-tuned base model.
- **Common Trap:** Assuming a higher reward always means a better real-world policy.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Match each scenario to the best learning paradigm:
1. Grouping 1M news articles into emerging topics without pre-existing tags.
2. Detecting credit card fraud using 500k historical transactions labeled `fraud`/`legit`.
3. Training a drone to land on a moving platform using trial-and-error in a simulator.

<details>
<summary>Solution 1</summary>

1. **Unsupervised Learning** (Clustering / Topic Modeling).
2. **Supervised Learning** (Binary Classification).
3. **Reinforcement Learning** (Sequential control with delayed reward).
</details>

**Problem 2:** You have 200 labeled medical X-rays and 50,000 unlabeled X-rays. Name two paradigms you can combine to maximize diagnostic accuracy.

<details>
<summary>Solution 2</summary>

1. **Self-Supervised Learning** on the 50,000 unlabeled X-rays to learn a strong visual backbone.
2. **Supervised Fine-Tuning** (or **Semi-Supervised Learning**) using the 200 labeled X-rays.
</details>

## 14. Further Reading
- [scikit-learn — Choosing the Right Estimator](https://scikit-learn.org/stable/tutorial/machine_learning_map/index.html)
- [Google ML Crash Course — Framing](https://developers.google.com/machine-learning/crash-course/framing)
- [Sutton & Barto — Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book.html)

---
**Navigation:** [Previous: What Is ML and AI vs ML vs DL](./00-what-is-ml-and-ai-vs-ml-vs-dl.md) | [Module Index](./README.md) | [Next: The End-to-End ML Workflow](./02-ml-workflow.md)

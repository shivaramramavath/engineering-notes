# Perceptron & Multi-Layer Perceptron (MLP)

> **Summary:** A perceptron is a linear binary classifier, while a Multi-Layer Perceptron (MLP) stacks multiple layers of weighted sums and non-linear activations to approximate arbitrary continuous functions.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Beginner |
| **Prerequisites** | [Optimisation](../05-optimisation/README.md) |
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

- **Perceptron (Rosenblatt, 1957):** A single artificial neuron that computes a weighted sum of inputs plus a bias and passes it through a step function:
  ```text
  y_hat = 1 if (w^T x + b) >= 0 else 0
  ```
- **Multi-Layer Perceptron (MLP / Feedforward Neural Network):** A neural network composed of an **input layer**, one or more **hidden layers**, and an **output layer**, where every neuron in one layer connects to every neuron in the next (**fully connected / dense**), with non-linear activation functions between layers.

---

## 2. Why It Exists

1. **The XOR Problem (Linear Separability Limit):** A single perceptron can only draw a single straight hyperplane, so it can learn `AND` and `OR` but **cannot** solve `XOR` (Minsky & Papert, 1969).
2. **Universal Approximation:** Adding even a single hidden layer with a non-linear activation (e.g., ReLU, sigmoid) allows an MLP to represent non-linear decision boundaries like `XOR` and approximate any continuous function on a compact domain to arbitrary precision.
3. **Automatic Feature Representation:** Instead of manually engineering polynomial or interaction features, hidden layers learn hierarchical combinations of raw inputs automatically.

---

## 3. Intuition & Analogy

Think of a committee making a hiring decision:
- **Single Perceptron:** One manager looks at all resume scores (GPA, experience, projects), multiplies each by an importance weight, and says "Hire" if the total crosses a threshold. Works if the rule is simple, fails if you need "strong GPA *OR* strong projects, but not both extremes."
- **MLP:** First, a panel of junior reviewers (Hidden Layer 1) each check a specific pattern—one looks for "research fit," another for "engineering depth," another for "leadership." Then a senior committee (Hidden Layer 2 / Output) combines those intermediate judgements into a final decision.

---

## 4. How It Works

```mermaid
flowchart LR
    X1["x1"] --> H1["h1 = f(W1*x + b1)"]
    X2["x2"] --> H1
    X1 --> H2["h2 = f(W1*x + b1)"]
    X2 --> H2
    H1 --> Y["y_hat = g(W2*h + b2)"]
    H2 --> Y
```

### Forward Pass Equations (Layer $l$)
For input vector $a^{(0)} = x \in \mathbb{R}^{d_{\text{in}}}$:
```text
z^(l) = W^(l) * a^(l-1) + b^(l)    (linear / affine transformation)
a^(l) = sigma(z^(l))               (element-wise non-linear activation)
```
For a mini-batch $X \in \mathbb{R}^{B \times d_{\text{in}}}$:
```text
Z^(l) = A^(l-1) @ W^(l)^T + b^(l)  (shape: B x d_out)
```
**Parameter Count** for a dense layer mapping $d_{\text{in}} \to d_{\text{out}}$:
```text
Parameters = d_in * d_out (weights) + d_out (biases)
```

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Perceptron** | Single-layer linear threshold unit; converges only on linearly separable data. |
| **Hidden Layer** | Any layer between the input and output layers that learns intermediate representations. |
| **Dense / Fully Connected Layer** | Layer where each neuron receives connections from every neuron in the previous layer. |
| **Universal Approximation Theorem** | States that a feedforward network with a single sufficiently wide hidden layer and non-polynomial activation can approximate any continuous function on a bounded domain. |
| **Forward Pass** | Computing layer activations sequentially from input $x$ to output $\hat{y}$. |
| **Width vs. Depth** | Width = neurons per layer; Depth = number of layers. Deeper networks often represent compositional functions exponentially more efficiently than shallow wide ones. |

---

## 6. Worked Example / Numerical

Compute the forward pass and parameter count of a 2-layer MLP:
- Input $x = [1.0, -2.0]^T$ ($d_{\text{in}} = 2$).
- Hidden layer: $2 \to 2$ with ReLU ($\max(0, z)$), weights $W^{(1)} = \begin{bmatrix} 1 & -1 \\ 2 & 1 \end{bmatrix}$, bias $b^{(1)} = [0, 1]^T$.
- Output layer: $2 \to 1$ with Sigmoid $\sigma(z) = 1 / (1 + e^{-z})$, weights $W^{(2)} = [1.5, -1.0]$, bias $b^{(2)} = 0.5$.

**Step 1: Hidden Layer**
- $z^{(1)}_1 = (1)(1.0) + (-1)(-2.0) + 0 = 1 + 2 = 3.0 \implies a^{(1)}_1 = \text{ReLU}(3.0) = 3.0$.
- $z^{(1)}_2 = (2)(1.0) + (1)(-2.0) + 1 = 2 - 2 + 1 = 1.0 \implies a^{(1)}_2 = \text{ReLU}(1.0) = 1.0$.
- Hidden activations $a^{(1)} = [3.0, 1.0]^T$.

**Step 2: Output Layer**
- $z^{(2)} = (1.5)(3.0) + (-1.0)(1.0) + 0.5 = 4.5 - 1.0 + 0.5 = 4.0$.
- $\hat{y} = \sigma(4.0) = \frac{1}{1 + e^{-4.0}} \approx \frac{1}{1 + 0.0183} \approx 0.9820$.

**Step 3: Total Trainable Parameters**
- Layer 1: $(2 \times 2) + 2 = 6$.
- Layer 2: $(2 \times 1) + 1 = 3$.
- Total = **$9$ parameters**.

---

## 7. Advantages, Disadvantages & Trade-Offs

- **Advantages:**
  - General-purpose function approximator for tabular or fixed-length feature vectors.
  - Simple, highly parallelisable matrix multiplications (`GEMM`) on GPUs.
- **Disadvantages:**
  - **No inductive bias for spatial/temporal structure:** Flattening a $224 \times 224 \times 3$ image ($150,528$ inputs) into an MLP explodes parameter counts and loses 2D translation invariance.
  - **Fixed input size:** Cannot naturally handle variable-length sequences without padding/truncation.
  - **Data & Compute Hungry:** On small tabular datasets (<10k rows), Gradient Boosted Decision Trees (XGBoost/LightGBM) usually outperform MLPs.

---

## 8. Comparison Table

| Model | Decision Boundary | Handles Non-Linearity (XOR)? | Spatial/Temporal Inductive Bias | Typical Best Use Case |
| :--- | :--- | :---: | :---: | :--- |
| **Single Perceptron** | Linear hyperplane | No | None | Historical baseline |
| **Logistic Regression** | Linear (probabilistic) | No | None | Linearly separable / calibrated baseline |
| **MLP (Feedforward)** | Arbitrary non-linear | Yes | None | Tabular DL, Transformer FFN sub-layers |
| **CNN** | Non-linear (local filters) | Yes | Translation equivariance | Images, audio spectrograms |
| **Transformer** | Non-linear (attention) | Yes | Pairwise token interaction | Text, multimodal, sequences |

---

## 9. Real-World Usage

- **Inside Transformers (FFN Block):** Every Transformer layer contains a 2-layer MLP (Feed-Forward Network) applied independently to each token position, accounting for roughly two-thirds of a Transformer's parameters!
- **Recommender Systems & Ads CTR:** Wide & Deep / DeepFM architectures use MLPs over learned embedding concatenations.
- **Classification Heads:** Virtually every CNN, ViT, or LLM ends with a linear projection or small MLP head mapping representations to class logits.

---

## 10. Common Misconceptions

1. **"Stacking linear layers without activation functions makes a deeper, smarter MLP."**
   - *Correction:* A composition of linear transformations is still a single linear transformation: $W_2(W_1 x) = (W_2 W_1)x = W_{\text{eff}} x$. Without non-linear activations, a 100-layer MLP has the exact same expressive power as a 1-layer linear model.
2. **"Universal Approximation Theorem guarantees an MLP will easily learn any function."**
   - *Correction:* It is an *existence* theorem (a wide enough 1-hidden-layer network *exists*), not an *optimisation* or *generalisation* guarantee—it may require exponentially many neurons or fail to train via SGD.
3. **"More hidden layers and neurons are always better."**
   - *Correction:* Excess capacity without sufficient data/regularisation causes severe overfitting and slower training.

---

## 11. Quick Revision

- A **Perceptron** computes $\text{step}(w^T x + b)$ and can only solve linearly separable problems (fails on XOR).
- An **MLP** stacks dense layers with **non-linear activations** to learn non-linear boundaries.
- Without non-linear activations, deep linear networks collapse into a single matrix multiplication.
- Parameter count for a dense layer $d_{\text{in}} \to d_{\text{out}}$ is $d_{\text{in}} \cdot d_{\text{out}} + d_{\text{out}}$.
- MLPs lack spatial/sequence inductive bias, so CNNs/Transformers dominate vision and text, while MLPs remain core building blocks inside Transformer FFN layers and tabular/recsys heads.
- **1-Minute Spoken Interview Answer:** *"A single perceptron computes a thresholded weighted sum, which limits it to linear decision boundaries—famously failing on XOR. A Multi-Layer Perceptron overcomes this by stacking fully connected layers separated by non-linear activation functions like ReLU. Without those non-linearities, multiple layers would collapse into a single linear transformation. By the Universal Approximation Theorem, an MLP can approximate any continuous function, though in practice we prefer deeper architectures for compositional efficiency and use MLPs as core building blocks inside Transformer feed-forward layers and classification heads."*

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why can't a single perceptron solve the XOR problem, and how does an MLP solve it?</summary>

- **Concise Answer (2–5 sentences):** The XOR truth table places $(0,0)$ and $(1,1)$ in class 0, and $(0,1)$ and $(1,0)$ in class 1. No single straight line can separate these diagonally opposite pairs in 2D space, so XOR is not linearly separable. An MLP with a hidden layer of at least 2 neurons can learn two linear boundaries (e.g., OR and NAND) and combine them with an AND neuron in the output layer to isolate the XOR region.
- **Go Deeper:** Specifically, $x_1 \oplus x_2 = (x_1 \lor x_2) \land \neg(x_1 \land x_2)$.
- **Likely Follow-Up:** *What is the minimum number of hidden neurons needed for 2-input XOR?* Two hidden neurons with step/ReLU/sigmoid activations.
- **Common Trap:** Saying "perceptrons can't solve XOR because they don't use backpropagation"—even with any training rule, a single linear hyperplane cannot separate XOR.
</details>

<details>
<summary>2. [Basic] What happens if you remove all non-linear activation functions from a 10-layer MLP?</summary>

- **Concise Answer (2–5 sentences):** The entire 10-layer network collapses mathematically into a single linear transformation $y = W_{\text{eff}} x + b_{\text{eff}}$, where $W_{\text{eff}} = W_{10} W_9 \cdots W_1$. It loses all ability to represent non-linear decision boundaries and has no greater expressive power than simple linear or logistic regression.
- **Go Deeper:** Deep linear networks are still studied theoretically because their optimisation dynamics differ from single-layer models, but their *representational capacity* is strictly linear.
- **Likely Follow-Up:** *What about the final output layer in regression?* The final layer in regression typically has *no* activation (linear output) so predictions can span $(-\infty, +\infty)$, while hidden layers must remain non-linear.
- **Common Trap:** Thinking multiple linear layers still learn "hierarchical" features.
</details>

<details>
<summary>3. [Basic] How do you calculate the number of parameters in an MLP?</summary>

- **Concise Answer (2–5 sentences):** For each dense layer mapping $d_{\text{in}}$ inputs to $d_{\text{out}}$ outputs, there is a weight matrix of size $d_{\text{in}} \times d_{\text{out}}$ and a bias vector of size $d_{\text{out}}$, giving $d_{\text{in}} \cdot d_{\text{out}} + d_{\text{out}}$ parameters. You sum this across all layers (remembering the input layer itself has 0 parameters).
- **Go Deeper:** If `bias=False` (common in some modern Transformer linear projections before LayerNorm/RMSNorm), the parameter count is just $d_{\text{in}} \cdot d_{\text{out}}$.
- **Likely Follow-Up:** *Why do some architectures drop biases?* When a normalisation layer immediately follows a linear layer, subtracting the mean cancels out any additive bias anyway.
- **Common Trap:** Counting input neurons as having weights, or forgetting to add the bias terms.
</details>

<details>
<summary>4. [Intermediate] What does the Universal Approximation Theorem say, and what are its practical limitations?</summary>

- **Concise Answer (2–5 sentences):** The Universal Approximation Theorem (Cybenko 1989; Hornik 1991) proves that a feedforward network with a single hidden layer containing a finite number of neurons and a non-polynomial activation can approximate any continuous function on a compact subset of $\mathbb{R}^n$ to any desired accuracy. However, it does not say how many neurons are needed (it can be exponential in input dimension), nor does it guarantee that gradient descent will find those weights or that the network will generalise without overfitting.
- **Go Deeper:** This is why we use **deep** networks: depth allows compositional reuse of features, representing certain functions with exponentially fewer parameters than a shallow width-only network.
- **Likely Follow-Up:** *Does ReLU satisfy the theorem?* Yes—ReLU is non-polynomial (piecewise linear), as shown by Leshno et al. (1993).
- **Common Trap:** Treating the theorem as a proof that 1-hidden-layer networks are always sufficient in practice.
</details>

<details>
<summary>5. [Intermediate] Why are MLPs rarely used directly on raw images or long text sequences?</summary>

- **Concise Answer (2–5 sentences):** First, flattening a high-resolution image (e.g., $224 \times 224 \times 3 = 150,528$ inputs) into a dense layer creates tens of millions of parameters in the first layer alone, leading to severe overfitting. Second, MLPs lack **translation equivariance** (a cat shifted 5 pixels right activates completely different weights) and cannot handle variable-length sequences natively. CNNs and Transformers encode spatial/relational inductive biases with weight sharing.
- **Go Deeper:** Note that **MLP-Mixer** (Tolstikhin et al., 2021) showed patch-based MLPs can still compete on Vision if trained on huge datasets, but CNNs/ViTs remain more data-efficient.
- **Likely Follow-Up:** *How do Transformers use MLPs without blowing up parameters?* Transformers apply a small shared MLP *independently* to each token embedding (weight sharing across sequence positions).
- **Common Trap:** Saying MLPs *cannot* process images at all—they can, just inefficiently without spatial weight sharing.
</details>

<details>
<summary>6. [Intermediate] What is the difference between a Perceptron and Logistic Regression?</summary>

- **Concise Answer (2–5 sentences):** Both compute a linear combination $w^T x + b$, but the Perceptron applies a hard **step function** ($\{0, 1\}$ or $\{-1, +1\}$) and updates weights only on misclassified points using the Perceptron learning rule. Logistic Regression applies the smooth **sigmoid** function to output calibrated probabilities in $(0, 1)$ and minimises Binary Cross-Entropy via gradient descent.
- **Go Deeper:** On linearly separable data, the Perceptron algorithm is guaranteed to converge to *some* separating hyperplane, whereas Logistic Regression continues pushing margins outward (unless regularised).
- **Likely Follow-Up:** *Why can't we train a step-function Perceptron with backpropagation?* Its derivative is $0$ everywhere except at $0$ where it is undefined, giving no gradient signal.
- **Common Trap:** Confusing a single-layer perceptron with a sigmoid neuron trained via gradient descent.
</details>

<details>
<summary>7. [Advanced] Why do deeper networks generally outperform shallower, wider networks with the same parameter budget?</summary>

- **Concise Answer (2–5 sentences):** Real-world functions (vision, language, physics) are inherently **hierarchical and compositional**—edges form textures, textures form parts, parts form objects. A deep network reuses lower-layer features exponentially across upper layers, whereas a shallow network must memorise flat combinations independently. Deeper networks also create exponentially more linear regions (in ReLU networks) per parameter than shallow networks.
- **Go Deeper:** Montúfar et al. (2014) proved that the number of linear regions in a ReLU network grows polynomially in width but **exponentially in depth**.
- **Likely Follow-Up:** *What happens when you make an MLP too deep without skip connections?* Vanishing/exploding gradients and degradation of signal propagation—solved by Residual Connections (ResNets) and LayerNorm/BatchNorm.
- **Common Trap:** Assuming depth alone is free—without proper initialisation, normalisation, and residual connections, very deep MLPs fail to train.
</details>

<details>
<summary>8. [Advanced] On tabular data, why do GBDTs (XGBoost/LightGBM) often beat MLPs?</summary>

- **Concise Answer (2–5 sentences):** Tabular data often has heterogeneous feature types (categorical, skewed numerical, uninformative noise features) and irregular, axis-aligned decision boundaries. Decision trees naturally split orthogonally on individual features, ignore irrelevant columns, and handle unscaled/missing values effortlessly. MLPs are rotationally invariant (mixing all features via dot products), making them sensitive to uninformative features and less sample-efficient on small-to-medium tabular datasets.
- **Go Deeper:** Modern tabular DL architectures (e.g., TabNet, FT-Transformer) close the gap using feature tokenisation and attention, especially on very large datasets ($>100$k rows) or multimodal inputs.
- **Likely Follow-Up:** *When would you pick an MLP over XGBoost on tabular data?* When you need end-to-end joint training with text/image embeddings, online/streaming gradient updates, or multi-task outputs.
- **Common Trap:** Claiming deep learning is always superior to tree ensembles on every data modality.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Calculate the total number of trainable parameters in an MLP with architecture `784 -> 256 -> 128 -> 10` (all layers have biases).
- **Solution:**
  - Layer 1 (`784 -> 256`): $784 \times 256 + 256 = 200,704 + 256 = 200,960$.
  - Layer 2 (`256 -> 128`): $256 \times 128 + 128 = 32,768 + 128 = 32,896$.
  - Layer 3 (`128 -> 10`): $128 \times 10 + 10 = 1,280 + 10 = 1,290$.
  - Total = $200,960 + 32,896 + 1,290 = \mathbf{235,146}$ parameters.

**Problem 2:** A 1-hidden-layer MLP has $2$ inputs, $2$ hidden ReLU neurons, and $1$ output neuron. Verify that $W^{(1)} = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}, b^{(1)} = [0, -1]^T$, $W^{(2)} = [1, -2], b^{(2)} = 0$ computes `XOR` for $(x_1, x_2) \in \{0, 1\}^2$.
- **Solution:**
  - $(0,0)$: $z^{(1)} = [0, -1] \xrightarrow{\text{ReLU}} [0, 0] \implies y = 0$.
  - $(0,1)$: $z^{(1)} = [1, 0] \xrightarrow{\text{ReLU}} [1, 0] \implies y = 1(1) - 2(0) = 1$.
  - $(1,0)$: $z^{(1)} = [1, 0] \xrightarrow{\text{ReLU}} [1, 0] \implies y = 1$.
  - $(1,1)$: $z^{(1)} = [2, 1] \xrightarrow{\text{ReLU}} [2, 1] \implies y = 1(2) - 2(1) = 0$.
  Exact XOR!

---

## 14. Further Reading
- [Deep Learning Book — Chapter 6: Deep Feedforward Networks (Goodfellow et al.)](https://www.deeplearningbook.org/contents/mlp.html)
- [CS231n: Neural Networks Part 1 (Stanford)](https://cs231n.github.io/neural-networks-1/)
- [PyTorch `nn.Linear` Documentation](https://pytorch.org/docs/stable/generated/torch.nn.Linear.html)

---
**Navigation:** [Previous: —](#) | [Module Index](./README.md) | [Next: Activation Functions](./01-activation-functions.md)

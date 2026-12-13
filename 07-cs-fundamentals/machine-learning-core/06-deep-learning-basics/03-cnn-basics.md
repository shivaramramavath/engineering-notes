# Convolutional Neural Networks (CNN) Basics

> **Summary:** Convolutional Neural Networks use local sliding filters, weight sharing, and spatial pooling to extract hierarchical visual features with translation equivariance and far fewer parameters than dense MLPs.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [Backpropagation](./02-backpropagation.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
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

A **Convolutional Neural Network (CNN)** is a deep learning architecture designed for grid-structured data (images, spectrograms, 3D volumes). Instead of connecting every input pixel to every neuron, a CNN slides small learnable **kernels (filters)** across the spatial dimensions, producing **feature maps** that are progressively downsampled via **pooling** or **strided convolutions**.

---

## 2. Why It Exists

1. **Parameter Explosion in MLPs:** A $224 \times 224 \times 3$ RGB image has $150,528$ values; connecting it to a $1,000$-neuron MLP layer requires $>150$ million parameters in layer 1 alone. A CNN with $64$ filters of size $3 \times 3$ uses only $(3 \times 3 \times 3 + 1) \times 64 = 1,792$ parameters!
2. **Spatial Locality:** Nearby pixels are strongly correlated (forming edges, corners, textures), whereas distant pixels are loosely correlated in early layers.
3. **Translation Equivariance:** An edge detector learned for the top-left corner should work equally well in the bottom-right corner—achieved via **weight sharing** across all spatial positions.

---

## 3. Intuition & Analogy

Imagine searching a huge "Where's Waldo?" poster with a small magnifying glass:
- Instead of memorising the entire poster at once, you slide the same small magnifying glass (**kernel**) over every patch of the poster, checking "is there a red-and-white stripe here?" (**convolution**).
- Early layers use simple magnifying glasses (horizontal edges, colour blobs). Middle layers combine those detections into shapes (glasses, hats). Deep layers combine shapes into objects (Waldo's face).
- **Pooling** is like zooming out to make a coarse summary map: "Yes, there was a hat somewhere in the upper-left quadrant," making the detector tolerant to slight shifts.

---

## 4. How It Works

```mermaid
flowchart LR
    I["Input Image (H x W x C_in)"] --> C1["Conv2D + ReLU (K_out filters)"]
    C1 --> P1["MaxPool / Stride=2"]
    P1 --> C2["Deeper Conv Blocks (ResNet)"]
    C2 --> GAP["Global Average Pooling"]
    GAP --> FC["Linear Classifier -> Logits"]
```

### Key Output Size & Parameter Formulas

For an input of spatial size $H \times W$ (assume square $N \times N$), kernel size $K$, padding $P$, and stride $S$:
```text
Output_Size = floor( (N + 2*P - K) / S ) + 1
```
For a `Conv2D` layer with $C_{\text{in}}$ input channels, $C_{\text{out}}$ filters of size $K \times K$:
```text
Parameters = (K * K * C_in + 1) * C_out   (omit +1 if bias=False)
```
Notice that **spatial size $(H, W)$ does NOT affect the parameter count** of a convolutional layer!

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Kernel / Filter** | Small learnable weight tensor ($K \times K \times C_{\text{in}}$) slid across the input to detect a specific local pattern. |
| **Stride ($S$)** | Number of pixels the filter shifts per step; $S=2$ halves spatial resolution. |
| **Padding ($P$)** | Adding border pixels (usually zeros) around the input to preserve spatial dimensions (`same` padding) or include border pixels. |
| **Pooling (Max / Avg)** | Downsampling operation summarising each $k \times k$ patch; reduces compute and adds local translation invariance. |
| **Receptive Field** | Region of the original input image that influences a given neuron in a deeper layer (grows with depth, kernel size, and dilation). |
| **1x1 Convolution** | Pointwise convolution ($K=1$) that mixes information across channels and changes channel dimensionality cheaply. |
| **Depthwise Separable Conv** | Splits standard conv into spatial filtering per channel + $1\times 1$ channel mixing (used in MobileNet/EfficientNet). |

---

## 6. Worked Example / Numerical

**1. Output Spatial Dimensions:**
Input feature map: $32 \times 32 \times 3$. Apply a `Conv2D` layer with $C_{\text{out}} = 16$ filters, kernel $K = 5$, padding $P = 2$, stride $S = 1$.
- Output height & width:
  ```text
  Output_Size = floor((32 + 2*2 - 5) / 1) + 1 = floor(31 / 1) + 1 = 32
  ```
- Output shape: **$32 \times 32 \times 16$** (spatial size preserved!).

**2. Parameter Count:**
- Each filter has $5 \times 5 \times 3 = 75$ weights $+ 1$ bias $= 76$ parameters.
- Total parameters for $16$ filters $= 76 \times 16 = \mathbf{1,216}$ parameters.

**3. Subsequent MaxPool ($K = 2, S = 2, P = 0$):**
- Output size: $\lfloor (32 + 0 - 2) / 2 \rfloor + 1 = 15 + 1 = 16$.
- Output shape: **$16 \times 16 \times 16$** ($0$ learnable parameters!).

---

## 7. Advantages, Disadvantages & Trade-Offs

- **Advantages:**
  - Strong inductive bias (locality + translation equivariance) $\implies$ high data efficiency on vision tasks.
  - Parameter count is independent of image resolution; handles variable input sizes when paired with Global Average Pooling.
- **Disadvantages:**
  - **Limited Global Context in Early Layers:** Standard $3 \times 3$ convolutions only see local neighbourhoods; capturing global relationships requires many layers or large receptive fields.
  - **Not Rotation/Scale Invariant by Default:** Requires data augmentation (random crops, flips, rotations) to handle scale/orientation changes.

---

## 8. Comparison Table

| Layer / Architecture | Learnable Params | Spatial Downsampling | Key Role |
| :--- | :---: | :---: | :--- |
| **Standard Conv ($3 \times 3$)** | $(9 C_{\text{in}} + 1) C_{\text{out}}$ | If $S > 1$ | Local spatial + channel feature extraction |
| **$1 \times 1$ Conv** | $(C_{\text{in}} + 1) C_{\text{out}}$ | No | Bottleneck channel compression/expansion |
| **Depthwise Separable Conv** | $(K^2 + C_{\text{out}}) C_{\text{in}}$ | If $S > 1$ | ~$8\text{--}9\times$ fewer FLOPs/params (mobile/edge) |
| **MaxPool ($2 \times 2, S=2$)** | $0$ | Halves $H, W$ | Keeps strongest activation; local shift invariance |
| **Global Avg Pool (GAP)** | $0$ | $H \times W \to 1 \times 1$ | Replaces huge Flatten+FC head; prevents overfitting |

---

## 9. Real-World Usage

- **Backbones:** **ResNet** (residual skip connections), **ConvNeXt** (modernised CNNs competing with ViTs), **EfficientNet / MobileNet** (edge/mobile inference).
- **Object Detection & Segmentation:** **YOLO**, **Faster R-CNN**, **U-Net** (encoder-decoder with skip connections for medical imaging and diffusion model backbones).
- **Audio & 1D Signals:** 1D CNNs on raw waveforms or 2D CNNs on Mel-spectrograms.

---

## 10. Common Misconceptions

1. **"CNNs are translation *invariant*."**
   - *Correction:* Convolutional layers are translation **equivariant** (shifting the input shifts the feature map by the same amount). **Pooling** (especially Global Average Pooling) and data augmentation provide approximate translation **invariance**.
2. **"Convolution in DL is mathematically strict convolution."**
   - *Correction:* Frameworks actually implement **cross-correlation** (sliding the kernel without flipping it 180°); since weights are learned, flipping doesn't matter.
3. **"Pooling layers have learnable weights."**
   - *Correction:* Standard MaxPool and AvgPool have **zero** learnable parameters.

---

## 11. Quick Revision

- CNNs exploit **local connectivity** and **weight sharing** to slash parameter counts and achieve **translation equivariance**.
- Output size formula: $\lfloor (N + 2P - K) / S \rfloor + 1$.
- Parameter count: $(K^2 \cdot C_{\text{in}} + 1) \cdot C_{\text{out}}$ (independent of image $H, W$).
- **Two $3\times 3$ convs** have the same $5\times 5$ receptive field as one $5\times 5$ conv, but with fewer parameters ($18$ vs $25$ per channel) and an extra ReLU non-linearity.
- **Global Average Pooling (GAP)** replaces massive Flatten+Dense heads, cutting parameters and overfitting.
- **1-Minute Spoken Interview Answer:** *"CNNs are designed for grid data like images, using small learnable filters slid across the image with shared weights. This solves the parameter explosion of dense MLPs and gives translation equivariance—a feature detector learned in one corner works everywhere. Early layers learn edges, while deeper layers combine them into textures and objects as the receptive field grows, with strided convolutions or pooling progressively downsampling spatial dimensions and Global Average Pooling summarising features before classification."*

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why are two $3 \times 3$ convolutions preferred over one $5 \times 5$ convolution?</summary>

- **Concise Answer (2–5 sentences):** Stacking two $3 \times 3$ convolutional layers (stride 1) achieves the exact same $5 \times 5$ effective receptive field as a single $5 \times 5$ layer, but uses fewer parameters ($2 \times 3^2 = 18$ vs. $5^2 = 25$ per channel—a $28\%$ reduction) and introduces two non-linear activations (ReLU) instead of one, increasing representational power.
- **Go Deeper:** Similarly, three $3 \times 3$ layers match a $7 \times 7$ receptive field ($27$ vs. $49$ weights per channel), a core insight of VGGNet.
- **Likely Follow-Up:** *What if you use $1 \times 1$ bottlenecks (ResNet)?* A $1\times 1 \to 3\times 3 \to 1\times 1$ bottleneck reduces channels before the $3\times 3$ conv, cutting FLOPs even further in deep networks.
- **Common Trap:** Forgetting that stacking two $3 \times 3$ layers also doubles the number of non-linearities.
</details>

<details>
<summary>2. [Basic] What is the difference between Translation Equivariance and Translation Invariance?</summary>

- **Concise Answer (2–5 sentences):** Translation **equivariance** means if you shift the input image by $(\Delta x, \Delta y)$, the output feature map shifts by the exact same $(\Delta x, \Delta y)$—standard convolutional layers are equivariant because of weight sharing. Translation **invariance** means the final class prediction stays unchanged when the object moves; this is achieved approximately through pooling (especially Global Average Pooling) and data augmentation.
- **Go Deeper:** Note that strided convolutions ($S > 1$) and max-pooling can slightly break strict shift-equivariance due to sub-pixel aliasing unless anti-aliased (BlurPool) is used.
- **Likely Follow-Up:** *Are CNNs rotation invariant?* No—rotating an image changes how horizontal/vertical filters respond, requiring rotation augmentation or specialised group-equivariant CNNs.
- **Common Trap:** Using "invariant" and "equivariant" interchangeably.
</details>

<details>
<summary>3. [Basic] What is the purpose of Padding and Stride?</summary>

- **Concise Answer (2–5 sentences):** **Padding** (typically zeros) adds border pixels around the input so output spatial dimensions don't shrink at every layer (`same` padding) and border pixels get visited as often as centre pixels. **Stride** controls the step size of the filter; setting $S = 2$ downsamples spatial height and width by roughly half, reducing memory/FLOPs and expanding the receptive field.
- **Go Deeper:** For a $3 \times 3$ kernel with $S=1$, $P=1$ preserves spatial size ($N + 2(1) - 3 + 1 = N$).
- **Likely Follow-Up:** *What is "valid" vs. "same" padding?* `valid` means $P=0$ (output shrinks); `same` pads so output size equals $\lceil N / S \rceil$.
- **Common Trap:** Thinking zero-padding adds learnable parameters—it adds zero parameters.
</details>

<details>
<summary>4. [Intermediate] What is a $1 \times 1$ convolution and why is it useful?</summary>

- **Concise Answer (2–5 sentences):** A $1 \times 1$ convolution slides a $1 \times 1 \times C_{\text{in}}$ filter across each pixel independently, computing a linear combination across channels followed by a non-linearity. It is used to cheaply reduce or expand channel depth (bottlenecks in Inception/ResNet), add cross-channel interaction, and replace heavy dense layers in fully convolutional networks.
- **Go Deeper:** For a $56 \times 56 \times 256$ feature map, reducing channels from $256 \to 64$ with a $1\times 1$ conv before a $3\times 3$ conv cuts FLOPs by nearly $4\times$.
- **Likely Follow-Up:** *How is a $1 \times 1$ conv mathematically related to a dense layer?* It is literally a shared `nn.Linear(C_in, C_out)` applied independently to every $(h, w)$ spatial location.
- **Common Trap:** Thinking a $1 \times 1$ conv does nothing because its spatial size is $1 \times 1$—it operates across the **channel** dimension!
</details>

<details>
<summary>5. [Intermediate] Why did modern CNNs replace `Flatten + Dense` layers with Global Average Pooling (GAP)?</summary>

- **Concise Answer (2–5 sentences):** Flattening a $7 \times 7 \times 512$ feature map into a $25,088$-dim vector and connecting it to a $4,096$-dim dense layer creates $>100$ million parameters in the head alone, causing massive overfitting and locking the network to a fixed input resolution. Global Average Pooling averages each $H \times W$ feature map into a single scalar ($1 \times 1 \times 512$), using $0$ parameters and allowing arbitrary input image sizes.
- **Go Deeper:** GAP also acts as a structural regulariser, forcing each channel in the final conv layer to correspond meaningfully to semantic class evidence.
- **Likely Follow-Up:** *Does GAP discard spatial layout?* Yes, at the very final layer—which is desirable for classification, though not for object detection or segmentation.
- **Common Trap:** Using GAP in tasks that require exact spatial coordinates (like bounding-box regression or segmentation) without keeping spatial feature maps.
</details>

<details>
<summary>6. [Intermediate] Explain Depthwise Separable Convolutions (MobileNet) and their speedup.</summary>

- **Concise Answer (2–5 sentences):** A standard $K \times K$ convolution couples spatial filtering and channel mixing in one step, costing $K^2 \cdot C_{\text{in}} \cdot C_{\text{out}}$ multiplies per pixel. Depthwise separable convolution splits this into two steps: (1) a **depthwise** $K \times K$ conv applied independently to each input channel ($K^2 \cdot C_{\text{in}}$), followed by (2) a **pointwise** $1 \times 1$ conv mixing across channels ($C_{\text{in}} \cdot C_{\text{out}}$). For $K=3$, this cuts parameters and FLOPs by roughly $8\text{--}9\times$.
- **Go Deeper:** The exact ratio of compute is $\frac{1}{C_{\text{out}}} + \frac{1}{K^2} \approx \frac{1}{9}$ when $C_{\text{out}}$ is large.
- **Likely Follow-Up:** *What is the trade-off?* Slightly lower representational capacity per layer (less cross-channel spatial correlation) and sometimes lower hardware utilisation on GPUs compared to dense $3 \times 3$ GEMMs, though huge wins on mobile CPUs/NPUs.
- **Common Trap:** Confusing depthwise convolution (`groups=C_in`) with $1 \times 1$ pointwise convolution.
</details>

<details>
<summary>7. [Advanced] What is Dilated (Atrous) Convolution and where is it used?</summary>

- **Concise Answer (2–5 sentences):** Dilated convolution inserts spaces (zeros) between kernel weights with dilation rate $d$, expanding the effective kernel size to $K_{\text{eff}} = K + (K - 1)(d - 1)$ without increasing parameters or losing spatial resolution. This allows networks to capture multi-scale global context without downsampling via pooling, which is critical in **semantic segmentation** (DeepLab) and **audio generation** (WaveNet).
- **Go Deeper:** A $3 \times 3$ kernel with $d=2$ covers a $5 \times 5$ area using only $9$ weights.
- **Likely Follow-Up:** *What is the "gridding artifact" in dilated convolutions?* Stacking the same dilation rate repeatedly skips intermediate pixels in a checkerboard pattern; hybrid dilated rates (e.g., $d=1, 2, 5$) fix this.
- **Common Trap:** Thinking dilated convolutions add extra parameters—the parameter count stays identical to $d=1$.
</details>

<details>
<summary>8. [Advanced] How do CNNs compare to Vision Transformers (ViTs) in inductive bias and data scaling?</summary>

- **Concise Answer (2–5 sentences):** CNNs have strong built-in inductive biases—locality, weight sharing, and 2D translation equivariance—allowing them to generalise well on small-to-medium datasets. Vision Transformers split images into patches and use global self-attention with minimal spatial bias, so they underperform CNNs on small datasets without pre-training, but scale better and surpass CNNs when trained on massive datasets (e.g., ImageNet-21k / JFT) or with strong self-supervised pre-training.
- **Go Deeper:** Hybrid architectures (e.g., ConvNeXt, CoAtNet, Swin Transformer) combine local CNN/windowed inductive biases with Transformer scaling.
- **Likely Follow-Up:** *Why do ViTs struggle on small datasets from scratch?* Self-attention has to learn spatial locality from scratch, whereas CNNs get it for free.
- **Common Trap:** Claiming CNNs are obsolete—modernised CNNs like ConvNeXt remain competitive in accuracy and often faster at high resolutions.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Given an input of shape $64 \times 64 \times 32$, you apply a `Conv2D` with $64$ filters, $K = 3, P = 1, S = 2$. Find the output shape and parameter count (with bias).
- **Solution:**
  - Output spatial size: $\lfloor (64 + 2(1) - 3) / 2 \rfloor + 1 = \lfloor 63 / 2 \rfloor + 1 = 31 + 1 = 32$.
  - Output shape: **$32 \times 32 \times 64$**.
  - Parameters: $(3 \times 3 \times 32 + 1) \times 64 = (288 + 1) \times 64 = \mathbf{18,496}$.

**Problem 2:** Compare the parameters of a standard $3\times 3$ Conv ($C_{\text{in}} = 64, C_{\text{out}} = 128$, no bias) vs. a Depthwise Separable Conv with the same channels.
- **Solution:**
  - Standard Conv: $3 \times 3 \times 64 \times 128 = \mathbf{73,728}$.
  - Depthwise Separable: $(3 \times 3 \times 64) + (1 \times 1 \times 64 \times 128) = 576 + 8,192 = \mathbf{8,768}$ (~$8.4\times$ fewer!).

---

## 14. Further Reading
- [CS231n: Convolutional Neural Networks for Visual Recognition](https://cs231n.github.io/convolutional-networks/)
- [Deep Residual Learning for Image Recognition (He et al., 2015)](https://arxiv.org/abs/1512.03385)
- [PyTorch `nn.Conv2d` Documentation](https://pytorch.org/docs/stable/generated/torch.nn.Conv2d.html)

---
**Navigation:** [Previous: Backpropagation](./02-backpropagation.md) | [Module Index](./README.md) | [Next: RNN & LSTM Basics](./04-rnn-lstm-basics.md)

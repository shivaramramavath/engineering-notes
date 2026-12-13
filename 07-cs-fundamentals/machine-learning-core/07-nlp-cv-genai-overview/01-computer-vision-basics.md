# Computer Vision (CV) Basics

> **Summary:** Computer Vision extracts structured semantic information—such as image classes, bounding boxes, and pixel-level masks—from raw pixel grids using convolutional backbones, Vision Transformers, and geometric/overlap metrics like IoU and mAP.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Beginner |
| **Prerequisites** | [CNN Basics](../06-deep-learning-basics/03-cnn-basics.md) |
| **Interview Importance** | Editorial judgement: Common |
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

**Computer Vision (CV)** enables machines to interpret visual data (images and video) represented as 2D/3D numerical pixel tensors $(H \times W \times C)$. Core CV tasks form a hierarchy of increasing spatial granularity:
1. **Image Classification:** Assign one label to the whole image.
2. **Object Detection:** Localise and classify multiple objects with bounding boxes $(x, y, w, h, \text{class})$.
3. **Semantic Segmentation:** Classify *every pixel* into a category (e.g., road, sky, car).
4. **Instance / Panoptic Segmentation:** Distinguish separate instances of the same class at the pixel level (car 1 vs. car 2).

---

## 2. Why It Exists

1. **Semantic Gap:** Raw RGB pixels ($0\text{--}255$) change dramatically under lighting, viewpoint, occlusion, and scale—yet human perception recognises the same object effortlessly.
2. **Spatial Precision:** Self-driving cars, medical tumour delineation, and warehouse robotics need exact 2D/3D locations and boundaries, not just an image-level tag.
3. **Automation at Scale:** Visual inspection, OCR, satellite monitoring, and content moderation require high-throughput visual understanding.

---

## 3. Intuition & Analogy

Imagine looking at a street photo:
- **Classification** asks: *"Is there a car in this photo?"* (Yes/No).
- **Object Detection** draws a tight rectangle around each car and pedestrian: *"Car at box A, Pedestrian at box B."*
- **Semantic Segmentation** colours every single pixel with a paint-by-numbers brush: *"All car pixels blue, all road pixels grey."*
- **Instance Segmentation** gives Car #1 light blue and Car #2 dark blue so they don't merge into one blob.

---

## 4. How It Works

```mermaid
flowchart LR
    Img["Input Image (H x W x 3)"] --> Pre["Resize, Normalise, Augment"]
    Pre --> Back["Backbone (ResNet / ConvNeXt / ViT)"]
    Back --> Neck["Feature Pyramid (FPN) Multi-Scale"]
    Neck --> Head{"Task Head"}
    Head -->|"Classification"| Cls["GAP + Linear -> Class"]
    Head -->|"Detection"| Det["Boxes + Class + NMS"]
    Head -->|"Segmentation"| Seg["Decoder (U-Net) -> H x W Mask"]
```

### Core Evaluation & Post-Processing Formulas
1. **Intersection over Union (IoU / Jaccard Index):** Measures overlap between predicted box/mask $A$ and ground-truth $B$:
   ```text
   IoU(A, B) = Area(A intersect B) / Area(A union B)
             = Area(A intersect B) / (Area(A) + Area(B) - Area(A intersect B))
   ```
2. **Non-Maximum Suppression (NMS):** Object detectors predict thousands of overlapping candidate boxes; NMS keeps the highest-confidence box and suppresses overlapping boxes of the same class whose $\text{IoU} > \tau_{\text{nms}}$ (e.g., $0.5$).
3. **Mean Average Precision (mAP):** Computes Precision-Recall curve AP per class at an IoU threshold (e.g., $\text{mAP}@0.5$, or COCO's $\text{mAP}@0.5:0.95$ averaged across $0.50, 0.55, \dots, 0.95$) and averages across all classes.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Backbone** | Pre-trained feature extractor (e.g., ResNet, ViT, Swin) producing multi-scale feature maps. |
| **Feature Pyramid Network (FPN)** | Combines high-resolution/low-semantic early features with low-resolution/high-semantic deep features to detect both tiny and huge objects. |
| **IoU (Intersection over Union)** | Overlap ratio in $[0, 1]$ used to evaluate bounding boxes and segmentation masks. |
| **NMS (Non-Maximum Suppression)** | Post-processing step removing duplicate overlapping bounding boxes for the same object. |
| **mAP (Mean Average Precision)** | Standard object detection metric combining classification confidence, precision-recall, and box localisation IoU. |
| **Data Augmentation** | Label-preserving transforms (flips, crops, colour jitter, MixUp, Mosaic) that prevent overfitting on visual datasets. |
| **Transfer Learning** | Initialising backbones with ImageNet/CLIP pre-trained weights rather than training from random weights. |

---

## 6. Worked Example / Numerical

**Compute IoU between two axis-aligned bounding boxes:**
- Ground truth box $A$: $(x_1=10, y_1=10)$ to $(x_2=50, y_2=50)$.
- Predicted box $B$: $(x_1=30, y_1=20)$ to $(x_2=70, y_2=60)$.

**Step 1: Individual Areas**
- $\text{Area}(A) = (50 - 10) \times (50 - 10) = 40 \times 40 = 1600$.
- $\text{Area}(B) = (70 - 30) \times (60 - 20) = 40 \times 40 = 1600$.

**Step 2: Intersection Box**
- $x_{\text{left}} = \max(10, 30) = 30$, $y_{\text{top}} = \max(10, 20) = 20$.
- $x_{\text{right}} = \min(50, 70) = 50$, $y_{\text{bottom}} = \min(50, 60) = 50$.
- $\text{Width} = \max(0, 50 - 30) = 20$, $\text{Height} = \max(0, 50 - 20) = 30$.
- $\text{Area}(A \cap B) = 20 \times 30 = \mathbf{600}$.

**Step 3: Union & IoU**
- $\text{Area}(A \cup B) = 1600 + 1600 - 600 = 2600$.
- $\text{IoU} = 600 / 2600 = 3 / 13 \approx \mathbf{0.231}$.
*(Since $0.231 < 0.50$, this prediction would count as a False Positive at $\text{mAP}@0.5$!)*

---

## 7. Advantages, Disadvantages & Trade-Offs

- **Two-Stage Detectors (Faster R-CNN):** Propose regions (RPN) then classify/refine $\implies$ high accuracy on small/dense objects, slower inference.
- **One-Stage Detectors (YOLO, SSD):** Predict boxes & classes directly on a grid in one pass $\implies$ real-time speed (60–150+ FPS), historically slightly lower small-object precision (now largely closed by modern YOLOv8/v11 + FPN).
- **DETR (Transformer-based Detection):** Uses bipartite Hungarian matching loss to predict a fixed set of boxes directly $\implies$ **no NMS needed**, cleaner end-to-end pipeline, though slower to converge without deformable attention.

---

## 8. Comparison Table

| Task | Output Granularity | Classic Architecture | Primary Loss | Primary Metric |
| :--- | :--- | :--- | :--- | :--- |
| **Classification** | 1 label / image | ResNet, ConvNeXt, ViT | Cross-Entropy | Top-1 / Top-5 Accuracy |
| **Object Detection** | Boxes + labels | YOLO, Faster R-CNN, DETR | Box (GIoU/L1) + Cls (Focal/CE) | mAP@0.5 / mAP@0.5:0.95 |
| **Semantic Segmentation** | Class / pixel | U-Net, DeepLabv3+, SegFormer | Pixel CE + Dice Loss | mIoU (Mean IoU) / Dice |
| **Instance Segmentation** | Per-object pixel masks | Mask R-CNN, SAM | Box + Cls + Mask BCE | Mask mAP |

---

## 9. Real-World Usage

- **Transfer Learning:** Fine-tuning ImageNet, DINOv2, or CLIP-pretrained backbones instead of training from scratch cuts data requirements by $10\text{--}100\times$.
- **Medical Imaging:** **U-Net** with **Dice Loss** (handles extreme foreground/background pixel imbalance) for tumour and organ segmentation.
- **Zero-Shot / Multimodal Vision:** **CLIP** aligns image and text embeddings via contrastive learning; **SAM (Segment Anything)** enables promptable segmentation; **VLMs** (GPT-4o, Gemini, Qwen-VL) feed ViT patch tokens directly into LLMs.

---

## 10. Common Misconceptions

1. **"Pixel Accuracy is a good metric for Semantic Segmentation."**
   - *Correction:* If 95% of an image is background sky/road and 5% is a pedestrian, predicting "all background" gives 95% pixel accuracy while completely missing the pedestrian! Always use **mIoU** or **Dice Score**.
2. **"Transfer learning always freezes the entire backbone."**
   - *Correction:* Freezing the backbone works only when your target domain is very similar to ImageNet and your dataset is tiny; usually, unfreezing and fine-tuning with a small learning rate yields much better accuracy.
3. **"Data augmentation is applied to validation/test images too."**
   - *Correction:* Training uses random augmentations (crops, flips, jitter), whereas validation/test uses deterministic resizing/centre-cropping (unless explicitly doing Test-Time Augmentation, TTA).

---

## 11. Quick Revision

- CV tasks scale in granularity: **Classification** $\to$ **Object Detection** $\to$ **Semantic Segmentation** $\to$ **Instance Segmentation**.
- **IoU** $= \text{Intersection} / \text{Union}$ measures localisation accuracy; **NMS** removes duplicate overlapping detections.
- **mAP** averages Precision-Recall area across classes and IoU thresholds ($0.5:0.95$).
- **FPN** merges multi-scale features so detectors find both tiny distant objects and large foreground objects.
- Never use raw Pixel Accuracy on imbalanced segmentation—use **mIoU** or **Dice Loss/Score**.
- **1-Minute Spoken Interview Answer:** *"Computer Vision maps raw pixel grids to semantic outputs across four main levels: classification, object detection, semantic segmentation, and instance segmentation. Modern pipelines pair a pre-trained CNN or Vision Transformer backbone with a Feature Pyramid Network to handle multiple scales, followed by a task-specific head. Localisation is measured using Intersection over Union (IoU), duplicate boxes are pruned via Non-Maximum Suppression, and detectors are benchmarked with mAP, while segmentation uses mIoU or Dice to avoid misleading pixel-accuracy scores on imbalanced classes."*

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Explain Intersection over Union (IoU) and why it is used.</summary>

- **Concise Answer (2–5 sentences):** IoU measures the overlap between a predicted bounding box (or mask) $A$ and the ground-truth $B$ as $\text{Area}(A \cap B) / \text{Area}(A \cup B)$, ranging from $0$ (no overlap) to $1$ (perfect match). It is scale-invariant and simultaneously penalises both missing the object (low intersection) and predicting an overly huge box (large union).
- **Go Deeper:** In bounding box regression losses, plain L1/L2 on $(x, y, w, h)$ doesn't align with IoU, so modern detectors use **GIoU / CIoU** loss directly.
- **Likely Follow-Up:** *What IoU threshold is standard for deciding a True Positive in detection?* Typically $0.5$ (PASCAL VOC) or averaged across $0.50\text{--}0.95$ (COCO).
- **Common Trap:** Forgetting to subtract the intersection from `Area(A) + Area(B)` when computing the union!
</details>

<details>
<summary>2. [Basic] What is Non-Maximum Suppression (NMS) and why do object detectors need it?</summary>

- **Concise Answer (2–5 sentences):** Object detectors evaluate thousands of dense anchors or grid cells, so a single car often triggers 10–50 overlapping bounding box predictions. NMS sorts candidate boxes of the same class by confidence, keeps the highest-scoring box, and deletes any other box whose IoU with it exceeds a threshold (e.g., $0.5$). It repeats with the next highest surviving box until no duplicates remain.
- **Go Deeper:** If two real cars stand close together, standard NMS might suppress the second car; **Soft-NMS** decays overlapping scores instead of hard-deleting them, and **DETR** eliminates NMS entirely via one-to-one Hungarian matching.
- **Likely Follow-Up:** *Is NMS run per class or across all classes?* Usually **per class** (`class-aware NMS`), so overlapping a "person" and a "bicycle" doesn't suppress one of them.
- **Common Trap:** Thinking NMS is a differentiable training layer—classic NMS is a non-differentiable inference post-processing step.
</details>

<details>
<summary>3. [Basic] Why is Pixel Accuracy misleading for Semantic Segmentation, and what should you use instead?</summary>

- **Concise Answer (2–5 sentences):** In segmentation, background pixels often make up 90%–99% of the image (e.g., brain MRI tumour or road lane markings). A trivial model that predicts "background" everywhere achieves 95%+ pixel accuracy while having 0% recall on the target. Instead, use **mean IoU (mIoU)** or **Dice Coefficient** ($2|A \cap B| / (|A| + |B|)$), which evaluate overlap per class equally.
- **Go Deeper:** Training with **Dice Loss + Cross-Entropy** is standard in medical segmentation because Dice directly optimises overlap on tiny foreground regions.
- **Likely Follow-Up:** *How do IoU and Dice relate mathematically?* $\text{Dice} = \frac{2 \cdot \text{IoU}}{1 + \text{IoU}}$—they always rank models identically, with Dice giving slightly higher numerical values.
- **Common Trap:** Reporting 98% pixel accuracy on a medical dataset as a success metric.
</details>

<details>
<summary>4. [Intermediate] Compare One-Stage (YOLO) vs. Two-Stage (Faster R-CNN) object detectors.</summary>

- **Concise Answer (2–5 sentences):** Two-stage detectors (Faster R-CNN) first use a Region Proposal Network (RPN) to filter background and propose candidate regions, then extract RoI features to classify and refine boxes—achieving high accuracy on small/crowded objects at higher latency. One-stage detectors (YOLO, RetinaNet) predict box offsets and class probabilities directly from feature map grids in a single forward pass, enabling real-time speeds.
- **Go Deeper:** RetinaNet closed the accuracy gap for one-stage detectors by introducing **Focal Loss** to stop abundant background anchors from drowning out foreground gradients.
- **Likely Follow-Up:** *What does RoIAlign fix compared to RoIPool in Faster/Mask R-CNN?* RoIPool rounds coordinates to integer grid cells, causing spatial misalignment that hurts pixel-level masks; RoIAlign uses bilinear interpolation for exact alignment.
- **Common Trap:** Assuming two-stage detectors are always more accurate than modern YOLO variants—modern anchor-free YOLOs with FPNs match or beat older two-stage models at a fraction of the latency.
</details>

<details>
<summary>5. [Intermediate] What is a Feature Pyramid Network (FPN) and why is it critical for detection?</summary>

- **Concise Answer (2–5 sentences):** In a CNN backbone, early layers have high spatial resolution (good for tiny objects) but weak semantics, while deep layers have strong semantics (good for large objects) but coarse spatial resolution (e.g., $32\times$ downsampled, where a 10-pixel object disappears). An FPN adds a top-down pathway with lateral skip connections to merge deep semantic features back into high-resolution maps, allowing detection across all object scales.
- **Go Deeper:** Small objects are assigned to high-resolution pyramid levels ($P_3$), while large objects are assigned to coarse levels ($P_5/P_6$).
- **Likely Follow-Up:** *How does U-Net relate to FPN?* U-Net uses the same encoder-decoder + skip-connection idea, but reconstructs all the way back to full $H \times W$ resolution for pixel-wise segmentation.
- **Common Trap:** Trying to detect 15-pixel objects solely from the final $7 \times 7$ layer of a ResNet.
</details>

<details>
<summary>6. [Intermediate] How does a Vision Transformer (ViT) process an image?</summary>

- **Concise Answer (2–5 sentences):** ViT splits an image (e.g., $224 \times 224 \times 3$) into fixed-size non-overlapping patches (e.g., $16 \times 16 \implies 14 \times 14 = 196$ patches), flattens and linearly projects each patch into a token embedding, adds 1D/2D positional embeddings (plus an optional `[CLS]` token), and passes the sequence through a standard Transformer Encoder.
- **Go Deeper:** The patch projection is literally implemented as a single `Conv2d(3, d_model, kernel_size=16, stride=16)`.
- **Likely Follow-Up:** *What happens to ViT compute if you double image resolution from $224$ to $448$?* Patch count $T$ quadruples ($196 \to 784$), so self-attention ($O(T^2)$) becomes $16\times$ more expensive!
- **Common Trap:** Thinking ViT processes individual pixels as tokens—at $224\times 224 = 50,176$ pixels, $O(T^2)$ attention would be completely intractable.
</details>

<details>
<summary>7. [Advanced] How does CLIP work and why is it foundational for modern Multimodal AI?</summary>

- **Concise Answer (2–5 sentences):** CLIP (Radford et al., 2021) trains an image encoder (ViT/ResNet) and a text encoder (Transformer) jointly on 400M `(image, caption)` pairs using **contrastive loss (InfoNCE)**: pulling matching image-text embeddings together while pushing mismatched pairs in the batch apart. This enables **zero-shot image classification** (comparing an image against text prompts like `"a photo of a {class}"`) and provides the aligned visual encoder used in Vision-Language Models and Diffusion models.
- **Go Deeper:** Given a batch of $N$ pairs, CLIP computes an $N \times N$ cosine similarity matrix and applies symmetric Cross-Entropy along both rows (image-to-text) and columns (text-to-image).
- **Likely Follow-Up:** *What are CLIP's blind spots?* Counting objects, fine-grained spatial relations ("left of" vs "right of"), and out-of-distribution OCR/medical images—because captions are coarse bag-of-concepts descriptions.
- **Common Trap:** Thinking CLIP is trained with a fixed 1,000-class ImageNet Softmax head.
</details>

<details>
<summary>8. [Advanced] Compare Transfer Learning strategies: Linear Probing vs. Full Fine-Tuning vs. LoRA.</summary>

- **Concise Answer (2–5 sentences):** **Linear Probing** freezes the entire pre-trained backbone and trains only a new linear classification head—fast and immune to overfitting on tiny datasets, but capped if features need adaptation. **Full Fine-Tuning** updates all backbone weights with a small learning rate—highest accuracy on medium/large datasets, but expensive and risks overfitting on tiny data. **LoRA** freezes the backbone and injects small trainable low-rank adapter matrices, achieving near-full fine-tuning accuracy with $<1\%$ trainable parameters.
- **Go Deeper:** A common best practice is **LP-FT** (Linear Probe first, *then* Full Fine-Tune) so random head gradients don't distort pre-trained backbone features in epoch 1.
- **Likely Follow-Up:** *When does Linear Probing fail badly?* When the target domain differs drastically from pre-training (e.g., X-rays or satellite radar on an ImageNet backbone).
- **Common Trap:** Fine-tuning a pre-trained ViT with a large `1e-3` learning rate and destroying pre-trained representations.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Ground-truth box $A = [0, 0, 10, 10]$ and Predicted box $B = [5, 5, 15, 15]$ (format `[x1, y1, x2, y2]`). Compute IoU and Dice score.
- **Solution:**
  - $\text{Area}(A) = 100$, $\text{Area}(B) = 100$.
  - Intersection: $[5, 5, 10, 10] \implies 5 \times 5 = 25$.
  - Union: $100 + 100 - 25 = 175$.
  - $\text{IoU} = 25 / 175 = 1/7 \approx \mathbf{0.143}$.
  - $\text{Dice} = (2 \times 25) / (100 + 100) = 50 / 200 = \mathbf{0.250}$.

**Problem 2:** A ViT uses patch size $14 \times 14$ on a $224 \times 224$ image and prepends 1 `[CLS]` token. How many tokens enter the Transformer encoder?
- **Solution:**
  - Grid of patches: $(224 / 14) \times (224 / 14) = 16 \times 16 = 256$ patch tokens.
  - Plus 1 `[CLS]` token $= \mathbf{257}$ tokens.

---

## 14. Further Reading
- [CS231n: Detection and Segmentation (Stanford)](https://cs231n.stanford.edu/)
- [An Image is Worth 16x16 Words: Vision Transformers (Dosovitskiy et al., 2020)](https://arxiv.org/abs/2010.11929)
- [Learning Transferable Visual Models From Natural Language Supervision — CLIP (Radford et al., 2021)](https://arxiv.org/abs/2103.00020)

---
**Navigation:** [Previous: NLP Basics](./00-nlp-basics.md) | [Module Index](./README.md) | [Next: LLM Basics](./02-llm-basics.md)

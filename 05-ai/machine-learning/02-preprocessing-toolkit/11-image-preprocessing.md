# 11 — Image Preprocessing

> Standardize pixel scales, channel layouts (HWC vs CHW), resizing, and train-only augmentations for both tabular baselines (image_basic) and deep vision models.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [05 — Scaling & Transforms](./05-scaling-and-transforms.md) |
| **Time to Read** | 12 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1`, PyTorch `2.14.1` |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions](#4-interfaces--abstractions)
5. [Minimal Verified Example](#5-minimal-verified-example)
6. [Edge Cases & Pitfalls](#6-edge-cases--pitfalls)
7. [Best Practices](#7-best-practices)
8. [When to Use & Comparison](#8-when-to-use--comparison)
9. [Production Notes (Caching, Queues & Observability)](#9-production-notes-caching-queues--observability)
10. [Interview Questions](#10-interview-questions)
11. [Practice Exercises](#11-practice-exercises)
12. [Summary & Cheat Sheet](#12-summary--cheat-sheet)
13. [Further Reading](#13-further-reading)

---

## 1. What & Why
- **Definition:** Image preprocessing converts raw pixel arrays (`uint8` in `[0, 255]`, varying resolutions and color spaces) into normalized, fixed-shape floating-point tensors.
- **Problem Statement:** Neural networks and linear/SVM baselines diverge or saturate if fed unscaled `[0, 255]` integers, crash on mismatched image heights/widths, or fail silently if RGB/BGR channels or HWC/CHW axes are swapped.
- **Real-World Relevance:** Almost every vision bug in production comes from a mismatch between training and inference normalization (e.g., training on `[0, 1]` floats vs serving `[0, 255]` `uint8`s, or BGR from OpenCV vs RGB from PIL).

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **Pixel Normalization:**
    - `[0, 1]` rescaling (`pixel / 255.0`) for simple CNNs/autoencoders.
    - Per-channel ImageNet standardization: `(x - [0.485, 0.456, 0.406]) / [0.229, 0.224, 0.225]` when fine-tuning ImageNet-pretrained backbones.
    - Per-pixel `StandardScaler` (`"image_basic"` in `ml_toolkit/preprocess.py`) for flattened tabular image baselines (e.g., MNIST/Digits with `LogisticRegression`, `SVC`, `MLPClassifier`).
  - **Channel Ordering:** PIL/NumPy/OpenCV use **HWC** `(Height, Width, Channels)`, whereas PyTorch expects **CHW** `(Channels, Height, Width)` (or `NCHW` for batches).
  - **Resizing & Aspect Ratio:** Either direct resize `(H, W)` or aspect-preserving resize + center-crop / letterbox padding.
  - **Data Augmentation:** Random flips, crops, color jitter—applied **strictly to training data**, never to validation/test/inference!

---

## 3. How It Works Internally
In `ml_toolkit/preprocess.py`, `"image_basic"` applies `StandardScaler` directly to flattened numeric pixel columns (`roles.numeric`) inside `ColumnTransformer`.

```mermaid
flowchart LR
    A["Raw Image (uint8 HWC)"] --> B["Resize / Crop to Fixed (H, W)"]
    B --> C["Train Only: Random Flip / Jitter"]
    C --> D["Scale to float32 [0,1] + Standardize"]
    D --> E{"Model Type?"}
    E -->|Tabular Baseline| F["Flatten + image_basic (StandardScaler)"]
    E -->|CNN / ViT| G["Permute HWC -> CHW Tensor"]
```

---

## 4. Interfaces & Abstractions
- Toolkit recipe: `build_preprocessor("image_basic", roles)` in `ml_toolkit/preprocess.py` ([13 — Building Pipelines with ColumnTransformer](./13-building-pipelines-with-columntransformer.md)).

---

## 5. Minimal Verified Example
> **Setup:** Uses `build_preprocessor("image_basic", roles)` from `ml_toolkit/preprocess.py`, verified in `E:\Learning\ML-scratch\tests\test_toolkit.py`.

```python
from ml_toolkit import ColumnRoles, build_preprocessor

prep = build_preprocessor("image_basic", ColumnRoles(numeric=("n1", "n2")))
X_img = prep.fit_transform(df[["n1", "n2"]].fillna(0))
print(X_img.shape)
```

**Observed Output (scratch-verified in `test_all_preprocessing_recipes`):**
```text
(10, 2)
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Applying random augmentations to `val`/`test` | Reusing train transform pipeline for eval | Non-deterministic validation metrics & lower accuracy | Keep separate `train_transform` (with aug) and `eval_transform` (deterministic) |
| Swapping BGR (OpenCV) and RGB (PIL/PyTorch) | `cv2.imread()` returns BGR by default | Pretrained model accuracy drops sharply | Convert `cv2.cvtColor(img, cv2.COLOR_BGR2RGB)` at load time |
| Horizontal flip on text/digits/left-right labels | Blindly copying ImageNet augmentation | `"6"` vs `"9"` or `"left turn"` sign becomes wrong label! | Only use label-preserving augmentations |
| Dividing by `255.0` twice (or forgetting to divide) | `ToTensor()` already scales `uint8` to `[0, 1]` | Inputs compressed to `[0, 0.004]` or `[0, 255]` | Assert input tensor range (`min`/`max`) in unit tests |

---

## 7. Best Practices
- Always verify color space (`RGB`), tensor layout (`CHW` vs `HWC`), and value range (`[0, 1]` vs `[-1, 1]`) with a quick assertion in your data loader.
- For small flattened datasets (e.g., 8×8 or 28×28 grayscale), `image_basic` + `PCA` + `SVC`/`MLPClassifier` is a fast sanity-check baseline before training a CNN.
- Keep augmentation **outside** deterministic validation/test transforms and **inside** the training dataset wrapper.

---

## 8. When to Use & Comparison

| Approach | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`image_basic` (`StandardScaler` on pixels)** | Small tabular pixel baselines (Digits, MNIST) | Natural photos with translation/scale variance | Simple & fast; no spatial translation invariance |
| **CNN / ViT + ImageNet Normalization** | Natural images, object detection, fine-tuning | Tiny datasets (<100 images) without pretrained weights | High accuracy & spatial invariance; needs GPU/ONNX |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Pre-resize and store decoded training images in fast local/SSD storage (or WebDataset/Parquet) so CPU decoding doesn't bottleneck GPU training.
- **Background Work:** Offload batch image preprocessing/thumbnailing to async worker queues.
- **Telemetry:** Log image resolution distributions, corrupted-decode rates, and channel mean/std drift in production.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why must data augmentation (random crops, flips, color jitter) never be applied to the validation or test set?</summary>

- **Concise Answer:** Validation and test metrics must be deterministic and reflect real-world inference inputs. Augmenting test images injects artificial distortion and randomness, making evaluations noisy and unrepresentative of production.
- **Go Deeper:** The only exception is Test-Time Augmentation (TTA), where a model averages predictions over deterministic crops/flips of the same image—which is an *inference ensemble* technique, not random evaluation noise.
- **Common Trap:** Sharing a single `transform` object across `train_dataset` and `val_dataset`.
</details>

<details>
<summary>2. [Intermediate] What happens if you fine-tune an ImageNet-pretrained model using [0, 1] scaling instead of ImageNet mean/std normalization?</summary>

- **Concise Answer:** The first convolutional layer's pretrained weights expect zero-centered inputs with ImageNet channel statistics (`mean=[0.485, 0.456, 0.406]`, `std=[0.229, 0.224, 0.225]`). Feeding `[0, 1]` shifts activations into a biased regime, slowing convergence and hurting zero-shot/few-shot accuracy.
- **Go Deeper:** Always match the exact preprocessing contract of the pretrained checkpoint you load.
- **Common Trap:** Changing normalization without checking the backbone's preprocessing config.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Debug a shape/range mismatch</summary>

- **Task:** Your PyTorch inference service receives an OpenCV image `img` of shape `(224, 224, 3)` in BGR `uint8` `[0, 255]`. List the exact 3 preprocessing steps needed before passing it to an RGB ImageNet model.
- **Solution:**
```text
1. Convert BGR -> RGB: img = img[:, :, ::-1] (or cv2.cvtColor(img, cv2.COLOR_BGR2RGB)).
2. Scale to float32 [0, 1] and standardize per channel with ImageNet mean/std.
3. Transpose HWC -> CHW and add batch dim: (1, 3, 224, 224).
```
</details>

---

## 12. Summary & Cheat Sheet
- Standardize pixel range (`[0, 1]` or ImageNet stats) identically between train and inference.
- Watch **BGR vs RGB** and **HWC vs CHW** conversions.
- Apply random augmentations **only** to training data.
- Use `"image_basic"` in `ml_toolkit` for flattened pixel baselines.

---

## 13. Further Reading
- [PyTorch `torchvision.transforms.v2` Documentation](https://pytorch.org/vision/stable/transforms.html)

---

**Navigation:** [Prev: 10 — Text Preprocessing](./10-text-preprocessing.md) | [Module Index](./README.md) | [Next: 12 — Time-Series Preprocessing](./12-time-series-preprocessing.md)

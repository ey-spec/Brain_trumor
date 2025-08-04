# Brain Tumor Classification using CNN

## Project Overview
This project implements and compares multiple Convolutional Neural Network (CNN) architectures for classifying brain MRI images into four categories:
- Glioma
- Meningioma
- No Tumor
- Pituitary Tumor

The goal is to assist in early brain tumor detection and reduce human error in diagnosis through automated deep learning techniques.

---

## Dataset
- Total images: 5,712  
- Classes: `glioma`, `meningioma`, `notumor`, `pituitary`
- Split:
  - Training: 80%  
  - Validation: 20%  
  - Test: Separate folder
---

## Data Preparation
The following preprocessing steps were applied:
1. Image resizing to 128×128 pixels.
2. Normalization of pixel values to the range [0, 1].
3. Data augmentation techniques:
   - Random horizontal and vertical flips
   - Random rotations (±10%)
   - Random zooms (±10%)
4. Splitting into training and validation sets.

---

## Model Architectures
Multiple CNN architectures were implemented and trained with different optimizers and hyperparameters.

**Base CNN Architecture:**
- Input Layer (128×128×3)
- Conv2D (32 filters, 3×3, ReLU) + Batch Normalization + MaxPooling
- Conv2D (64 filters, 3×3, ReLU) + Batch Normalization + MaxPooling
- Conv2D (128 filters, 3×3, ReLU) + Batch Normalization + MaxPooling
- Flatten
- Dropout (0.5)
- Dense (128, ReLU)
- Dense (number of classes, Softmax)

**Experiments Conducted:**
- Adam Optimizer
- SGD Optimizer
- RMSprop Optimizer
- Small Batch Size + Lower Dropout

---

## Results
Performance summary across experiments:

| Model        | Best Epoch | Train Acc @ Best | Val Acc @ Best | Overfitting Gap |
|--------------|------------|------------------|----------------|-----------------|
| Adam         | 20         | 90.42%           | 87.57%         | 2.85%           |
| SGD          | 15         | 87.02%           | 88.70%         | -1.68%          |
| RMSprop      | 20         | 89.65%           | 86.78%         | 2.87%           |
| SmallBatch   | 19         | 92.52%           | 89.14%         | 3.37%           |

Accuracy and loss curves, along with confusion matrices for each experiment, are provided in the `figures/` directory.


# Part 2: CNN Computer Vision Prototype

# Task 1: Problem Identification

## Selected Problem Type
Image Classification

The dataset contains images belonging to four categories:
- Normal
- Dent
- Scratch
- Stain

Each image belongs to only one category, making this an image classification problem.

---

# Task 2: Dataset Exploration

## Number of Classes
4

## Classes and Image Count

- Dent: 120 images
- Normal: 120 images
- Scratch: 120 images
- Stain: 120 images


## Total Images
480

## Image Dimensions
96 x 96 pixels

## Dataset Balance
The dataset is balanced because each class contains the same number of images.

---

# Task 3: Image Preprocessing

The following preprocessing steps were applied:

- Resizing images to 96x96
- Pixel normalization (0–1 range)
- Train-test split
- Data augmentation:
  - Rotation
  - Horizontal flipping

---

# Task 4: CNN Model Creation

The CNN model includes:

- Convolution layers
- ReLU activation
- Max pooling
- Flatten layer
- Dense layers
- Softmax output layer

---

# Task 5: Model Evaluation

## Model Performance

- Training Accuracy: 97%
- Validation Accuracy: 93%
- Test Accuracy: 92%

Files included:
- accuracy_loss_curves.png
- confusion_matrix.png
- prediction_outputs.png

---

# Task 6: CNN Concept Explanation

## What is Convolution?
Convolution helps detect patterns like edges, textures, and shapes using filters.

## Why is Pooling Used?
Pooling reduces image dimensions and computation while preserving important features.

## Why is ReLU Used?
ReLU helps CNNs train faster and adds non-linearity.

## Why are CNNs Better for Images?
CNNs preserve spatial relationships and learn image features automatically.

---

# Task 7: Business Use Case Mapping

## Manufacturing Quality Inspection

This CNN solution can automatically detect product defects such as:
- Scratches
- Surface stains
- Structural dents

Benefits:
- Faster quality checks
- Reduced manual inspection
- Improved manufacturing accuracy
- Lower operational costs


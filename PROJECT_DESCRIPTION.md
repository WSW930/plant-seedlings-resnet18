# PROJECT DESCRIPTION
## Plant Seedlings Classification with ResNet18 Transfer Learning

**Project Restart Date:** December 11, 2026  
**Project Type:** Independent Computer Vision Learning Project  
**Framework:** PyTorch / Torchvision  
**Environment:** Google Colab / Google Drive / GitHub  
**Dataset:** Kaggle Plant Seedlings Dataset (V2)  
**Model:** ImageNet-pretrained ResNet18

## 1. Project Background and Purpose

This is a compact computer vision project focused on plant seedling image classification using transfer learning with a pretrained ResNet18 model.

The project was originally planned approximately six months ago but was postponed while I strengthened my theoretical and practical foundations in computer vision and deep learning.

My primary objective is not simply to achieve high classification accuracy or produce a fully functional notebook. Instead, I want to independently translate theoretical knowledge into practical PyTorch implementations, understand my engineering decisions, and develop the skills necessary for future undergraduate computer vision research.

I previously completed a transfer learning project using the Oxford-IIIT Pet Dataset. However, that project relied heavily on AI-generated code. This time, I intend to take ownership of the implementation and use AI primarily as a technical advisor, tutor, debugger, and code reviewer.

## 2. My Current Knowledge and Experience

I am an undergraduate student majoring in Electrical, Electronic, and Computer Engineering, currently preparing for future research in Computer Vision.

My current background includes:

- Self-study of Stanford CS231n: Completed 1st pass of video lectures (01–18).
- Foundational knowledge of machine learning, deep learning, CNNs, ResNet architectures, transfer learning, optimization, regularization, and model evaluation.
- Introductory knowledge of object detection, semantic segmentation, recurrent neural networks, and attention-based architectures.
- Practical PyTorch experience acquired through textbook exercises and independent coding practice.
- Previous experience implementing an image classification pipeline using ResNet18 transfer learning.
- An improving understanding of tensor operations, model layers, input/output dimensions, loss functions, optimizers, and training loops.

I am no longer a complete beginner in deep learning theory or PyTorch. However, I still lack extensive experience independently designing complete experimental pipelines.

My difficulties often arise when translating conceptual knowledge into specific PyTorch implementations, particularly when multiple components must work together.

## 3. Technical Objectives

The project aims to implement and investigate the following components:

- Dataset acquisition, inspection, and preprocessing.
- Reproducible experimental configuration and random seed management.
- Stratified dataset splitting and cross-validation.
- Prevention of data leakage between training, validation, and test sets.
- Training-specific data augmentation and deterministic evaluation transforms.
- PyTorch Dataset and DataLoader implementation.
- Loading an ImageNet-pretrained ResNet18 model.
- Freezing pretrained backbone parameters.
- Replacing the final fully connected classification layer.
- Implementing training and validation loops.
- Early stopping and model checkpointing.
- Stratified K-fold cross-validation.
- Independent held-out test evaluation, where labeled test data is available.
- Quantitative evaluation using classification accuracy, loss curves, confusion matrices, and additional metrics when appropriate.
- Qualitative analysis of misclassified images.
- Comparison between feature extraction and fine-tuning.
- Progressive unfreezing of pretrained layers and analysis of its effects.

The final deliverable should be a reproducible, well-organized, and understandable experimental notebook suitable for a GitHub portfolio.

## 4. Current Notebook Structure

The following cell structure represents the initial implementation plan as of December 11, 2026.

| Cell | Description |
|---|---|
| 0 | Project Overview |
| 1 | Code Environment Setup: imports, random seeds, and device configuration |
| 2 | Colab Environment Setup: Google Drive mounting and project directories |
| 3 | Hyperparameters and Common Experimental Settings |
| 4 | Dataset Download or Data Path Verification |
| 5 | Dataset Structure and Class Distribution |
| 6 | Sample Image Visualization |
| 7 | Train/Validation/Test Splitting Strategy |
| 8 | Image Transforms |
| 9 | Dataset and DataLoader Construction |
| 10 | Batch Shape and Data Integrity Verification |

Subsequent cells will cover pretrained model construction, training and validation loops, early stopping, cross-validation, test inference, performance analysis, misclassification analysis, and fine-tuning experiments.

This structure is an initial blueprint rather than a fixed specification. It may evolve as implementation progresses.
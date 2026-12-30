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

[Exp00 notebook](notebooks/01_plant_seedlings_resnet18_baseline.ipynb) · Updated December 30, 2026 (Day 20)

Cells 0–9 cover setup and the data pipeline. Part 3 starts at Cell 10. Cells 0–13 are implemented. Cells 14–18 are planned for the frozen ResNet18 baseline with basic transforms.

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
| 10 | Model Construction and Configuration |
| 11 | Loss Function and Optimizer Configuration |
| 12 | Training and Validation Functions |
| 13 | Training Loop and Early Stopping |
| 14 | Training History and Learning Curves |
| 15 | Best Checkpoint Evaluation and Validation Predictions |
| 16 | Per-Class Errors and Confusion Matrix |
| 17 | Misclassified Image Gallery |
| 18 | Exp00 Summary and Exp01 Comparison Plan (Markdown) |

### Part 3 completion criteria

Cell 13 already trained the baseline on the selected fold. The lowest validation loss was **0.506013 at epoch 29 of 30**, with **83.99% validation accuracy**. This is a single-fold result.

- **14** — Plot training and validation loss and accuracy against epoch. Mark epoch 29 and describe the generalization gap. Use the in-memory history if available. Otherwise recover all 30 rows from the saved Cell 13 output before rerunning anything. Label recovered values as rounded and save the table separately.
- **15** — Restore `Exp00_best.pt` with the same fold, class mapping and evaluation transforms. Use evaluation mode without gradients. Record the sample ID or path, true class, predicted class and top probability for every validation image. Check unique coverage and compare sample-weighted loss and accuracy with Cell 13 at the reported precision. Investigate discrepancies before continuing.
- **16** — Reuse Cell 15 predictions. Report support, error count and error rate per true class. Show counts and row-normalized rates in a 12 × 12 matrix (rows = true, columns = predicted). Check that off-diagonal counts sum to total errors. Rank the top three directed confusions by count and inspect their reverse directions.
- **17** — Show up to three examples per leading confusion using the recorded paths. Caption each with truth, prediction and model probability. Separate visible similarities from hypotheses about causes.
- **18** — Summarize the baseline settings, fold, best epoch, validation metrics, main confusions and limitations. Define the Exp01 fine-tuning hypothesis and keep the split, basic transforms, metrics and checkpoint selection rule fixed. Document any optimizer changes.

### Beyond Exp00

Compare experiments on validation data. For stratified five-fold comparisons, use identical folds and reset the model, optimizer and stopping state for every fold. Report mean and standard deviation across folds. Once the configuration and training duration are fixed, train the final model on the development set and evaluate once on the held-out test set. Keep test results out of model selection and error-driven tuning.

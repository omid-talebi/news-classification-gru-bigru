# MLP Experiments: Complexity, Optimization & Regularization

Deep Learning course project exploring how **network depth, width, activation functions, regularization techniques, and optimization strategies** influence the performance and generalization ability of Multi-Layer Perceptrons (MLPs).

This project combines **controlled synthetic experiments** with a **real-world multi-class classification dataset (CoverType)** to analyze:

- Model complexity
- Bias-Variance tradeoff
- Optimization behavior
- Regularization effects
- Generalization performance

---

# Project Overview

The goal of this project is to study the behavior of Multi-Layer Perceptron networks under different architectural and training configurations.

The experiments investigate how changing:

- Network depth and width
- Activation functions
- Regularization methods
- Learning rates
- Batch sizes
- Optimization algorithms

affects model performance and convergence.

---

# Project Objectives

- Generate synthetic classification datasets
- Compare shallow and deep neural networks
- Analyze the effect of network width and depth
- Visualize decision boundaries
- Estimate Bias and Variance
- Compare different activation functions
- Study Dropout and L2 regularization
- Analyze learning rate and batch size effects
- Compare SGD and Adam optimizers
- Train MLP models on the CoverType dataset

---

# Dataset

This project uses two types of datasets:

## Synthetic Dataset

A generated binary classification dataset is used for controlled experiments:

- Samples: 3500
- Features: 2
- Task: Binary Classification

This dataset allows visualization of decision boundaries and analysis of model complexity.

## Real-World Dataset

The **CoverType** dataset is used for evaluating model performance on a large-scale classification problem.

Dataset characteristics:

- Samples: ~581,000
- Features: 54
- Classes: 7
- Contains class imbalance

Because of class imbalance, **Macro F1-score** is used as the main evaluation metric.

---

# Project Structure
.....
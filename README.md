# AIC354 - Machine Learning Fundamentals (Assignment 03)

**Course:** Machine Learning Fundamentals (AIC354)  
**Institution:** COMSATS University Islamabad, Sahiwal Campus  
**Topic:** Implementation and Evaluation of Machine Learning Algorithms Using Python  

---

## Overview
This repository contains the theoretical analysis, Python implementations (Google Colab), and visual evaluations for **Clustering** and **Artificial Neural Networks (ANN) with Backpropagation**.

---

## 1. Introduction to Clustering
**Clustering** is an unsupervised machine learning technique used to group unlabeled data points based on similarity so that observations within the same cluster are closely related while remaining distinct from other clusters.

### Concepts Learned:
* **K-Means Clustering:** Partitions data into $K$ spherical clusters around centroids; optimal $K$ is chosen using the **Elbow Method (WCSS)**, though it remains sensitive to outliers.
* **DBSCAN:** A density-based algorithm governed by radius ($\epsilon$) and `MinPts` that discovers arbitrarily shaped clusters and separates low-density outliers as **noise points** (unlike K-Means).
* **Hierarchical Clustering:** Builds a multi-level **dendrogram** using Agglomerative (bottom-up) or Divisive (top-down) strategies, where **Single Linkage** can cause chaining while **Complete Linkage** forms compact clusters.

![Clustering Comparison](Images/Clustering.png)

---

## 2. Introduction to Artificial Neural Networks (ANN) & Backpropagation
An **Artificial Neural Network (ANN)** consists of interconnected layers of neurons (**Input**, **Hidden**, and **Output layers**) that learn complex non-linear mappings from data.

### Concepts Learned:
* **Forward Propagation:** Computes weighted sums ($z = \sum w_i x_i + b$) and applies non-linear activation functions (ReLU, Sigmoid) to generate predictions.
* **Loss Function:** Quantifies prediction error (e.g., Binary Cross-Entropy) between predicted probabilities and true labels.
* **Backpropagation & Gradient Descent:** Uses the chain rule of calculus to propagate error backward, computing gradients ($\frac{\partial L}{\partial w}$) to update weights and biases iteratively.
* **Learning Rate Impact:** A learning rate that is too high causes overshooting/divergence, whereas one that is too low leads to slow convergence.

![ANN Architecture and Backpropagation](Images/ANN-Backpropagation.png)

---

## Repository Contents
* `Assignment-03.pdf` — Complete assignment report with answers and Python visualizations.
* `Images/Clustering.png` — Visual comparison of K-Means, Hierarchical Clustering, and DBSCAN.
* `Images/ANN-Backpropagation.png` — Labelled architecture diagram illustrating forward and backward propagation.

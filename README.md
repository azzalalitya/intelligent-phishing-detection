# Intelligent Phishing Website Detection: A CNN-SVM Approach with Nature-Inspired Hyperparameter Tuning

[cite_start]An advanced machine learning repository focused on detecting phishing websites using a hybrid architecture[cite: 3, 35]. [cite_start]This project implements a **1D Convolutional Neural Network (CNN)** for feature extraction [cite: 33, 366][cite_start], combined with a **Support Vector Machine (SVM)** classifier optimized via the **Grey Wolf Optimizer (GWO)** metaheuristic algorithm[cite: 29, 35].

---

## 🚀 Key Highlights & Achievements
* [cite_start]**Advanced Hybrid Architecture:** Leverages 1D-CNN to transform raw tabular features into a robust 256-dimensional latent representation[cite: 54, 56, 365, 382].
* [cite_start]**Metaheuristic Optimization:** Implements GWO to dynamically search for optimal SVM hyperparameters ($C$, $\gamma$, degree, and coef0), heavily mitigating False Positive Rates (FPR)[cite: 45, 57, 58, 400].
* [cite_start]**Multi-Scenario Benchmarks:** Evaluated across 3 distinct data scales (up to 12,407 samples) with a peak test accuracy of **96.47%**[cite: 308, 315, 520, 583].

---

## 📊 Performance Summary
[cite_start]Our hybrid model was rigorously tested under 3 scenarios using public phishing datasets (`phishing.csv` and `PhishingData.arff`)[cite: 54, 308]:

| Scenario (Dataset) | Best Kernel | Accuracy | Precision | Recall | F1-Score | FPR |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Dataset 1** (11,054 samples) | Polynomial | **0.9647** | 0.9699 | 0.9667 | 0.9683 | 0.0378 |
| **Dataset 2** (1,353 samples) | Linear | **0.9041** | 0.8750 | 0.8909 | 0.8829 | 0.0870 |
| **Merged Dataset** (12,407 samples) | RBF | **0.9565** | 0.9516 | 0.9687 | 0.9601 | 0.0578 |

### 🔍 Key Insights
1. [cite_start]**Data Scale vs. Kernel Efficiency:** Non-linear kernels (Poly & RBF) dominate on larger datasets by capturing intricate dimension mappings[cite: 586]. [cite_start]Smaller data benefit more from Linear kernels to prevent noise-driven overfitting[cite: 588].
2. [cite_start]**GWO Impact:** Dynamically balances exploration and exploitation, successfully driving the False Positive Rate (FPR) down to critical minimums[cite: 591, 593].

---

## 📁 Repository Structure
```text
├── ProjectUAS_Dataset1.ipynb   # 1D-CNN + GWO-SVM Training for Scenario 1 (phishing.csv)
├── ProjectUAS_Dataset2.ipynb   # 1D-CNN + GWO-SVM Training for Scenario 2 (PhishingData.arff)
├── ProjectUAS_DatasetMix.ipynb # Data Harmonization & Testing for Merged Scenario
├── PhishingData.arff           # Raw Dataset 2 (1,353 samples)
├── phishing.csv                # Raw Dataset 1 (11,054 samples)
└── training.csv                # Extracted / Harmonized Dataset
```
---

## ⚙️ Model Architecture
1. 1D-CNN Feature Extractor
Input Layer: Shape (40, 1)
Convolutional Layers: 2x Conv1D (32 filters, kernel size = 1, Activation: ReLU)
Pooling Layers: 2x MaxPooling1D (pool size = 1)
Dense Layer: Fully Connected layer generating a dense 256-dimensional vector.

2. GWO-SVM Optimization Bounds
$C$ (Regularization): [0.01 – 100]
$\gamma$ (Gamma): [0.001 – 10]
Degree (Poly): [1 – 5]
Coef0 (Sigmoid): [-10 – 10]
GWO Config: 10 Wolves, 15 Max Iterations.

---

## 🛠️ Tech Stack & Libraries
Language: Python
Deep Learning: TensorFlow / Keras
Machine Learning & Preprocessing: Scikit-Learn (SVC, IterativeImputer, QuantileTransformer)
Data Science: Pandas, NumPy, SciPy

---

## 👥 Authors
Azza Almira Lalitya - S1 Information Systems, Universitas Airlangga   
Kisnaya Fianggi Maysha Putri - S1 Information Systems, Universitas Airlangga 

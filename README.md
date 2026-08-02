# Breast Cancer Classification Using Artificial Neural Networks (ANN)

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-ANN-green)
![Framework](https://img.shields.io/badge/Framework-TensorFlow%20%7C%20Keras-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Healthcare](https://img.shields.io/badge/Domain-Healthcare-blueviolet)

## Project Overview

This project implements an **Artificial Neural Network (ANN)** using **TensorFlow** and **Keras** to classify breast cancer tumors as **Malignant** or **Benign**. The model is trained on the **Breast Cancer Wisconsin Diagnostic Dataset** available through **Scikit-learn**.

The project demonstrates how deep learning techniques can be applied to medical diagnosis by learning patterns from diagnostic measurements and accurately predicting tumor categories.

---

## Objectives

- Build an Artificial Neural Network for binary classification.
- Preprocess and standardize medical diagnostic data.
- Train and evaluate a deep learning model.
- Predict tumor type for unseen patient data.
- Demonstrate the application of AI in healthcare.

---

## Technology Stack

### Programming Language
- Python

### Deep Learning
- TensorFlow
- Keras

### Data Processing
- NumPy
- Pandas

### Machine Learning
- Scikit-learn

### Visualization
- Matplotlib

### Development Environment
- Jupyter Notebook

---

## Dataset

### Source

Breast Cancer Wisconsin Diagnostic Dataset (Scikit-learn)

```python
from sklearn.datasets import load_breast_cancer

breast_cancer_dataset = load_breast_cancer()
```

### Dataset Summary

| Attribute | Value |
|-----------|------:|
| Total Samples | 569 |
| Features | 30 |
| Classes | 2 |
| Labels | Malignant (0), Benign (1) |

The dataset contains diagnostic measurements computed from digitized images of fine needle aspirates of breast masses.

---

## Project Workflow

```
Dataset
    │
    ▼
Data Preprocessing
    │
    ▼
Feature Scaling
    │
    ▼
Train-Test Split
    │
    ▼
ANN Model Development
    │
    ▼
Model Training
    │
    ▼
Prediction
    │
    ▼
Performance Evaluation
```

---

## Data Preprocessing

The following preprocessing steps were performed:

- Load dataset from Scikit-learn
- Convert dataset into a Pandas DataFrame
- Handle feature-target separation
- Standardize features using StandardScaler
- Split data into training and testing datasets

---

## Model Architecture

```
Input Layer (30 Features)
        │
        ▼
Dense Layer (20 Neurons, ReLU)
        │
        ▼
Output Layer (2 Neurons, Sigmoid)
```

---

## Key Features

- Binary Tumor Classification
- Artificial Neural Network (ANN)
- Feature Scaling using StandardScaler
- Prediction on Unseen Patient Data
- Deep Learning using TensorFlow/Keras
- Performance Evaluation

---

## Example Prediction

```
Model Output

[[0.6822296  0.00714156]]

Predicted Class: 0

The tumour is Malignant
```

---

## Results

The Artificial Neural Network successfully learns diagnostic patterns from medical data and accurately classifies tumors into:

- Malignant
- Benign

This project demonstrates the effectiveness of neural networks for healthcare-related binary classification problems and provides a practical implementation of deep learning using TensorFlow and Keras.

---

## Repository Structure

```
Breast-Cancer-Classification/
│
├── dataset/
├── notebooks/
│   └── Breast_Cancer_Classification.ipynb
│
├── models/
│
├── images/
│
├── results/
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Breast-Cancer-Classification.git
```

Navigate into the project:

```bash
cd Breast-Cancer-Classification
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
Breast_Cancer_Classification.ipynb
```

---

## Future Improvements

- Hyperparameter optimization
- Cross-validation
- Early stopping and regularization
- Model deployment using Streamlit
- Explainable AI using SHAP
- Transfer learning for medical imaging applications

---

## Skills Demonstrated

- Deep Learning
- Artificial Neural Networks
- TensorFlow
- Keras
- Medical Data Analysis
- Binary Classification
- Data Preprocessing
- Feature Scaling
- Model Evaluation
- Healthcare AI

---

## Learning Outcomes

This project provided hands-on experience in:

- Deep Learning model development
- Artificial Neural Networks
- Medical data preprocessing
- Feature scaling techniques
- Binary classification
- TensorFlow/Keras implementation
- Model evaluation and prediction

---

## Acknowledgements

This project was developed using open-source libraries including:

- TensorFlow
- Keras
- Scikit-learn
- NumPy
- Pandas
- Matplotlib

Special thanks to **Siddhardhan** for educational content and practical guidance on Machine Learning and Deep Learning.

YouTube Channel:
https://www.youtube.com/@Siddhardhan

---

## License

This project is intended for educational and academic purposes.

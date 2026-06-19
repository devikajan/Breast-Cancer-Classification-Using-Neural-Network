# Breast Cancer Classification Using Neural Networks

## Overview

This project implements a Deep Learning model using TensorFlow/Keras to classify breast cancer tumors as **Malignant** or **Benign** using the Breast Cancer Wisconsin Diagnostic Dataset available in Scikit-learn.

The objective of this project is to demonstrate the application of Artificial Neural Networks (ANNs) in healthcare by building a binary classification model capable of predicting tumor type from diagnostic measurements.

---

## Features

* Data preprocessing and exploration
* Feature scaling using StandardScaler
* Artificial Neural Network implementation using TensorFlow/Keras
* Binary classification of breast cancer tumors
* Model training and evaluation
* Prediction system for new patient data
* Performance analysis using Deep Learning techniques

---

## Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Pandas
* Scikit-learn
* Matplotlib
* Jupyter Notebook

---

## Dataset

This project uses the Breast Cancer Wisconsin Diagnostic Dataset provided by Scikit-learn.

```python
from sklearn.datasets import load_breast_cancer

breast_cancer_dataset = load_breast_cancer()
```

### Dataset Information

| Attribute     | Value                     |
| ------------- | ------------------------- |
| Total Samples | 569                       |
| Features      | 30                        |
| Classes       | 2                         |
| Target Labels | Malignant (0), Benign (1) |

The dataset contains diagnostic measurements computed from digitized images of breast mass cell nuclei.

---

## Model Architecture

The Artificial Neural Network consists of:

* Input Layer (30 Features)
* Hidden Layer (20 Neurons, ReLU Activation)
* Output Layer (2 Neurons, Sigmoid Activation)

### Architecture

```text
Input Layer (30 Features)
          ↓
Dense Layer (20 Neurons, ReLU)
          ↓
Output Layer (2 Neurons, Sigmoid)
```

---

## Workflow

1. Load the Breast Cancer Dataset using Scikit-learn
2. Convert the dataset into a Pandas DataFrame
3. Split data into training and testing sets
4. Standardize features using StandardScaler
5. Build the Neural Network using TensorFlow/Keras
6. Train the model
7. Evaluate model performance
8. Generate predictions on unseen data
9. Classify tumors as Malignant or Benign

---

## Example Prediction

### Model Output

```text
[[0.6822296  0.00714156]]

Predicted Class: 0

The tumour is Malignant
```

---

## Results

The Neural Network successfully learns patterns from diagnostic measurements and accurately classifies tumors as Malignant or Benign.

The project demonstrates the effectiveness of Deep Learning techniques for binary classification problems in healthcare applications.

---

## How to Run the Project

### Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Breast-Cancer-Classification-Using-Neural-Network.git
```

### Navigate to the Project Directory

```bash
cd Breast-Cancer-Classification-Using-Neural-Network
```

### Install Dependencies

```bash
pip install numpy pandas matplotlib scikit-learn tensorflow
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
Breast_Cancer_Classification_With_Neural_network.ipynb
```

and run all cells.

---

## Learning Outcomes

Through this project, I gained practical experience in:

* Data preprocessing and feature scaling
* Artificial Neural Network design
* TensorFlow/Keras model development
* Binary classification techniques
* Model evaluation and prediction systems
* Deep Learning applications in healthcare

---

## Acknowledgements

This project was developed using several powerful open-source libraries:

* NumPy
* Pandas
* Scikit-learn
* TensorFlow / Keras
* Matplotlib

I would like to thank the developers and maintainers of these libraries for making Machine Learning and Deep Learning accessible to learners and developers worldwide.

Special thanks to **Siddhardhan** for his educational content and guidance on Machine Learning and Deep Learning concepts.

YouTube Channel:
https://www.youtube.com/@Siddhardhan

---

## License

This project is intended for educational and learning purposes.


# Breast Cancer Disease Prediction

## 1. Project Overview

This project aims to build a Machine Learning model that predicts whether a breast tumor is **Malignant (Cancerous)** or **Benign (Non-Cancerous)** using medical diagnostic data.

The project uses Python and Scikit-learn to train and evaluate a Logistic Regression classification model.

## 2. Dataset Description

The project uses the Breast Cancer Wisconsin Diagnostic Dataset available directly through Scikit-learn.

- Total samples: 569
- Number of features: 30
- Target classes:
  - Malignant
  - Benign

The dataset contains medical measurements such as radius, texture, perimeter, area, smoothness, and compactness.

## 3. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- GitHub

## 4. Project Workflow

The project follows these steps:

1. Importing the required libraries.
2. Loading the Breast Cancer dataset.
3. Preparing the data using Pandas.
4. Separating features (X) and target (y).
5. Splitting the dataset into training (80%) and testing (20%) sets.
6. Checking for duplicate records.
7. Applying StandardScaler for feature scaling.
8. Training the Logistic Regression model.
9. Evaluating model performance.
10. Visualizing the Confusion Matrix.

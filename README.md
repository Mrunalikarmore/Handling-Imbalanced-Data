# 📊 Handling Imbalanced Data in Machine Learning



## Project Overview

Class imbalance is a common challenge in machine learning classification tasks, especially in domains such as fraud detection, healthcare, cybersecurity, and anomaly detection.

This project explores multiple techniques for handling imbalanced datasets and compares their impact on classification performance.

The Credit Card Fraud Detection dataset was used to demonstrate how different balancing approaches affect model behavior and evaluation metrics.

---

## Problem Statement

Fraudulent transactions represent only a small fraction of all transactions.

As a result, machine learning models may become biased toward the majority class and fail to identify important minority-class observations.

The objective of this project is to evaluate various imbalance handling techniques and determine their effectiveness in improving fraud detection.

---

## Dataset

**Credit Card Fraud Detection Dataset:kaggle**


Due to GitHub file size limitations, the dataset is not included in this repository.
Dataset source:
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud


- Total Transactions: 284,807
- Fraudulent Transactions: 492
- Legitimate Transactions: 284,315

Target Variable:

- 0 → Legitimate Transaction
- 1 → Fraudulent Transaction

This represents a highly imbalanced classification problem.

---

## Techniques Implemented

### 1. Baseline Logistic Regression

A Logistic Regression model was trained on the original imbalanced dataset to establish baseline performance.

---

### 2. Random Undersampling

Randomly reduces the majority class until both classes contain equal samples.

**Advantages**
- Simple implementation
- Faster training

**Disadvantages**
- Information loss
- Discards valuable majority-class data

---

### 3. Random Oversampling

Duplicates minority-class observations until both classes are balanced.

**Advantages**
- Retains all original data

**Disadvantages**
- Risk of overfitting
- Creates duplicate observations

---

### 4. SMOTE

Synthetic Minority Oversampling Technique.

Creates synthetic minority-class samples instead of duplicating existing observations.

**Advantages**
- Reduces overfitting
- Generates new minority-class examples

**Disadvantages**
- May introduce noisy synthetic samples

---

### 5. Balanced Random Forest

An ensemble learning technique designed specifically for imbalanced datasets.

For each tree:
- Retains all minority-class samples
- Randomly samples an equal number of majority-class samples
- Trains a balanced decision tree

Final predictions are generated using majority voting.

---

### 6. Class Weighting

Instead of modifying the dataset, higher penalties are assigned to minority-class misclassifications during training.

**Advantages**
- No data duplication
- No information loss
- Easy to implement

---

## Evaluation Metrics

The following metrics were used to evaluate model performance:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

### Why Not Accuracy Alone?

In imbalanced datasets, a model can achieve high accuracy simply by predicting the majority class.

Therefore, Precision, Recall, and F1 Score provide more meaningful insights into model performance.

---

## Key Findings

- Accuracy is not sufficient for evaluating imbalanced classification problems.
- Recall is critical in fraud detection because missing fraudulent transactions can be costly.
- Sampling techniques and cost-sensitive learning significantly improve minority-class detection.
- Ensemble methods can effectively handle severe class imbalance.
- Each technique presents a trade-off between Precision and Recall.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Imbalanced-Learn

---

## Project Structure


If you found this project helpful, consider giving it a star.

Thank you for visiting this repository!

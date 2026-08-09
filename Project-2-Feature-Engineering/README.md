# Credit Card Fraud Detection using Machine Learning

## Overview

Machine learning project for detecting fraudulent credit card
transactions.

## Dataset

-   50,000 sampled transactions
-   31 features
-   No missing values
-   46 duplicate rows removed
-   SMOTE used for class balancing

## Models

  Model                   Accuracy   Precision   Recall     F1   ROC-AUC
  --------------------- ---------- ----------- -------- ------ ---------
  Logistic Regression       0.9990        0.82     0.88   0.85      0.97
  Random Forest             0.9995        0.95     0.93   0.94      0.99

## Key Findings

-   Random Forest outperformed Logistic Regression.
-   Most important features: V14, V4, V10, V17, V12.

## Tech Stack

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn,
imbalanced-learn

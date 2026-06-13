# Employee Attrition & Performance

## Overview

This project focuses on predicting employee attrition using machine learning techniques. It includes data preprocessing, feature engineering, handling class imbalance, and model evaluation.

## Dataset

The dataset used is HR Employee Attrition dataset (`WA_Fn-UseC_-HR-Employee-Attrition.csv`).

## Key Steps

### Data Preprocessing

* Encoding categorical variables using:

  * Target Encoding
  * One-Hot Encoding
* Converting binary features (Yes/No → 0/1)
* Dropping irrelevant columns

### Outlier Handling

* Detected using IQR method
* Applied `log1p` transformation on skewed numerical features

### Feature Selection

* Variance Threshold
* Recursive Feature Elimination (RFECV)
* Correlation-based filtering

### Handling Imbalanced Data

* SMOTE
* ADASYN

### Models Used

* XGBoost
* Logistic Regression
* AdaBoost
* KNN

### Evaluation

* ROC Curve & AUC
* Accuracy Score
* Cross Validation

## Results

* XGBoost achieved strong performance but showed signs of overfitting based on cross-validation.

## Notes

* Further tuning is needed to reduce overfitting.
* Feature selection strategies can be improved.

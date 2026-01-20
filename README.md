# Bank Marketing Campaign Predictor
Machine learning model to predict customer subscriptions to fixed-term savings deposits for a Portuguese retail bank.

## Overview
Goal: Predict whether customers will subscribe to fixed-term savings deposits to maximize successful subscriptions while minimizing unnecessary calls and campaign costs.
Dataset: 41,188 observations, 20 features (UCI ML Repository - Moro et al.)
Class Distribution: Highly imbalanced (89% no, 11% yes)

## Results
F1 Score - 0.4888
Precision -	0.43
Recall - 0.52
Best Model: Random Forest (fine-tuned with GridSearchCV)

## Top 3 Predictors:
Number of employees (35.9%)
Consumer price index (28.3%)
Consumer confidence index (16.2%)
Economic indicators prove most influential for prediction.

## Methodology
Data Preprocessing:
- Stratified train/test split for imbalanced data
- Feature selection based on correlation analysis
- Missing value imputation (mode for categorical)
- One-hot encoding for categorical features
- StandardScaler for numerical features
- Automated pipeline for reproducibility

Hyperparameter Tuning
- GridSearchCV with 5-fold cross-validation
- Parameters: max_depth, n_estimators, class_weight

# Bank Marketing Campaign Predictor
Machine learning model to predict customer subscriptions to fixed-term savings deposits for a Portuguese retail bank.

## Overview
Predicts whether customers will subscribe to a fixed-term deposit (yes/no) using bank marketing campaign data. Optimizes campaign efficiency by minimizing unnecessary calls while maximizing successful subscriptions.

Dataset: 41,188 observations, 20 features (UCI ML Repository)

## Results
F1 Score (Test): 0.4888
Model: Random Forest (fine-tuned)
Key Predictors: Employment rate, consumer price index, consumer confidence index

## Features
- Stratified train/test split for imbalanced data
- Automated preprocessing pipeline (encoding, scaling, imputation)
- Model comparison (Logistic Regression, Decision Tree, Random Forest)
- GridSearchCV hyperparameter tuning
- 5-fold cross-validation

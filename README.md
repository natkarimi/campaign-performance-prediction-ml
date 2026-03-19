# Campaign Performance Prediction (Machine Learning)

This project focuses on predicting high-performing social media campaigns using machine learning models on a large-scale dataset (300,000+ records).

## Problem Statement

Marketing teams run multiple campaigns but often lack a clear way to identify which campaigns will perform best.  
This project aims to predict high-performing campaigns using historical campaign data.

## Dataset

The dataset used in this project is publicly available on Kaggle:

🔗 [https://www.kaggle.com/datasets/YOUR-LINK-HERE](https://www.kaggle.com/datasets/jsonk11/social-media-advertising-dataset)

Due to size limitations, the dataset is not included in this repository.

## Approach

### 1. Data Preprocessing
- Checked for missing values (none found)
- Encoded categorical variables using one-hot encoding
- Scaled numerical features

### 2. Target Definition
- Created a binary classification target:
  - High-performing campaigns = Top 25% ROI

### 3. Exploratory Data Analysis
- Analyzed distributions of key variables
- Explored relationships between engagement metrics and ROI

### 4. Model Development
Implemented and compared:
- Logistic Regression
- Support Vector Machine (SVM)
- Random Forest
- XGBoost

### 5. Evaluation
- ROC-AUC
- Accuracy
- Confusion Matrix
- Classification Report

### 6. Real-World Consideration
- Applied chronological train-test split to prevent data leakage

## Key Insight

Engagement metrics such as clicks, impressions, and engagement score are strong indicators of campaign performance.

## How to Run

1. Download the dataset from Kaggle using the link above  
2. Place the dataset file in your working directory  
3. Update the file path in the notebook if needed  
4. Run all cells in the notebook  

## Tools Used
- Python
- Pandas
- Scikit-learn
- XGBoost
- Matplotlib / Seaborn

## What This Project Shows

- Ability to work with large datasets (300k+ records)
- Strong understanding of classification problems
- Real-world thinking (avoiding data leakage)
- Model comparison and evaluation

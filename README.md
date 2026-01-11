# SEP 4DM3 Final Project — Loan Approval Prediction & Naive Bayes Classification Demo

### Authors:
- **Henis Nakrani**
- **Ishika Vaghasiya** 

---

## 📌 Overview

This project focuses on predicting **loan approval status** using multiple machine learning classification algorithms and comparing their performance. The pipeline includes:

✔ Data cleaning  
✔ Exploratory Data Analysis (EDA)  
✔ Feature Engineering  
✔ Train/Test Splitting  
✔ Cross-Validation for Hyperparameter Tuning  
✔ Confusion Matrices  
✔ ROC Curves & AUC  
✔ Computational Timing Comparison  
✔ Final Model Selection & Interpretation  

Additionally, a small **manual Naive Bayes classification demo** on car acceptability is included to illustrate Bayesian reasoning without using ML libraries.

---

## 🧾 Dataset Details

Dataset source: **Kaggle Loan Approval Dataset**

Key fields include:

- loan_id
- dependents
- education
- self_employed
- income_annum
- loan_amount
- loan_term
- cibil_score
- residential_assets_value
- commercial_assets_value
- luxury_assets_value
- bank_asset_value
- loan_status (Target: Approved/Rejected)

---

## 🧼 Data Preprocessing & Cleaning

Steps performed:

1. Removed missing values
2. Cleaned rows with empty loan status
3. Converted status to binary target
4. Handled negative data values
5. Target class distribution:


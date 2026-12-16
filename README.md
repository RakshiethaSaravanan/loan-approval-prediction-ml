# Loan Approval Prediction Using Machine Learning

## Project Overview

This project focuses on predicting loan approval status using machine learning classification algorithms. It was completed as **Project 03** as part of my Machine Learning Internship at **BASIXERA TECH**.

The project uses applicant information, financial attributes, credit history, and property area to explore patterns associated with loan approval outcomes.

## Objectives

- Understand and explore a loan prediction dataset.
- Perform data cleaning and exploratory data analysis (EDA).
- Handle missing values and encode categorical variables.
- Build a machine learning preprocessing pipeline.
- Train and evaluate multiple classification algorithms.
- Compare model performance using classification metrics.
- Generate predictions for sample loan applications.

## Dataset

The project uses a loan prediction dataset containing **614 records and 13 columns**, including the target variable `Loan_Status`.

Key features include:

- Gender
- Marital status
- Number of dependents
- Education
- Self-employment status
- Applicant income
- Co-applicant income
- Loan amount
- Loan amount term
- Credit history
- Property area

**Target variable:** `Loan_Status`

- `Y` — Loan approved
- `N` — Loan not approved

The `Loan_ID` column is excluded from model training because it serves as an identifier rather than a predictive feature.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Google Colab

## Project Workflow

1. Load and inspect the dataset.
2. Identify missing values and duplicate records.
3. Clean and preprocess the data.
4. Perform exploratory data analysis.
5. Separate features and target variable.
6. Split the data into training and testing sets.
7. Apply numerical scaling and categorical encoding.
8. Train three classification models.
9. Evaluate model performance.
10. Generate predictions for a sample application.

## Machine Learning Models

The following classification algorithms were implemented:

1. **Logistic Regression**
2. **Decision Tree Classifier**
3. **Random Forest Classifier**

## Model Evaluation

The models were evaluated on a held-out test set containing 123 applications.

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 86.18% | 84.00% | 98.82% | 90.81% |
| Decision Tree | 75.61% | 82.35% | 82.35% | 82.35% |
| Random Forest | 82.11% | 84.62% | 90.59% | 87.50% |

*Precision, recall, and F1-score in this table refer to the approved class. Results are from one train-test split and may vary with different data splits.*

### Key Findings

- Logistic Regression achieved the highest test accuracy at **86.18%**.
- Logistic Regression also achieved the highest approved-class recall at **98.82%**.
- Random Forest achieved the highest approved-class precision at **84.62%**.
- The confusion matrices showed that model performance differed between approved and not-approved applications.

Based on these test results, Logistic Regression was the strongest model by accuracy. However, its recall for the not-approved class was lower, showing why multiple evaluation metrics are important.

## Sample Prediction

A sample loan application was passed through the preprocessing pipeline and evaluated by all three trained models.

**Observed output:**

- Logistic Regression: Approved
- Decision Tree: Approved
- Random Forest: Approved

All three models predicted the approved class for this illustrative input. This example demonstrates model inference and does not guarantee an actual loan approval.

## Repository Contents

- `BASIXERA_Loan_Approval_Prediction.ipynb` — Notebook containing data analysis, preprocessing, model training, evaluation, and predictions.
- `requirements.txt` — Python package dependencies.
- `README.md` — Project documentation.

Saved model files and the final internship report can be added to the repository if needed.

## Skills Gained

- Data preprocessing and exploratory data analysis
- Categorical feature encoding and numerical feature scaling
- Classification model development
- Model evaluation and comparison
- Confusion matrix interpretation
- Using Scikit-learn pipelines
- Working with Google Colab and GitHub

## Limitations

This project is intended for educational purposes. The dataset is limited, and the results come from a single train-test split. Model performance should be validated on additional data before drawing broader conclusions.

**This project must not be used as the sole basis for real-world loan approval or lending decisions.**

## Acknowledgment

This project was completed as part of my Machine Learning Internship at **BASIXERA TECH**, providing practical experience in developing and evaluating machine learning classification models.

---

**Author:** Rakshietha Saravanan

**Domain:** Machine Learning

**Project:** Assignment 03 — Loan Approval Prediction

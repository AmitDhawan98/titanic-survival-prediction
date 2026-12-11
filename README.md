# Titanic Survival Prediction

Predicting whether a passenger survived the Titanic disaster using machine learning classification models.

## Problem
Binary classification: predict passenger survival (Survived = 1, Not Survived = 0) based on passenger details such as class, sex, age, and fare.

## Dataset
Titanic dataset from Kaggle: https://www.kaggle.com/datasets/amitdhawan/titanic-dataset

## Workflow
1. Data cleaning and handling missing values
2. Exploratory Data Analysis (EDA) with visualizations
3. Feature encoding using One-Hot Encoding
4. Train/test split
5. Model training and comparison
6. Hyperparameter tuning with GridSearchCV and cross-validation
7. Evaluation using Accuracy, Precision, F1-score, and ROC-AUC

## Models Compared
- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

## Results (Test Set)
| Model | Highlight |
|---|---|
| XGBoost | Highest accuracy (81%) and precision (81%) |
| Logistic Regression | Highest F1-score (0.74) and ROC-AUC (0.85) |
| Random Forest | 98% train accuracy vs. 80% test accuracy, a sign of overfitting |

## Key Insight
High training accuracy doesn't guarantee good performance on new data. Random Forest's train–test gap showed why validating generalization matters when choosing a model.

## Tools & Libraries
Python, Pandas, NumPy, Matplotlib, Seaborn, scikit-learn, XGBoost

## Author
**Amit Kumar Dhawan**, Aspiring Data Scientist | ML & Generative AI
Email: amitrampurakhurd@gmail.com

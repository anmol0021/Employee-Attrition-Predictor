# Employee Attrition Prediction

## Project Overview

Employee attrition is a major challenge for organizations, leading to increased recruitment costs, productivity loss, and knowledge gaps. This project aims to predict whether an employee is likely to leave the company using machine learning techniques on the IBM HR Analytics Employee Attrition dataset.

The project follows a complete machine learning workflow including data preprocessing, exploratory data analysis (EDA), feature engineering, handling class imbalance, model training, evaluation, and model explainability.


## Dataset

* Dataset: IBM HR Analytics Employee Attrition Dataset
* Total Samples: 1470
* Features: 30 Employee Attributes
* Target Variable: Attrition (Yes / No)

The dataset contains employee demographic, job-related, compensation, satisfaction, and performance information.


## Project Pipeline

1. Data Understanding and Exploration
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Correlation Analysis
5. Feature Encoding and Scaling
6. Train-Test Split
7. Class Imbalance Handling using SMOTE
8. Model Training
9. Hyperparameter Tuning
10. Threshold Optimization
11. SHAP Explainability Analysis
12. Final Model Selection


## Models Evaluated

### Logistic Regression

* Hyperparameter Tuning using GridSearchCV
* Class Imbalance Handling using SMOTE
* Threshold Optimization for business-oriented decision making

### Random Forest

* Hyperparameter Tuning using RandomizedSearchCV
* Feature Importance Analysis



## Final Model

The final selected model is Logistic Regression with SMOTE-based oversampling and threshold tuning.

### Why Logistic Regression?

Although Random Forest achieved slightly higher accuracy, Logistic Regression provided significantly higher recall for identifying employees likely to leave the organization, making it more suitable for HR retention strategies.


## Results

| Metric    | Value |
| --------- | ----- |
| Recall    | 0.83  |
| Precision | 0.32  |
| F1 Score  | 0.46  |
| ROC-AUC   | 0.79  |

Decision Threshold: 0.30



## Key Business Insights

SHAP explainability analysis identified the following factors as the strongest drivers of employee attrition:

* Total Working Years
* OverTime
* Environment Satisfaction
* Years With Current Manager
* Number of Companies Worked
* Job Satisfaction
* Years Since Last Promotion
* Years At Company
* Job Level
* Monthly Income

These insights can help HR departments proactively identify at-risk employees and design retention strategies.


## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Imbalanced-learn (SMOTE)
* SHAP
* Joblib


## Project Structure

```text
emp_attrition_pred/

├── data/
├── models/
│   └── final_pipeline.pkl
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_eda.ipynb
│   └── 03_preprocessing.ipynb
├── reports/
├── requirements.txt
└── README.md
```

---

## Future Improvements

* Deploy the model using Streamlit or Flask
* Experiment with advanced ensemble models such as XGBoost and LightGBM
* Incorporate automated retraining pipelines
* Build a dashboard for HR analytics and employee retention monitoring

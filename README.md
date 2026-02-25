# 🏦 Credit Risk Classification System  
## End-to-End Machine Learning Pipeline for Loan Default Prediction

---

## 📌 Project Overview

This project presents a complete end-to-end machine learning pipeline developed to automate credit risk assessment for a digital lending platform. The primary objective was to replace slow and inconsistent manual loan evaluation processes with a fast, scalable, and data-driven predictive system.

The solution predicts whether a loan applicant is likely to repay (**good**) or default (**bad**) based on demographic and financial attributes. The final system is designed to generate real-time predictions while minimizing financial risk for the organization.

---

## 🎯 Business Objective

Financial institutions face significant challenges in identifying high-risk applicants during loan approval. Manual processes are:

- Time-consuming (3–5 days per application)  
- Inconsistent across decision-makers  
- Difficult to scale  
- Prone to financial losses due to undetected defaults  

The goal of this project was to:

- Automate credit risk prediction  
- Achieve at least **75% recall** for default cases  
- Enable predictions in under one second  
- Maintain interpretability and reliability  

---

## 📊 Dataset Information

The project uses the **German Credit Risk Dataset**, which contains 1,000 loan applications labeled as either:

- **Good** – Creditworthy applicant  
- **Bad** – Default risk  

### Key Features

- Age  
- Job category  
- Housing type  
- Saving accounts  
- Checking account balance  
- Credit amount  
- Loan duration  
- Loan purpose  

---

## 🔍 Project Workflow

This project follows the complete machine learning lifecycle:

### 1️⃣ Exploratory Data Analysis (EDA)

- Identified patterns between financial attributes and default risk  
- Analyzed class distribution  
- Studied correlations and feature behavior  
- Generated visualizations including histograms, boxplots, heatmaps, ROC curves, and confusion matrices  

---

### 2️⃣ Data Preprocessing

- Handled missing values in savings and checking accounts  
- Applied encoding to categorical variables  
- Standardized numerical features where required  
- Performed an 80–20 train-test split  

---

### 3️⃣ Feature Engineering

Created additional meaningful features to improve predictive performance, including:

- Credit-to-Duration Ratio  
- Age Group categories  
- High-Risk Loan Purpose indicator  
- Account Stability Score  

---

### 4️⃣ Model Development

Four classification models were implemented and compared:

- Logistic Regression  
- Decision Tree  
- Random Forest  
- XGBoost  

---

### 5️⃣ Hyperparameter Tuning

- Applied GridSearchCV with 5-fold cross-validation  
- Optimized models using **Recall** as the primary scoring metric  
- Selected best-performing hyperparameters  

---

### 6️⃣ Experiment Tracking

MLflow was used to log:

- Hyperparameters  
- Evaluation metrics  
- Model artifacts  

This ensured reproducibility and structured experiment tracking.

---

### 7️⃣ Model Evaluation

Models were evaluated using:

- Accuracy  
- Precision  
- Recall  
- F1 Score  
- AUC-ROC  

Special emphasis was placed on **Recall**, as failing to detect a defaulter leads to direct financial loss.

---

## 🏆 Final Model Selection

The **Random Forest** model demonstrated the best overall performance.

### Why Random Forest?

- Achieved recall greater than 75% for default cases  
- Maintained strong AUC-ROC performance  
- Balanced precision and recall effectively  
- More stable than Decision Tree  
- More interpretable than XGBoost  

This model was selected for potential deployment.

---

## 🚀 Business Impact

The proposed solution enables:

- Instant credit risk prediction (< 1 second)  
- Reduced financial loss from defaults  
- Faster loan approvals  
- Improved decision consistency  
- Scalable processing of large application volumes  

---

## 🛠 Deployment Strategy

The model can be deployed as:

- A REST API using FastAPI  
- Hosted on AWS EC2 or Google Cloud  
- Containerized using Docker  

### Monitoring Recommendations

- Track recall and AUC periodically  
- Monitor data drift using stability metrics  
- Retrain the model quarterly or when performance declines  

---

## 📁 Project Structure
T2_Project_MayankSharma/
│
├── Notebooks/
│   ├── 01_EDA_Preprocessing.ipynb
│   ├── 02_Model_Development.ipynb
│   └── 03_Model_Evaluation.ipynb
│
├── Data/
│   ├── german_credit_data.csv
│   ├── X_train.csv
│   ├── X_test.csv
│   ├── y_train.csv
│   └── y_test.csv
│
├── Models/
│   ├── logistic_regression.pkl
│   ├── decision_tree.pkl
│   ├── random_forest.pkl
│   └── xgboost.pkl
│
├── Visualizations/
│   ├── target_distribution.png
│   ├── confusion_matrices.png
│   ├── roc_curves.png
│   └── feature_importance.png
│
└── Report/
    └── Technical_Report.pdf


---

## 🧠 Key Learnings

- Importance of business-driven metric selection  
- Practical application of hyperparameter tuning  
- Real-world experiment tracking using MLflow  
- Model interpretability considerations  
- End-to-end pipeline reproducibility  

---

## 📌 Future Improvements

- Cost-sensitive learning to penalize false negatives  
- Threshold tuning to further improve recall  
- SHAP-based explainability for regulatory transparency  
- Automated CI/CD pipeline for deployment  
- Real-time monitoring dashboard  

---

## 👤 Author

**Mayank Sharma**

# Customer Churn Prediction with Tableau Dashboard

This project focuses on predicting customer churn using Machine Learning techniques and presenting business insights through interactive Tableau dashboards. The objective is to help organizations identify high-risk customers, understand churn drivers, and support strategic retention planning.

---

## Project Overview

Customer churn significantly affects the financial performance of subscription-based businesses. By analyzing customer demographics, service usage, billing behavior, and support interactions, this project develops a predictive model to identify customers likely to discontinue services.

The project includes:

- Machine Learning model for churn classification  
- Risk scoring for each customer  
- Tableau dashboards for business analysis  
- Segmentation insights and recommended retention strategies  

---

## Workflow

### 1. Data Preparation
- Handling missing values  
- Encoding categorical variables  
- Deriving new features such as tenure and support activity  
- Generating the churn label  
- Creating a risk score (0–100) based on model predictions  

### 2. Exploratory Data Analysis (EDA)
- Churn distribution and trends  
- Customer segment analysis  
- Service usage behavior  
- Billing and contract type patterns  

### 3. Machine Learning Modeling
The following models were developed and compared:

- Logistic Regression  
- Random Forest  
- XGBoost (best-performing model)

Evaluation metrics:

- ROC-AUC  
- Accuracy  
- Precision and Recall  
- Confusion Matrix  

The final model produces:

- Predicted churn probability  
- Risk score for each customer  

---

## Tableau Dashboard

The Tableau component includes three dashboards designed for business users.

### Dashboard 1: Executive Summary
- Overall churn rate  
- Monthly churn trends  
- High-risk customer count  
- Churn distribution by contract type  
- Churn distribution by payment method  
- Estimated value at risk  

### Dashboard 2: Segmentation and Insights
- Churn rate by tenure  
- Heatmap of monthly charges vs. tenure  
- Service usage segmentation  
- Distribution of predicted churn probability  

### Dashboard 3: High-Risk Customer Table
Contains detailed information for targeted retention actions:

- Customer ID  
- Predicted churn probability  
- Risk score  
- Value at risk  
- Recommended retention action  

A Tableau Public link can be added here once the dashboard is published.

---

## Repository Structure
customer-churn-prediction/
│
├── README.md
├── requirements.txt
│
├── data/
│   └── churn_data.csv
│
├── notebooks/
│   └── churn_model.ipynb
│
├── models/
│   └── churn_model.pkl
│
├── tableau/
│   ├── churn_dashboard.twb
│   └── screenshots/
│       ├── summary.png
│       ├── segmentation.png
│       └── high_risk_list.png

---

## Risk Score Calculation


Risk Categories:  
- High Risk: 70–100  
- Medium Risk: 40–69  
- Low Risk: 0–39  

---

## Key Insights

- Month-to-month contract customers exhibit the highest churn rates.  
- Customers using mailed check as a payment method are more likely to churn.  
- Low-tenure customers show greater instability and higher churn probability.  
- Increased support ticket activity correlates strongly with churn.  
- Customers with high monthly charges but low engagement represent a high-risk group.  

---

## Technologies Used

### Python
- Pandas  
- NumPy  
- Scikit-Learn  
- XGBoost  
- Matplotlib and Seaborn  

### Tableau
- Interactive dashboards  
- Segmentation-based visual analytics  
- Executive-level churn reporting  

---

## How to Reproduce

1. Clone the repository.  
2. Install dependencies using:  
3. Run the notebook to train the model and generate predictions.  
4. Export prediction results as a CSV file.  
5. Load the CSV into Tableau for visualization.  
6. Publish the dashboard to Tableau Public (optional).  

---

## Project Outcome

- Development of a predictive churn model with interpretable insights.  
- Identification of customers at high risk of churn.  
- Creation of business dashboards to support decision-making.  
- Practical application suitable for Data Analyst, Business Analyst, and Machine Learning roles.



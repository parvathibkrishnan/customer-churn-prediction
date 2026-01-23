#  Customer Churn Prediction (Telco) – Machine Learning Project

##  Project Overview
This project predicts whether a telecom customer will **churn (leave the service)** based on customer demographics, subscription services, contract type, billing method, and payment details.  
The goal is to help businesses identify **high-risk customers** early and take actions to improve retention. :contentReference[oaicite:0]{index=0}

---

##  Objective
✅ Build a churn prediction model using the **Telco Customer Churn dataset**  
✅ Perform data cleaning + preprocessing  
✅ Train and evaluate classification models  
✅ Generate churn probability + risk category output for business use (Tableau-ready)

---

##  Dataset Details
- Rows: **7043**
- Columns: **21**
- Target column: **Churn** (`Yes` / `No`) :contentReference[oaicite:1]{index=1}

### Key Features
- Customer info: `gender`, `SeniorCitizen`, `Partner`, `Dependents`, `tenure`
- Services: `PhoneService`, `InternetService`, `OnlineSecurity`, `TechSupport`, etc.
- Billing: `Contract`, `PaperlessBilling`, `PaymentMethod`
- Charges: `MonthlyCharges`, `TotalCharges`

---

##  Data Preprocessing
Steps followed in the notebook: :contentReference[oaicite:2]{index=2}
- Converted `TotalCharges` from object → numeric (`errors="coerce"`)
- Filled missing values in `TotalCharges` using **median**
- Dropped `customerID` (not useful for prediction)
- Converted target column:
  - `Churn`: `Yes → 1`, `No → 0`
- Encoded categorical features using **One-Hot Encoding (`get_dummies`)**
- Performed **Stratified train-test split** (80/20)
- Feature scaling using **StandardScaler**

---

##  Models Implemented

###  1) Logistic Regression
- Accuracy: **0.81**
- Confusion Matrix:




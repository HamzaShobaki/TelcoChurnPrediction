# Telco Churn Prediction and Retention Intelligence System

### Applied Data Mining (402333) — American University of Madaba (AUM)

---

## 👥 Team Information

- **Course:** Applied Data Mining (402333)
- **Institution:** American University of Madaba (AUM)
- **Completed Milestones:**
  - **Phase 1:** Project Proposal (Idea, Problem Statement, and Environment Setup)
  - **Phase 2:** Data Warehousing, Cleaning, EDA, Leak-Free Preprocessing & Baseline Mining Models

| Student Name |
| :--- |
| **Hamza Shobaki** |
| **Samer Abuzeineh** |

---

## 📌 1. Project Proposal & Business Problem Formulation (Phase 1)

In the telecommunications sector, intense competition and minimal switching barriers make customer churn a primary driver of recurring revenue loss. Acquiring a new telecom subscriber costs between **5 to 7 times more** than retaining an existing account.

Conventional retention operations rely primarily on reactive win-back efforts initiated after a cancellation request is already submitted. By developing an automated early-warning predictive system using machine learning classification, telecom operators can identify attrition indicators weeks before contract termination.

### Target Users & Operational Context
- **Customer Retention Specialists & Call Center Agents:** Consume individual churn risk probability scores to offer targeted incentives (e.g., speed upgrades, contract discounts).
- **Marketing Campaign Managers:** Restructure vulnerable package offerings (e.g., month-to-month contracts and electronic check billing).

---

## 🎯 2. Research Question & Metric Justification

> **Quantifiable Research Question:**  
> *"Can a supervised machine learning classification pipeline accurately identify telecom subscribers at risk of churn, achieving a Macro-averaged F1-Score ≥ 0.75 and an actionable minority-class Churn Recall ≥ 0.80 across diverse customer tenure, contract type, and billing profiles while preventing data leakage?"*

### Metric Selection Rationale
With class imbalance (~26.5% churn prevalence), high **Churn Recall (≥ 0.80)** is essential because the financial cost of a **False Negative** (losing an active account) far exceeds the small operational cost of a **False Positive** (offering a loyalty discount to a customer who planned to stay). A **Macro F1-Score (≥ 0.75)** ensures balanced performance across both retained and churned cohorts.

---

## 📊 3. Data Mining Task & Star Schema Architecture

- **Primary Task:** Supervised Binary Classification (`Churn`: Yes / No).
- **Dataset Benchmark:** IBM Telco Customer Churn dataset (7,043 subscriber records, 21 features).
- **Target Feature Distribution:**
  - **Class 1 (Churn = Yes):** 1,869 subscribers (26.54%)
  - **Class 0 (Churn = No):** 5,174 subscribers (73.46%)

### Dimensional Star Schema (`warehouse_tables/`)

| Table Name | Key Attributes & Features | Role in Data Warehouse |
| :--- | :--- | :--- |
| `dim_customer_profile` | `customerID` (PK), `gender`, `SeniorCitizen`, `Partner`, `Dependents` | Demographics Dimension |
| `dim_telecom_services` | `customerID` (PK), `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies` | Subscriptions Dimension |
| `dim_contract_billing` | `customerID` (PK), `Contract`, `PaperlessBilling`, `PaymentMethod` | Billing & Contract Dimension |
| `fact_customer_churn` | `customerID` (FK), `tenure`, `MonthlyCharges`, `TotalCharges`, `charges_per_tenure` (engineered); **`Churn` (Target)** | Gold Fact Table (ML-Ready) |

---

## 🔍 4. Phase 2 Summary: Cleaning, EDA, Preprocessing & Baselines

- **Data Cleaning & Outlier Inspection:** Verified 0 duplicate rows, coerced `TotalCharges` to numeric and imputed 11 blank entries (`tenure = 0`) with `0.0`, and performed Interquartile Range (IQR) outlier checks across numerical features.
- **Exploratory Data Analysis (EDA):** Generated distribution plots, contract/tenure/billing comparisons, and a numerical correlation heatmap saved in `figures/`.
- **Leak-Free Preprocessing Pipeline:** Applied One-Hot Encoding (`drop_first=True`), Stratified 80/20 Train–Test Split, `StandardScaler` fitted strictly on `X_train`, and `SMOTE` applied exclusively to training data (keeping the 1,409-row test set untouched).
- **Baseline Mining Models:** Benchmarked **Decision Tree (`max_depth=5`)** and **Logistic Regression** on the hold-out test set using Accuracy, Macro F1-Score, Churn Recall, Churn Precision, and Confusion Matrices.

---

## 🛠️ 5. Technology Stack & Infrastructure

- **Compute & Distributed ETL:** Python 3.10+, Pandas, NumPy, and PySpark / Delta Lake architecture.
- **Visualization:** Matplotlib and Seaborn.
- **Machine Learning Frameworks:** Scikit-Learn 1.3+ (Preprocessing, Decision Trees, Logistic Regression), `imbalanced-learn` (SMOTE), and XGBoost (Phase 3).
- **Experiment Tracking & MLOps:** MLflow (Phase 3).

---

## 🚀 6. How to Run

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt

---

## 📂 5. Repository Directory Layout
```
TelcoChurnPrediction/
├── README.md                              # Project documentation (Phase 1 & Phase 2)
├── requirements.txt                       # Python package dependencies
├── Setup.py                               # Phase 1 environment verification script
├── Telco-Customer-Churn.csv               # IBM Telco raw benchmark dataset (7,043 rows)
├── Applied Data Mining Project.docx       # Phase 1 Proposal Deliverable
├── Phase2_EDA_Cleaning_Baseline.ipynb     # Phase 2 Notebook (ETL, Star Schema, EDA, SMOTE & Baselines)
└──  Phase_2_Progress_Report.docx           # Phase 2 Formal Progress Report Deliverable                 
```


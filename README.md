# 📊 Customer Churn Analysis  
### Data Preprocessing & Feature Engineering Project

---

## ✨ Overview  
This project focuses on **data preprocessing, feature engineering, and exploratory data analysis (EDA)** on a multi-source customer dataset.  

The goal is to transform raw, inconsistent data into a **clean, structured, and machine learning-ready dataset** to predict customer churn.

---

## 🎯 Problem Statement  
A consumer insights company provided customer data from multiple sources (CSV, JSON, SQL, API).  

The objective is to:
- Integrate data from different formats  
- Clean and preprocess the dataset  
- Perform exploratory data analysis  
- Prepare the dataset for churn prediction  

---

## 🧠 Machine Learning Objective  
Predict whether a customer will churn:

- `0` → Not Churn  
- `1` → Churn  

---

## 🗂️ Dataset Architecture  

| Source | Description |
|------|------------|
| CSV | Purchase data (Income, Purchases) |
| JSON | Customer info (Age, Gender) |
| SQL | Subscription data (Tenure, Churn) |
| API | Engagement data (App Usage Hours) |

All datasets are merged using **Customer_ID**.

---

## ⚙️ Workflow  
Data Generation → Data Acquisition → Data Merging → Data Cleaning → EDA → Data Profiling → ML Ready Dataset


---

## 🧹 Data Preprocessing  

- Handled missing values using imputation  
- Removed duplicate records  
- Converted incorrect data types  
- Standardized inconsistent categorical values  

---

## 📊 Exploratory Data Analysis  

### 🔹 Univariate Analysis  
- Distribution of Age, Income, Purchases  

### 🔹 Bivariate Analysis  
- Gender vs Purchases  
- Income vs Churn  

### 🔹 Multivariate Analysis  
- Correlation Heatmap  
- Pairplot  

---

## 📌 Key Insights  

- Higher income customers tend to purchase more  
- Lower income customers show higher churn tendency  
- Customers with higher tenure are less likely to churn  
- Gender has minimal impact on purchasing behavior  

---

## 📈 Data Profiling  

A profiling report was generated using **ydata-profiling**, including:

- Missing values  
- Descriptive statistics  
- Correlations  
- Data quality warnings  

Output file: `data_profile_report.html`

---

## 🛠️ Tech Stack  

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- SQLite  
- ydata-profiling  

---

## 💡 Key Learnings  

- Handling multi-source real-world data  
- Importance of data cleaning before ML  
- Performing EDA for insights  
- Identifying data quality issues through profiling  

---

## 🧩 Conclusion  

This project demonstrates how raw data from multiple sources can be transformed into a structured dataset suitable for machine learning.  

Effective preprocessing and analysis improve decision-making and model performance.


# Customer Churn Prediction Pipeline
## Data Preprocessing & Feature Engineering Report

### 1. Project Overview

The Customer Churn Prediction project focuses on understanding customer behavior and preparing customer data for machine learning.

The primary objective is to develop a structured data preprocessing pipeline that transforms raw customer information into clean, consistent, and machine-learning-ready data.

This project covers data exploration, categorical encoding, feature scaling, outlier detection, feature engineering, feature selection, and pipeline development.

### 2. Project Objectives

- Understand the structure and characteristics of customer data.
- Identify missing values and duplicate records.
- Analyze customer churn distribution.
- Convert categorical variables into numerical representations.
- Apply feature scaling techniques.
- Detect and handle statistical outliers.
- Create meaningful features from existing variables.
- Select relevant features for machine learning.
- Build a reusable preprocessing pipeline.

### 3. Dataset Description

**Dataset Name:** customer_churn.csv

**Dataset Dimensions:**
- Total Records: 500
- Total Columns: 9
- Numerical Columns: 5
- Categorical Columns: 4

#### Dataset Attributes

| Column | Description | Data Type |
|---|---|---|
| CustomerID | Unique customer identifier | String |
| Tenure | Customer subscription duration | Integer |
| MonthlyCharges | Monthly customer charges | Integer |
| TotalCharges | Total accumulated charges | Integer |
| Contract | Customer contract type | String |
| PaymentMethod | Customer payment method | String |
| PaperlessBilling | Paperless billing preference | String |
| SeniorCitizen | Senior citizen indicator (0/1) | Integer |
| Churn | Customer churn indicator (0/1) | Integer |

### 4. Data Exploration

The dataset was loaded using the Pandas library.

Initial inspection was performed using:
- `head()` to display the first five records.
- `shape` to identify dataset dimensions.
- `info()` to inspect column data types and non-null values.
- `describe(include='all')` to generate statistical summaries.

#### Initial Findings

- The dataset contains 500 customer records and 9 attributes.
- CustomerID contains unique customer identifiers.
- Tenure ranges from 1 to 71 months.
- MonthlyCharges range from 20 to 199.
- TotalCharges range from 159 to 7992.
- Contract contains three distinct categories.
- PaymentMethod contains three distinct categories.
- PaperlessBilling contains two distinct categories.
- Churn is represented as a binary variable.

### 5. Statistical Analysis

| Metric | Tenure | MonthlyCharges | TotalCharges |
|---|---:|---:|---:|
| Mean | 36.532 | 113.636 | 4237.882 |
| Median | 37 | 115 | 4182.5 |
| Standard Deviation | 20.667 | 51.800 | 2260.620 |
| Minimum | 1 | 20 | 159 |
| Maximum | 71 | 199 | 7992 |

The statistical summary provides an initial understanding of customer tenure, monthly charges, and accumulated charges.

### 6. Initial Churn Analysis

The target variable is `Churn`.

- 0 represents customers who stayed.
- 1 represents customers who left.

#### Churn Distribution

| Customer Category | Count | Percentage |
|---|---:|---:|
| Retained Customers | 447 | 89.4% |
| Churned Customers | 53 | 10.6% |
| Total | 500 | 100% |

The dataset contains an imbalanced target distribution, with retained customers representing the majority class.

This imbalance will be considered during subsequent model development and evaluation.

### 7. Initial Data Quality Assessment

The following checks were performed:

- Missing-value inspection.
- Duplicate-record inspection.
- Duplicate customer identifier inspection.
- Categorical value distribution analysis.
- Target variable distribution analysis.

Detailed verification results will be incorporated after reviewing the corresponding notebook outputs.

### 8. Initial Observations

1. CustomerID is an identifier and should not be used as a predictive feature.
2. Tenure, MonthlyCharges, and TotalCharges are numerical attributes.
3. Contract, PaymentMethod, and PaperlessBilling require categorical encoding.
4. SeniorCitizen is already represented as a binary variable.
5. Churn is the target variable for the prediction task.
6. The target distribution indicates class imbalance.

### 9. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

### 10. Conclusion

The initial exploration established the structure, attributes, and statistical characteristics of the customer churn dataset.

The dataset contains 500 records and 9 columns, including numerical customer information, categorical attributes, and a binary churn target.

The initial churn analysis identified 53 churned customers and 447 retained customers.

These findings establish the foundation for the next stages of the project, which will focus on categorical encoding, feature scaling, outlier treatment, feature engineering, and the development of a complete preprocessing pipeline.

---

**Project:** Customer Churn Prediction Pipeline  
**Phase:** Week 10 – Day 1  
**Status:** Initial Data Exploration Completed
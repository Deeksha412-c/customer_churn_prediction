# Customer Churn Prediction
## Data Preprocessing Report

### 1. Project Overview

This report documents the initial data exploration and preprocessing activities performed as part of the Customer Churn Prediction project.

The objective was to understand the dataset, identify data characteristics, and prepare customer information for machine learning.

### 2. Dataset Description

- **Dataset:** Customer Churn Dataset
- **Source:** https://bit.ly/customer-churn-data
- **Total records:** 500
- **Total columns:** 9

#### Dataset Features

| Column | Description |
|---|---|
| CustomerID | Unique customer identifier |
| Tenure | Number of months the customer has stayed |
| MonthlyCharges | Monthly amount charged |
| TotalCharges | Total amount charged |
| Contract | Customer contract type |
| PaymentMethod | Customer payment method |
| PaperlessBilling | Paperless billing status |
| SeniorCitizen | Senior citizen indicator (0 or 1) |
| Churn | Target variable indicating customer churn (0 or 1) |

### 3. Day 1: Data Exploration and Understanding

**Activities performed:**

- Imported the required Python libraries.
- Loaded the dataset using Pandas.
- Examined the first few records.
- Checked dataset dimensions and column information.
- Generated descriptive statistics.
- Examined categorical variable distributions.
- Visualized numerical distributions and churn distribution.
- Investigated missing values and duplicate records.

**Dataset observations:**

- The dataset contains 500 customer records and 9 columns.
- CustomerID contains unique customer identifiers.
- Churn is the target variable.
- There are 447 customers who stayed and 53 customers who churned.

**Target distribution:**

| Churn status | Customer count | Percentage |
|---|---:|---:|
| Stayed (0) | 447 | 89.4% |
| Churned (1) | 53 | 10.6% |

**Outcome:**

The dataset was explored and its numerical, categorical, and target variables were identified. The target distribution showed class imbalance, with fewer churned customers than retained customers.

### 4. Day 2: Categorical Data Encoding

**Objective:**

Convert categorical variables into numerical representations suitable for machine learning algorithms.

**Techniques implemented:**

**1. Label Encoding**

- Applied LabelEncoder to demonstrate encoding of the PaperlessBilling variable.
- Converted categorical labels into integer representations.

**2. One-Hot Encoding**

- Applied OneHotEncoder to PaymentMethod.
- Created separate binary columns for categorical values.
- Used `handle_unknown='ignore'` to handle previously unseen categories.

**3. Ordinal Encoding**

- Applied OrdinalEncoder to Contract.
- Defined the following order:

| Contract | Encoded value |
|---|---:|
| Month-to-month | 0 |
| One year | 1 |
| Two year | 2 |

**Outcome:**

Successfully implemented and examined three categorical encoding techniques.

### 5. Day 3: Feature Scaling

**Objective:**

Bring numerical features to comparable scales to support machine learning algorithms.

**Numerical features selected:**

- Tenure
- MonthlyCharges
- TotalCharges
- SeniorCitizen

CustomerID and Churn were excluded from scaling.

**Techniques implemented:**

**1. StandardScaler**

Transformed numerical features to have approximately zero mean and unit variance.

**2. MinMaxScaler**

Transformed numerical values into a range between 0 and 1.

**Validation:**

- Standard-scaled values were examined using descriptive statistics.
- Min-max-scaled values were checked for minimum and maximum values.
- Distribution plots and boxplots were used for visual comparison.

**Outcome:**

Successfully implemented and compared standardization and normalization techniques.

### 6. Day 4: Outlier Detection and Handling

**Objective:**

Identify potential outliers in numerical customer features.

**Features examined:**

- Tenure
- MonthlyCharges
- TotalCharges

SeniorCitizen was excluded because it is a binary variable.

**Methods implemented:**

**1. Interquartile Range (IQR)**

Used the first and third quartiles to calculate lower and upper outlier boundaries.

**2. Z-Score**

Used Z-scores to identify observations with an absolute Z-score greater than 3.

**Results:**

The IQR and Z-score analyses identified zero potential outliers in the three selected numerical features.

No observations were removed or capped. The original dataset was preserved.

**Outcome:**

Successfully implemented two outlier detection techniques and compared their results.

### 7. Overall Conclusion

The first four days focused on understanding and preparing the customer churn dataset.

The activities included:

- Initial data exploration
- Categorical data encoding
- Numerical feature scaling
- Outlier detection and handling

These preprocessing exercises provided the foundation for subsequent feature engineering, feature selection, and machine learning pipeline development.
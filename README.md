# Customer Churn Prediction – Data Preprocessing & Feature Engineering

## Project Overview

This project focuses on exploring, preprocessing, and preparing customer data for a machine learning-based customer churn prediction task.

The project demonstrates essential data analytics and machine learning techniques, including categorical encoding, feature scaling, outlier detection, feature engineering, feature selection, and machine learning pipeline creation.

A Random Forest classifier is integrated into a Scikit-learn pipeline to predict whether a customer is likely to leave a service.

## Objectives

- Understand and explore customer churn data.
- Perform categorical data encoding.
- Apply numerical feature scaling.
- Detect potential outliers.
- Create meaningful features from existing variables.
- Identify important predictive features.
- Build a reusable preprocessing and machine learning pipeline.
- Evaluate model performance using classification metrics and cross-validation.

## Dataset Information

- **Dataset:** Customer Churn Dataset
- **Source:** https://bit.ly/customer-churn-data
- **Records:** 500
- **Features:** 9 columns

### Dataset Columns

| Column | Description |
|---|---|
| CustomerID | Customer identifier |
| Tenure | Customer subscription duration |
| MonthlyCharges | Monthly charges |
| TotalCharges | Total charges |
| Contract | Contract type |
| PaymentMethod | Payment method |
| PaperlessBilling | Paperless billing status |
| SeniorCitizen | Senior citizen indicator |
| Churn | Target variable |

### Target Distribution

| Class | Customers | Percentage |
|---|---:|---:|
| Stayed | 447 | 89.4% |
| Churned | 53 | 10.6% |

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Jupyter Notebook
- Joblib

## Project Structure

```text
customer-churn-prediction/
│
├── churn_prediction_pipeline.ipynb
├── churn_data.csv
│
├── preprocessing_report.md
├── feature_engineering_documentation.md
├── README.md
│
├── feature_importance_results.csv
├── feature_selection_comparison.csv
├── high_correlation_pairs.csv
│
├── customer_churn_pipeline.pkl
├── requirements.txt
│
└── screenshots/
```

## Project Implementation

### Day 1 – Data Exploration

- Loaded and examined the dataset.
- Checked its structure and descriptive statistics.
- Explored categorical and numerical variables.
- Examined the churn distribution.

### Day 2 – Categorical Encoding

Implemented:

- Label Encoding
- One-Hot Encoding
- Ordinal Encoding

### Day 3 – Feature Scaling

Implemented:

- StandardScaler
- MinMaxScaler

### Day 4 – Outlier Detection

Implemented:

- Interquartile Range (IQR)
- Z-Score

No potential outliers were identified using the selected thresholds.

### Day 5 – Feature Engineering

Created five additional features:

| Feature | Description |
|---|---|
| AverageMonthlySpend | TotalCharges divided by Tenure |
| TenureCategory | Groups customers into New, Medium, and Long-term |
| CustomerValueSegment | Groups customers into Low, Medium, and High Value |
| HighMonthlyCharge | Indicates whether monthly charges exceed the median |
| ContractRisk | Indicates whether the contract is Month-to-month |

### Day 6 – Feature Selection

Implemented:

- Correlation analysis
- Random Forest feature importance
- Multicollinearity analysis

The eight provisionally selected features were:

1. Tenure
2. MonthlyCharges
3. TotalCharges
4. SeniorCitizen
5. Contract
6. PaymentMethod
7. PaperlessBilling
8. AverageMonthlySpend

### Day 7 – Data Pipeline Creation

Built a reusable machine learning pipeline using:

- SimpleImputer
- StandardScaler
- OneHotEncoder
- ColumnTransformer
- Scikit-learn Pipeline
- RandomForestClassifier

The dataset was divided into 80% training data and 20% testing data using stratified sampling.

The trained pipeline was saved as:

`customer_churn_pipeline.pkl`

## Model Evaluation

### Test Set Performance

| Metric | Score |
|---|---:|
| Accuracy | 99.00% |
| Precision | 91.67% |
| Recall | 100.00% |
| F1-score | 95.65% |

### 5-Fold Stratified Cross-Validation

| Metric | Mean Score | Standard Deviation |
|---|---:|---:|
| Accuracy | 0.9550 | 0.0127 |
| Precision | 0.7378 | 0.0722 |
| Recall | 0.9056 | 0.0849 |
| F1-score | 0.8082 | 0.0503 |

**Interpretation:**

The model achieved high recall during cross-validation, indicating that it identified most churned customers across the validation folds.

However, precision was lower than the single test-set result. This suggests that some customers predicted to churn may actually stay.

Cross-validation provides a more reliable estimate of generalization than relying only on the single test-set result.

## Installation and Setup

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

### 2. Navigate to the project folder

```bash
cd customer-churn-prediction
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `churn_prediction_pipeline.ipynb` and execute the cells.

## Future Improvements

- Perform hyperparameter tuning.
- Evaluate additional classification algorithms.
- Improve precision while maintaining strong churn recall.
- Investigate feature importance using permutation importance.
- Evaluate performance on additional unseen customer data.
- Develop a simple interface for customer churn predictions.

## Conclusion

This project provided practical experience in data exploration, preprocessing, feature engineering, feature selection, and machine learning pipeline development.

The final Scikit-learn pipeline integrates preprocessing and Random Forest classification into a reusable workflow.

The project demonstrates an end-to-end approach to preparing customer data and developing a baseline customer churn prediction model.

## Author

**Student Project – Data Analytics Internship**


# Feature Engineering Documentation

## 1. Overview

Feature engineering is the process of creating meaningful new features from existing dataset columns to improve the information available to machine learning algorithms.

## 2. Dataset

Customer Churn Dataset – 500 records.

## 3. Engineered Features

### 3.1 AverageMonthlySpend
- Formula: `TotalCharges / Tenure`
- Purpose: Estimates average monthly spending based on total charges and tenure.

### 3.2 TenureCategory
- New: Tenure ≤ 12 months
- Medium: Tenure between 13 and 36 months
- Long-term: Tenure > 36 months
- Purpose: Groups customers according to their relationship duration.

### 3.3 CustomerValueSegment
- Low Value
- Medium Value
- High Value
- Method: Segmentation using the 33rd and 66th percentiles of TotalCharges.
- Purpose: Groups customers based on cumulative spending.

### 3.4 HighMonthlyCharge
- 1: MonthlyCharges greater than the dataset median.
- 0: MonthlyCharges less than or equal to the dataset median.
- Purpose: Identifies customers with above-median monthly charges.

### 3.5 ContractRisk
- 1: Month-to-month contract.
- 0: One-year or two-year contract.
- Purpose: Identifies customers with month-to-month contracts.
- Note: This is a contract indicator, not a direct measurement of churn probability.

## 4. Validation

The five engineered features were inspected for:
- Successful column creation.
- Missing values.
- Appropriate data types.
- Numerical feature statistics.
- Categorical and binary feature distributions.

## 5. Visualization

Count plots were created to examine:
- Tenure categories.
- Customer value segments.
- High monthly charge distribution.
- Contract risk distribution.

## 6. Conclusion

Five new features were successfully engineered and explored. These features provide additional customer information for subsequent feature selection and machine learning preprocessing.

Note: Thresholds and category boundaries calculated during exploration must be learned from training data only when building the final machine learning pipeline to prevent data leakage.


# Day 6: Feature Selection

## 1. Objective

Identify relevant features for predicting customer churn and investigate redundant features.

## 2. Techniques Implemented

### 2.1 Correlation Analysis
- Calculated correlations between encoded features and the Churn target.
- Ranked features according to the strength of their linear relationship with Churn.
- Visualized relationships using a correlation heatmap.

### 2.2 Random Forest Feature Importance
- Trained a Random Forest classifier.
- Used a stratified 80:20 train-test split.
- Applied balanced class weights.
- Extracted and ranked feature importance scores.
- Visualized the top 10 features.

### 2.3 Multicollinearity Investigation
- Calculated absolute correlations between predictor features.
- Identified feature pairs with correlation greater than or equal to 0.85.
- Investigated potential redundancy among engineered and original features.

## 3. Generated Outputs

- Feature importance ranking.
- Correlation analysis results.
- Feature selection comparison.
- Highly correlated feature pairs.

## 4. Conclusion

Two feature-selection approaches were implemented successfully: correlation analysis and Random Forest feature importance.

A correlation-based redundancy investigation was also performed.

Final feature retention should be determined using validation performance, with preprocessing and feature selection fitted exclusively on training data.


### Day 7: Data Pipeline Creation and Model Evaluation

**Objective**

Develop a reusable machine learning pipeline for customer churn prediction using Scikit-learn.

**Implementation**

1. Prepared eight selected input features and the Churn target.
2. Split the dataset into 80% training and 20% testing data using stratified sampling.
3. Created a numerical preprocessing pipeline using median imputation and StandardScaler.
4. Created a categorical preprocessing pipeline using most-frequent imputation and OneHotEncoder.
5. Combined both pipelines using ColumnTransformer.
6. Integrated preprocessing and RandomForestClassifier using Pipeline.
7. Trained the model and generated predictions.
8. Evaluated model performance using classification metrics and a confusion matrix.
9. Saved the trained pipeline as `customer_churn_pipeline.pkl`.
10. Performed 5-fold stratified cross-validation.

**Test Set Results**

| Metric | Score |
|---|---:|
| Accuracy | 99.00% |
| Precision | 91.67% |
| Recall | 100.00% |
| F1-score | 95.65% |

**Cross-Validation Results**

| Metric | Mean | Standard Deviation |
|---|---:|---:|
| Accuracy | 0.9550 | 0.0127 |
| Precision | 0.7378 | 0.0722 |
| Recall | 0.9056 | 0.0849 |
| F1-score | 0.8082 | 0.0503 |

**Conclusion**

The machine learning pipeline successfully integrates data preprocessing, feature transformation, model training, and evaluation. Cross-validation provides a more robust estimate of model performance than relying on a single train-test split.

The model demonstrates strong churn recall, although precision varies across validation folds. Further evaluation and tuning may improve generalization.
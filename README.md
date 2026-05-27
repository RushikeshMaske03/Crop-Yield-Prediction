# Corn Yield Prediction using Machine Learning

# 📌 Project Overview
This project focuses on predicting corn yield using Machine Learning techniques based on different agricultural input features.
The objective is to build a robust regression model that can accurately estimate crop yield and identify the major factors influencing agricultural productivity.

---
# 🎯 Problem Statement
predict corn yield using historical agricultural and demographic data

---
# 📂 Dataset Features
The dataset contains information related to agricultural. Target Variable:Yield

---
# ⚙️ Project Workflow
## 1. Data Loading & Basic Checks
Initial steps included:
- Loading dataset
- Checking shape and datatypes
- Identifying missing values
- Statistical summary
- Duplicate value checks
- null values checks
## 2. Data Preprocessing
### 1. Missing Value Handling:
#### Numerical Features: Median Imputation
- Used for skewed numerical data because median is resistant to outliers and extreme values.
#### categorical features: Mode Imputation
- it preserves the most frequent category.
### 2. Outlier Handling;
#### 3-Sigma Rule
- Used for normally distributed numerical features.
- Reason:
For normal distributions, almost all values lie within μ±3σ
- This method effectively removes extreme abnormal values.

#### IQR Method
- Used for skewed distributions.
- Reason:
Skewed data is not symmetric, so mean and standard deviation become unreliable.
- IQR is more robust for skewed distributions.
- Formula:
IQR = Q3 - Q1

---
# 📊 3. Exploratory Data Analysis (EDA)
## Univariate Analysis:
### Key Insights

- Household Size:
 Most households contain 3–6 members.

- Land Size (Acreage):
Majority of farms are between 0.5–0.6 acres.

- Fertilizer Usage:
Most farmers use 24–50 fertilizer units.

- Yield Distribution:
Higher yield values occur less frequently.

- Education:
Primary education is the most common.

- Gender:
Female farmers are slightly more represented.

- Age Groups:
Most farmers belong to the 36–45 age group.

- Advisory Source:
Radio is the dominant advisory source.Television and internet are least used.

- Extension Providers:
County Government is the largest provider.

- Advisory Language:
Kiswahili is the most commonly used language.
 
## Bivariate Analysis:
### Features Showing Linear Relationship with Yield
- Household Size
- Acreage
- Fertilizer Amount
- Reason:
As these variables increase, yield tends to increase proportionally.

### Features Showing Weak/No Relationship
- Latitude
- Longitude
- Reason:
Geographic coordinates alone do not strongly influence yield in this dataset.

## Categories Associated with Higher Yield
Higher yield was observed among farmers with:
- Age group: 18–35
- Degree-level education
- Extension service usage

This suggests that:
- younger farmers
- educated farmers
- farmers receiving agricultural guidance
tend to achieve better productivity.

---
# 🔀 4. Train-Test Splitting

Train-test split was performed before scaling and encoding to prevent data leakage.

Reason:
Applying preprocessing before splitting can leak information from test data into training data, causing unrealistic performance.

---

# 🔄 5. Feature Grouping

Some categorical levels had nearly identical yield behavior.

These categories were merged to:

- reduce dimensionality
- reduce noise
- improve generalization

---

# ⚖️ 6. Feature Scaling & Encoding

## Encoding Techniques
### 1. Ordinal Encoding
Used for ordered categorical features.

### 2. One-Hot Encoding
Used for nominal categorical variables.

Reason:
Machine Learning models require numerical representation.

---

## Standard Scaling

Applied to numerical features.

Reason:
Models like Ridge and Lasso Regression are sensitive to feature magnitude.

Standardization ensures all features contribute equally.

---

# 🔍 7. Feature Selection

Correlation heatmap analysis was performed to detect multicollinearity.

Observation:
- No strong multicollinearity was found.

Reason:
Highly correlated features can destabilize linear regression coefficients.

---

# 🤖 8. Model Building

The following regression models were trained:

- Linear Regression
- Ridge Regression
- Lasso Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor

---

## 📈 Model Evaluation Metrics

Models were evaluated using:

### R² Score
Measures explained variance.

### MAE (Mean Absolute Error)
Average prediction error.

### RMSE (Root Mean Squared Error)
Penalizes larger prediction errors.

---

## 📊 Performance Without Hyperparameter Tuning

| Model | R² Score | MAE | RMSE |
|---|---|---|---|
| Lasso Regression | 0.7157 | 40.91 | 70.15 |
| Ridge Regression | 0.7028 | 41.50 | 71.72 |
| Random Forest | 0.6967 | 44.49 | 72.46 |
| Gradient Boosting | 0.6898 | 46.89 | 73.27 |
| Linear Regression | 0.6813 | 44.14 | 74.27 |
| Decision Tree | 0.6245 | 49.77 | 80.62 |

---

### 🔄 Cross Validation & Hyperparameter Tuning

GridSearchCV with 5-Fold Cross Validation was applied.

Purpose:
- improve model generalization
- reduce overfitting
- find optimal hyperparameters

---

## 📊 Performance After CV & Hyperparameter Tuning

| Model | CV Score | Test R² | MAE | RMSE |
|---|---|---|---|---|
| Lasso Regression | 0.8702 | 0.7157 | 40.91 | 70.15 |
| Decision Tree | 0.8606 | 0.6876 | 45.01 | 73.53 |
| Gradient Boosting | 0.8684 | 0.6861 | 45.95 | 73.71 |
| Ridge Regression | 0.8638 | 0.6842 | 43.80 | 73.92 |
| Random Forest | 0.8861 | 0.6835 | 46.58 | 74.01 |
| Linear Regression | 0.8635 | 0.6813 | 44.14 | 74.27 |


<img width="450" height="200" alt="download" src="https://github.com/user-attachments/assets/25b293b6-5b81-4e02-962f-3dadf129f6d9" />

---

## 🏆 Best Model: Lasso Regression

### Why Lasso Performed Best
Lasso Regression achieved:
- Highest Test R² Score: `0.7157`
- Lowest MAE: `40.91`
- Lowest RMSE: `70.15`

This indicates the model generalized better on unseen data.

---

### Interpretation of Results

#### R² = 0.7157
The model explains approximately:

- **71.57% of the variance** in corn yield.

---

#### MAE = 40.91
On average, predictions differ from actual yield values by approximately:

- **±40.91 units**
---

## 📌 Why Other Models Performed Worse

### Random Forest & Gradient Boosting:

Although they achieved high CV scores, their Test R² dropped.
- Random Forest CV Score: `0.886`
- Test R²: `0.684`

This indicates overfitting.

---

### Decision Tree:

Decision Trees are prone to overfitting, especially on smaller datasets.

Even after tuning, performance remained lower than regularized linear models.

---

## Linear & Ridge Regression:

These models performed reasonably well because the dataset contains mostly linear relationships.

However, they could not handle noisy or less important features as effectively as Lasso Regression.

---

# 🛠️ Tech Stack
 
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

# 🚀 Future Improvements

- XGBoost / LightGBM
- Feature engineering
- Deployment using FastAPI
- Cloud deployment on AWS

# 📌 Author

Rushikesh Maske

Data Science | Machine Learning

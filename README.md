# 🏠 House Prices Prediction (Kaggle Competition)

This project is a solution to the famous Kaggle competition:

**House Prices - Advanced Regression Techniques**

The goal of this project is to predict house sale prices using machine learning techniques based on various housing features.

---

## 📌 Problem Statement

Using different housing-related features such as area, quality, number of rooms, garage details, and more, the objective is to build a machine learning model that can accurately predict house prices.

---

## 📂 Dataset

The dataset contains:

* `train.csv` → training dataset with target column `SalePrice`
* `test.csv` → testing dataset without target values
* `sample_submission.csv` → sample submission format

Competition Link:
https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques

---

## ⚙️ Workflow

### 1. Data Preprocessing

* Handled missing values using mean/mode imputation
* Dropped columns with excessive missing values
* Combined train and test datasets for consistent preprocessing
* Applied one-hot encoding using `pd.get_dummies()`

---

### 2. Exploratory Data Analysis (EDA)

Performed visual analysis using:

* Missing value heatmaps
* Feature distributions
* Relationship between important features and sale price

---

### 3. Feature Engineering

Used important features such as:

* OverallQual
* GrLivArea
* GarageCars
* TotalBsmtSF
* FullBath
* YearBuilt
* LotArea
* Neighborhood
* And other encoded categorical features

---

## 🤖 Models Used

### 📌 Submission 1

* Model: **Random Forest Regressor**
* Baseline regression model for price prediction

### 📌 Submission 2

* Model: **XGBoost Regressor**
* Improved performance with boosting-based ensemble learning

---

## 📊 Results

* Achieved improved leaderboard score using XGBoost
* Learned advanced preprocessing techniques for regression tasks
* Improved prediction accuracy compared to baseline models

---

## 🧠 Key Learnings

* Handling missing values effectively
* Importance of feature engineering
* Working with categorical encoding
* Difference between classification and regression problems
* Ensemble learning with Random Forest and XGBoost
* End-to-end Kaggle competition workflow

---

## 🛠️ Tech Stack

* Python 🐍
* Pandas & NumPy
* Matplotlib & Seaborn
* Scikit-learn
* XGBoost
  
---

## 📌 Author

Machine Learning beginner project demonstrating regression workflow and Kaggle competition pipeline.

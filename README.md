# PaisaBazaar Banking Fraud Analysis

## 📌 Project Overview

PaisaBazaar Banking Fraud Analysis is a data analytics and machine learning project focused on analysing customer financial behaviour, identifying credit-risk patterns, and predicting customer credit scores.

The project uses exploratory data analysis, statistical hypothesis testing, feature engineering, data preprocessing, and machine learning techniques to understand the factors associated with customer creditworthiness.

> **Note:** The dataset does not contain a direct fraud/non-fraud label. Therefore, the current project focuses primarily on credit risk and behavioural analysis rather than claiming supervised fraud detection.

---

## 🎯 Problem Statement

Financial institutions need to evaluate customer financial behaviour accurately to identify credit-risk patterns and make better lending decisions.

The objective of this project is to:

- Analyse customer financial and credit behaviour.
- Identify variables associated with creditworthiness.
- Understand relationships between debt, credit utilisation, payment behaviour, and credit scores.
- Perform statistical hypothesis testing.
- Engineer meaningful financial-risk features.
- Build a machine learning model to predict customer credit scores.
- Identify potentially anomalous financial behaviour for future fraud-analysis extensions.

---

## 📊 Dataset

The dataset contains customer-level financial and credit information, including:

- Age
- Annual Income
- Monthly In-hand Salary
- Number of Bank Accounts
- Number of Credit Cards
- Interest Rate
- Number of Loans
- Delayed Payments
- Outstanding Debt
- Credit Utilisation Ratio
- Credit History Age
- Monthly Investment
- Monthly Balance
- Payment Behaviour
- Credit Mix
- Credit Score

### Target Variable

`Credit_Score`

The target contains three categories:

- **Good**
- **Standard**
- **Poor**

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- XGBoost
- Google Colab
- GitHub

---

## 🔍 Project Workflow

### 1. Data Understanding

- Dataset shape
- Dataset information
- Duplicate-value analysis
- Missing-value analysis
- Variable descriptions
- Unique-value analysis
- Descriptive statistics

### 2. Data Wrangling

- Data cleaning
- Missing-value handling
- Duplicate removal
- Data-type correction
- Categorical data preparation

### 3. Exploratory Data Analysis

The project contains 15 visualisations covering relationships between financial variables and credit scores.

Key areas analysed include:

- Credit Score distribution
- Age
- Annual Income
- Outstanding Debt
- Credit Utilisation Ratio
- Monthly Balance
- Delayed Payments
- Payment Delays
- Number of Credit Cards
- Interest Rate
- Number of Loans
- Monthly EMI
- Payment Behaviour
- Correlation analysis
- Pairwise relationships

---

## 📈 Statistical Analysis

Hypothesis testing was performed to determine whether important financial variables have statistically significant differences across credit-score categories.

Examples include:

- Credit Utilisation Ratio vs Credit Score
- Outstanding Debt vs Credit Score
- Number of Delayed Payments vs Credit Score

### Statistical Test

**One-Way ANOVA** was used where a continuous variable was compared across the three credit-score groups.

A significance level of **5% (α = 0.05)** was considered.

---

## ⚙️ Feature Engineering

New financial-risk features were created to capture relationships that raw variables may not represent effectively.

### Engineered Features

**Debt-to-Income Ratio**

```text
Outstanding Debt / Annual Income

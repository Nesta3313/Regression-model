# Predicting Housing Prices Using Multiple Linear Regression and Statistical Inference

This project applies **multiple linear regression** and **classical statistical inference** to the Ames Housing dataset.  
The goal is to understand which property characteristics best explain variation in home prices
and to build an interpretable predictive model grounded in statistical reasoning.

---

## Project Objectives

### **1. Build a statistically valid regression model**
- Identify meaningful predictors of housing prices  
- Fit a multiple linear regression model  
- Interpret coefficients in real-world terms  
- Conduct hypothesis tests and confidence interval analysis  

### **2. Validate model assumptions**
- Linearity  
- Normality of residuals  
- Homoscedasticity  
- Multicollinearity (via VIF)  

### **3. Evaluate the model**
- R-squared and adjusted R-squared  
- Statistical significance (p-values)  
- Effect sizes  
- Residual patterns and diagnostic plots  

### **4. Produce a clean, professional analysis notebook**
Located in:  
`notebooks/01_regression_analysis.ipynb`

---

## 📊 Dataset

**Dataset:** Ames Housing Dataset  
**Source:** Publicly available (Kaggle version)  
**Rows:** ~2,900  
**Columns:** 81 variables including structural features, quality indicators, and sale information.

The dataset is stored in: data/raw/housing.csv


---

## 🧠 Methodology Overview

### **1. Exploratory Data Analysis (EDA)**  
Examined:
- Distributions  
- Missing values  
- Correlation structure  
- Outliers  

### **2. Feature Selection**
Predictors chosen using:
- Correlation with SalePrice  
- Real-estate domain knowledge  
- Numeric stability & low missingness  
- Interpretability for classical regression

Selected initial predictors:
- OverallQual  
- GrLivArea  
- GarageCars  
- TotalBsmtSF  
- FullBath  
- YearBuilt  

### **3. Data Transformations**
- Log transformation of SalePrice to reduce skew  
- Handled missing values by removing rows only for selected predictors  

### **4. Regression Modeling**
Model built using **statsmodels OLS** for:
- Coefficient interpretation  
- p-values  
- Confidence intervals  
- F-statistics  

### **5. Multicollinearity Check**
Used **Variance Inflation Factor (VIF)** to confirm no collinearity issues.

---




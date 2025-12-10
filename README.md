# Deliverable-4
# Breast Cancer Dataset Analysis

## Overview
This project analyzes a breast cancer dataset from the SEER Program (2017 update) containing **4,024 patient records** with demographic and clinical features such as age, tumor size, cancer stage, hormone receptor status, and survival outcomes. The aim was to explore patterns in the data and build predictive models for survival months, survival status, and cancer stage.

---

## Project Workflow

### 1. Data Preparation
- **Missing Values:** Numeric columns imputed with the median; categorical with the mode.  
- **Duplicates & Formatting:** Removed duplicates, standardized categorical labels, and stripped whitespace.  
- **Encoding:** Label encoding for regression tasks; one-hot encoding for classification tasks.  

### 2. Exploratory Data Analysis (EDA)
- Identified demographic patterns (most patients aged 40–70, 85% White).  
- Found correlations between tumor size, staging, and hormone status.  
- Visualized distributions, stage frequencies, and clinical relationships.  

### 3. Modeling
- **Regression:** Linear and Ridge Regression for survival months prediction; Ridge selected for stability (R² = 0.060, RMSE = 22.419).  
- **Classification:** Decision Tree (85.6% accuracy) and tuned k-NN (88.66% accuracy) for survival status; Random Forest (82% accuracy) for cancer stage prediction.  
- **Clustering:** K-Means (k=3) segmented patients into low-, moderate-, and high-risk groups.  
- **Association Rules:** Apriori revealed clinically relevant patterns, such as strong ER–PR positivity correlation (>85% confidence).  

---

## Key Insights
- Early detection focus on ages 40–60 could improve outcomes.  
- Cluster-based risk groups can guide personalized follow-up care.  
- Demographic imbalances (race, marital status) require fairness checks in modeling.  

---

## Ethical Considerations
Data was fully de-identified. Stratified sampling and exclusion of sensitive attributes were used to mitigate bias. Future work should address demographic imbalance for broader applicability.  

---



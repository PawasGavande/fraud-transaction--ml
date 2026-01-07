### **Fraud Transaction Detection using Machine Learning**

##### Project Overview

**STEP 1: Libraries**

This project builds a machine learning model to proactively detect fraudulent transactions and 

generate actionable fraud-prevention insights.

**STEP 2: Dataset Loading \& Inspection**

The dataset contains over 6.3 million transactions with 10 features. The target variable isFraud 

indicates fraudulent activity. Initial inspection helps understand data structure and types.

**STEP 3: Exploratory Data Analysis (EDA)**

EDA is performed to analyze transaction patterns and class imbalance, which is critical for 

guiding model selection and evaluation in fraud detection.

**STEP 4: Data Cleaning \& Preprocessing**

Data is prepared by checking missing values, handling outliers, and ensuring consistency to 

improve model reliability.

**STEP 5: Outlier \& Multicollinearity Analysis**

Log transformation is applied to transaction amounts to reduce skewness. Correlation analysis 

identifies expected multicollinearity among balance features, which tree-based models can 

handle effectively.

**STEP 6: Feature Engineering \& Selection**

Categorical variables are encoded, irrelevant identifiers are removed, and meaningful 

transactional features are selected based on domain relevance.

**STEP 7: Train–Validation Split**

Data is split into training and validation sets using stratified sampling to preserve fraud 

distribution and ensure fair evaluation.

**STEP 8: Model Development (Random Forest)**

A Random Forest model is used to capture complex fraud patterns. Stratified sampling is applied 

during training to ensure computational efficiency.

**STEP 9: Model Evaluation**

Model performance is assessed using Precision, Recall, F1-score, Confusion Matrix, and ROC

AUC, with ROC-AUC being critical for imbalanced data.

**STEP 10: Feature Importance \& Business Insights**

Key fraud drivers such as transaction amount, balance inconsistencies, and transaction types 

(TRANSFER, CASH\_OUT) are identified and used to derive actionable fraud-prevention 

strategies.


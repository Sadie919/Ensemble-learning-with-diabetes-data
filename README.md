# Ensemble Learning Comparison

This project compares ensemble learning methods with baseline machine learning models on an imbalanced classification dataset.

The goal is to demonstrate model selection, hyperparameter tuning, and proper evaluation using metrics suitable for imbalanced data.

## 📊 Dataset

The dataset contains medical features such as glucose level, blood pressure, BMI, age, and other health indicators.

**Target Variable**
- `1` → Diabetes  
- `0` → No Diabetes

## Models Compared

### Baseline Models
- Logistic Regression  
- Decision Tree  
- K-Nearest Neighbors  

### Ensemble Methods
- Bagging: Bagging Tree, Random Forest, Extra Trees  
- Boosting: AdaBoost, Gradient Boosting  

## Training Strategy

- Stratified Train-Test Split  
- Hyperparameter tuning using GridSearchCV  
- Cross-validation with Stratified K-Fold

## Evaluation Metrics

Because the dataset is imbalanced, accuracy alone is not reliable. This project focuses on:

- AUC-ROC  
- PR-AUC (Average Precision)  
- Precision  
- Recall  
- F1-score  
- Accuracy (for reference)

## Key Observations

- Ensemble models generally outperform single models.  
- Boosting methods achieved the highest AUC.

💻 Code & Notebook

You can review the full project code in the shared notebook or run it directly in Google Colab:

👉 **[Open the notebook in Google Colab]([https://colab.research.google.com/drive/1UsjbKR82hXeNTiHSzsOBXlBb6mp5X6d6?usp=sharing]**


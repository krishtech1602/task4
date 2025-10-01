# Logistic Regression – Binary Classification  

##  Project Overview  
This project implements **Logistic Regression** for a binary classification task using the **Breast Cancer Wisconsin dataset**.  
The main objective is to understand how logistic regression works, evaluate it with different metrics, and analyze the effect of changing decision thresholds.  

---

##  Steps Performed  
1. Loaded the **Breast Cancer Wisconsin dataset** from Scikit-learn  
2. Preprocessed the data (standardization using `StandardScaler`)  
3. Split dataset into **training** and **testing** sets  
4. Trained a **Logistic Regression model** using `sklearn.linear_model.LogisticRegression`  
5. Evaluated model performance with:  
   - Confusion Matrix  
   - Precision & Recall  
   - ROC Curve & AUC Score  
6. Tuned the **classification threshold** and observed impact on precision & recall  

---

##  Results  
- Achieved high accuracy in classifying **malignant vs benign tumors**  
- Precision and Recall values demonstrate model reliability  
- ROC-AUC score close to **1.0**, showing strong separability between classes  
- Lowering threshold increased **recall** but decreased **precision**  

---

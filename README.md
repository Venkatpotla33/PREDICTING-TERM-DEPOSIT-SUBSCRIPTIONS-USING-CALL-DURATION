# PREDICTING-TERM-DEPOSIT-SUBSCRIPTIONS-USING-CALL-DURATION

# 📊 Predicting Bank Term Deposit Subscriptions using Machine Learning

A Machine Learning project that predicts whether a customer will subscribe to a bank term deposit by analyzing demographic, financial, and campaign-related data. The project compares a **baseline Logistic Regression model** with an **enhanced model using engineered behavioral features** to improve prediction accuracy and marketing efficiency.

---

## 📌 Project Overview

Banks spend significant resources on telemarketing campaigns, but identifying customers who are likely to subscribe to a term deposit remains a challenge.

This project leverages the **Bank Marketing Dataset** to build a predictive analytics model capable of identifying potential subscribers. In addition to the original dataset features, three novel behavioral features were engineered to improve customer targeting and campaign performance.

---

## 🚀 Features

- Predict customer term deposit subscriptions
- Logistic Regression classification model
- Behavioral Feature Engineering
- Data preprocessing pipeline
- Model performance comparison
- ROC-AUC, Precision-Recall, Confusion Matrix analysis
- Learning Curve evaluation

---

## 🧠 Machine Learning Concepts Used

- Supervised Learning
- Binary Classification
- Logistic Regression
- Feature Engineering
- Data Preprocessing
- One-Hot Encoding
- Feature Scaling
- Pipeline Construction
- Model Evaluation

---

## 📂 Dataset

**Dataset:** Bank Marketing Dataset

The dataset contains customer information including:

- Age
- Job
- Marital Status
- Education
- Account Balance
- Housing Loan
- Personal Loan
- Contact Type
- Campaign Attempts
- Previous Campaign Outcome
- Call Duration
- Subscription Status (Target Variable)

---

## 🔍 Feature Engineering

To improve prediction performance, three novel behavioral features were introduced:

### 📈 Customer Stability Score (CSS)

Measures financial reliability by combining:

- Account Balance
- Default Status

---

### 📞 Engagement Intensity Index (EII)

Captures customer engagement using:

- Call Duration
- Campaign Attempts
- Previous Customer Interactions

---

### 🚫 Campaign Fatigue Indicator (CFI)

Identifies customers who may be less responsive due to repeated marketing contacts.

---

## ⚙️ Machine Learning Pipeline

### Baseline Model

- Data Cleaning
- Train-Test Split (80:20)
- StandardScaler
- OneHotEncoder
- ColumnTransformer
- Logistic Regression

---

### Enhanced Model

Same pipeline as the baseline with the addition of:

- Customer Stability Score
- Engagement Intensity Index
- Campaign Fatigue Indicator

---

## 🛠️ Technologies Used

- Python
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📊 Model Evaluation

The models were evaluated using:

- Accuracy
- ROC-AUC Score
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Precision-Recall Curve
- Learning Curves

---

## 📈 Results

| Metric | Baseline Model | Enhanced Model |
|---------|---------------:|---------------:|
| Accuracy | **0.9012** | **0.9022** |
| ROC-AUC | 0.9056 | 0.9082 |
| Precision | 0.6445 | 0.6543 |
| Recall | 0.3478 | 0.3488 |
| F1 Score | 0.4518 | 0.4550 |

### Key Findings

- Improved customer targeting using engineered features.
- Better ROC-AUC and Precision-Recall performance.
- Reduced false negatives.
- Improved identification of potential subscribers.
- Better generalization on unseen data.

---

## 📊 Feature Importance

The engineered features significantly contributed to prediction performance:

- ✅ Customer Stability Score (CSS)
- ✅ Engagement Intensity Index (EII)
- ✅ Campaign Fatigue Indicator (CFI)

These behavioral features enhanced customer segmentation and marketing efficiency.

---

## 📁 Project Structure

```
Bank-Term-Deposit-Prediction/
│
├── Dataset/
│   ├── bank.csv
│
├── notebooks/
│   ├── Data_Preprocessing.ipynb
│   ├── Feature_Engineering.ipynb
│   ├── Model_Training.ipynb
│
├── Results/
│   ├── Accuracy Comparison
│   ├── ROC Curve
│   ├── Precision Recall Curve
│   ├── Confusion Matrix
│   └── Learning Curves
│
├── requirements.txt
└── README.md
```

---

## 💡 Business Impact

This predictive model helps banks:

- Improve marketing campaign efficiency
- Reduce unnecessary customer contacts
- Increase subscription conversion rates
- Optimize campaign costs
- Enable data-driven customer targeting

---

## 🔮 Future Enhancements

- Random Forest Classifier
- XGBoost Classifier
- Gradient Boosting
- Hyperparameter Optimization
- SHAP Explainability
- LIME Interpretability
- SMOTE for Class Imbalance
- REST API Deployment
- Real-time Prediction System

---

## 🎯 Learning Outcomes

This project provided hands-on experience in:

- Machine Learning Pipelines
- Feature Engineering
- Customer Behavior Analytics
- Predictive Modeling
- Model Evaluation
- Financial Data Analytics
- Business Intelligence

---

## 👨‍💻 Authors

**P. Venkata Narayana**  
*M.Tech in Data Science*  
GITAM University

**N. Gulshan Kumar**  
*M.Tech in Data Science*  
GITAM University

---

## ⭐ If you found this project useful, consider giving it a star!

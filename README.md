**Credit Card Fraud Detection**
This project aims to detect fraudulent credit card transactions using machine learning models on an imbalanced dataset. It applies various algorithms to distinguish legitimate transactions from fraud with high accuracy.

**Dataset**
Source: https://www.kaggle.com/code/annastasy/anomaly-detection-credit-card-fraud/input
Transactions: 284,807
Fraud cases: 492 (0.172%)
Features: 30 anonymized numerical features + Amount + Class (target variable: 0 = Normal, 1 = Fraud)

⚠️ The dataset is not included in this repo (due to size limits). Download it directly from Kaggle.

**🧠 Algorithms & Techniques Used**
-> Logistic Regression
-> **Anomaly detection Algorithms**
    -> Isolation Forest
    -> Local Outlier Factor(LOF)
    -> One-Class SVM
    -> DBSCAN

**Results**
Evaluated using Accuracy, Precision, Recall, F1-score, ROC-AUC
Models compared to determine the best performer for fraud detection.

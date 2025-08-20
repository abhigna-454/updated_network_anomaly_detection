# Network Anomaly Detection using Machine Learning

## 📌 Problem Statement
Detect anomalies in network traffic (e.g., malicious behavior) using a machine learning model.

## 📂 Dataset
- Features: duration, protocol_type, service, flag, src_bytes, dst_bytes
- Label: normal / anomaly

## ⚙️ Workflow
1. Load dataset (`network_data.csv`)
2. Preprocess (handle missing values, encode categorical features)
3. Train-Test Split (70-30)
4. Train model using **Random Forest Classifier**
5. Evaluate with Accuracy, Confusion Matrix, Classification Report, ROC-AUC
6. Check Feature Importance
7. Save trained model (`anomaly_detector.pkl`)

## 🛠️ Tech Stack
- Python
- Pandas, NumPy (data handling)
- Scikit-learn (ML model + evaluation)
- Joblib (model saving)

## ▶️ How to Run
```bash
pip install pandas scikit-learn joblib
python network_anomaly_detection.py
```

## 📊 Example Output
```
Train Accuracy: 1.0
Test Accuracy: 0.92

Confusion Matrix:
[[50  2]
 [ 3 45]]

Classification Report:
              precision    recall  f1-score   support
       normal       0.94      0.96      0.95        52
      anomaly       0.96      0.94      0.95        48

accuracy                           0.95       100
macro avg       0.95      0.95      0.95       100
weighted avg    0.95      0.95      0.95       100

ROC-AUC Score: 0.97

Feature Importance:
       Feature      Importance
4     dst_bytes        0.40
3     src_bytes        0.30
0      duration        0.15
1 protocol_type        0.07
2       service        0.05
5          flag        0.03

Sample Predictions:
   Actual  Predicted
0  normal     normal
1  anomaly    anomaly
2  normal     normal
3  anomaly    normal
4  normal     normal
5  anomaly    anomaly
6  normal     normal
7  anomaly    anomaly
8  normal     normal
9  anomaly    anomaly
```

---
✨ This project demonstrates anomaly detection in network traffic using Machine Learning.

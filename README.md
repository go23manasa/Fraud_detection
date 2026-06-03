# 💳 Fraud Detection on Online Payments

A machine learning project to detect fraudulent financial transactions with high precision using classical ML models trained on real-world payment data.

---

## 📌 Overview

Financial fraud is a growing threat in digital payment ecosystems. This project builds and evaluates multiple classification models — Logistic Regression, Random Forest, and XGBoost — on a labeled transaction dataset to identify fraudulent activity. The best-performing model (XGBoost) achieves **>90% precision** and is serialized for deployment.

---

## 🧠 Models Compared

| Model | Notes |
|---|---|
| Logistic Regression | Baseline linear classifier |
| Random Forest | Ensemble of decision trees |
| **XGBoost** ✅ | **Best performer — deployed** |

All models are evaluated on **AUC-ROC**, **precision**, **recall**, and **F1-score** to handle the class imbalance inherent in fraud datasets.

---

## 📊 Dataset

- Format: Excel (`.xlsx`)
- Features: Transaction type, amount, origin/destination balances, fraud flag
- Dropped columns: `nameOrig`, `nameDest` (identifiers, not predictive)
- Target column: `isFraud` (binary: 0 = legitimate, 1 = fraud)
- Train/Test split: **70% / 30%** with stratification to preserve class ratio

---

## 🗂️ Repository Structure

```
Fraud_detection/
├── Untitled0.ipynb            # Jupyter notebook with full pipeline
├── untitled0.py               # Python script version of the notebook
└── fraud_detection_model.pkl  # Serialized XGBoost model (joblib)
```

## 📈 Results

The XGBoost classifier outperformed the other models and was selected as the final model based on AUC-ROC score and precision on the test set.

- **Precision: >90%** on fraudulent transaction detection
- Confusion matrix visualization included in the notebook

---

## 🛠️ Tech Stack

- **Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib, Seaborn, Joblib
- **Environment:** Google Colab / Jupyter Notebook
- **Model Serialization:** joblib (`.pkl`)

---

## 🔮 Future Improvements

- Add SMOTE or undersampling to handle class imbalance more explicitly
- Build a REST API (FastAPI/Flask) to serve the model for real-time inference
- Add feature importance visualization
- Hyperparameter tuning with GridSearchCV or Optuna
- Containerize with Docker for portable deployment

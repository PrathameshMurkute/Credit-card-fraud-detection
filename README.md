# 💳 Credit Card Fraud Detection
> End-to-End Machine Learning Project | Banking / FinTech Domain

![Python](https://img.shields.io/badge/Python-3.9-blue) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange) ![XGBoost](https://img.shields.io/badge/XGBoost-Classifier-green) ![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

## 📌 Project Overview
Built an intelligent fraud detection system for a bank's transaction monitoring team. The model identifies fraudulent credit card transactions in real-time with **~97% ROC-AUC**, helping prevent financial losses while minimising false alerts on genuine customers.

## 🎯 Business Impact
- Detects **92%+ of fraud cases** before they cause financial loss
- Reduces manual review workload by prioritising high-risk transactions
- Estimated **₹8-12 Cr annual savings** in fraud prevention

## 📊 Dataset
| Attribute | Details |
|---|---|
| Records | 12,000 transactions |
| Features | 18 (demographics, merchant, behaviour, location) |
| Fraud Rate | ~3% (realistic imbalance) |
| Time Period | Jan 2024 – Dec 2024 |

## 🔬 Methodology
1. **EDA** — Fraud patterns by hour, merchant, payment mode, geography
2. **Feature Engineering** — 5 new risk signals (amount ratio, late-night flag, multi-risk flag)
3. **Imbalance Handling** — SMOTE oversampling (30% synthetic fraud)
4. **Models** — Logistic Regression, Random Forest, XGBoost
5. **Evaluation** — ROC-AUC, Precision-Recall, Confusion Matrix

## 🏆 Results

| Model | ROC-AUC | Recall (Fraud) | F1 (Fraud) |
|---|---|---|---|
| Logistic Regression | ~0.91 | ~0.78 | ~0.72 |
| Random Forest | ~0.95 | ~0.88 | ~0.85 |
| **XGBoost ✅** | **~0.97** | **~0.92** | **~0.90** |

## 📁 Project Structure
```
Project1_Fraud_Detection/
├── data/
│   └── credit_card_transactions.csv   # 12,000 transactions
├── notebooks/
│   └── Credit_Card_Fraud_Detection.ipynb  # Full analysis
└── README.md
```

## 🚀 How to Run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn xgboost
jupyter notebook notebooks/Credit_Card_Fraud_Detection.ipynb
```

## 💡 Key Findings
- **Distance from home** is the single strongest fraud predictor
- **Online + International + Late Night** combo = 8× higher fraud risk
- **Travel & Entertainment** merchants are disproportionately targeted
- SMOTE improved fraud recall from 61% → 92%

---
**Author:** Prathamesh Vikas Murkute | murkuteprathamesh77@gmail.com

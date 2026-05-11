# 📊 Bank Marketing Campaign Analysis & Customer Subscription Prediction

## 🧠 Project Overview
This project analyzes a bank marketing dataset to understand customer behavior and build machine learning models to predict whether a customer will subscribe to a term deposit.

The goal is to improve marketing efficiency, reduce costs, and increase conversion rates using data-driven insights.

---

## 🎯 Objectives
- Analyze customer behavior during marketing campaigns
- Identify key factors affecting subscription decisions
- Compare different machine learning models
- Predict customer subscription likelihood
- Optimize marketing strategy (timing, contact, duration)

---

## 📂 Dataset Features
The dataset includes:
- Demographics: age, job, marital status, education
- Financial info: housing loan, personal loan, default
- Campaign data: contact type, duration, campaign count
- Economic indicators: employment rate, euribor, CPI
- Target: subscription (yes/no)

---

## 📊 Key Insights
- Best performing month: **May**
- Best day: **Thursday**
- Higher call duration increases conversion rate
- Excessive campaign contacts reduce success rate
- Cellular contact performs better than telephone

---

## 🤖 Machine Learning Models Used

| Model | Accuracy | Recall |
|------|---------|--------|
| Logistic Regression | 0.79 | 0.89 |
| Random Forest | 0.90 | 0.65 |
| XGBoost | 0.90 | 0.71 |

👉 **Best Model: XGBoost**

---

## 🏆 Final Result
The XGBoost model was selected as the best model due to its balance between precision and recall, making it suitable for identifying potential subscribing customers.

---

## 📈 Business Impact
- Increase conversion rate
- Reduce unnecessary marketing costs
- Improve customer targeting
- Optimize campaign timing and strategy

---

## 🛠️ Tools Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- XGBoost

---

## 🚀 How to Run
```bash
pip install -r requirements.txt
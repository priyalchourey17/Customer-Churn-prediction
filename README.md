# Customer-Churn-prediction
📞 Telco Customer Churn Prediction & Business Insights

This repository delivers a comprehensive analysis and predictive model for customer churn using the *Telco Customer Churn dataset*. The project covers data preprocessing, exploratory analysis, key metric engineering (such as Lifetime Value), and a supervised machine learning classification pipeline designed to help telcos proactively identify and retain at-risk subscribers.

---

## 📊 Key Highlights & Insights

*   *Early Risk Window: Retained customers boast more than double the loyalty duration (~37.6 months) compared to churned subscribers (~18 months*), emphasizing the importance of early-stage engagement.
*   *Subscription Models: Month-to-month contracts experience a heavy **40–45%* churn rate, while two-year contracts remain exceptionally stable at *<5%* churn.
*   *High-Value Vulnerability: Fiber Optic subscribers exhibit high attrition rates (~40–45%*) despite yielding a higher financial value, marking them as the primary targets for dedicated customer support.
*   *Customer Lifetime Value (LTV): Retained customers have an average projected LTV of *$27,809.79*, outperforming churned customers ($18,265.92*) by over 50%. InternetService and Contract types stand out as the primary drivers of this lifetime equity.

---

## 🤖 Model Performance & Validation

We trained a robust *Random Forest Classifier* to identify churn patterns across customer profiles:

*   *Overall Accuracy*: ~80%
*   *Non-Churn (Class 0) Precision / Recall*: 0.83 / 0.92
*   *Churn (Class 1) Precision / Recall*: 0.67 / 0.46
*   *Primary Predictors*: Customer Tenure, Contract Length, and Monthly Bill Charges.

---

## 🛠️ Tech Stack

*   *Language*: Python 3
*   *Data Science*: Pandas, NumPy, Scikit-Learn
*   *Data Visualization*: Matplotlib, Seaborn
*   *Model Deployment/Caching*: Joblib

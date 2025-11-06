# 📊 Customer Churn Prediction - Inferential Statistics and Predictive Analytics

### 🎓 Course Details

**Course Code:** 21AIC401T
**Course Name:** Inferential Statistics and Predictive Analytics
**Assignment Type:** Case Study-Based Modeling Project
**Institution:** SRM University – Department of Computational Intelligence, School of Computing

---

## 🧩 Project Overview

This project focuses on developing and validating a **Customer Churn Prediction** model for a telecom company. The goal is to identify customers who are likely to discontinue their services (churn) using statistical inference and predictive modeling techniques.

Customer churn has a major financial impact on telecom companies. By predicting churn, organizations can take proactive retention measures to reduce losses and improve customer satisfaction.

---

## 🎯 Objectives

* To analyze customer behavior using statistical and exploratory techniques.
* To identify the most significant factors influencing churn.
* To build and compare predictive models such as **CHAID** and **Logistic Regression**.
* To evaluate models using **Accuracy, ROC-AUC, Lift, and Gains Charts**.
* To demonstrate model deployment and updating using **Pickle/Joblib**.

---

## 🗂️ Dataset Details

* **Dataset Name:** `WA_Fn-UseC_-Telco-Customer-Churn.csv`
* **Source:** [Kaggle – Telco Customer Churn Dataset](https://www.kaggle.com/blastchar/telco-customer-churn)
* **Records:** 7,043 customers
* **Target Variable:** `Churn` (Yes/No)
* **Key Features:**

  * `gender`, `SeniorCitizen`, `Partner`, `Dependents`
  * `tenure`, `PhoneService`, `InternetService`
  * `Contract`, `PaymentMethod`, `MonthlyCharges`, `TotalCharges`

---

## 🧹 Data Preparation

* Handled missing values and removed duplicate records.
* Converted categorical features into numerical representations using **Label Encoding**.
* Normalized continuous variables for model training.
* Conducted **Exploratory Data Analysis (EDA)** using visualizations such as histograms, boxplots, and correlation heatmaps.

---

## 🧠 Modeling Approach

### 1. **CHAID Algorithm**

* Used to extract decision rules and identify major churn influencers.
* Generated interpretable business rules showing how contract type and tenure affect churn.

### 2. **Logistic Regression**

* Implemented as a baseline classification model.
* Provided interpretable coefficients to understand each variable’s contribution.
* Achieved around **75% accuracy** on test data.

---

## 📈 Model Evaluation

Models were compared using:

* **Accuracy**
* **ROC–AUC Score**
* **Lift and Gains Charts**

Logistic Regression showed better performance consistency, while CHAID provided clearer interpretability for decision-making.

---

## 🚀 Deployment and Updating

* Model serialized using **Pickle** for deployment.
* Designed an update framework that allows retraining on new customer data periodically.
* Can be integrated with web applications for real-time churn prediction.

---

## 📁 Repository Structure

```
Customer_Churn_Prediction/
│
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── notebooks/
│   └── Customer_churn_Prediction_ISPA.ipynb
│
├── visuals/
│   └── charts_and_graphs/
│
├── model/
│   └── churn_model.pkl
│
├── README.md
└── report/
    └── Customer_Churn_Report.pdf
```

---

## 🧾 Requirements

To run the project, install the following:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

---

## ⚙️ How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/<your-username>/Customer-Churn-Prediction.git
   ```
2. Navigate to the project folder and open the notebook:

   ```bash
   jupyter notebook notebooks/Customer_churn_Prediction_ISPA.ipynb
   ```
3. Run all cells to generate analysis, models, and visualizations.

---

## 📬 Author

**Name:** [Your Full Name]
**Register Number:** [Your Roll Number]
**Email:** [Your SRM Email]
**GitHub:** [Your GitHub Link]

---

## 📚 References

1. Kaggle – [Telco Customer Churn Dataset](https://www.kaggle.com/blastchar/telco-customer-churn)
2. IBM SPSS Modeler Documentation
3. Scikit-learn Machine Learning Library Documentation
4. SRM University – Case Study Assignment Guidelines

---

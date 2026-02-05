# Insurance Quote Purchase Prediction (Hastings Direct Case Study)

## 📌 Project Overview
This project analyses a motor insurance quote dataset and builds a predictive model to determine whether a customer will purchase an insurance policy.

The objective is to simulate a real-world insurance analytics task:  
**predicting sales conversion from quote data to support pricing and decision making.**

The work includes:
- Data exploration
- Feature engineering
- Predictive modelling
- Business interpretation of results

---

## 🎯 Business Problem
Insurance companies generate thousands of quotes daily, but only a portion convert into sales.

Being able to predict conversion allows the business to:
- Optimise pricing strategies
- Identify high-value customers
- Improve marketing targeting
- Increase quote-to-sale conversion rate

---

## 📊 Dataset
The dataset contains motor insurance quote records including customer, vehicle, and pricing attributes.

Target Variable:
- `Purchase` (1 = customer bought policy, 0 = did not purchase)

---

## 🔍 Data Exploration
Key tasks performed:
- Missing value analysis
- Distribution analysis
- Correlation analysis
- Feature importance investigation
- Identification of behavioural patterns in buyers vs non-buyers

The exploration stage helped determine which factors influence purchasing behaviour.

---

## ⚙️ Modelling Approach

### Steps Followed
1. Data cleaning and preprocessing
2. Feature engineering
3. Train/test split
4. Model training
5. Performance evaluation

### Algorithms Considered
- Logistic Regression
- Decision Tree / Random Forest
- Gradient Boosting (if used)

### Evaluation Metrics
- Accuracy
- Precision & Recall
- ROC-AUC
- Confusion Matrix

---

## 📈 Results & Insights
The model identifies characteristics of customers more likely to purchase insurance.

Example insights:
- Pricing sensitivity strongly affects conversion
- Certain customer segments show higher purchase probability
- Feature importance highlights drivers of policy purchase behaviour

---

## 💡 Business Value
The model can help Hastings Direct:

- Adjust pricing dynamically
- Prioritise high-probability leads
- Reduce churn risk
- Improve underwriting strategy

---

## 🛠️ Tools Used
- Python
- Pandas / NumPy
- Scikit-learn
- Matplotlib / Seaborn
- Jupyter Notebook

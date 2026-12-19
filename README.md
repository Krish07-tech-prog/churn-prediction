# Customer Churn Prediction

Predicts which telecom customers are likely to leave, and finds what drives churn.

## Dataset
Telco Customer Churn (7,043 customers, 21 columns). About 26% of customers churned.

## What I Did
1. Cleaned the data (fixed `TotalCharges`, removed 11 incomplete rows)
2. Explored churn by contract, tenure, charges and internet service
3. Trained Logistic Regression and Random Forest models
4. Handled class imbalance and compared the models
5. Found the factors that drive churn

## Results
| Model | Recall (churn) | ROC-AUC |
|---|---|---|
| Random Forest | 0.51 | 0.818 |
| Logistic Regression (balanced) | **0.80** | **0.835** |

The balanced Logistic Regression model catches 80% of customers who leave.

## Key Findings
- Month-to-month customers churn at 43%, versus 3% on two-year contracts
- Customers who leave are mostly new, pay more per month, and use fiber optic internet
- Long tenure, long contracts and tech support keep customers

![What drives churn](screenshots/feature_importance.png)

## Limitations
- Tenure, MonthlyCharges and TotalCharges are closely related, so their individual effects are hard to separate
- The model shows association, not proof of cause

## Tech Stack
Python, pandas, scikit-learn, seaborn, matplotlib

## How to Run
```
git clone https://github.com/Krish07-tech-prog/churn-prediction.git
cd churn-prediction
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/01_explore.ipynb
```
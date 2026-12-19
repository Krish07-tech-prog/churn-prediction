# Customer Churn Prediction

Predicts which telecom customers are likely to leave, and finds what drives churn.

## Dataset
Telco Customer Churn: 7,043 customers and 21 columns. About 26% of customers churned.

## What I Did
1. Cleaned the data (fixed `TotalCharges` and removed 11 incomplete rows)
2. Explored churn by contract type, tenure, monthly charges and internet service
3. Prepared the data for machine learning (encoding and an 80/20 train/test split)
4. Trained Logistic Regression and Random Forest models
5. Handled class imbalance and compared the models
6. Found the factors that drive churn

## Results
| Model | Recall (churn) | ROC-AUC |
|---|---|---|
| Random Forest | 0.51 | 0.818 |
| Logistic Regression (balanced) | **0.80** | **0.835** |

The balanced Logistic Regression model catches 80% of the customers who leave. It makes more false alarms, but missing a churner usually costs more than a wasted retention offer.

## Key Findings
- Month-to-month customers churn at 43%, compared with 3% on two-year contracts
- Customers who leave are mostly new, pay more per month, and use fiber optic internet
- Long tenure, long contracts and tech support help keep customers

## Charts
![Churn by contract](screenshots/churn_by_contract.png)
![Tenure by churn](screenshots/tenure_by_churn.png)
![What drives churn](screenshots/feature_importance.png)

## Limitations
- Tenure, MonthlyCharges and TotalCharges are closely related, so their separate effects are hard to tell apart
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

## Future Improvements
- Add a Power BI dashboard
- Try Gradient Boosting and tune the models
- Test different probability thresholds
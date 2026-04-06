# Customer Churn Predictor

Predicts which telecom customers are likely to churn.

## Results
- Random Forest AUC: 0.826
- XGBoost AUC: 0.838
- Reduced missed churners by 57% using scale_pos_weight

## Key findings
- Month-to-month contracts churn most
- Early tenure customers churn most
- Higher monthly charges correlate with churn

## Stack
Python, XGBoost, Scikit-learn, SHAP, Pandas

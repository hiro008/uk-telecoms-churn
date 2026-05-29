1. Project Overview

This project builds a predictive model to identify customers likely to cease in March, using:  
January behavioural data (mobile usage, call events)    
Contract snapshot as of 1 February  
March cease outcomes as the target

2. Temporal Design (Leakage‑Free)

To ensure the model only uses information available at decision time:  
January → Behavioural features (usage, calls, engagement)  
1 February → Contract snapshot (tenure, tariff, OOC status)  
March → Cease outcomes (target variable)


3.  Repository Structure

```
project/
│
│
├── notebooks/
│   └── churn.ipynb  # Jupyter notebooks for exploration & modelling
│
├── reports/
│   ├── analysis_outputs/  # EDA charts & tables
│   ├── code_outputs/ # HTML/PDF exports of notebooks & scripts
│   └── model_outputs/  # Model artefacts
│       └── Logististics Regresion/
│       └── Random Forest/
│       └── Model Comparison/
│     
├── Presentation/  # powerpoint
├── Requirement
└── README.md
```



5. Modelling Approach

  4.1 Data Preparation  
Clean behavioural data  
Join contract snapshot  
Create engineered features  
Train/test split based on time  

  4.2 Models Trained  
Logistic Regression  
Random Forest  

 4.3 Evaluation Metrics:  
AUC      
Recall  
Precision@K (1%, 3%, 5%)  
Lift@5%  
PR curves and lift chart  
SHAP (for Random Forest  


5. Model Outputs

Each model folder contains:   
pr_curve.png  
lift_curve.png  
feature_importance.png  
shap_summary_plot.png (tree models)  


6. Model Comparison Summary

| Metric | Logistic Regression | Random Forest | Winner |
| --- | --- | --- | --- |
| **AUC** | 0.847 | 0.858 | RF |
| **Precision@1%** | 0.48 | 0.50 | RF |
| **Precision@3%** | 0.37 | 0.39 | RF |
| **Precision@5%** | 0.33 | 0.35 | RF |
| **Recall** | 0.73 | 0.73 | Tie |
| **Lift@5%** | 7.23 | 7.70 | RF |

7. Next Steps  
Add more behavioural features  
Test XGBoost  
Build SHAP explainability  
Deploy monthly scoring pipeline  
Run A/B test to measure uplift  


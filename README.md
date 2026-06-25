# Customer Churn Prediction
 
**Goal:** Predict which telecom customers are likely to cancel service,
enabling proactive retention strategies.
 
## Results
| Model               | F1-Score | AUC-ROC |
|---------------------|----------|---------|
| Logistic Regression | 0.6029    | 0.837    |
| Random Forest       | 0.6034     | 0.819    |
| XGBoost (Tuned)     | **0.6223** | **0.841**|
 
## Key Findings
- Contract type is the strongest churn predictor
- Customers without OnlineSecurity churn 2.4x more often
- Month-to-month customers churn at 43% vs 3% for 2-year contracts
- SHAP analysis revealed tenure and monthly charges drive most predictions
 
## Project Structure
notebooks/01_eda.ipynb            — Exploratory Data Analysis
notebooks/02_feature_engineering  — Feature engineering & preprocessing
notebooks/03_modeling.ipynb       — Model training, tuning, evaluation
 
## How to Run
git clone https://github.com/yourusername/churn-prediction
cd churn-prediction
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
jupyter notebook
 
## Dataset
Telco Customer Churn — IBM Sample Dataset via Kaggle
7,032 customers | 20 features | 26% churn rate
 
## Tech Stack
Python | pandas | scikit-learn | XGBoost | SHAP | Matplotlib | Seaborn
 
## Model Performance
![ROC Curves](outputs/figures/roc_curves.png)
 
## Feature Importance (SHAP)
![SHAP Summary](outputs/figures/shap_beeswarm.png)

## Churn Distribution
![EDA](outputs/figures/01_churn_distribution.png)

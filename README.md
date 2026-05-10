# Customer Churn Prediction — Machine Learning

## Project Overview
An end-to-end machine learning project predicting customer churn for a telecom 
company. Built and compared three ML models, identified the top drivers of churn, 
and created a risk segmentation system to prioritise retention efforts.

## Dataset
- **Source:** Kaggle — Telco Customer Churn (BlastChar)
- **Size:** 7,043 customers, 21 features
- **Target:** Churn (Yes/No) — 26.5% churn rate

## Tools & Technologies
- **Python** — Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
- **Machine Learning** — Logistic Regression, Random Forest, Gradient Boosting
- **Power BI** — Interactive dashboard with DAX measures
- **Jupyter Notebook** — Analysis and documentation
- **GitHub** — Version control and portfolio hosting

## Project Pipeline
Raw CSV → Cleaning → EDA → Encoding → Train/Test Split →
Model Training → Evaluation → Risk Segmentation → Power BI Dashboard

## Machine Learning Models Compared

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 79.84% | 64.06% | 54.81% | 59.08% | 0.8404 |
| Random Forest | 79.49% | 64.31% | 51.07% | 56.93% | 0.8250 |
| **Gradient Boosting** | **80.77%** | **67.82%** | **52.41%** | **59.13%** | **0.8442** |

**Winner: Gradient Boosting** — highest accuracy, precision, and ROC-AUC

## Top 5 Churn Drivers (Feature Importance)

| Rank | Feature | Importance |
|---|---|---|
| 1 | Contract Type | 40.1% |
| 2 | Tenure | 14.6% |
| 3 | Monthly Charges | 13.0% |
| 4 | Total Charges | 8.6% |
| 5 | Online Security | 8.1% |

## Risk Segmentation Results

| Segment | Customers | Actual Churn Rate |
|---|---|---|
| High Risk | 182 | 73.6% |
| Medium Risk | 346 | 43.1% |
| Low Risk | 881 | 10.3% |

## Key Business Insights

1. **Contract type is the #1 churn driver** — month-to-month customers churn far more than annual contract customers. Incentivise longer contracts.
2. **New customers are highest risk** — churn peaks in the first 12 months. Invest in onboarding experience.
3. **High monthly charges drive churn** — customers paying above $65/month are significantly more likely to leave. Consider loyalty discounts.
4. **Online Security and Tech Support reduce churn** — bundle these into standard packages.
5. **182 High Risk customers need immediate outreach** — 3 in 4 will churn without intervention.

## Dashboard Features
- 4 KPI cards — Total Customers, Churned, High Risk Count, Best ROC-AUC
- Feature importance bar chart — top 10 churn drivers
- Model comparison chart — Accuracy, F1, ROC-AUC across all 3 models
- Risk segment donut chart — Low/Medium/High breakdown
- Churn rate by risk segment column chart
- Risk segment slicer filtering all visuals

## Dashboard Preview
![Dashboard](dashboard_preview.png)
![Feature Importance](feature_importance.png)
![Confusion Matrices](confusion_matrices.png)

## How to Run
1. Download dataset from Kaggle: search "Telco Customer Churn BlastChar"
2. Rename file to `churn.csv` and place in project folder
3. Install dependencies:
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
4. Run `churn_analysis.ipynb` cells in order
5. Open `Churn_Prediction_Dashboard.pbix` in Power BI Desktop

## ML Concepts Demonstrated
- Binary classification with imbalanced data
- Label encoding for categorical variables
- Stratified train/test splitting
- Model comparison using multiple metrics
- Feature importance analysis
- Risk segmentation using probability thresholds
- Confusion matrix interpretation
- ROC-AUC scoring

## Author
**Abhishek More** — Data Scientist / Data Analyst

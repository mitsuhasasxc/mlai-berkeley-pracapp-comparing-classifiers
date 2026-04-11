# Practical Application III: Comparing Classifiers

**UC Berkeley HAAS Professional Certificate in ML/AI - Module 17**

---

## Business Problem

A Portuguese bank ran telephone marketing campaigns to promote term deposit subscriptions. The goal is to **predict which clients will subscribe**, enabling the bank to target high-probability customers, reduce wasted outreach, and improve campaign ROI.

## Dataset

[UCI Machine Learning Repository - Bank Marketing](https://archive.ics.uci.edu/ml/datasets/bank+marketing) (`bank-additional-full.csv`): 41,188 records with 20 input features covering client demographics, campaign contact details, and socioeconomic indicators. The data spans 17 campaigns from May 2008 to November 2010.

## Approach

Four classifiers were compared with default settings (baseline), then tuned via GridSearchCV:

| Model | Tuned ROC-AUC | Tuned F1-Score | Key Strength |
|---|---|---|---|
| **Logistic Regression** | **~0.80** | **~0.47** | Best balance of performance, speed, interpretability |
| SVM (Linear) | ~0.80 | ~0.33 | Competitive AUC, fast with LinearSVC |
| Decision Tree | ~0.79 | ~0.36 | Interpretable, captures non-linear patterns |
| K-Nearest Neighbors | ~0.77 | ~0.36 | Simple, no distributional assumptions |

**Evaluation metric choice:** Because the dataset is heavily imbalanced (~88.7% "no" vs. ~11.3% "yes"), accuracy alone is misleading. We prioritize **ROC-AUC** and **F1-score** to properly evaluate minority-class performance.

## Key Findings

1. **Logistic Regression is the recommended model** - highest ROC-AUC and F1 with fast training and full coefficient interpretability.
2. **Economic indicators are the strongest predictors** - Euribor 3-month rate, employment variation rate, and number of employees dominate feature importance.
3. **Previous campaign success (`poutcome = success`)** is the single most powerful client-level predictor.
4. **Contact method matters** - cellular contacts outperform telephone.
5. **Over-contacting hurts** - more than 2–3 calls per campaign show diminishing returns.

## Recommendations

- Deploy Logistic Regression as the primary scoring model for campaign targeting.
- Prioritize re-engaging previously successful clients.
- Schedule campaigns during favorable economic conditions (low Euribor rates).
- Cap contact attempts at 2–3 per client per campaign.
- Focus seasonal efforts on March, September, October, and December.

## Next Steps

- Test ensemble methods (Random Forest, XGBoost) for potential performance gains.
- Apply SMOTE or threshold tuning to improve recall on the minority class.
- Engineer interaction features and deploy in an A/B test pilot.

## Repository Structure

```
├── README.md
├── prompt_III.ipynb                          # Full analysis notebook (executed)
└── data/
    └── bank-additional/
        └── bank-additional-full.csv          # Dataset
```

## Jupyter Notebook

[View the notebook →](prompt_III.ipynb)

---

*Data source: [Moro et al., 2014] S. Moro, P. Cortez and P. Rita. A Data-Driven Approach to Predict the Success of Bank Telemarketing. Decision Support Systems, Elsevier, 62:22-31, June 2014.*

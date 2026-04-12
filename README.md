# Practical Application III: Comparing Classifiers

**UC Berkeley HAAS Professional Certificate in ML/AI - Module 17**

---

## Business Problem

A Portuguese bank ran telephone marketing campaigns to promote term deposit subscriptions. The goal is to **predict which clients will subscribe**, enabling the bank to target high-probability customers, reduce wasted outreach, and improve campaign ROI.

## Dataset

**UCI Machine Learning Repository - Bank Marketing: bank-additional-full.csv**

41,188 records with 20 input features covering client demographics, campaign contact details, and socioeconomic indicators. The data spans 17 campaigns from May 2008 to November 2010.

## Approach

Four classifiers were compared with default settings (baseline), then tuned.

Metrics Used

Each model was evaluated using:

- Accuracy – overall correctness
- ROC‑AUC – ability to distinguish classes
- F1 Score – balance between precision and recall
- Δ (Delta) – improvement after tuning

| Model | Tuned ROC-AUC | Tuned F1-Score | Key Strength |
|---|---|---|---|
| **Logistic Regression** | **~0.80** | **~0.47** | Best balance of performance, speed, interpretability |
| SVM (Linear) | ~0.80 | ~0.33 | Competitive AUC, fast with LinearSVC |
| Decision Tree | ~0.79 | ~0.36 | Interpretable, captures non-linear patterns |
| K-Nearest Neighbors | ~0.77 | ~0.36 | Simple, no distributional assumptions |

**Evaluation metric choice:** Because the dataset is heavily imbalanced (~88.7% "no" vs. ~11.3% "yes"), accuracy alone is misleading. We prioritize **ROC-AUC** and **F1-score** to properly evaluate minority-class performance.

## Primary Recommendation: Decision Tree
### Recommend the Decision Tree when the goal is:
- Maximizing tuned performance
- Leveraging interpretability
- Demonstrating clear improvements across metrics

### Alternative Recommendation: Logistic Regression
Recommend Logistic Regression when the goal is:
- Stability and reliability
- Strong interpretability
- Improved minority‑class detection (F1 improved by +0.1274)

## Final Summary
- Best baseline model: Linear SVM
- Best tuned model: Decision Tree
- Recommended model:
  - Decision Tree for performance and interpretability
  - Logistic Regression for stability and minority‑class performance

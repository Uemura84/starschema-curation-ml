# README.md — Star Schema vs Features Signal Demo

## Overview
This project demonstrates a common misconception in enterprise data: **“if we just plug our star schema into AI, it will find the patterns.”**

In practice, **raw star schemas introduce noise** (IDs, high-cardinality dims, single-order snapshots), while **curated features** (recency, frequency, spend, diversity, channel mix) align with the true drivers of business outcomes. 

We simulate a retail-like dataset and compare three approaches:

- **STAR-SNAPSHOT** → one row per customer, using their last order before the snapshot date (BI-style view).
- **STAR-FULL** → aggregate the entire star schema with one-hot encodings (the naïve “plug the whole star” baseline).
- **CURATED** → engineered RFM-style features explicitly designed for churn prediction.

The target is **60-day churn** (no purchase in the following 60 days). 

## Key Insights
- Curated features consistently outperform both star-schema baselines on ROC AUC, PR AUC, and Precision@K.
- STAR-SNAPSHOT loses temporal context (only the last order).
- STAR-FULL creates a very wide, sparse feature space that trees can overfit.
- CURATED features encode meaningful signals → higher generalization and business impact.

## What’s Inside
- **Synthetic data generator**: customers, products, orders, latent purchase intensity.
- **Churn label**: based on future inactivity.
- **Feature views**: STAR-SNAPSHOT, STAR-FULL, CURATED.
- **Models**: Logistic Regression and Random Forest.
- **Metrics**: ROC AUC, PR AUC, Precision@K (top 1%, 5%, 10%, 20%).
- **Plots**: Bar charts for AUC and PR AUC, plus Precision@K comparison.

## How to Run
```bash
# Clone this repo
pip install -r requirements.txt
# or install packages manually
pip install numpy pandas scikit-learn matplotlib

# Run the demo (Python script or Jupyter Notebook)
python star_vs_features_demo.py
```

## Expected Results
- **CURATED > STAR-SNAPSHOT > STAR-FULL** in predictive performance.
- Even modest AUC lifts (~0.03–0.05) translate to **significant gains in Precision@K** → more true churners identified with the same budget.

## Business Takeaway
> *“Star schemas are great for BI, not for AI. To make AI work, we must curate features that encode business logic and predictive signals.”*

This project provides a reproducible, visual demonstration you can use to explain **why feature engineering and feature catalogs matter** for AI readiness.

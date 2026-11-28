# Telco Customer Churn Prediction

End-to-end imbalanced binary classification pipeline to identify high-risk telecommunications subscribers and surface actionable retention drivers using the **IBM Telco Customer Churn** dataset.

---

## Problem & Methodology

Customer churn datasets are inherently imbalanced, making raw accuracy misleading. This project emphasizes **leak-free preprocessing**, **cross-validated model benchmarking**, and **cost-aware decision threshold optimization**:

1. **Multi-Iteration Leak-Free Preprocessing (`ColumnTransformer`)**
   - Built three progressive preprocessing iterations isolating numerical scaling, categorical encoding, and domain feature creation inside leak-free pipelines.
   - Engineered behavioral and risk features including tenure ratios, average monthly spend, charge differentials (`charges_diff`), service bundle aggregations (`num_services`), and contract risk indicators (`is_monthly`, `no_security`, `no_support`).

2. **Model Benchmarking (8+ Classifier Families)**
   - Evaluated Logistic Regression (L1/L2/ElasticNet), Random Forest, SVM, KNN, Gaussian/Bernoulli Naive Bayes, **XGBoost**, **LightGBM**, and **CatBoost** using 5-fold cross-validation scored on **ROC-AUC**.
   - Tuned gradient boosting regularization (`reg_lambda`, `l2_leaf_reg`) and class-imbalance weights (`scale_pos_weight`, `class_weights`) via `GridSearchCV`.

3. **Decision Threshold Optimization (Youden's J Statistic)**
   - Rather than relying on the default `0.50` probability cutoff, tuned decision thresholds using **Youden's J statistic** (`J = TPR - FPR`) to balance churn recall against retention campaign false-positive costs.

---

## Results

- **5-Fold Cross-Validation Mean ROC-AUC:** **0.8638 (±0.0084)** (CatBoost with Iteration 3 engineered features)
- **Hold-out Test ROC-AUC:** **0.8451** | Accuracy: **80.24%**

### ROC Curve Comparison
![ROC Curves across Tree-Based Classifiers](assets/telco_roc_curve.png)

### Key Churn Drivers (Feature Importance)
![Feature Importance for Churn Prediction](assets/telco_feature_importance.png)

**Actionable Business Takeaways:**
- **Contract Structure & Tenure:** Month-to-month contracts and low-tenure customers represent the strongest attrition risk; converting early-stage users to annual plans yields the highest retention leverage.
- **Pricing & Value Perception:** Elevated monthly charges combined with high `charges_diff` and lack of add-on support/security services strongly correlate with churn.

---

## Repository Structure

```text
telco-customer-churn-prediction/
├── assets/
│   ├── telco_roc_curve.png
│   └── telco_feature_importance.png
├── telco_churn_pipeline.ipynb      # Full EDA, 3-iteration preprocessing, modeling & evaluation
├── requirements.txt
├── .gitignore
└── README.md
```

## Setup & Usage

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Download the IBM Telco Customer Churn Excel dataset (`Telco_customer_churn.xlsx`) and place it in `data/Telco_customer_churn.xlsx`.
3. Open and run `telco_churn_pipeline.ipynb`.

---

**Author:** Shansha Ridho Illahi

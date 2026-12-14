
# UC05 – Telecom Customer Plan Fit and Retention

## 1. Model Information

- Project: Telecom Customer Plan Fit and Retention
- Domain: Telecommunications
- Classification Model: HistGradientBoosting
- Regression Model: HistGradientBoostingRegressor
- Selected Regression Model: HistGradientBoostingRegressor
- Development Language: Python
- Intended Users: Customer retention and business analytics teams

## 2. Model Objectives

- Predict customer churn risk within the next 30 days.
- Prioritize high-risk customers for retention review.
- Predict next-month internet data consumption.
- Identify potential customer plan mismatches.

## 3. Dataset Information

- Cleaned Dataset Records: 592,800
- Known Churn Records: 558,864
- Regression Eligible Records: 581,330
- Dataset Period: January to December 2025

## 4. Input Features

Total Input Features: 16

month, tenure_months, monthly_fee_inr, data_allowance_gb, data_usage_gb, voice_minutes, dropped_call_rate_pct, avg_download_mbps, network_outage_minutes_30d, support_contacts_30d, bill_late_days, satisfaction_score_1_to_5, region, plan_type, contract_type, source_channel

## 5. Target Variables

- Classification Target: churn_next_30d
- Regression Target: next_month_data_gb

Customer identifiers, ingestion identifiers and future
target values are excluded from input features.

## 6. Temporal Dataset Split

| Dataset | Period | Classification Records |
|---|---|---:|
| Training | January-August 2025 | 357,462 |
| Validation | September-October 2025 | 100,524 |
| Testing | November-December 2025 | 100,878 |

## 7. Classification Performance

| Metric | Validation | Test |
|---|---:|---:|
| Accuracy | 0.8397 | 0.8372 |
| Precision | 0.6198 | 0.6066 |
| Recall | 0.1393 | 0.1334 |
| F1-Score | 0.2275 | 0.2187 |
| ROC-AUC | 0.7437 | 0.7427 |
| PR-AUC | 0.4120 | 0.4109 |
| Precision@8% | 0.5254 | 0.5162 |
| Recall@8% | 0.2481 | 0.2418 |

## 8. Regression Performance

| Metric | Median Baseline | HistGradientBoosting |
|---|---:|---:|
| Validation MAE (GB) | 21.6166 | 4.2870 |
| Validation RMSE (GB) | 39.0123 | 8.0136 |
| Test MAE (GB) | 21.7315 | 4.2972 |
| Test RMSE (GB) | 39.3634 | 8.0298 |

## 9. Business Review Capacity

- Eligible Test Customers: 100,878
- Maximum Review Capacity: 8%
- Selected Customers: 8,070
- Actual Churners Captured: 4,166
- Missed Churners: 13,065
- Unnecessary Contacts: 3,904

## 10. Model Limitations

- The model was developed using 2025 customer data.
- Future customer behaviour may change.
- Missing or inaccurate customer information may affect predictions.
- The model may produce different error rates across customer groups.
- The 8% review capacity limits the number of churners identified.
- Risk scores are not necessarily calibrated probabilities.
- Regression predictions contain uncertainty.
- Predictions do not establish causal relationships.

## 11. Human Review and Responsible Usage

- Use risk scores to prioritize customer reviews.
- Customer retention staff must verify recommendations.
- Do not automatically change customer subscription plans.
- Do not automatically send retention offers.
- Monitor model performance and group-wise errors regularly.

## 12. Deployment Recommendation

Deploy the model initially as a human-supervised
decision-support prototype, subject to further validation.

The model is not intended to make autonomous customer decisions.

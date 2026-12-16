# UC05 – Telecom Customer Plan Fit and Retention: Model Card

**Intended users:** NovaLink Mobile (fictional) retention and analytics teams.  
**Classification:** MLP Neural Network. **Regression:** HistGradientBoostingRegressor.  
**Purpose:** Rank next-30-day churn risk for human review and estimate next-month data use.

## Data and methodology
- Intake: HTTP GET (verified SHA-256). Raw records 600,000; exact duplicate copies removed 7,200; cleaned records 592,800.
- Churn target: churn_next_30d; regression target: next_month_data_gb. Unknown outcomes excluded for the corresponding supervised task.
- Features (16): month, tenure_months, monthly_fee_inr, data_allowance_gb, data_usage_gb, voice_minutes, dropped_call_rate_pct, avg_download_mbps, network_outage_minutes_30d, support_contacts_30d, bill_late_days, satisfaction_score_1_to_5, region, plan_type, contract_type, source_channel.
- Jan–Aug 2025 training (372,602); Sep–Oct validation (104,830); Nov–Dec testing (105,144).
- Median/mode imputation, scaling and encoding fitted only on training data; regression preprocessing fitted separately.
- Classifier selection: Recall@8%, then Average Precision, then ROC-AUC. Regression selection: validation MAE.

## Classification scores
| Metric | Validation | Test |
|---|---:|---:|
| Accuracy | 0.7037 | 0.7046 |
| Precision | 0.3166 | 0.3195 |
| Recall | 0.6477 | 0.6420 |
| F1-Score | 0.4253 | 0.4267 |
| ROC-AUC | 0.7441 | 0.7423 |
| PR-AUC | 0.4130 | 0.4114 |
| Precision@8% | 0.5246 | 0.5168 |
| Recall@8% | 0.2479 | 0.2415 |

## Regression scores
| Metric | Baseline | Boosted regressor |
|---|---:|---:|
| Validation MAE (GB) | 21.6166 | 4.2869 |
| Validation RMSE (GB) | 39.0123 | 8.0127 |
| Test MAE (GB) | 21.7315 | 4.2958 |
| Test RMSE (GB) | 39.3634 | 8.0262 |

## Review capacity and limitations
- Eligible test records 105,144; queue 8,411 (8.000%); captured churners 4,347; missed 13,655; unnecessary review 4,064.
- The data is simulated and confined to 2025; drift, future generalization, missingness and group errors require monitoring.
- Risk scores need not be calibrated probabilities; correlations are not causal.
- The queue supports human verification only. No autonomous plan changes, retention offers or guaranteed savings.
- Simulated costs are classroom assumptions; a controlled trial is needed to evaluate outreach effectiveness.

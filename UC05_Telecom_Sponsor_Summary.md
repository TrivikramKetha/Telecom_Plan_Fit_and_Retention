
# UC05 – Telecom Customer Plan Fit and Retention

## Executive Sponsor Summary

### Business Question

Which telecom customers should staff review first
when only 8% of eligible customers can be reviewed?

### Data Used

- Original Records: 600,000
- Exact Duplicates Removed: 7,200
- Cleaned Records: 592,800
- Known Churn Records: 558,864
- Period: January-December 2025

### Three Key Findings

**Finding 1 – Overall Customer Churn**

The overall churn rate is 16.90%,
with an approximate 95% confidence interval of
16.80% to 17.00%.

**Finding 2 – Contract-Based Churn Differences**

Annual contract churn rate: 13.03%.

Month-to-month contract churn rate: 20.58%.

The two-proportion statistical test produced a
p-value of 0.

These results describe associations and do not
establish causation.

**Finding 3 – Customer Churn Warning Signs**

The strongest numerical correlations with churn
among the analyzed features were:

Satisfaction Score 1 To 5 (r = -0.295), Dropped Call Rate Pct (r = 0.216), Support Contacts 30D (r = 0.210).

These are exploratory associations, not confirmed
causal drivers or model feature importance.

### Selected Model

HistGradientBoosting was selected using validation results.

- Validation Recall@8%:
  0.2481

- Logistic Regression Baseline Recall@8%:
  0.2472

- Final Test ROC-AUC: 0.7427

- Final Test PR-AUC: 0.4109

### Customer Review Queue Result

The top 8% review queue contains 8,070
customers out of 100,878
eligible November-December test customers.

The queue contains 4,166 of the
17,231 actual churners.

### Business Cost Evaluation

- Do-Nothing Cost: 1,723,100 units
- Model-Based Review Cost: 1,334,090 units
- Hypothetical Cost Reduction: 389,010 units

These costs are classroom assumptions.

### Customer Plan Fit

HistGradientBoosting regression achieved a test MAE
of 4.30 GB compared with
21.73 GB for the median baseline.

The plan analysis identified
33,016 potential downgrade reviews
and 17,876 potential upgrade reviews.

### Recommendation

Recommend a controlled, human-supervised pilot of the model-based retention review strategy.

Maintain the maximum 8% review capacity and allow
staff to make the final customer retention decision.

### Two Major Risks

1. The model was developed using 2025 data.
   Future customer behaviour may change.

2. The group Satisfaction Band: High Satisfaction showed a
   false negative rate of 98.14%,
   requiring further investigation.

### Next Experiment

Randomly divide the retention queue into treatment
and control groups.

Provide approved retention outreach to the treatment
group and compare future churn outcomes between
the two groups.

### Limitations

The system is a decision-support tool. It does not
automatically send offers, guarantee customer
retention or demonstrate actual financial savings.

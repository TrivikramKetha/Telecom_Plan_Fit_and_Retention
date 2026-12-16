# UC05 – Executive Sponsor Summary

**Business question:** Which customers should staff review first when only 8% can be reviewed?

**Data:** 600,000 original records; 7,200 exact duplicates removed; 592,800 retained; 582,576 known churn outcomes (Jan–Dec 2025).

## Three findings
1. Overall churn: 16.92% (approximate 95% CI 16.82%–17.01%).
2. Annual versus month-to-month churn: 13.06% vs 20.61%; two-sided p=0. Contract association is not causation.
3. Strongest numerical exploratory churn associations: satisfaction score 1 to 5 (r=-0.295), dropped call rate pct (r=+0.216), support contacts 30d (r=+0.209). These are not causal drivers or model importance.

**Model:** MLP Neural Network selected on validation; Recall@8% 24.79% vs Logistic baseline 24.69%. Test ROC-AUC 0.7423, AP 0.4114.

**Queue:** 8,411/105,144 eligible test records; captured 4,347/18,002 churners.

**Simulated costs:** Review 1,394,231 units vs doing nothing 1,800,200 units; difference 405,969 units. Not actual savings.

**Plan fit:** Boosted regression test MAE 4.30 GB vs baseline 21.73 GB; 32,688 potential downgrade and 17,881 upgrade reviews.

**Recommendation:** Recommend a controlled, human-supervised pilot of risk-based review, subject to safety and data-quality checks. Keep the maximum 8% capacity and human verification.

**Two risks:** (1) Simulated 2025 data may not generalize to future months. (2) Satisfaction Band: High Satisfaction had an FNR of 98.51% (overall 75.85%).

**Next experiment:** Randomize eligible queue members into approved-outreach and control groups and compare subsequent churn.

**Limits:** Decision support only. No automatic offers; no proof of retention impact or actual savings.

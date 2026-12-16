# UC05 – Business Decision Note

**Business problem:** Identify the customers staff should review first within 8% capacity.  
**Model:** MLP Neural Network; selected using validation Recall@8%, Average Precision and ROC-AUC.  
**Final test:** ROC-AUC 0.7423, AP 0.4114, Precision@8% 0.5168, Recall@8% 0.2415.

## Review queue
8,411 of 105,144 eligible test records (8.000%).
Captured 4,347 of 18,002 churners; missed 13,655; unnecessary contacts 4,064.

## Simulated strategy costs
- Do nothing: 1,800,200 units.
- Model-based review: 1,394,231 units.
- Difference: 405,969 units (22.55%).
These are hypothetical evaluation costs, not financial savings or evidence of intervention impact.

## Plan suitability and error review
Potential downgrade reviews: 32,688; upgrade reviews: 17,881; suitable: 40,611.
Satisfaction Band: High Satisfaction had an FNR of 98.51% (overall 75.85%). Interpret group differences cautiously; groups overlap and rates do not establish unfairness.

## Decision
Recommend a controlled, human-supervised pilot of risk-based review, subject to safety and data-quality checks.
Rank by risk; enforce the queue cap; staff verify recommendations; monitor error rates and drift.

## Next experiment
With appropriate approval, randomly divide a review queue into two groups. Give one group approved outreach and compare later churn with a control group receiving no additional outreach. Report uncertainty and account for normal care. This is needed to estimate causal intervention impact.

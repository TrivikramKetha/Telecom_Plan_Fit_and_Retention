
# UC05 – Business Decision Note

## Business Problem

The telecom company needs to identify customers
who are likely to churn while maintaining a maximum
customer review capacity of 8%.

## Proposed Solution

Use machine learning to rank customers according
to their predicted churn risk.

Use regression predictions to support customer
plan suitability analysis.

## Selected Classification Model

HistGradientBoosting

The model was selected using September-October
validation performance, prioritizing Recall@8%,
followed by PR-AUC and ROC-AUC.

## Final Test Results

- ROC-AUC: 0.7427
- PR-AUC: 0.4109
- Precision@8%: 0.5162
- Recall@8%: 0.2418

## Customer Retention Review Queue

- Eligible Customers: 100,878
- Customers Selected: 8,070
- Actual Review Capacity: 8.00%
- Actual Churners: 17,231
- Captured Churners: 4,166
- Missed Churners: 13,065
- Unnecessary Contacts: 3,904

## Business Cost Comparison

| Strategy | Hypothetical Cost |
|---|---:|
| Do Nothing | 1,723,100 units |
| Model-Based Review | 1,334,090 units |

- Hypothetical Cost Reduction: 389,010 units
- Cost Reduction Percentage: 22.58%

These values are classroom cost assumptions,
not actual financial savings.

## Customer Plan Suitability

- Customers Analyzed: 104,897
- Potential Downgrade Reviews: 33,016
- Potential Upgrade Reviews: 17,876
- Suitable Plans: 40,288

Plan suitability recommendations require staff verification.

## Error Analysis

Customer group requiring investigation:

- Group: Satisfaction Band: High Satisfaction
- False Negative Rate: 98.14%

This is an observed error pattern and does not
automatically establish unfairness or discrimination.

## Final Business Decision

Recommend a controlled, human-supervised pilot of the model-based retention review strategy.

## Operational Guidelines

1. Rank customers according to churn risk.
2. Maintain the maximum 8% review capacity.
3. Allow retention staff to verify customer information.
4. Review potential plan upgrade or downgrade options.
5. Monitor missed churners and unnecessary contacts.
6. Investigate group-wise prediction errors.

## Next Experiment

Conduct a controlled retention experiment.

Randomly divide the selected customer queue into
two groups:

- Treatment Group: Receives approved retention outreach.
- Control Group: Does not receive the additional outreach.

Compare churn outcomes after the observation period.

This experiment can help determine whether the
retention intervention actually reduces churn.

## Conclusion

The proposed system supports risk-based customer
prioritization and customer plan review.

It does not guarantee customer retention or
automatically prevent churn.

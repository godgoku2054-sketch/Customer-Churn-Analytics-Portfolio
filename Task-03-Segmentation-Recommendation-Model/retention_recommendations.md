# Retention Recommendation Memo

## Objective
Prioritize follow-up using observable account and service signals in the 15-customer sample. The score is an educational rule-based triage aid, not a prediction of an individual customer's behavior.

## Segment definitions

1. **Early-life / service-friction:** tenure ≤6 months OR support tickets ≥4. Prioritize onboarding, rapid issue resolution and a service-quality check.
2. **Long-tenure / contract-stable:** not in segment 1, and either a two-year contract or tenure ≥24 months. Protect satisfaction and recognize loyalty; do not assume they are immune to churn.
3. **Flexible monthly:** remaining month-to-month customers. Explain annual-plan value without coercive sales tactics; offer a clear opt-in incentive test.
4. **Annual-contract core:** remaining annual-contract customers. Maintain proactive service and monitor renewal dates.

## Risk score

- +35: month-to-month contract.
- +25: tenure ≤6 months.
- +20: support tickets ≥4.
- +10: monthly charges ≥75 data units.
- High ≥60; Medium 35–59; Low <35.

The thresholds are chosen for transparent triage, not optimized against a holdout set. A score is not a probability.

## Recommended actions

| Priority | Trigger | Action | Measurement |
|---|---|---|---|
| 1 | Early-life / service-friction | Contact within a defined service SLA; confirm issue resolution; provide onboarding guidance. | Ticket resolution time; repeat tickets; 30/60-day retention in a future cohort. |
| 2 | Month-to-month | Run a voluntary annual-plan value test with a control group; disclose terms clearly. | Conversion lift, margin, cancellation and complaint rate. |
| 3 | Repeated support tickets | Root-cause recurring issues and close the loop with customers. | First-contact resolution and repeat-contact rate. |
| 4 | Long-tenure customers | Monitor satisfaction and renewal events; offer relevant service improvements. | Renewal rate and satisfaction trend. |

## Validation and limitations

Boundary checks are included in the notebook (tenure exactly 6, tickets exactly 4, charges exactly 75). The 15-row dataset is not large enough for train/test evaluation, calibration, fairness analysis or reliable feature importance. It has no dates, intervention history, profit margin or customer feedback. Before production use, define a prediction horizon, build time-based training/validation splits, compare a simple baseline with a calibrated model, evaluate subgroup errors, and test retention actions experimentally. Do not use age or gender for targeting.

# Business Value Modeling

## Purpose

Tie dashboard signals to business value so decisions are ranked by impact, not just metric movement.

## When To Use

Use this skill when the dashboard supports prioritization, investment, triage, escalation, retention, cost reduction, or risk management.

## Inputs

- Business outcome
- Estimated benefit
- Estimated cost
- Probability of outcome
- Confidence level
- Action cost
- Time sensitivity

## Steps

1. Define the value metric: revenue, margin, cost, time, quality, retention, risk, or capacity.
2. Estimate the value of a successful action.
3. Estimate the probability that the action matters.
4. Estimate the cost of taking action.
5. Rank actions by expected value.
6. Show confidence and assumptions beside the score.

## Dashboard Outputs

- Expected value score
- Impact estimate
- Probability estimate
- Action cost
- Confidence level
- Ranked opportunity list

## Business Value Checks

- A high metric score is not always high value.
- A high-value action with low confidence may need investigation before execution.
- A low-cost action may rank above a higher-impact action if confidence is stronger.

## Done Criteria

- The dashboard shows value at stake.
- Prioritization accounts for probability and action cost.
- Stakeholders can see why one item ranks above another.

## Formula

```md
Expected value = potential impact x probability of success - action cost
```

Use a simple version first. Precision can improve later.

# Predictive Ranking and Prioritization

## Purpose

Rank entities by likelihood, impact, and actionability so teams know what to do first.

## When To Use

Use this skill when the dashboard supports triage, escalation, intervention, sales prioritization, bug fixing, incident prevention, or roadmap planning.

## Inputs

- Entity list
- Target outcome
- Driver features
- Impact estimate
- Action cost
- Capacity constraint

## Steps

1. Define the target outcome.
2. Estimate likelihood or risk.
3. Estimate business impact.
4. Estimate action cost.
5. Combine the estimates into a priority score.
6. Show evidence for each ranked item.
7. Track action outcomes.

## Dashboard Outputs

- Ranked action queue
- Risk score
- Impact score
- Expected value score
- Evidence panel
- Outcome feedback column

## Business Value Checks

- Ranking should match action capacity.
- Users need evidence, not just scores.
- Scores should be calibrated enough for prioritization.

## Done Criteria

- Ranked items are actionable.
- The ranking rule is visible.
- Users can inspect why an item is ranked.
- Outcomes are tracked after action.

## Priority Score Pattern

```md
Priority = likelihood x impact x actionability x confidence - action cost
```

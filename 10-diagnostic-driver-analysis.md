# Diagnostic Driver Analysis

## Purpose

Explain why a metric changed and where intervention is most likely to help.

## When To Use

Use this skill when stakeholders ask why performance moved, what caused a KPI change, or where to focus next.

## Inputs

- KPI movement
- Time period
- Segments
- Driver metrics
- Baseline period
- Business events

## Steps

1. Confirm the KPI definition and movement.
2. Compare against baseline.
3. Decompose the movement by segment.
4. Decompose the movement by driver.
5. Separate volume effects from rate effects.
6. Identify likely explanations.
7. State confidence and caveats.

## Dashboard Outputs

- KPI bridge
- Driver breakdown
- Segment contribution chart
- Before and after comparison
- Explanation summary
- Caveat notes

## Business Value Checks

- Diagnosis should lead to a specific action.
- Do not confuse correlation with causation.
- Show contribution to business value, not only metric change.

## Done Criteria

- The dashboard explains the largest drivers.
- The explanation is tied to segments and actions.
- Assumptions and caveats are visible.

## Example

```md
Churn risk increased because usage dropped among mid-market accounts onboarded in the last 60 days, especially those with unresolved support tickets.
```

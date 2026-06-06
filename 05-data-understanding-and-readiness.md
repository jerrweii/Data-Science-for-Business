# Data Understanding and Readiness

## Purpose

Determine whether the available data can support the dashboard decision reliably.

## When To Use

Use this skill before committing to metrics, models, or visualizations.

## Inputs

- Source systems
- Entity IDs
- Event timestamps
- Data dictionary
- Known data quality issues
- Refresh schedule

## Steps

1. List source systems.
2. Map entity IDs across systems.
3. Check freshness and latency.
4. Check completeness and coverage.
5. Identify missing or biased data.
6. Validate time zones and event ordering.
7. Document caveats in the dashboard.

## Dashboard Outputs

- Data freshness badge
- Coverage score
- Missing data warning
- Source table notes
- Metric caveat panel

## Business Value Checks

- A decision dashboard must make uncertainty visible.
- Stale data can be worse than no data for urgent decisions.
- Coverage gaps can bias prioritization.

## Done Criteria

- Source systems are documented.
- Data freshness is visible.
- Known gaps are stated.
- The dashboard does not hide major uncertainty.

## Readiness Checklist

```md
Can we identify the entity?
Can we observe the outcome?
Can we observe useful drivers before the decision?
Can we refresh data at the decision cadence?
Can users trust the metric definitions?
```

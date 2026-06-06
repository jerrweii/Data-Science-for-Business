# Data Preparation and Feature Design

## Purpose

Turn raw data into decision-ready measures, dimensions, and model features.

## When To Use

Use this skill when building metrics, driver views, ranking logic, predictions, or segmentation.

## Inputs

- Raw events
- Entity tables
- Outcome definitions
- Historical windows
- Business rules
- Segment definitions

## Steps

1. Clean entity IDs and timestamps.
2. Join source systems at the chosen unit of analysis.
3. Define time windows.
4. Create driver features.
5. Normalize counts where exposure differs.
6. Encode categories consistently.
7. Validate features against business expectations.

## Dashboard Outputs

- Feature definition table
- Driver metrics
- Rolling window metrics
- Normalized comparisons
- Data lineage notes

## Business Value Checks

- Features must be available before the decision point.
- Avoid leakage from future outcomes.
- Prefer interpretable features for operational dashboards.

## Done Criteria

- Features are documented.
- Time windows are explicit.
- Joins are validated.
- Users can understand the main drivers.

## Example Features

```md
7-day active usage
30-day support ticket count
Review latency
Deployment failure rate
Revenue at risk
Feature adoption depth
Incident recurrence count
Customer health trend
```

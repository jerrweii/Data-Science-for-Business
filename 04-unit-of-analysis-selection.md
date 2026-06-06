# Unit of Analysis Selection

## Purpose

Choose the entity being measured, scored, compared, or acted on.

## When To Use

Use this skill before modeling, segmentation, ranking, or dashboard layout decisions.

## Inputs

- Decision
- Action owner
- Available entities
- Available data grain
- Workflow destination

## Steps

1. Identify the entity that receives the action.
2. Confirm the entity exists in the data.
3. Confirm the entity can be tracked over time.
4. Align metrics to the same grain.
5. Avoid mixing incompatible grains in one chart.

## Dashboard Outputs

- Entity selector
- Grain label
- Entity-level table
- Drilldown path
- Entity history panel

## Business Value Checks

- If the action is taken on accounts, the unit should usually be account.
- If the action is taken on tickets, the unit should usually be ticket.
- If the action is taken on teams, the unit should usually be team.

## Done Criteria

- The unit of analysis is explicit.
- Each metric is valid at that grain.
- Drilldowns preserve entity identity.
- Ranked lists show actionable entities, not abstract aggregates.

## Common Units

```md
Customer
Account
Feature
Team
Sprint
Issue
Pull request
Release
Incident
Campaign
Experiment
Repository
```

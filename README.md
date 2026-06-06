# Reusable Skills for Decision-Engineering Dashboards

This folder distills *Data Science for Business* into repeatable skills for analytics dashboard development. The operating principle is simple:

> A dashboard is not a collection of charts. It is a decision instrument.

Every dashboard should make a business decision clearer, faster, and more valuable. Use these skills as modular checklists when designing, reviewing, or improving dashboards.

## Core Workflow

Use this sequence for most dashboard work:

1. [Decision Framing](./01-decision-framing.md)
2. [Business Value Modeling](./02-business-value-modeling.md)
3. [Metric and Target Design](./03-metric-and-target-design.md)
4. [Unit of Analysis Selection](./04-unit-of-analysis-selection.md)
5. [Data Understanding and Readiness](./05-data-understanding-and-readiness.md)
6. [Data Preparation and Feature Design](./06-data-preparation-and-feature-design.md)
7. [Baseline and Lift Thinking](./07-baseline-and-lift-thinking.md)
8. [Segmentation and Profiling](./08-segmentation-and-profiling.md)
9. [Predictive Ranking and Prioritization](./09-predictive-ranking-and-prioritization.md)
10. [Diagnostic Driver Analysis](./10-diagnostic-driver-analysis.md)
11. [Causal Evaluation](./11-causal-evaluation.md)
12. [Deployment and Decision Cadence](./12-deployment-and-decision-cadence.md)

## Decision-Engineering Template

Before building a dashboard, fill this out:

```md
Decision:
Decision owner:
Decision cadence:
Business value at stake:
Available actions:
Unit of analysis:
Target outcome:
Primary KPI:
Leading indicators:
Baseline:
Segments:
Prioritization rule:
Evaluation method:
Workflow destination:
```

## Dashboard Pattern

A disciplined business-value dashboard should usually include:

- Decision header: decision, owner, cadence, value at stake.
- KPI scorecard: current outcome, target, baseline, change.
- Driver breakdown: what is moving the KPI.
- Segment view: where the issue or opportunity concentrates.
- Ranked action queue: what to act on first.
- Expected value view: impact, probability, action cost, confidence.
- Evidence panel: why an entity is flagged or ranked.
- Outcome tracking: whether actions improved results.
- Data quality notes: freshness, coverage, definitions, caveats.

## Quality Bar

A dashboard is not done until it can answer:

- What decision does this support?
- Who acts on it?
- What action should change?
- What value is at stake?
- What baseline are we beating?
- How will we know the dashboard improved the decision?

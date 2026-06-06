# Causal Evaluation

## Purpose

Estimate whether an action, intervention, product change, or process change caused a business outcome.

## When To Use

Use this skill for experiments, launches, pricing changes, onboarding changes, process improvements, or operational interventions.

## Inputs

- Intervention
- Treated group
- Comparison group
- Outcome metric
- Pre-period and post-period
- Confounders

## Steps

1. Define the causal question.
2. Identify treated and comparison groups.
3. Check pre-period comparability.
4. Measure post-period outcome difference.
5. Control for obvious confounders.
6. State whether the evidence supports a causal claim.
7. Track unintended consequences.

## Dashboard Outputs

- Experiment readout
- Treatment versus control comparison
- Pre-post trend
- Difference estimate
- Confidence and caveat panel
- Guardrail outcomes

## Business Value Checks

- A metric improvement is not automatically caused by the intervention.
- Causal evidence should inform whether to scale, stop, or modify the action.
- Guardrails protect against hidden costs.

## Done Criteria

- The causal question is explicit.
- Comparison logic is visible.
- Caveats are stated.
- The dashboard recommends scale, iterate, or stop.

## Common Designs

```md
A/B test
Holdout group
Matched comparison
Difference-in-differences
Before and after with caveats
```

# Week 25 · Design a replication

What result would change your mind?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `10-research/`

## Day 1 · Predict

Pick one claim from weeks 11–24 and one paper. State the difference between its setup and yours.

## Day 2 · Derive

Define the estimand, sign, practical threshold and a plausible competing explanation.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

For matched seeds use $d_i=M_{i,A}-M_{i,B}$ and $\bar d=\sum_i d_i/n$. The independent unit here is a training run pair. Tokens in a run do not create independent seeds.

</details>

Reading for this unit — [Research protocol](../templates/experiment.md) · reuse the primary reading from your chosen week.

## Day 3 · Implement independently

Write a paired runner that saves configs and raw rows. Verify identical conditions give zero difference deterministically.

## Day 4 · Test a prediction

Pilot on development data only. Estimate cost and check that a deliberately broken condition is detected. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Freeze a protocol with held-out data, seed list, stopping rule, negative control and a result that refutes the prediction.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

# Week 21 · Activation patching

Can restoring a state rescue a prediction?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `08-interpretability/`

## Day 1 · Predict

Change one source symbol in a repeated prefix. Keep target, foil and positions fixed.

## Day 2 · Derive

Derive recovery from the two endpoints. Predeclare when to report only raw differences.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

For clean, corrupted and patched gaps c, b and p, the recovered fraction is $(p-b)/(c-b)$. It equals zero at baseline and one at full recovery. Small denominators amplify noise.

</details>

Reading for this unit — [In-context Learning and Induction Heads](https://arxiv.org/abs/2209.11895) · separate pattern evidence from interventions.

## Day 3 · Implement independently

Cache clean activations and replace one position in a corrupted run. Check self-patching and full final-state restoration.

## Day 4 · Test a prediction

Compare candidate and irrelevant positions on fresh pairs. Include a shuffled donor control and raw gap changes. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Explain a recovery above one and specify the narrow causal claim supported by your intervention.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

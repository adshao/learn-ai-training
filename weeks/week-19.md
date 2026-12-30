# Week 19 · Reading residual streams

What can a hidden state reveal?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `08-interpretability/`

## Day 1 · Predict

Generate repeated random symbol blocks with a known continuation. Reserve unseen strings for evaluation.

## Day 2 · Derive

Derive the gap and test whether normalizing separate summands preserves it.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

For final normalized state h and readout rows $u_a,u_b$, the logit gap is $(u_a-u_b)^Th$ plus bias difference. A linear readout distributes over sums before nonlinear normalization.

</details>

Reading for this unit — [In-context Learning and Induction Heads](https://arxiv.org/abs/2209.11895) · separate pattern evidence from interventions.

## Day 3 · Implement independently

Capture layer states without changing outputs. Apply the same final norm and readout at each depth. Verify last-layer parity.

## Day 4 · Test a prediction

Compare correct-versus-foil gaps by depth on repeated and shuffled blocks with matched token counts. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Explain why an early decodable answer need not be used later. Give a counterexample with a canceling branch.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

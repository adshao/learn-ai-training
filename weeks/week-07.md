# Week 07 · Optimization and generalization

Can training improve while predictions worsen?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `03-neural-networks/`

## Day 1 · Predict

Generate noisy sine samples with fixed train and validation indices. Draw a constant baseline.

## Day 2 · Derive

Derive the gain and choose rates that match long-run constant-gradient steps.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

For velocity $v_t=\mu v_{t-1}+g_t$, substitution gives $v_t=\sum_{k=0}^{t-1}\mu^k g_{t-k}$ from zero. Constant gradients approach gain $1/(1-\mu)$.

</details>

Reading for this unit — [Neural Networks Zero to Hero](../advanced/v1/materials/courses-and-videos.md) · compare training diagnostics.

## Day 3 · Implement independently

Implement momentum and validation checkpoint selection for a small tanh regressor. Test zero momentum against SGD.

## Day 4 · Test a prediction

Compare zero and 0.9 momentum with matched gain and batch order. Plot train and validation curves. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Explain why the lowest validation score is optimistic after repeated selection. Specify a fresh test protocol.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

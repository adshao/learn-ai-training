# Week 14 · A tiny decoder

What must work before a long training run?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `06-mini-gpt/`

## Day 1 · Predict

Choose a tiny configuration and write a parameter budget including learned positions and norms.

## Day 2 · Derive

Reconcile every term against named tensors. Count shared storage once.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

Token embeddings contribute $VC$ weights. With bias-free projections attention contributes $4C^2$ and a width-4C MLP adds $8C^2$ per block. A tied readout reuses the embedding matrix.

</details>

Reading for this unit — [GPT walkthrough](../advanced/v1/materials/courses-and-videos.md) · audit shapes after your first run.

## Day 3 · Implement independently

Assemble your blocks into a decoder. Overfit one fixed batch with distinct prefixes and verify causal invariance.

## Day 4 · Test a prediction

Compare tied and untied readouts at fixed width. Record unique parameters and steps to a preset training loss cap. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Explain why contradictory targets for an identical prefix prevent zero loss. Build a failing fixture.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

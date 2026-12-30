# Week 10 · Embeddings and context

When is a longer context useful?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `04-language-models/`

## Day 1 · Predict

Build histories for alternating runs where the next character depends on the previous two.

## Day 2 · Derive

Derive a repeated row gradient and count first-layer weights as context grows.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

One-hot multiplication $e_i^TE=E_{i:}$ selects a row. Repeated indices add their upstream gradients. Concatenating k lookups gives width $kd$.

</details>

Reading for this unit — [makemore](../advanced/v1/materials/courses-and-videos.md) · compare token batches and loss conventions.

## Day 3 · Implement independently

Build a lookup and context MLP using tensor operations. Test boundary padding and repeated tokens.

## Day 4 · Test a prediction

Compare contexts 1 and 2 on the same target positions. Report validation loss and parameter counts. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Propose a parameter-matched control and identify a context collision it cannot fix with width alone.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

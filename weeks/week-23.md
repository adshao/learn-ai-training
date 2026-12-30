# Week 23 · Low-rank adaptation

How much can a frozen layer change?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `09-post-training/`

## Day 1 · Predict

Count update weights for a 64 by 64 matrix at ranks 2 and 8.

## Day 2 · Derive

Derive both factor gradients from an upstream matrix G. Predict the first step if only B starts at zero.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

For $W\in\mathbb R^{m\times n}$ use $W'=W+BA$ with inner dimension r. The image of BA lies in the column space of B. Trainable size is $r(m+n)$.

</details>

Reading for this unit — [LoRA](https://arxiv.org/abs/2106.09685) · inspect factor initialization.

## Day 3 · Implement independently

Wrap one projection in your own adapter. Freeze the base and verify initial parity, frozen weights and merged inference.

## Day 4 · Test a prediction

Compare ranks 2 and 8 on the same supervised split at fixed update scale and steps. Record exact match and trainable count. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Explain why initializing both factors to zero stalls. Test the prediction.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

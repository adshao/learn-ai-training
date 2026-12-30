# Week 11 · Scaled dot-product attention

Why divide by the square root of width?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `05-transformer/`

## Day 1 · Predict

Hand-compute two scores and a weighted average with basis keys and equal queries.

## Day 2 · Derive

Derive the variance, identifying where independence matters. Predict entropy as width grows.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

With independent centered unit-variance components and independent q and k, each product has variance one. Adding d independent products gives variance d, so $q^Tk/\sqrt d$ has unit variance.

</details>

Reading for this unit — [Attention Is All You Need](https://arxiv.org/abs/1706.03762) · trace section 3 and identify decoder-only changes.

## Day 3 · Implement independently

Write single-head attention from matmul and stable softmax. Check identical values and row sums.

## Day 4 · Test a prediction

At widths 8, 64 and 256 compare scaled and raw scores using matched Gaussian draws. Log variance and mean row entropy. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Predict what breaks if q and k are the same vector. Separate diagonal scores in a new test.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

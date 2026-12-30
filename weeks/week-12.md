# Week 12 · Causality and positions

How can a model accidentally read tomorrow?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `05-transformer/`

## Day 1 · Predict

Draw four input positions and their shifted targets. Mark allowed keys.

## Day 2 · Derive

Prove the permutation identity for unmasked attention using row softmax. Identify the step a fixed mask breaks.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

Set $s_{ij}=-\infty$ for $j>i$ before softmax. Exponentiation gives zero future mass and the denominator sums over allowed keys. With no mask or positions a row permutation P gives $A(PX)=PA(X)$.

</details>

Reading for this unit — [Attention Is All You Need](https://arxiv.org/abs/1706.03762) · trace section 3 and identify decoder-only changes.

## Day 3 · Implement independently

Implement a causal mask and positional lookup. Test length one and suffix replacement with dropout off.

## Day 4 · Test a prediction

Toggle the mask with fixed weights. Measure maximum prefix logit change under the same suffix edit. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Show how masking after softmax can leak information through normalization. Construct a two-key test.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

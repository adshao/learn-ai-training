# Week 13 · Multi-head residual blocks

How does a signal cross many layers?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `05-transformer/`

## Day 1 · Predict

Trace (B,T,C) through four heads and back. Count projection weights.

## Day 2 · Derive

Derive the residual backward rule and LayerNorm mean and variance axes.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

For $y=x+F(N(x))$, $J_y=I+J_FJ_N$. Backward therefore includes a direct copy of the incoming gradient. This does not guarantee a stable norm.

</details>

Reading for this unit — [Attention Is All You Need](https://arxiv.org/abs/1706.03762) · trace section 3 and identify decoder-only changes.

## Day 3 · Implement independently

Build split/merge, multi-head projection, LayerNorm and pre-norm feedforward block. Check split/merge identity and zero branches.

## Day 4 · Test a prediction

Toggle residual additions in a fixed random stack. Plot input gradient norms by depth for a common output probe. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Give a branch Jacobian that cancels the direct path. Explain why the experiment alone cannot establish trainability.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

# Week 24 · Preference optimization

What changes when two answers compete?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `09-post-training/`

## Day 1 · Predict

Construct paired correct and corrupted reversals. Balance lengths and hold out prompts.

## Day 2 · Derive

Expand sequence log probabilities as sums over answer tokens. Derive the sign of each gradient.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

Let $s(y)=\log\pi(y\mid x)-\log\pi_{\rm ref}(y\mid x)$ and $m=\beta(s(y_w)-s(y_l))$. For $L=-\log\sigma(m)$ differentiation gives $\sigma(m)-1$ with respect to m.

</details>

Reading for this unit — [DPO](https://arxiv.org/abs/2305.18290) · unpack the reference term in equation 7.

## Day 3 · Implement independently

Implement a stable pair loss with frozen reference. Check identical policies give log 2 and swapped pairs negate the margin.

## Day 4 · Test a prediction

Compare clean and randomly flipped training labels at fixed beta. Evaluate clean held-out margins and both answer log probabilities. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Demonstrate how winning probability can fall while the margin improves. State what synthetic labels cannot establish.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

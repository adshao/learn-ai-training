# Week 03 · Probability and surprise

Why does a confident mistake cost so much?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `01-mathematics/`

## Day 1 · Predict

Count outcomes in AAAB. Compare probability of this ordered string under two coins.

## Day 2 · Derive

Use the log product rule, then differentiate the binary loss under $p_B=1-p_A$ to locate its minimum.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

For independent draws with counts $c_i$, likelihood is $\prod_i p_i^{c_i}$. Taking negative logs and dividing by $N$ gives $H(q,p)=-\sum_i q_i\log p_i$ with $q_i=c_i/N$.

</details>

Reading for this unit — Work through the numerical example from Day 1 with pencil and paper.

## Day 3 · Implement independently

Implement mean negative log likelihood in nats. Test an impossible observed event and an absent class.

## Day 4 · Test a prediction

Sweep predicted A probability through 0.5, 0.75, 0.99. Compare accuracy and loss on AAAB. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Construct two forecasts with equal accuracy but reversed loss ranking after a distribution shift.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

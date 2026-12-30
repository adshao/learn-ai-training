# Week 16 · RMSNorm and gated MLPs

How do modern blocks allocate parameters?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `07-modern-llm/`

## Day 1 · Predict

Calculate both normalizations on (2,2) and (1,−1) with unit gain.

## Day 2 · Derive

Derive the matched width and show what a positive rescaling does when epsilon is negligible.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

RMSNorm rescales by dividing by $\sqrt{\sum x_i^2/d+\epsilon}$ without subtracting the mean. A gated branch uses three matrices of total size $3Ch$ against $8C^2$ for the old MLP, giving $h\approx8C/3$.

</details>

Reading for this unit — [RMSNorm](https://arxiv.org/abs/1910.07467) and [GLU variants](https://arxiv.org/abs/2002.05202) · identify the normalization axis and gate.

## Day 3 · Implement independently

Implement RMSNorm and a SiLU gate times a linear branch. Check zeros and count parameters.

## Day 4 · Test a prediction

Train matched runs swapping only the normalization. Then isolate the gate in a separate comparison. Report loss and gradient norms. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Explain which comparison would be confounded if both changes were bundled.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

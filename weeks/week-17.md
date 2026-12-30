# Week 17 · Rotary position embeddings

Where does relative distance enter a score?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `07-modern-llm/`

## Day 1 · Predict

Rotate basis vectors by a quarter turn. Label query and key positions.

## Day 2 · Derive

Multiply the two rotation matrices by hand. Show norm preservation.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

Rotate each coordinate pair by $m\theta$. Orthogonality and angle addition give $(R_mq)^T(R_nk)=q^TR_{n-m}k$. Each pair may use a different frequency.

</details>

Reading for this unit — [RoFormer](https://arxiv.org/abs/2104.09864) · reconstruct the relative rotation.

## Day 3 · Implement independently

Implement pairwise rotations on queries and keys. Remove additive positions. Check zero offset and odd width handling.

## Day 4 · Test a prediction

Shift all position IDs by the same amount with fixed tokens. Compare score drift for rotary and learned additive positions. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Explain why shift invariance alone says little about performance on longer sequences.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

# Week 05 · Tensor backpropagation

Where do the batch axes go in backward?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `02-autograd/`

## Day 1 · Predict

Label every axis for X of shape (3,2) and W of shape (2,4).

## Day 2 · Derive

Expand one bias and one weight derivative by index. Include a mean loss factor exactly once.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

For $Y=XW+b$, insert $dY=dXW+XdW+db$ into $dL=\sum_{ij}G_{ij}dY_{ij}$. Collect coefficients to get $GW^T$, $X^TG$ and row sum $\sum_i G_{i:}$.

</details>

Reading for this unit — [micrograd walkthrough](../advanced/v1/materials/courses-and-videos.md) · compare graph traversal after your implementation.

## Day 3 · Implement independently

Implement affine, tanh and their backward passes using arrays. Check a random directional derivative of their composition.

## Day 4 · Test a prediction

Duplicate the batch under sum and mean reductions. Compare parameter gradient norms. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Explain the result for a bias broadcast over both batch and time. Test that shape.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

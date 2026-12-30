# Week 01 · Vectors and linear maps

Why do two weight vectors give the same score?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `01-mathematics/`

## Day 1 · Predict

Score (1,2) and (2,4) with weights (2,0) and (0,1). Explain each multiplication.

## Day 2 · Derive

Derive the output shape for three samples and two outputs. Find a nonzero invisible perturbation.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

Expand $xw=\sum_j x_jw_j$. For rows $X_i$ stack the scores to get $y=Xw$. Linearity gives $\Delta y=X\Delta w$, so a perturbation in the null space is invisible.

</details>

Reading for this unit — Work through the numerical example from Day 1 with pencil and paper.

## Day 3 · Implement independently

Implement dot and matrix multiplication with loops. Reject ragged inputs and check a rectangular case against NumPy.

## Day 4 · Test a prediction

Replace only the second row by (2,3). Measure the largest score difference before and after. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Give a third input that distinguishes the weights. Explain why adding more proportional rows cannot help.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

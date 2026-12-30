# Week 02 · Least squares and gradients

How far can a descent step go?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `01-mathematics/`

## Day 1 · Predict

Plot the loss for x=(1,2), y=(2,4) and scalar weights from −1 to 5.

## Day 2 · Derive

Recover the gradient from the linear term. For one weight derive the multiplier on the error after one step.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

Set $r=Xw-y$ and $L=r^Tr/(2n)$. Expanding $\Vert r+Xh\Vert ^2$ gives linear term $2h^TX^Tr$ and quadratic term $\Vert Xh\Vert ^2$. Hence $\nabla L=X^Tr/n$.

</details>

Reading for this unit — Work through the numerical example from Day 1 with pencil and paper.

## Day 3 · Implement independently

Write vectorized descent and a central difference checker. Test a nonzero residual in float64.

## Day 4 · Test a prediction

Run 20 steps each at rates 0.1, 0.8 and 1 from zero. Compare error sign and magnitude. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Predict how doubling both x and y shifts the stable step range. Verify numerically.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

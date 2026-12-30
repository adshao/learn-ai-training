# Week 04 · Scalar reverse mode

Why can a correct local derivative give a wrong gradient?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `02-autograd/`

## Day 1 · Predict

Draw the graph at x=2. Mark shared nodes and repeated operands separately.

## Day 2 · Derive

Trace each edge backward and verify by expanding the polynomial.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

For $u=x^2$ and $z=u+ux$, the paths contribute $\partial z/\partial u=1+x$. Thus $dz/dx=2x(1+x)+u$. Both edges into the multiply matter.

</details>

Reading for this unit — [micrograd walkthrough](../advanced/v1/materials/courses-and-videos.md) · compare graph traversal after your implementation.

## Day 3 · Implement independently

Build scalar add, multiply, topological order and backward. Check x+x, x*x and the shared graph against finite differences.

## Day 4 · Test a prediction

Replace gradient addition by assignment in a temporary variant. Compare errors on a chain and a fork. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Design a graph that exposes a traversal bug even when each local derivative passes.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

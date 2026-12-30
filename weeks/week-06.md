# Week 06 · Nonlinear representations

What does depth buy on XOR?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `03-neural-networks/`

## Day 1 · Predict

Plot the four binary XOR points. Try separating them with one line.

## Day 2 · Derive

Prove the collapse and draw two parallel boundaries that isolate the positive points.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

Two linear layers collapse since $(XW+b)V+c=X(WV)+(bV+c)$. A ReLU introduces boundaries where the slope changes. Within one region its Jacobian is a diagonal gate.

</details>

Reading for this unit — [Neural Networks Zero to Hero](../advanced/v1/materials/courses-and-videos.md) · compare training diagnostics.

## Day 3 · Implement independently

Use your backward passes to train a two-hidden-unit tanh network. Check gradients before training.

## Day 4 · Test a prediction

Compare identity and tanh hidden layers across five paired seeds. Record success count and loss. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Sketch the learned hidden points for a success or failure and predict the effect of removing one unit.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

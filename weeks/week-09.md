# Week 09 · Neural language models

How do logits learn a distribution?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `04-language-models/`

## Day 1 · Predict

Compute probabilities for logits (0,0,0). Predict the direction of each update.

## Day 2 · Derive

Derive the gradient and show its entries sum to zero.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

For label y, $L=-z_y+\log\sum_j e^{z_j}$. Differentiating gives $p_i-1[i=y]$. Subtracting the largest logit cancels between both terms.

</details>

Reading for this unit — [makemore](../advanced/v1/materials/courses-and-videos.md) · compare token batches and loss conventions.

## Day 3 · Implement independently

Implement stable log-softmax and manual bigram SGD. Check logits (1000,999) and compare gradients to autograd.

## Day 4 · Test a prediction

Train on a tiny corpus with all transitions observed. Compare each learned row to unsmoothed counts as steps increase. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Explain why finite logits cannot exactly match a zero count. Distinguish this from undertraining.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

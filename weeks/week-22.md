# Week 22 · Supervised fine-tuning

Which tokens supervise an assistant?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `09-post-training/`

## Day 1 · Predict

Create synthetic reversal prompts and answers. Split by input and include an end marker.

## Day 2 · Derive

Align a shifted target mask by hand. Trace a gradient path from answer loss to a prompt embedding.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

For target mask m, $L=\sum_t m_t L_t/\sum_t m_t$. A masked logit has zero direct loss derivative, yet earlier prompt representations can affect later answers through attention.

</details>

Reading for this unit — [Post-training readings](../advanced/v1/materials/papers/post-training.md) · isolate the supervised stage of InstructGPT.

## Day 3 · Implement independently

Implement answer-only loss on your decoder. Handle padding and an empty answer mask explicitly. Check direct logit gradients.

## Day 4 · Test a prediction

Compare full-sequence and answer-only training from the same checkpoint. Measure held-out exact match and original corpus loss. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Explain why including the first answer token needs a logit at the last prompt position.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

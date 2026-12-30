# Week 18 · Grouped keys and values

Which tensors grow during decoding?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `07-modern-llm/`

## Day 1 · Predict

Draw the mapping from four query heads to two key/value heads.

## Day 2 · Derive

Derive the cache cost and the ratio to four independent key/value heads.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

For L layers, B streams, T tokens, G key/value heads, head width d and s bytes per element, cached keys and values occupy $2LBTGds$ bytes excluding allocation overhead.

</details>

Reading for this unit — [GQA](https://arxiv.org/abs/2305.13245) · compare key sharing schemes.

## Day 3 · Implement independently

Implement grouped projections and incremental decoding with rotary offsets. Compare every step against full-prefix logits of the same model.

## Day 4 · Test a prediction

Sweep G over 1, 2 and 4. Measure stored tensor bytes before expansion and maximum within-model logit error. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Diagnose an error appearing only after the first cached token. Separate memory savings from claims about quality.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

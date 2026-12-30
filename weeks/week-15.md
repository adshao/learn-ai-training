# Week 15 · Training and sampling

Does a better sample imply a better model?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `06-mini-gpt/`

## Day 1 · Predict

Freeze a document split and check that no training window crosses into validation.

## Day 2 · Derive

Derive token-weighted loss for unequal batches and the temperature log odds rule.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

Perplexity is $\exp(\sum_t L_t/N)$ over N scored targets. Temperature replaces logits by $z/T$ so log odds between two tokens scale by $1/T$.

</details>

Reading for this unit — [GPT walkthrough](../advanced/v1/materials/courses-and-videos.md) · audit shapes after your first run.

## Day 3 · Implement independently

Implement checkpoint resume with optimizer and RNG state, evaluation and sampling. Compare the next CPU step to uninterrupted training.

## Day 4 · Test a prediction

Sample at temperatures 0.6, 1 and 1.4 from one checkpoint. Compare repetition and entropy on fixed prefixes, keeping base validation loss separate. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Explain why per-token perplexities across different tokenizations can mislead. Propose a common denominator.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

# Week 08 · Count language models

How much history does prediction need?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `04-language-models/`

## Day 1 · Predict

Split whole strings before counting. Hand-count transitions for ab and aa with start and end symbols.

## Day 2 · Derive

Normalize a seen row and an unseen row. Explain what happens at zero smoothing.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

Apply the product rule to $p(x_{1:T})=\prod_t p(x_t\mid x_{<t})$. A bigram keeps only the last symbol. Adding $\alpha$ to each count yields denominator $c_i+\alpha V$.

</details>

Reading for this unit — [makemore](../advanced/v1/materials/courses-and-videos.md) · compare token batches and loss conventions.

## Day 3 · Implement independently

Write a character codec, count table and seeded sampler with an end token and length cap. Check every row sum.

## Day 4 · Test a prediction

Compare unigram and bigram validation nats per target with the same alphabet and smoothing. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Give two histories the model must treat identically and design a sequence where that hurts.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

# Week 26 · Independent research report

How robust is the conclusion?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `10-research/`

## Day 1 · Predict

Rebuild the baseline from the frozen protocol. Record environment, revision and deviations.

## Day 2 · Derive

Derive the variance of the mean under independence. Identify what shared data limits you to claiming.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

For independent paired differences, sample variance is $s^2=\sum_i(d_i-\bar d)^2/(n-1)$ and estimated standard error is $s/\sqrt n$. Few runs give an uncertain estimate even with many tokens.

</details>

Reading for this unit — [Research protocol](../templates/experiment.md) · reuse the primary reading from your chosen week.

## Day 3 · Implement independently

Run the frozen comparison on at least three independent seed pairs at toy scale. Save failures as well as successes.

## Day 4 · Test a prediction

Report raw pairs, mean and uncertainty. Run one separately labeled exploratory stress test on a changed assumption. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Reproduce one row from a clean start. Defend the narrowest claim, strongest alternative explanation and next falsifiable question.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

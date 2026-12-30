# Week 20 · Head ablation

Does a striking attention pattern matter?

[Course map](../roadmap/26-week-plan.md) · [Shared fixtures](../materials/guide.md) · Private folder `08-interpretability/`

## Day 1 · Predict

Locate the key that follows an earlier occurrence of the current token. Score attention to that key across heads.

## Day 2 · Derive

Compute paired effects on three invented examples. Explain why a large attention weight can carry a zero value.

<details>
<summary>Check your reasoning after attempting the derivation</summary>

On a fixed example define $\Delta=g_{\rm intact}-g_{\rm ablated}$ for the target gap g. Averaging paired differences preserves sign and controls for baseline difficulty.

</details>

Reading for this unit — [In-context Learning and Induction Heads](https://arxiv.org/abs/2209.11895) · separate pattern evidence from interventions.

## Day 3 · Implement independently

Zero one head output before the output projection. Verify an identity hook and exact restoration after removal.

## Day 4 · Test a prediction

Select a head on development data. Compare it to random same-layer heads on held-out examples. Report individual effects. Save a [paired comparison](../templates/experiment.md).

## Day 5 · Defend the result

Test mean replacement. Explain how an unusual intervention or redundant head affects the claim.

Pass when you can reconstruct the argument without notes, rerun the check, and answer a fresh variation of this question with evidence. Log the first unresolved step in your [private record](../progress/PROGRESS.md).

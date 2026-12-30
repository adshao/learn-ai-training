# Week 09: Preference Data and DPO

## Outcome

Understand preference data, chosen/rejected pairs, and DPO. Complete a small experiment or experiment design.

## Day 1

- Materials: Deep RL from Human Preferences.
- Build: read HH-RLHF or a similar preference dataset schema.
- Write: record the chosen/rejected data structure.
- Check: explain how preference data differs from supervised labels.

## Day 2

- Materials: InstructGPT paper.
- Build: draw the SFT -> reward model -> PPO flow.
- Write: record the data and training signal for each stage.
- Check: distinguish demonstration data, comparison data, and reward signals.

## Day 3

- Materials: DPO paper.
- Build: prepare 30-100 preference pairs.
- Write: explain what DPO simplifies compared with PPO.
- Check: explain why DPO still depends on data quality.

## Day 4

- Materials: TRL DPO docs.
- Build: run DPO, run a dry run, or write a hardware-limited experiment plan.
- Write: record comparison dimensions for base/SFT/DPO outputs.
- Check: explain how poor chosen/rejected data can damage training.

## Day 5

- Materials: Week 09 paper notes.
- Build: finish the DPO report.
- Write: `projects/post-training-mini-lab/reports/dpo.md` and `progress/weekly-reviews/week-09.md`.
- Check: explain the post-training loop using concrete data.

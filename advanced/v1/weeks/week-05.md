# Week 05: nanochat Pipeline I

## Outcome

Understand the main nanochat path for tokenization, pretraining data, base training, and eval.

## Day 1

- Materials: nanochat README.
- Build: draw the nanochat file structure.
- Write: record differences between nanochat and nanoGPT.
- Check: explain why nanochat is the better current mainline project.

## Day 2

- Materials: nanochat tokenizer and data files.
- Build: trace the tokenizer and pretraining data pipeline.
- Write: draw the data flow.
- Check: explain how tokenization affects training and cost.

## Day 3

- Materials: base training scripts.
- Build: read the training entry point, config, model depth, batch size, and sequence length parameters.
- Write: record the smallest runnable configuration and hardware limits.
- Check: explain why model depth acts as a complexity dial.

## Day 4

- Materials: eval scripts and CORE metric notes.
- Build: trace the eval call path.
- Write: record eval metrics and the training feedback loop.
- Check: explain why pretraining needs stable evals.

## Day 5

- Materials: scaling laws or Chinchilla in `materials/papers/foundations.md`.
- Build: draft the pipeline I sections of `progress/project-notes/nanochat-pipeline.md`.
- Write: `progress/paper-notes/scaling-laws.md` or `progress/paper-notes/chinchilla.md`, plus `progress/weekly-reviews/week-05.md`.
- Check: explain compute/data/model size tradeoffs.

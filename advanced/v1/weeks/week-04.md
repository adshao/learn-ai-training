# Week 04: nanoGPT Code Reading

## Outcome

Understand nanoGPT as a compact training system and complete one small modification.

## Day 1

- Materials: nanoGPT README.
- Build: map the repository structure and run path.
- Write: record the responsibilities of `model.py`, `train.py`, and the data path.
- Check: explain why nanoGPT is a useful training-code reading entry point.

## Day 2

- Materials: `model.py`.
- Build: read GPTConfig, CausalSelfAttention, Block, and GPT.
- Write: draw the module graph.
- Check: map the Week 03 GPT implementation to nanoGPT.

## Day 3

- Materials: `train.py`.
- Build: read config, batch loading, forward pass, loss, backward pass, optimizer, eval, and checkpoint logic.
- Write: draw the training loop.
- Check: explain gradient accumulation and eval interval.

## Day 4

- Materials: optimizer and sampling code.
- Build: make one small change, such as logging, sampling output, eval report, or config comments.
- Write: record behavior before and after the change.
- Check: the change must be explainable, not large.

## Day 5

- Materials: nanoGPT issues or discussions related to training.
- Build: finish `labs/04-nanogpt-code-reading.md`.
- Write: `progress/project-notes/nanogpt-code-reading.md` and `progress/weekly-reviews/week-04.md`.
- Check: explain a GPT training loop in interview style.

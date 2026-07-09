# Week 03: GPT From Scratch

## Outcome

Implement a minimal GPT and understand causal self-attention and Transformer blocks.

## Day 1

- Materials: GPT from scratch video up to the attention section.
- Build: implement a bigram baseline.
- Write: record tokenization, batching, and loss.
- Check: explain next-token prediction.

## Day 2

- Materials: GPT from scratch self-attention section; abstract of `Attention Is All You Need`.
- Build: implement single-head causal self-attention.
- Write: explain why a causal mask is required.
- Check: explain the roles of Q, K, and V.

## Day 3

- Materials: GPT from scratch sections on multi-head attention and blocks.
- Build: implement multi-head attention, feed-forward layers, residual connections, and layernorm.
- Write: draw a Transformer block.
- Check: explain why residual connections and layernorm help training.

## Day 4

- Materials: GPT from scratch generation section.
- Build: train the small model and generate samples.
- Write: record loss, generated samples, and obvious failures.
- Check: explain how temperature or sampling affects output.

## Day 5

- Materials: `Attention Is All You Need` in `materials/papers/foundations.md`.
- Build: finish `labs/03-gpt-from-scratch.md`.
- Write: `progress/paper-notes/attention-is-all-you-need.md` and `progress/weekly-reviews/week-03.md`.
- Check: explain a Transformer using the implementation.

# Week 16: vLLM and PagedAttention

## Outcome

Understand the core serving ideas in vLLM: KV cache, PagedAttention, batching, and scheduling.

## Day 1

- Materials: vLLM docs overview.
- Build: draw the vLLM serving request path.
- Write: record the OpenAI-compatible API, engine, scheduler, and worker roles.
- Check: explain the relationship between a serving engine and model weights.

## Day 2

- Materials: PagedAttention paper.
- Build: draw KV cache paging and the block table.
- Write: `progress/paper-notes/pagedattention.md`.
- Check: explain why KV cache becomes a bottleneck.

## Day 3

- Materials: vLLM docs on automatic prefix caching and continuous batching.
- Build: define TTFT, TPOT, and throughput.
- Write: metrics definition table.
- Check: distinguish latency from throughput.

## Day 4

- Materials: FlashAttention paper overview.
- Build: compare attention kernel optimization with serving memory management.
- Write: `progress/paper-notes/flashattention.md`.
- Check: do not confuse FlashAttention with PagedAttention.

## Day 5

- Materials: Week 16 notes.
- Build: finish vLLM notes.
- Write: `projects/serving-systems-lab/reports/vllm-notes.md` and `progress/weekly-reviews/week-16.md`.
- Check: explain vLLM from a software systems perspective.

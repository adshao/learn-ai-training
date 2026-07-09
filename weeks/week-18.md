# Week 18: LMCache

## Outcome

Understand how LMCache helps with KV cache reuse/offload for long-context, multi-turn, RAG, and agent workloads.

## Day 1

- Materials: LMCache docs overview.
- Build: draw the relationship between LMCache and vLLM/SGLang.
- Write: record the problem LMCache solves.
- Check: explain why vLLM should be studied before LMCache.

## Day 2

- Materials: LMCache KV cache reuse docs.
- Build: design shared-prefix and multi-turn scenarios.
- Write: record cache hit rate, TTFT, and storage-layer metrics.
- Check: the workload must show why caching matters.

## Day 3

- Materials: LMCache offload/storage docs.
- Build: draw GPU/CPU/local/remote storage layers.
- Write: tradeoff table.
- Check: explain speed, capacity, and complexity tradeoffs.

## Day 4

- Materials: RAG and agent long-context scenarios.
- Build: design an agent/RAG benchmark.
- Write: benchmark plan.
- Check: consider cache invalidation and consistency; cache hits are not free.

## Day 5

- Materials: Week 18 notes.
- Build: finish the LMCache report.
- Write: `projects/serving-systems-lab/reports/lmcache.md` and `progress/weekly-reviews/week-18.md`.
- Check: explain why LMCache matters for AI infrastructure work.

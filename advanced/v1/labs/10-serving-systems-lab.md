# Lab 10: Serving Systems Lab

## Goal

Understand the boundaries between vLLM, LMCache, and SGLang, and explain latency, throughput, KV cache, prefix caching, and long-context tradeoffs.

## Materials

- https://docs.vllm.ai/
- https://docs.lmcache.ai/
- https://docs.sglang.ai/
- https://arxiv.org/abs/2309.06180

## Tasks

- [ ] Read the PagedAttention paper and write a note.
- [ ] Run or design a vLLM benchmark.
- [ ] Record TTFT, TPOT, throughput, and GPU memory.
- [ ] Study LMCache KV reuse/offload scenarios.
- [ ] Compare SGLang structured generation and rollout workloads.

## Deliverable

- `projects/serving-systems-lab/reports/serving-systems-comparison.md`

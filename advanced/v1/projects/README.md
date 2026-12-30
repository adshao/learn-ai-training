# Projects

This directory stores portfolio projects and experiment code. The goal is not to "finish resources" but to produce reviewable engineering evidence.

## Recommended Order

1. `karpathy-training-notes`: training notes and modifications for micrograd, makemore, GPT from scratch, nanoGPT, and nanochat.
2. `post-training-mini-lab`: minimal SFT, LoRA, DPO, GRPO, or reward modeling experiment.
3. `llm-eval-lab`: eval runner, graders, LLM judge, failure taxonomy, and regression report.
4. `human-feedback-workflow`: preference data schema, rubrics, review queue, and JSONL export.
5. `serving-systems-lab`: vLLM, LMCache, and SGLang experiments for throughput, latency, KV cache, and long-context workloads.
6. `capstone-eval-feedback-pipeline`: final integrated portfolio project.

## Each Project Should Include

- `README.md`: problem, goal, how to run, and results.
- `docs/design.md`: architecture, data flow, and tradeoffs.
- `reports/`: experiment reports and failure analysis.
- `data/`: sample data or data download instructions.
- `tests/`: minimal validation.
- Clear run commands or reproduction steps.

## Portfolio Acceptance Criteria

- Reproducible, not just screenshots.
- Metrics, not just subjective descriptions.
- Failure examples, not only success cases.
- Data quality discussion.
- System design perspective: versions, cost, latency, concurrency, observability, and regression detection.

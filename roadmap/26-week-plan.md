# 26-Week AI Training Learning Plan

## Goal

Build six months of portfolio evidence for AI Model Training, Post-training, LLM Evals, RL Data, Human Feedback, and Serving Infrastructure.

## Weekly Rhythm

- 8-12h: code, experiments, and source-code reading.
- 4-6h: videos, papers, and official documentation.
- 3-5h: experiment reports, failure analysis, and architecture notes.
- 2-4h: portfolio packaging, resume work, and interview preparation.

Each week should produce:

- One study note or paper note.
- One experiment, source-code modification, benchmark, or design document.
- One weekly review.
- One git commit.

## Pacing

The default rhythm assumes 17-27 hours per week. If you have less time, stretch the calendar instead of skipping artifacts:

- Around 10 hours per week: give each plan week two calendar weeks (a 52-week route). Keep every `Build` and `Write` item; cut optional materials first.
- Around 5 hours per week: keep Phases 1 and 3 at full depth, and take Phases 2, 4, and 5 at reading-plus-design depth using the downgrade paths in `materials/compute.md`.
- If a week ends unfinished, carry the deliverable into the next week rather than marking it complete. The checklist should reflect artifacts that exist, not time that passed.

Hardware requirements and per-phase fallbacks are documented in [materials/compute.md](../materials/compute.md).

## Phase 1: Karpathy-Style Training Foundations

### Week 1: micrograd and Backprop

- Daily plan: [week-01.md](../weeks/week-01.md)
- Focus: scalar autograd, computation graphs, reverse-mode autodiff.
- Deliverable: `progress/project-notes/micrograd-backprop.md`

### Week 2: makemore and Language Modeling

- Daily plan: [week-02.md](../weeks/week-02.md)
- Focus: character-level LM, n-gram, MLP, embedding, sampling.
- Deliverable: `progress/project-notes/makemore-language-model.md`

### Week 3: GPT From Scratch

- Daily plan: [week-03.md](../weeks/week-03.md)
- Focus: causal self-attention, Transformer block, generation.
- Deliverable: `progress/project-notes/gpt-from-scratch.md`

### Week 4: nanoGPT Code Reading and Modification

- Daily plan: [week-04.md](../weeks/week-04.md)
- Focus: minimal GPT training loop, model internals, optimizer, checkpointing.
- Deliverable: `progress/project-notes/nanogpt-code-reading.md`

### Week 5: nanochat Pipeline I

- Daily plan: [week-05.md](../weeks/week-05.md)
- Focus: tokenizer, pretraining data, base training, evaluation.
- Deliverable: pipeline I sections of `progress/project-notes/nanochat-pipeline.md`, plus one scaling paper note.

### Week 6: nanochat Pipeline II

- Daily plan: [week-06.md](../weeks/week-06.md)
- Focus: SFT, RL, inference, benchmark, scaling notes.
- Deliverable: completed `progress/project-notes/nanochat-pipeline.md` and `docs/career/training-foundations-summary.md`

## Phase 2: Post-training and Hugging Face Tooling

### Week 7: HF Transformers, Datasets, Tokenizers

- Daily plan: [week-07.md](../weeks/week-07.md)
- Focus: model loading, tokenizer behavior, dataset processing.
- Deliverable: `projects/post-training-mini-lab/reports/hf-stack.md`

### Week 8: SFT and LoRA

- Daily plan: [week-08.md](../weeks/week-08.md)
- Focus: supervised fine-tuning, PEFT, experiment tracking.
- Deliverable: `projects/post-training-mini-lab/reports/sft-lora.md`

### Week 9: Preference Data and DPO

- Daily plan: [week-09.md](../weeks/week-09.md)
- Focus: chosen/rejected pairs, DPO, reward-model intuition.
- Deliverable: `projects/post-training-mini-lab/reports/dpo.md`

### Week 10: RLHF, GRPO, Reward Hacking

- Daily plan: [week-10.md](../weeks/week-10.md)
- Focus: PPO/GRPO boundaries, reward hacking, data quality.
- Deliverable: `docs/career/post-training-concepts.md`

## Phase 3: Evals, Graders, Human Feedback

### Week 11: Eval Design and Rubrics

- Daily plan: [week-11.md](../weeks/week-11.md)
- Focus: task sets, rubrics, metrics, model behavior taxonomy.
- Deliverable: `projects/llm-eval-lab/docs/eval-design.md`

### Week 12: Eval Harness

- Daily plan: [week-12.md](../weeks/week-12.md)
- Focus: runner, result schema, deterministic graders, reports.
- Deliverable: `projects/llm-eval-lab/reports/eval-v1.md`

### Week 13: LLM-as-Judge and Grader Quality

- Daily plan: [week-13.md](../weeks/week-13.md)
- Focus: judge variance, bias, adversarial grader tests.
- Deliverable: `projects/llm-eval-lab/reports/grader-quality.md`

### Week 14: Human Feedback Workflow

- Daily plan: [week-14.md](../weeks/week-14.md)
- Focus: preference data schema, review workflow, export format.
- Deliverable: `projects/human-feedback-workflow/docs/preference-schema.md`

### Week 15: Agent Environments

- Daily plan: [week-15.md](../weeks/week-15.md)
- Focus: setup/run/grade lifecycle, task validators, SWE-bench/MLE-bench study.
- Deliverable: `projects/agent-environment-grader-suite/docs/task-schema.md`

## Phase 4: Serving Systems and Production Infrastructure

### Week 16: vLLM and PagedAttention

- Daily plan: [week-16.md](../weeks/week-16.md)
- Focus: KV cache, scheduler, batching, PagedAttention paper.
- Deliverable: `projects/serving-systems-lab/reports/vllm-notes.md`

### Week 17: vLLM Serving Benchmark

- Daily plan: [week-17.md](../weeks/week-17.md)
- Focus: OpenAI-compatible serving, latency, throughput, prefix caching.
- Deliverable: `projects/serving-systems-lab/reports/vllm-benchmark.md`

### Week 18: LMCache

- Daily plan: [week-18.md](../weeks/week-18.md)
- Focus: KV reuse, offload, long-context, multi-turn/RAG workloads.
- Deliverable: `projects/serving-systems-lab/reports/lmcache.md`

### Week 19: SGLang

- Daily plan: [week-19.md](../weeks/week-19.md)
- Focus: structured generation, serving runtime, RL rollout comparison.
- Deliverable: `projects/serving-systems-lab/reports/sglang.md`

### Week 20: Production System Design

- Daily plan: [week-20.md](../weeks/week-20.md)
- Focus: training/eval/serving infrastructure architecture.
- Deliverable: `docs/career/system-design-eval-feedback-serving.md`

## Phase 5: Capstone and Job Search

### Week 21: Capstone Scope

- Daily plan: [week-21.md](../weeks/week-21.md)
- Focus: project brief, success criteria, risk management.
- Deliverable: `projects/capstone-eval-feedback-pipeline/docs/brief.md`

### Week 22: Capstone Core Pipeline

- Daily plan: [week-22.md](../weeks/week-22.md)
- Focus: tasks, model calls, eval runner, data persistence.
- Deliverable: `projects/capstone-eval-feedback-pipeline/reports/pipeline-v1.md`

### Week 23: Capstone Feedback and Failure Analysis

- Daily plan: [week-23.md](../weeks/week-23.md)
- Focus: human feedback, grader QA, model behavior report.
- Deliverable: `projects/capstone-eval-feedback-pipeline/reports/failure-analysis.md`

### Week 24: Capstone Serving and Benchmark

- Daily plan: [week-24.md](../weeks/week-24.md)
- Focus: serving benchmark, cost/latency analysis, reproducibility.
- Deliverable: `projects/capstone-eval-feedback-pipeline/reports/serving-benchmark.md`

### Week 25: Portfolio and Interview Prep

- Daily plan: [week-25.md](../weeks/week-25.md)
- Focus: README, resume, system design, mock interviews.
- Deliverable: `docs/career/interview-bank.md`

### Week 26: Applications and Feedback Loop

- Daily plan: [week-26.md](../weeks/week-26.md)
- Focus: targeted applications, feedback, iteration.
- Deliverable: `docs/career/application-tracker.md`

# Compute and Hardware

Last verified: 2026-07.

This roadmap can be followed on a laptop, but some weeks benefit from a GPU. This file states what each phase actually needs, so hardware never becomes a silent blocker.

## Ground Rules

- Never block a week on hardware. Every training task has a downgrade path: read the code, run a tiny-scale version, and write the full-scale experiment plan you would run with more compute.
- A written, reproducible experiment plan with honest hardware limits is a valid artifact. Several weeks (for example nanochat benchmarks) expect exactly this.
- Prefer the smallest experiment that still teaches the mechanism. Loss going down on a tiny model teaches the same loop as a large run.

## Hardware Tiers

### Tier 1: CPU or Apple Silicon laptop only

- Covers: Weeks 1-7, 11-15, 20-26 fully; Weeks 5-6, 8-10, 16-19 at reading and tiny-scale depth.
- micrograd, makemore, and GPT-from-scratch train in minutes on CPU/MPS.
- nanoGPT and nanochat: read the code, run the smallest character-level or tiny config, record where hardware limits appear.
- Post-training: run SFT/LoRA/DPO on a sub-1B model with a few hundred samples, or write the experiment plan.
- Serving: read vLLM/SGLang source and docs, study benchmark reports, design the benchmark you would run.

### Tier 2: One consumer GPU (8-24 GB VRAM)

- Adds: real LoRA/QLoRA fine-tuning of 1-8B models (Weeks 8-10), small DPO runs, local vLLM serving and benchmarking of small models (Weeks 16-19).
- QLoRA on a 7-8B model fits in roughly 12-16 GB VRAM with 4-bit quantization.

### Tier 3: Rented cloud GPU

- Adds: nanochat tiny speedruns, multi-hour pretraining experiments, serving benchmarks on larger models.
- Rent by the hour for specific experiments instead of keeping an instance running.

## Rental Options

- Google Colab: https://colab.research.google.com/
  - Use for: free or cheap single-GPU notebooks for Weeks 8-10 fine-tuning experiments.
- Kaggle Notebooks: https://www.kaggle.com/code
  - Use for: free weekly GPU quota for small fine-tuning and eval runs.
- RunPod: https://www.runpod.io/
  - Use for: hourly rental of consumer and datacenter GPUs with SSH access, good for vLLM/SGLang benchmarks.
- Lambda Cloud: https://lambda.ai/
  - Use for: hourly A100/H100 instances for nanochat-scale training experiments.
- Vast.ai: https://vast.ai/
  - Use for: cheapest spot-market GPUs when reliability matters less than cost.

## Cost Expectations

- Weeks 1-7: zero required spend.
- Weeks 8-10: free tiers are usually enough; a paid single-GPU tier costs roughly 10-50 USD for the whole phase.
- Weeks 16-19: a few hours of hourly rental per benchmark, typically under 50 USD total if runs are planned before launching instances.
- nanochat full speedrun (optional, not required by this roadmap): multi-hundred USD on 8x H100; do the tiny-scale version instead unless you specifically want the full run.

## Per-Phase Downgrade Summary

| Phase | Ideal | Minimum viable |
| --- | --- | --- |
| 1 (Weeks 1-6) | Any laptop | Any laptop |
| 2 (Weeks 7-10) | One GPU or Colab | Laptop: sub-1B models, tiny datasets, written full-scale plan |
| 3 (Weeks 11-15) | API budget for model calls | Small API budget or local small models via Ollama |
| 4 (Weeks 16-19) | One GPU for local serving | Laptop: source reading, published benchmarks, benchmark design doc |
| 5 (Weeks 20-26) | Whatever the capstone needs | Reuse Phase 2-4 fallbacks |

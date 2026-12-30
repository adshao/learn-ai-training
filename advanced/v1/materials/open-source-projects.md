# Open Source Projects

Last verified: 2026-07.

## Karpathy Training Projects

### micrograd

- Link: https://github.com/karpathy/micrograd
- Category: training fundamentals
- Use for: backpropagation, autograd, and a minimal neural network library.
- Study depth: read the source, rewrite the core, add tests, and write a one-page explanation of backpropagation.
- Week: 1

### makemore

- Link: https://github.com/karpathy/makemore
- Category: language modeling fundamentals
- Use for: character-level language models, embeddings, MLPs, batchnorm, and training stability.
- Study depth: run the notebook or scripts, modify the model, and record loss plus sample quality.
- Week: 2

### nanoGPT

- Link: https://github.com/karpathy/nanoGPT
- Category: compact GPT training
- Use for: reading a minimal GPT training loop, model definition, optimizer, checkpointing, and sampling.
- Study depth: focus on `model.py` and `train.py`, then make one small modification.
- Week: 4
- Note: excellent as a training-code reading entry point, but `nanochat` should be the longer-term main project.

### nanochat

- Link: https://github.com/karpathy/nanochat
- Category: full LLM training pipeline
- Use for: tokenization, pretraining, SFT, RL, eval, and inference as a complete pipeline.
- Study depth: read the pipeline, run CPU/MPS or tiny experiments, and write a system design note.
- Weeks: 5-6

## Post-training Projects

### TRL

- Link: https://huggingface.co/docs/trl/index
- Repo: https://github.com/huggingface/trl
- Category: post-training
- Use for: SFT, reward modeling, DPO, GRPO, PPO, and related trainers.
- Weeks: 8-10

### PEFT

- Link: https://huggingface.co/docs/peft/index
- Category: parameter-efficient fine-tuning
- Use for: LoRA and QLoRA experiments under hardware constraints.
- Weeks: 8-9

## Evals and Agent Benchmarks

### OpenAI Evals

- Link: https://github.com/openai/evals
- Category: eval harness
- Use for: eval registries, graders, and model-graded eval design patterns.
- Weeks: 11-13

### SWE-bench

- Link: https://github.com/SWE-bench/SWE-bench
- Category: coding agent benchmark
- Use for: agent tasks, patch validation, and real-repository issue evaluation.
- Weeks: 15, 21-23

### MLE-bench

- Link: https://github.com/openai/mle-bench
- Category: ML engineering benchmark
- Use for: machine-learning engineering task environment design.
- Weeks: 15, 21-23

## Serving Systems

### vLLM

- Link: https://github.com/vllm-project/vllm
- Docs: https://docs.vllm.ai/
- Category: inference serving
- Use for: PagedAttention, continuous batching, prefix caching, and OpenAI-compatible serving.
- Weeks: 16-17

### LMCache

- Link: https://github.com/LMCache/LMCache
- Docs: https://docs.lmcache.ai/
- Category: KV cache and long-context serving
- Use for: KV cache reuse/offload, long-context workloads, multi-turn conversations, RAG, and agent serving optimization.
- Week: 18

### SGLang

- Link: https://github.com/sgl-project/sglang
- Docs: https://docs.sglang.ai/
- Category: serving and structured generation
- Use for: structured generation, agent serving, and RL rollout backend comparisons.
- Week: 19

## Contribution Strategy

The first goal is not to submit a PR immediately. Build visible source-reading and experiment evidence first:

1. Read core files and draw the data flow.
2. Run a minimal experiment.
3. Modify a small parameter or module.
4. Write a regression or benchmark report.
5. Then look for documentation, test, or small bugfix contribution opportunities.

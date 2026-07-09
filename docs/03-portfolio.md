# Portfolio Plan

The portfolio goal is to show that the learner can transfer existing programming and software engineering skill into AI training, post-training, evals, human data, and serving infrastructure.

## Project 1: Karpathy Training Notes

- Path: [../projects/karpathy-training-notes/](../projects/karpathy-training-notes/)
- Purpose: show understanding of the training process, not just API use.
- Scope: micrograd, makemore, GPT from scratch, nanoGPT, and nanochat.
- Evidence: source-code notes, training-loop diagrams, loss records, failed configurations, and code modifications.

## Project 2: Post-training Mini Lab

- Path: [../projects/post-training-mini-lab/](../projects/post-training-mini-lab/)
- Purpose: show practical understanding of SFT, LoRA, preference data, and DPO or GRPO boundaries.
- Scope: small dataset, SFT or LoRA, chosen/rejected pairs, DPO run or experiment design.
- Evidence: training report, data schema, quality risks, and base/SFT/DPO output comparison.

## Project 3: LLM Eval Lab

- Path: [../projects/llm-eval-lab/](../projects/llm-eval-lab/)
- Purpose: the most important career-transition project. It shows the learner can define, run, and analyze model-behavior evaluations.
- Scope: eval samples, runner, deterministic grader, LLM judge, failure taxonomy, and Markdown report.
- Evidence: pass rate, win rate, cost, latency, judge disagreement, and failure examples.

## Project 4: Human Feedback Workflow

- Path: [../projects/human-feedback-workflow/](../projects/human-feedback-workflow/)
- Purpose: show the ability to design human data workflows, not just call models.
- Scope: preference schema, rubrics, review workflow, QA states, and JSONL export.
- Evidence: data examples, review-state diagram, and annotation-quality risk analysis.

## Project 5: Agent Environment Grader Suite

- Path: [../projects/agent-environment-grader-suite/](../projects/agent-environment-grader-suite/)
- Purpose: align with RL Data and Frontier Evals and Environments work.
- Scope: setup/run/grade/cleanup lifecycle, deterministic validators, semantic graders, and adversarial cases.
- Evidence: task schema, grader tests, and reward-hacking report.

## Project 6: Serving Systems Lab

- Path: [../projects/serving-systems-lab/](../projects/serving-systems-lab/)
- Purpose: show ability to discuss serving tradeoffs with AI infrastructure teams.
- Scope: vLLM, LMCache, SGLang, KV cache, TTFT, TPOT, throughput, and prefix caching.
- Evidence: benchmark plan or report, system comparison, and hardware-limit notes.

## Project 7: Capstone

- Path: [../projects/capstone-eval-feedback-pipeline/](../projects/capstone-eval-feedback-pipeline/)
- Suggested title: Production-grade LLM Eval and Human Feedback Pipeline for Coding Agents.
- Purpose: combine evals, human feedback, graders, and serving benchmarks into one portfolio-ready project.
- Evidence: README, architecture, data schema, eval methodology, failure taxonomy, and serving/cost analysis.

## Resume Bullet Template

- Built an LLM evaluation harness for coding-agent tasks with deterministic graders, LLM-as-judge review, cost/latency tracking, and failure taxonomy for instruction-following, tool-use, factuality, and reward-hacking failures.
- Designed a human feedback workflow that collects rubric-based critiques and pairwise preferences, exports versioned JSONL datasets, and includes reviewer QA states for annotation consistency.
- Analyzed vLLM, LMCache, and SGLang serving tradeoffs across TTFT, TPOT, throughput, KV cache reuse, and long-context workloads.

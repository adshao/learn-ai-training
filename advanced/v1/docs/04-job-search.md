# Job Search Strategy

## Target Role Keywords

Search for these terms:

- LLM Evals
- Model Evaluation
- AI Evaluation Engineer
- Human Data
- RL Data
- Post-Training
- Model Behavior
- AI Trainer
- Data Quality for AI
- Reinforcement Learning Data
- Agent Environments
- Grader / Reward Signals
- Synthetic Data
- AI Safety Evals

## Company Types

Suggested priority:

1. Frontier labs: OpenAI, Anthropic, Google DeepMind, xAI, Meta AI.
2. AI data and eval companies: Scale, Surge, Mercor, Invisible, Handshake, Snorkel.
3. AI safety and eval organizations such as METR.
4. Agent and coding-agent startups.
5. Vertical AI companies that need domain evals or human feedback.

## Translate Existing Experience

Programming and software engineering experience is useful when translated into AI-team language:

- Distributed systems -> scalable eval and training-data pipelines.
- API/application engineering -> model call orchestration and tool-use harnesses.
- Data engineering -> dataset versioning and quality workflows.
- Observability -> experiment tracking and model behavior regression detection.
- Product engineering -> internal tools for researchers, labelers, and vendors.
- Reliability -> reproducible training and eval runs.

## Resume Structure

The first screen should include:

1. One-line positioning: Software engineer transitioning into LLM evals, RL data, and post-training infrastructure.
2. Links to the three strongest AI projects.
3. Key skills: Python, PyTorch, LLM APIs, evals, graders, human feedback, data pipelines, TypeScript, FastAPI, Docker.
4. Existing engineering experience reframed as infra, reliability, data, or platform outcomes.

Do not write the resume as "learning AI." Write it as "built smaller versions of systems used in AI training work."

## Interview Preparation

### Python Live Coding

- JSON/CSV data processing.
- Async API calls.
- Retry, backoff, and rate limiting.
- Top-k, aggregation, and sampling.
- Small evaluator or grader functions.

### ML Basics

- Train/validation/test split.
- Overfitting and regularization.
- Precision, recall, and F1.
- Calibration.
- Cross entropy.
- Embeddings and attention.
- Conceptual boundaries between RLHF, DPO, and reward models.

### Evals System Design

Practice questions:

- Design a system for evaluating a coding agent.
- Design a platform for collecting human preference data.
- Design a grader pipeline that can detect reward hacking.
- How would you make evals repeatable, scalable, and auditable?
- How would you handle LLM-as-judge bias and variance?

### Behavioral Interviews

Prepare five stories:

- Defining metrics from ambiguous requirements.
- Finding a system quality problem and adding observability.
- Building internal tools that improved team speed.
- Handling cross-team data or platform dependencies.
- Making reversible decisions with incomplete information.

## Weekly Application Flow

Starting around Week 20:

1. Find 30-50 roles each week.
2. Tag each role by track: evals, RL data, post-training, human data, or trainer.
3. Rewrite three bullets for the role.
4. Record application status.
5. Update the interview question bank and portfolio after each interview.

Maintain [career/application-tracker.md](career/application-tracker.md) to stay consistent with the Markdown tracking style. Suggested fields:

- date
- company
- role
- url
- track
- status
- next action
- notes

## Thirty-Second Introduction

Template:

> I am a software engineer with experience building reliable data-heavy systems. Over the last six months I have focused on LLM evals, human feedback workflows, and post-training data infrastructure. I built an eval harness with deterministic and LLM-based graders, a human preference collection workflow, and sandboxed agent tasks with reward-hacking tests. I am looking for roles where I can help AI teams turn noisy model behavior problems into measurable evals, high-quality training data, and production-grade feedback loops.

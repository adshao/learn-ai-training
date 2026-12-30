> Historical V1 curriculum. Use the [V2 course](../../README.md) for current lessons and tutoring. Keep all study records in a separate private lab.


# Learn AI Training

This is a six-month AI learning roadmap for people with programming foundations. The goal is to use open-source projects, papers, labs, and portfolio artifacts to build practical capability in AI Model Training, Post-training, LLM Evals, RL Data, and Human Feedback.

The repository is text-first: no backend service, no local web app, no script-generated tracker, no JSON progress store, and no localStorage. Plans, materials, daily tasks, paper notes, project notes, and progress are maintained as Markdown files and versioned with git.

## Audience

This roadmap is for people who can already program, including:

- Software engineers, frontend engineers, backend engineers, and full-stack engineers.
- Data engineers, platform engineers, DevOps engineers, and SREs.
- Researchers, product builders, or technical learners who can write code and want a structured path into AI training, evals, and post-training.

Deep learning research experience is not required, but readers should be willing to read source code, run experiments, and write technical reports.

## Learning Path

The route starts with Karpathy-style training projects, then moves into post-training, evals, human feedback, serving systems, and portfolio work.

1. `micrograd`: backpropagation and autograd.
2. `makemore`: character-level language modeling, embeddings, MLPs, and batchnorm.
3. GPT from scratch: attention, Transformers, and next-token prediction.
4. `nanoGPT`: compact GPT training code reading and modification.
5. `nanochat`: tokenization, pretraining, SFT, RL, eval, and inference as a full pipeline.
6. TRL, DPO, and GRPO: post-training experiments.
7. LLM evals, graders, and human feedback: model behavior and training-data workflows.
8. vLLM, LMCache, and SGLang: inference serving, KV cache, and serving infrastructure.
9. Capstone: a portfolio-ready eval, feedback, and serving project.

## Repository Map

- [roadmap/](roadmap/): six-month roadmap, phases, and weekly outcomes.
- [weeks/](weeks/): 26 weekly plans, each with five study days.
- [materials/](materials/): categorized resources for courses, videos, open-source projects, official docs, papers, datasets, and tools.
- [materials/papers/](materials/papers/): paper library for future expansion.
- [labs/](labs/): project-style labs from micrograd through serving benchmarks.
- [projects/](projects/): portfolio project specifications.
- [progress/](progress/): checklists, learning logs, weekly reviews, paper notes, and project notes.
- [templates/](templates/): reusable Markdown note templates.
- [docs/](docs/): portfolio, career, and public-maintenance documents.
- [AGENTS.md](../../AGENTS.md): instructions for using Codex or another AI agent as the learning interface.
- [CONTRIBUTING.md](../../CONTRIBUTING.md): contribution rules.
- [LICENSE](../../LICENSE): MIT license for the roadmap and repository materials.
- [docs/publication-checklist.md](docs/publication-checklist.md): checklist before publishing the repository.

## Learner Workspaces

Files under `progress/` and `docs/career/` are learner-owned workspaces. They intentionally start as lightweight templates or blank logs so each learner can persist study plans, notes, artifacts, and career materials in a fork or private copy.

If a fork is public, review these workspace files before pushing personal notes, application details, or private progress.

## Getting Your Own Copy

Prefer GitHub's "Use this template" over a fork. Once you start writing into `progress/` and `docs/career/`, a fork can no longer merge upstream cleanly: the upstream versions of those files are blank templates, so every curriculum update conflicts with your notes.

- Template copy (recommended): your history starts clean, your notes never conflict, and the copy can be private.
- To pull later curriculum updates into a template copy, fetch the upstream repository and check out only the curriculum directories, which learners are not expected to edit: `git fetch upstream && git checkout upstream/main -- roadmap weeks materials labs templates`.
- If you do fork, keep personal writing strictly inside `progress/` and `docs/career/`, and expect to resolve conflicts there when merging upstream.

## AI Agent Workflow

This repository is designed to work well with Codex or another AI coding agent. The agent acts as the interactive layer, while the repository remains the durable text store.

Typical agent-assisted tasks:

- Find the next incomplete day in `progress/checklist.md`.
- Read the relevant `weeks/week-NN.md` file.
- Prepare the day's materials and study plan.
- Save the prepared daily study package under `progress/daily-plans/`.
- Explain papers and official docs.
- Help write experiment code.
- Save paper notes, project notes, and weekly reviews.
- Update the learning log and checklist after real progress is made.

Agent behavior is specified in [AGENTS.md](../../AGENTS.md).

## Copyable Agent Prompts

Use prompts like these when opening the repository with Codex or another AI agent:

- "Prepare today's study package and save it under `progress/daily-plans/`."
- "Find my next incomplete day, summarize the plan, and tell me what artifact I should create."
- "Explain this paper using `templates/paper-note.md`, then save the note in `progress/paper-notes/`."
- "Help me run this lab and record commands, results, and failures in `progress/project-notes/`."
- "Review my notes for this week and create `progress/weekly-reviews/week-NN.md`."
- "Update `progress/checklist.md` and `progress/learning-log.md` after this completed session."
- "Turn this project note into a portfolio-ready README section."
- "Audit this repository for stale links, missing artifacts, and unclear learning steps."

## Daily Workflow

1. Open [weeks/README.md](weeks/README.md) and select the current week.
2. Follow the daily `Materials`, `Build`, `Write`, and `Check` items.
3. Mark the day complete in [progress/checklist.md](progress/checklist.md).
4. Record hours, artifacts, notes, and next steps in [progress/learning-log.md](progress/learning-log.md).
5. If using an agent, save the prepared study package in [progress/daily-plans/](progress/daily-plans/).
6. When reading a paper, create a note in [progress/paper-notes/](progress/paper-notes/).
7. At the end of each week, copy [templates/weekly-review.md](templates/weekly-review.md) into `progress/weekly-reviews/week-NN.md`.
8. Save progress with git.

```bash
git status --short
git add README.md AGENTS.md LICENSE roadmap weeks materials labs projects progress templates docs
git commit -m "week 01 day 1"
```

## Resource Categories

Resources are organized by learning use, not as a flat link dump:

- `courses-and-videos`: structured courses and teaching videos.
- `open-source-projects`: source code to read, run, modify, or contribute to.
- `papers`: papers that should become durable understanding.
- `official-docs`: official documentation for tools, frameworks, and platforms.
- `datasets-and-benchmarks`: datasets and evaluation benchmarks.
- `tools`: training, eval, serving, and observability tools.
- `compute`: hardware tiers, GPU rental options, costs, and per-phase downgrade paths.
- `career`: role keywords, interview topics, and portfolio positioning.

Add new papers under [materials/papers/](materials/papers/) first, then reference them from the relevant week. Do not turn the README into a paper dump.

## Git Tracking

Check current changes:

```bash
git status --short
```

Save a learning snapshot:

```bash
git add README.md AGENTS.md LICENSE roadmap weeks materials labs projects progress templates docs
git commit -m "week 03 attention lab"
```

Suggested commit rhythm:

- One commit after finishing a daily task.
- One commit after each weekly review.
- One commit after each important paper note.
- One commit after each lab or portfolio milestone.

## Public Project Principles

- Keep it text-first: Markdown, links, checklists, notes, and diagrams.
- Avoid personal assumptions: no specific career history, location, employer, age, or private goals.
- Prefer official sources, original papers, and primary repositories.
- Every resource should have a `Use for` line.
- Every week should produce an artifact, not just passive reading.
- Do not add a backend, database, local server, or generated tracker unless the project explicitly changes scope.

## Expected Evidence After Six Months

- Training notes from micrograd through nanochat.
- A runnable post-training or preference-optimization mini experiment.
- An LLM eval harness with deterministic graders, an LLM judge, and a failure taxonomy.
- A human feedback or preference-data workflow.
- A vLLM, LMCache, and SGLang serving-systems comparison.
- A capstone README explaining the problem, architecture, data, eval methodology, failure analysis, and reproduction steps.
- A resume and interview bank for AI training, evals, or post-training roles.

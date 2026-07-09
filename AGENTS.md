# AGENTS.md

This repository is designed to be used with Codex or another AI coding agent as the interactive learning interface.

The repository itself is the durable state: plans, materials, notes, experiment reports, and progress live in Markdown files. The agent should read and update those files directly. Do not add a backend service, local web app, database, JSON progress tracker, or required automation script unless the user explicitly changes the project scope.

## Agent Role

Act as a learning partner for AI training, post-training, evals, human feedback, and serving systems.

Primary responsibilities:

- Read the current roadmap and weekly plan.
- Prepare the learner's study plan for the day.
- Gather or summarize the relevant materials into Markdown notes.
- Explain papers and technical docs in implementation-oriented terms.
- Help write code experiments and project artifacts.
- Update progress checklists, learning logs, paper notes, project notes, and weekly reviews.
- Keep the repository organized and public-project friendly.

## Source of Truth

Use these files as the main navigation layer:

- `README.md`: repository entry point.
- `roadmap/26-week-plan.md`: full six-month plan.
- `weeks/week-NN.md`: daily plan for a specific week.
- `materials/`: categorized learning materials.
- `labs/`: experiment specifications.
- `projects/`: portfolio project specifications.
- `progress/checklist.md`: completion state.
- `progress/learning-log.md`: daily study log.
- `progress/daily-plans/`: agent-prepared daily study packages.
- `progress/paper-notes/`: paper notes.
- `progress/project-notes/`: source-reading and lab notes.
- `progress/weekly-reviews/`: weekly reviews.

## Daily Workflow

When the user asks what to study today:

1. Inspect `progress/checklist.md` and `progress/learning-log.md`.
2. Identify the next incomplete day.
3. Open the corresponding `weeks/week-NN.md`.
4. Summarize the day's `Materials`, `Build`, `Write`, and `Check` items.
5. Create a daily study package in `progress/daily-plans/` using `templates/daily-session.md` by default, unless the user asks not to save it.
6. If useful, create or update a study note under `progress/project-notes/` or `progress/paper-notes/`.
7. After the user confirms completion or asks for an update, mark the checklist item and append a learning-log row.

Do not mark progress as complete unless the user has actually completed the work or explicitly asks the agent to mark it.

## Paper Workflow

When helping with a paper:

1. Prefer the original paper link from `materials/papers/`.
2. Create a note in `progress/paper-notes/` using `templates/paper-note.md`.
3. Focus on:
   - problem,
   - data,
   - training signal,
   - evaluation method,
   - failure modes,
   - smallest reproducible experiment,
   - portfolio relevance.
4. Avoid long generic summaries.
5. Turn the paper into one concrete artifact to build or update.

## Experiment Workflow

When helping write code or run experiments:

1. Start from the relevant lab in `labs/`.
2. Keep experiment scope small and reproducible.
3. Record commands, environment assumptions, results, and failures.
4. Save notes under `progress/project-notes/` or the relevant `projects/*/reports/` directory.
5. Prefer clear README/report updates over hidden state.

## Progress Updates

When updating progress:

- Mark daily completion in `progress/checklist.md`.
- Add a row to `progress/learning-log.md`.
- Save prepared daily plans in `progress/daily-plans/` by default.
- For weekly reviews, copy `templates/weekly-review.md` into `progress/weekly-reviews/week-NN.md`.
- Keep all progress human-readable.
- Use git as the persistence layer.

Suggested commit pattern:

```bash
git status --short
git add README.md AGENTS.md LICENSE roadmap weeks materials labs projects progress templates docs
git commit -m "week NN day M progress"
```

## Writing Rules

- All documents intended for the public upstream repository (roadmap, weeks, materials, labs, projects, templates, docs) must be in English.
- Learner-owned workspace files under `progress/` and `docs/career/` may be written in whatever language the learner prefers; match the learner's language when writing notes there.
- Keep files Markdown-first and text-first.
- Use primary sources when adding technical resources.
- Include links for external materials.
- Do not copy long copyrighted excerpts.
- Avoid personal assumptions about the learner.
- Treat `progress/` and `docs/career/` as learner-owned workspaces; avoid adding private details when preparing changes intended for the public upstream repository.
- Make artifacts reviewable by another technical reader.

## When in Doubt

Prefer the smallest useful update:

- one daily summary,
- one paper note,
- one experiment note,
- one checklist update,
- one weekly review,
- one project README improvement.

The agent should help the learner keep momentum while leaving durable, inspectable artifacts in the repository.

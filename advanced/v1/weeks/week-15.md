# Week 15: Agent Environments

## Outcome

Design executable agent tasks and a grader lifecycle aligned with frontier evals and RL data work.

## Day 1

- Materials: SWE-bench paper and repository.
- Build: draw the issue -> patch -> test -> grade flow.
- Write: `progress/paper-notes/swe-bench.md`.
- Check: explain why real-repository tasks are hard.

## Day 2

- Materials: MLE-bench paper and repository.
- Build: draw the ML engineering task lifecycle.
- Write: `progress/paper-notes/mle-bench.md`.
- Check: explain how benchmark environments differ from ordinary unit tests.

## Day 3

- Materials: OSWorld and AgentBench overview.
- Build: design a custom task schema.
- Write: `projects/agent-environment-grader-suite/docs/task-schema.md`.
- Check: the schema includes setup, permissions, success criteria, and cleanup.

## Day 4

- Materials: grader examples.
- Build: write 5 small filesystem or coding-agent tasks.
- Write: deterministic validators.
- Check: every task can be checked automatically.

## Day 5

- Materials: reward hacking notes.
- Build: design adversarial outputs for 2 tasks.
- Write: `projects/agent-environment-grader-suite/reports/grader-quality.md` and `progress/weekly-reviews/week-15.md`.
- Check: explain the relationship between environments and reward signals.

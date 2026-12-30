# Week 11: Eval Design and Rubrics

## Outcome

Start building the LLM eval lab by defining tasks, rubrics, metrics, and a failure taxonomy.

## Day 1

- Materials: HELM paper or site.
- Build: choose 3 eval task categories such as coding, reasoning, tool-use, or domain QA.
- Write: record task-selection rationale.
- Check: each task category must have observable success criteria.

## Day 2

- Materials: OpenAI Evals repository structure.
- Build: define an eval sample schema.
- Write: draft `projects/llm-eval-lab/docs/eval-design.md`.
- Check: the schema must include input, expected behavior, grader hint, and metadata.

## Day 3

- Materials: Model Cards and Data Statements.
- Build: write 30-50 eval samples.
- Write: record data sources and contamination risks.
- Check: the sample set must not be only easy cases.

## Day 4

- Materials: rubric design references.
- Build: write rubrics for each task category.
- Write: record ambiguity and revision rules.
- Check: two reviewers should be able to score with rough agreement.

## Day 5

- Materials: Week 11 notes.
- Build: create the first failure taxonomy.
- Write: `progress/weekly-reviews/week-11.md`.
- Check: evals must be repeatable measurement, not just asking a model a few questions.

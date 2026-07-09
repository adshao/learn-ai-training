# Week 13: LLM-as-Judge and Grader Quality

## Outcome

Understand LLM-as-judge bias, variance, and adversarial risk. Build a grader quality report.

## Day 1

- Materials: LLM-as-judge examples and eval docs.
- Build: add a judge grader for one task category.
- Write: judge instruction, rubric, and output schema.
- Check: judge output must be structured and parseable.

## Day 2

- Materials: judge bias and variance discussions.
- Build: repeat judge calls or compare judge models on the same samples.
- Write: disagreement report.
- Check: record inconsistent examples, not only averages.

## Day 3

- Materials: reward hacking examples.
- Build: create 10 adversarial answers.
- Write: identify which answers fooled the grader.
- Check: grader quality must be tested with attack cases.

## Day 4

- Materials: failure taxonomy.
- Build: update the taxonomy and grader layers.
- Write: boundaries between deterministic, semantic, and human review checks.
- Check: explain which tasks are not suitable for LLM judges.

## Day 5

- Materials: Week 13 notes.
- Build: finish the grader quality report.
- Write: `projects/llm-eval-lab/reports/grader-quality.md` and `progress/weekly-reviews/week-13.md`.
- Check: explain judge risk in interview style.

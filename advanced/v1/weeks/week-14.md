# Week 14: Human Feedback Workflow

## Outcome

Design preference data and reviewer workflow. Understand human data infrastructure as an engineering problem.

## Day 1

- Materials: HH-RLHF dataset; OpenAssistant dataset.
- Build: compare the schemas of the two datasets.
- Write: record input, response, preference, and review metadata.
- Check: explain why reviewer identity and task status matter.

## Day 2

- Materials: InstructGPT data collection section.
- Build: design a preference schema.
- Write: `projects/human-feedback-workflow/docs/preference-schema.md`.
- Check: the schema can be exported as JSONL.

## Day 3

- Materials: rubric and annotation guideline references.
- Build: write reviewer guidelines for 3 task types.
- Write: record ambiguous cases.
- Check: the guidelines should reduce subjective ambiguity.

## Day 4

- Materials: data quality references.
- Build: design review queue, double review, escalation, and reject reason states.
- Write: review workflow diagram.
- Check: explain how low-quality annotation can harm training.

## Day 5

- Materials: Week 14 notes.
- Build: prepare 30 preference examples.
- Write: `progress/weekly-reviews/week-14.md`.
- Check: explain human feedback as a system, not just manual scoring.

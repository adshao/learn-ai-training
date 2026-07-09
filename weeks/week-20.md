# Week 20: Production System Design

## Outcome

Integrate the first 19 weeks into a system design for training, eval, feedback, and serving infrastructure.

## Day 1

- Materials: all earlier project notes.
- Build: draw the eval pipeline architecture.
- Write: data flow from tasks -> model outputs -> graders -> reports.
- Check: every artifact has a version.

## Day 2

- Materials: human feedback workflow notes.
- Build: draw the reviewer queue and preference export flow.
- Write: review states and quality gates.
- Check: handle low-quality reviewers and ambiguous samples.

## Day 3

- Materials: serving systems notes.
- Build: draw online/offline inference serving architecture.
- Write: latency, cost, and rate-limit plan.
- Check: the system supports both batch eval and interactive review.

## Day 4

- Materials: observability references.
- Build: design run store, artifact store, and dataset registry.
- Write: schema and retention notes.
- Check: answer how to reproduce an eval from two weeks ago.

## Day 5

- Materials: Week 20 notes.
- Build: finish the system design document.
- Write: `docs/career/system-design-eval-feedback-serving.md` and `progress/weekly-reviews/week-20.md`.
- Check: present the design in 30 minutes.

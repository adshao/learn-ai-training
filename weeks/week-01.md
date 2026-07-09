# Week 01: micrograd and Backprop

## Outcome

Understand and explain the core autograd mechanism in micrograd. Produce one backpropagation note.

## Day 1

- Materials: first half of the micrograd video in `materials/courses-and-videos.md`; micrograd entry in `materials/open-source-projects.md`.
- Build: clone or read the micrograd README and locate the core fields of the `Value` class.
- Write: record `data`, `grad`, `_prev`, and `_backward` in `progress/project-notes/micrograd-backprop.md`.
- Check: explain why a computation graph needs to keep parent nodes.

## Day 2

- Materials: micrograd video section on backpropagation.
- Build: manually derive forward and backward values for a small expression.
- Write: draw a Mermaid graph with value and gradient annotations.
- Check: explain how the chain rule flows through the graph.

## Day 3

- Materials: micrograd tests and examples.
- Build: write 5 gradient checks and compare them with PyTorch.
- Write: document one gradient case that is easy to get wrong.
- Check: explain why gradient accumulation is necessary.

## Day 4

- Materials: micrograd demo notebook or example.
- Build: train a small MLP and change hidden size or learning rate.
- Write: record loss changes and one failed configuration.
- Check: explain symptoms of learning rates that are too high or too low.

## Day 5

- Materials: review the week notes.
- Build: update the completion state for `labs/01-micrograd-autograd.md`.
- Write: copy `templates/weekly-review.md` to `progress/weekly-reviews/week-01.md`.
- Check: explain autograd in five minutes to someone with programming foundations.

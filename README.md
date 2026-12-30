# Learn AI Training · V2.0

Build a small language model, inspect how it makes a prediction, then test a claim about it. The course assumes basic programming. You can start with Python loops and a pencil.

**[Open the 26-week plan](roadmap/26-week-plan.md)** · [Placement](placement.md) · [First lesson](weeks/week-01.md) · [Optional advanced routes](advanced/README.md)

## Start a session

1. Keep this checkout as a course library. Create a separate private folder such as a sibling `ai-lab/`. Copy [the blank record](progress/PROGRESS.md) there as `PROGRESS.md` and enter the course path and commit. Keep work and data private.
2. Open the lab in your assistant. Give it access to read this checkout. For automatic startup, copy [the tutor instructions](AGENTS.md) into the lab as `AGENTS.md` for Codex or `CLAUDE.md` for Claude Code. You can also read the lessons without an assistant.
3. Say “开始今天的学习” or “Start today's lesson”. On a fresh record the tutor begins with one placement question. To start directly, request Week 01.
4. Use [the lab guide](materials/guide.md) for tools, datasets and baselines. Record comparisons with the [experiment template](templates/experiment.md).

## What you will be able to show

| Units | Evidence |
| --- | --- |
| 01–05 | A matrix calculation, a loss derivation and two independent checks of backpropagation |
| 06–10 | A trained nonlinear classifier and character predictors compared on held-out strings |
| 11–15 | A causal decoder with prefix tests, resumable training and measured sampling behavior |
| 16–18 | Isolated architecture changes and a cache checked against full decoding |
| 19–21 | A prediction traced from readout to ablation and controlled activation replacement |
| 22–24 | Supervised, low-rank and preference updates audited on synthetic tasks |
| 25–26 | An independently reproducible claim with uncertainty and a counterexample or limitation |

A week contains five sessions. Split sessions freely. If the Transformer units take eight weeks, keep working until you can explain, implement, test and defend the result. A failed hypothesis can pass. A passing test without an explanation needs another session.

## Returning from V1

The original course is preserved at Git tag `v1.0`. Its [reading lists and projects](advanced/v1/README.md) use the old week numbers. Match previous work by demonstrated skill using placement. Keep existing personal notes in a separate backup before switching versions. Never overwrite old progress with a blank template.

[Contributing](CONTRIBUTING.md) · [MIT license](LICENSE)

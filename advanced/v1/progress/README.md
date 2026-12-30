# Progress

This directory tracks learning progress with Markdown. Progress is persisted through plain files and git, not scripts, backend services, web apps, JSON trackers, or localStorage.

## Files

- [checklist.md](checklist.md): daily completion status for all 26 weeks.
- [learning-log.md](learning-log.md): daily hours, artifacts, notes, and next steps.
- [daily-plans/](daily-plans/): AI-agent prepared daily study packages.
- [weekly-reviews/](weekly-reviews/): weekly reviews.
- [paper-notes/](paper-notes/): paper notes.
- [project-notes/](project-notes/): open-source project and portfolio project notes.
- [glossary.md](glossary.md): glossary.

## Daily Recording Flow

1. Mark the current day in `checklist.md`.
2. Add one row to `learning-log.md`.
3. If an AI agent prepared the study session, save it under `daily-plans/`.
4. If a paper was read, copy `../templates/paper-note.md` into `paper-notes/`.
5. If an experiment was completed, copy `../templates/lab-note.md` into `project-notes/`.
6. Commit the learning snapshot.

```bash
git status --short
git add progress weeks projects docs
git commit -m "week NN day M"
```

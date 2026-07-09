# Publication Checklist

Current status: ready for public beta.

Re-run this checklist before each public release or major documentation update.

## Content

- [x] README explains the audience and scope without personal context.
- [x] Weekly plans are complete for all 26 weeks.
- [x] Materials are categorized instead of dumped into one list.
- [x] Papers are grouped under `materials/papers/`.
- [x] Every core resource has a `Use for` note.
- [x] Progress tracking uses Markdown checkboxes and git.
- [x] No backend service, local server, database, generated tracker, or required script exists.

## Legal and Attribution

- [x] MIT license is present in `LICENSE`.
- [x] Original courses, repos, papers, and docs are attributed with links.
- [x] No long copyrighted excerpts are included.
- [x] Summaries are original and concise.

## Contribution Hygiene

- [x] `CONTRIBUTING.md` is current.
- [x] Resource rules are documented for future materials.
- [x] Paper categories are documented under `materials/papers/`.
- [x] Public wording avoids personal assumptions.

## Repository Hygiene

- [x] `git status --short` is clean at review time.
- [x] No tracked `.js`, `.py`, `.json`, `.html`, `.css`, or service files remain.
- [x] Markdown links for top-level navigation work.
- [x] Old local app references are removed.

## Maintenance Cadence

Re-check quarterly, not only at release time:

- [ ] External links pass the link-check workflow (or an agent audit using the README audit prompt).
- [ ] `Last verified` dates in `materials/` files are updated after each audit.
- [ ] Deliverable paths agree across `roadmap/26-week-plan.md`, `weeks/week-NN.md`, `labs/*.md`, and `progress/checklist.md`.
- [ ] Resources made obsolete by tooling or model changes are replaced or marked `Watch`.

# Product brief revision 2

## 2026-12-10 kl. 23:09 — Truls Gundersen Fjellstad

### Task
Import supporting documents into the repo:
- the assessment guide for part 1
- the textbook's installation appendix A
- the updated app idea (docx), whose figures must never become public

Then restart the BMAD product brief process to refine the existing brief, building on it rather than overriding it, using the professor's feedback and the new material.

### Plan
- Gitignore a private folder before copying anything in. Put the originals and the docx figures there.
- Convert the PDFs/docx to markdown in BMAD's project-knowledge folder (`docs/`).
- Run `bmad-product-brief` in update mode, coaching path. Log decisions in the brief's `.memlog.md`.

### Result
- `.gitignore`: added `docs/private/`. Verified with `git check-ignore` that the originals and all 5 figures are ignored.
- `docs/private/` (local only) holds:
  - the originals (2 PDFs + the docx)
  - `app-idea-figures/image1-5.png`
  - text extracts of both PDFs
- `docs/course/sensorveiledning-ibe160-del1.md`: clean markdown of the assessment guide, in Norwegian.
- `docs/app-idea/draft-ibe160-app-idea.md`: text-only conversion with cleaned headings and a privacy note. Its image links resolve only locally.
- Appendix A: deliberately kept local only. It's a chapter of the copyrighted course textbook, and its content is already summarised in the brief addendum.
- These imports are not committed yet.
- Brief update started. 10 memlog entries (36–45) record:
  - the platform framing: 5 modules in the vision, a subset built for the assignment
  - the validation design for Module 1 (method test + forecast test, using Volue's historical forecast issues)
  - the baselines: no adjustment, and Volue's own forecast
  - CRPS left open
  - the winter first-stage factors: wind, temperature-driven demand, net exports, nuclear
  - the data terms for Nord Pool, Volue and NUCS
  - the working mode
- Paused before any change to `brief.md` or `addendum.md`.

### Open items
- Decide which module(s) to build for the assignment. The professor recommends Module 1. The user leans to Module 4, with Module 5 as a bonus.
- Confirm the exact hand-in date. This drives how much scope is realistic.
- Decide how the sensor gets access to the licensed Nord Pool/Volue data. The options are a private repo, separate delivery, or a synthetic demo set, plus access control if anything is hosted.
- Decide whether appendix A should be committed despite the copyright concern.
- Resume the brief update. Then: success criteria, demo-mode plan, user flow and key views, then draft all changes for review.

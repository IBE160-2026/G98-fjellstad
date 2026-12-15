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
- The imports and the memlog update are committed locally as `8e400dd` ("Import assessment guide and app idea as reference docs"). It contains 4 files and nothing from `docs/private/`. It's not pushed yet, because the user wants to look over the app-idea file first.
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
- Go through the points raised before the pause:
  - Claude's view: Module 4 first, framed as the platform's product layer with a pluggable model source, and the deviation from the professor's advice justified in the brief.
  - Make extra Module 4 views (spreads, arbitrage checker) the bonus, rather than Module 5.
  - CRPS as a secondary metric.
  - Whether the repo is private, and what that means for committing a demo extract.
  - The source of market prices for Module 4, and which Volue forecast to compare against.

## 2026-12-12 kl. 17:03 — Truls Gundersen Fjellstad

### Task
Continue the coaching-path brief update from where we paused. Settle the module choice and the open questions about Module 4's inputs before drafting.

### Plan
- Work through the open decisions one round at a time and log each in the brief's `.memlog.md`.
- Draft all brief and addendum changes in one pass once the decisions are in place.

### Result
- Memlog entries 46–56. No changes to `brief.md` or `addendum.md` yet.
- **Module choice resolved:** Module 4 (Products & Signals) only, deliberately departing from the professor's Module 1 recommendation. Module 5 is not a bonus. Later extensions run roughly 4 → 5 → 1/2/3.
- **Module 4 core views:** signal overview, one contract over time, spreads, forward curve, and click-through linking. The arbitrage checker is the only stretch item.
- **Forecast input:** three Volue forecast models stitched by priority (EC00/12 ensemble → EC monthly → long-term weather-year forecast). They differ in scenario counts, resolutions and issue frequencies.
- **Stitching:** leaning to random resampling. Whatever method is used must be consistent across all stitched series, using the same issues and the same pairing.
- **Prices and units:** market prices come through the Volue API, using close prices. UK closing prices are likely only in GBP, so FX conversion is needed.
- **Repo:** the GitHub repo is public, so licensed Volue data can't be committed.
- No fixed hand-in date yet; the user is asking the professor about a later delivery.

### Open items
- Choose the demo-data route for the examiner, given the public repo.
- Define measurable success criteria for Module 4.
- Find out how colleagues stitch scenarios across forecast models.

## 2026-12-13 kl. 22:53 — Truls Gundersen Fjellstad

### Task
Continue the brief update: demo data for the examiner given the public repo, measurable success criteria, and the core user flow.

### Plan
- Coaching round on the three topics. Log the decisions in the brief's `.memlog.md`.

### Result
- Memlog entries 57–62. `brief.md` and `addendum.md` are still unchanged.
- `gh` is now logged in. It confirms the repo is PUBLIC; the user plans to keep it public through assessment.
- **Demo mode:** must use real data. Access is limited to approved users through an email allowlist and owner approval, and the owner's Volue key is never exposed. A database stores previously fetched data, and demo mode reads that stored data. Claude's advice: this is feasible and a standard pattern, but demo mode should read a stored snapshot rather than proxy live Volue calls. The brief states only the requirements; the mechanism is decided in architecture.
- **Success criteria:** to be checkable but not over-specified. No run-time or speed targets. Core flows, automated tests, the user's manual cross-checks, and runnable from the README.
- **UK:** stays in the first version, with EFA calendar logic.
- **User flow:** the 5-step core flow is accepted.

### Open items
- The user should confirm Claude's demo-access advice before drafting.

## 2026-12-14 kl. 16:07 — Truls Gundersen Fjellstad

### Task
Confirm demo access. Take in the user's extensions to the app-idea document, including two new private screenshots. Then draft all brief and addendum changes in one pass for review.

### Plan
- Protect the new screenshots first, then read the saved changes to the idea document.
- Settle the remaining scope questions, log the decisions in the brief's `.memlog.md`, and draft `brief.md` and `addendum.md`.

### Result
- **Screenshots protected.** VS Code had saved the pasted screenshots in `docs/app-idea/`, which wasn't ignored. `.gitignore` now ignores images there. The two real screenshots were moved to `docs/private/app-idea-figures/image6.png` and `image7.png`, and the document's links were updated. Verified with `git check-ignore`; nothing private was committed. The user deleted the duplicate copies.
- **Demo access confirmed.** Demo mode reads only the stored database of real data and never calls Volue with the owner's key. A user with their own Volue key gets live data.
- **New input from the idea document:**
  - Module 4 view G: the market price as a percentile of the model outcome space and of past delivered prices.
  - Module 4 view H: distributions of past delivered prices for contracts and spreads.
  - Module 5: optimal hedge ratio.
  - New Module 6: a portfolio management simulator.
- **Scope:** all of Module 4 is in scope; only the arbitrage checker (E) is a bonus. The build order within Module 4 follows technical dependencies. The later module order is 4, 5, 2, 6, 3, 1 (tentative). The historical sample is chosen by the user, with no regime adjustment.
- **Draft written** for `brief.md` and `addendum.md`, with memlog entries 63–71 (uncommitted, awaiting review):
  - six-module platform, with the rationale for Module 4
  - 5-step user flow and key views A–H
  - stitching requirement
  - three data sources (live, demo, constructed) and the demo access requirements
  - checkable success criteria
  - staged delivery
  - data terms
  - Modules 1, 2, 3, 5 and 6 moved to the addendum, with all existing Module 1 detail kept
- **Approved.** The user confirmed the constructed no-key dataset and the Volue terms wording, and approved `brief.md` and `addendum.md` with no changes. The user stated a deadline stance: quality first, the process is not to be shortened for the deadline, and a later deadline will be requested if needed (memlog entries 72–73).
- Committed locally as 58bd8ee: the brief, addendum, memlog, `.gitignore` and the link fixes in the idea document. Verified that the repo has no image, PDF or Word files in it.
- Pushed to origin/main at the user's request (75f6b79..35ab9cf, 10 commits including today's brief revision). Checked beforehand that the remote had nothing new and that none of the pushed files were private.

### Open items
- Finalize the brief, resuming Wednesday 2026-12-16: structure and prose review passes on `brief.md` and `addendum.md`, then `bmad-help` for the next workflow (likely PRD).

## 2026-12-15 kl. 18:25 — Truls Gundersen Fjellstad

### Task
Finish the brief process (Finalize). Then fold in the user's further updates to the idea document: Modules 1 and 2 as complete forecast modules, click-through interactivity, and a Module 5 template portfolio. Commit and push, but hold off on the next BMAD step.

### Plan
- Memlog audit shared with the user, then the structure and prose review passes from bmad-review on `brief.md` and `addendum.md`, as four parallel subagents that only report findings.
- Apply the findings, then discuss and apply the new idea-document input with the user.

### Result
- **Memlog audit:** no gaps. Entries 63 (repo may go private) and 73 (deadline stance) were deliberately left out of the brief.
- **Review fixes applied:**
  - Brief: 13 wording fixes; shorter platform paragraph; "forecast accuracy is not a criterion"; delivery stages labelled; news-synthesiser line removed from scope; pointers to the addendum.
  - Addendum: 24 wording fixes; context and open items now come before the vision modules; the Volue redistribution wording and the as-of rule for the market close fixed; a new table mapping the professor's feedback to the brief's answers.
- **Not followed:** the user rejected reordering the vision modules by build order, since the order is tentative, so they are back in number order (1, 2, 3, 5, 6).
- **Modules 1 and 2 renamed** "Short-term forecast module" and "Mid-term forecast module", to be complete modules eventually: all areas, own and external forecasts, and fundamentals views for Module 1. Module 2 works on contract periods, with fundamentals in aggregate. The horizon boundary stays (about 15 days / from W+3).
- **Interactivity principle** added: click through from figures to contract history, for example from a past outcome in H to C.
- **Module 5 template portfolio** added: an approximation of Statkraft's Nordic assets, including its share in Skagerrak Energi. Flagged to the user: its shares should come from public sources, since the repo is public.
- **Who This Serves** now says the work was handed in on 15 December 2026 and development continues.
- Memlog entries 74–80. Committed as f3c88e1 and pushed with this log.

### Open items
- Run `bmad-help` and start the next BMAD phase (likely the PRD) when the user says go.

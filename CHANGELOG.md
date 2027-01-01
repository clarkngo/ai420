# Changelog

Changes to the AI 420 student site that affect what students do, submit, or how it is graded. One entry per version, a few lines each. Layout and wording fixes are left out: `git log` has every change.

- The site publishes from `main`, so **Unreleased** is already live. It just hasn't been frozen as a version yet.
- Before a major change, freeze the current site with `tools/archive_version.py`. The frozen copies are in [`archive/`](archive/index.html).
- AI 420 has not been taught yet. The version that is first delivered gets a number when it is frozen, and from then on any change made during a term also needs a dated note on the site that students can see.
- The structure follows the AI 410 site (cityuseattle/ai410), which is the reference for all BSAI courses. When AI 410 changes what students do, check whether this course needs the same change.

## Unreleased

**The AI Challenge (AIC)** replaces the Hands-On Skill (HOS) and absorbs the Application Challenge (Nov 25):
- Each AIC has two parts, one per week: Part A: Build and Part B: Apply. Part B is the `challenge/` folder of the same repo, with no separate invite, and the last push to the repo is the submission.
- A no-AI **Post Mortem** closes each AIC (three prompts in `NOTES.md`, graded under Understand).
- **Muddiest Point removed.** A Concept Debate and a Knowledge Check every week (CD01–CD10, KC01–KC10): Debate A and a theory check in the first week of each module, Debate B and a skill check in the second.
- **Grading:** AIC Build criteria 12 points each and Part B Application 4, Analysis 8, Evaluation 12, Design 16; Concept Debates Participation 60% / Writing 40%; Knowledge Checks 10 points each, unlimited attempts, best attempt counts.
- **Term Project** is 40% of the grade: 200 points of team deliverables plus a 200-point individual Term Project interview in Week 9 or 10.

**Other changes:**
- AIC 4: ADK measures tokens, model calls and time by itself, so they are no longer listed as criteria; the guide says which defaults to change (a retired model, five judge calls) and that a scenario that crashed is saved as failed (Dec 30).
- AIC 3: the Create prompt says what `run_scenarios.py` expects from the trace recorder, and the challenge says which loops the repeat guard can stop (Dec 30).
- AIC 2: the challenge guide says how your tools learn which tenant is logged in (`lakeview.current_tenant()`), and that MCP itself refuses a value outside an enum (Dec 30).
- AIC 1 Part B: the planner commands use single quotes (in double quotes the terminal turned `$900` into `00`), and the spec now says the agent's instruction gives today's date (Dec 30).
- Concept Debates are explicitly on the Brightspace discussion board, and each Term Project phase is submitted in Brightspace (Dec 1).
- Lessons: the Week 1 / Week 2 tabs are searchable, the menu shows which week is open, and the Week N labels are links (Dec 1).
- New Term Project System map (`module-5/system-map.html`): the example project drawn as one system, with runs to step through and keyboard shortcuts (Dec 1).
- Module 1 has lecture videos for Parts 1–3 and an audio overview (Nov 25).

## v1.0: first version of the site (Nov 2026) · [frozen copy](archive/v1.0/index.html)

- Hands-On Skill (HOS), Application Challenges (AC) and Muddiest Point, as in AI 410 v1.
- Lessons, HOS guides, Application Challenges, simulators and reference pages.
- Builds run in Google Antigravity on the student's own computer, with GitHub Codespaces and Copilot as the fallback (Nov 16).
- Each HOS part starts a new agent conversation, and the guides say where to look in the code (Nov 17).

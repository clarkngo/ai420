# AI 420: Agentic AI · student site

The interactive lessons, hands-on guides, simulators and reference pages for **AI 420: Agentic AI** (City University of Seattle, School of Technology & Computing).

**Live site:** https://cityuseattle.github.io/ai420/

Students reach these pages from Brightspace. Graded work is submitted in Brightspace, except the AIC: each AIC is graded straight from the student's GitHub Classroom repository. Builds happen in that repository, cloned to the student's own computer and opened in Google Antigravity (GitHub Codespaces is the fallback for students who can't install software).

## What's where

| Path | Page |
|---|---|
| `index.html` | Course home |
| `start-here/accounts.html` | Account & service setup |
| `start-here/tools.html` | Tools you'll use all term |
| `start-here/ai-use.html` | AI Use Guide: the rule for each activity |
| `module-N/index.html` | Module N lesson (N = 1–4) |
| `module-N/hos-guide.html` | AIC N (AI Challenge) guide |
| `module-N/simulator.html` | Module N simulator |
| `module-N/application-challenge.html` | AIC N Part B challenge guide (the path keeps its old name because Brightspace links to it) |
| `module-5/index.html` | Term Project |
| `module-5/example-project.html` | Example Term Project (Campus Event Promoter): interactive demo |
| `module-5/system-map.html` | Term Project System map: the example project as one system, with runs to step through |
| `reference/` | Concept Companion, starter-code walkthrough, Concept Debate example |
| `CHANGELOG.md` | What changed for students in each version |
| `archive/` | Frozen, browsable copies of earlier versions (e.g. `archive/v1.0/`, made with `tools/archive_version.py`) |
| `assets/` | Shared `course.css` and `course.js`, images |
| `tools/check_site.py` | Pre-push checker |

Starter code lives in private template repositories, one per AI Challenge, with Part B in each repo's `challenge/` folder; students copy them through the Classroom50 invites linked from each lesson. Instructor material (teaching guide, answer keys, example answers) is not in this repository.

## Editing

Every page is a standalone HTML file. Edit it directly, then:

```bash
python3 tools/check_site.py            # links, anchors, accessibility basics, no instructor content
python3 tools/check_site.py --videos   # also confirm embedded YouTube videos still exist
```

Push to `main` and GitHub Pages republishes in a few minutes.

If a change affects what students do, submit, or how it is graded, add a line under **Unreleased** in `CHANGELOG.md` in the same PR.

**Brightspace links depend on these paths and `#section` ids.** Don't rename a page or a section `id` without updating the Brightspace links that point to it.

## Conventions

- **Layout:** every page uses the lesson layout: header, hero, sticky section nav, and `section.module.card` blocks. Shared styles are in `assets/course.css`.
- **Accessibility target: WCAG 2.2 AA.**
  - Links use `var(--link)`.
  - Week and module switchers are `role="group"` buttons with `aria-pressed`, not tabs.
  - Scrolling tables, diagrams and `<pre>` get `tabindex="0"`.
  - Inline SVG diagrams need `role="img"` and an `aria-label`.
  - Live updates go through a `.sr-only` `aria-live` element.
  - Smooth scrolling is `html:focus-within` only, so `#section` links from Brightspace land correctly.
- **Videos:** "Watch first" videos must have human captions. Videos with only auto-generated captions are labeled "Optional video", and the notes cover the same material.
- **Free tiers only:** everything runs on the student's computer (Antigravity, Google ADK) or in GitHub Codespaces, on free tiers. Anything that needs a paid key is optional.

### Full accessibility audit (each term)

Run axe-core (WCAG 2.2 AA rules) on every page in light and dark mode with all week panels and `<details>` open. Check that nothing scrolls sideways at 320 px, and that the focus ring is visible when tabbing through a lesson and a simulator.

## License

Course materials: [CC BY 4.0](LICENSE.md), © 2026 Clark Ngo. Third-party videos, screenshots and the CityU name and logo are not covered. Starter code: MIT (in the template repositories).

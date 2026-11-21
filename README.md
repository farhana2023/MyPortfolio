# Portfolio site

Plain HTML and CSS for GitHub Pages. No build step, no cost.

## Upload only these files to `farhana2023.github.io`

| File | What it is |
|---|---|
| `index.html` | Home page |
| `case-study-scorecard.html` | Scorecard case study |
| `styles.css` | Shared styles, light and dark mode |
| `images/scorecard.png`, `images/trends.png` | Power BI screenshots. The files there now are grey placeholders: replace them with your own (1280 x 720 PNG). `scorecard.png` = whole dashboard, no hospital selected; `trends.png` = The Ottawa Hospital clicked in the table |
| `resume.pdf` | Your resume (you add this) |

Do **not** upload the rest of this folder. It is working material, not site content:
- `data/`: raw CIHI extract. Keep it out of public repos unless CIHI's terms allow redistribution.
- `PLAN.md`, `PROJECT-BRIEF.md`: planning notes.
- `_drafts/`: unfilled templates (wait times, HL7/FHIR), moved out of the site on 2026-11-17. Anything uploaded is public even if not linked.

## Placeholders left to fill
GitHub account: **farhana2023** (confirmed 2026-11-18). Project repo name not decided: search both HTML files for `REPO LINK` and update those links once it exists. Screenshots: search for `SCREENSHOT SLOT`.

`index.html` (v3, 2026-11-17) is a short 5-section page with ONE featured project (wait times and occupancy). Yellow `[bracket]` highlights are facts still to supply; add `images/wait-times-dashboard.png`. The scorecard case study stays as a small "Also built" link. The earlier multi-project version is saved in `_drafts/index-v2-multi-project.html`.
Check with: search the uploaded files for `[`.

## Publish on GitHub Pages
1. On GitHub, create a public repo named exactly `farhana2023.github.io`.
2. Add file > Upload files: the files in the table above, keeping the `images/` folder. Commit.
3. Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. The site goes live at `https://farhana2023.github.io` within a few minutes.

Project links currently point to the profile `https://github.com/farhana2023`; update them (see `REPO LINK` comments) when the repo exists.

## Adding a case study
Copy `case-study-scorecard.html`, rename it, fill in the sections, and add a card for it in `index.html`.

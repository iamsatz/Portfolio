# Sateesh Kumar L: Portfolio

Static, self-contained portfolio site (no build step). Deployed on Vercel from the repo root.

## Stack

- Plain HTML + CSS. No framework, no build, no dependencies. Served as static files.

## Commands

- Local preview: `.claude/launch.json` config `portfolio` runs `npx serve -p 4000 .` (serves the root on :4000).
- No build, lint or test step.

## Folder map

- `index.html`: home. S1 hero + S2 sections (Case Studies, Selected Projects, Explorations).
- `case-studies/<slug>/index.html`: 3 deep case studies (aampe, rhythm-healthcare, first-responder). Styles: `assets/styles/case-studies.css`.
- `works/<slug>/index.html` + `works/index.html`: 17 work detail pages + listing. Styles: `assets/styles/site.css`.
- `explorations/<slug>/index.html`: 6 explorations incl. Bhor. Styles: `assets/styles/site.css`.
- `assets/css/styles.css`: home design system (tokens, BEM). `assets/styles/site.css` + `case-studies.css`: inner pages.
- `assets/`: images per section (`case-studies/`, `explorations/`, `projects/`, `work/`, `logos/`, `img/`, `images/`).

## Conventions

- Typeface: **Proza Libre** everywhere; the "Sateesh" wordmark is **Dancing Script**.
- Palette: warm cream `#F4F1EA` + ink `#211C17` + smartbeans-style pastel accents (coral / yellow / lime / sky).
- Dark mode was removed. Some unused `html[data-theme="dark"]` rules remain in `case-studies.css`; no page links a toggle.
- Inner-page content centered to 1080px to match the home gutters.
- Case studies use a per-study accent: Aampe = coral, Rhythm = sky, First Responder = lime.
- Headless preview screenshots come out blank when scrolled on heavy-image pages. Verify deep sections by DOM, not screenshot.

## Where things live

- `docs/decisions.md`: decisions log and completed work (moved out of this file).

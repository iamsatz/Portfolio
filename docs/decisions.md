# Decisions and completed work

Running log moved out of `CLAUDE.md` so it can grow without loading every session. Newest entries at the bottom.

## Decisions Log

Format: date · decision · why.

- 2026-06-02 · Source design is **Sketch**, read via the browser (no Sketch MCP) · can't read the file directly like Figma.
- 2026-06-03 · New site promoted to **repo root** (was `sateesh-portfolio-claude/`) · Vercel serves it with default settings.
- 2026-06-03 · **Proza Libre** site-wide + **Dancing Script** wordmark · matches the Sketch.
- 2026-06-03 · **Removed dark mode** and **all em dashes** · consistency + human tone (user preference).
- 2026-06-03 · **Per-case-study accent** + tinted section bands + left section rail · colorful editorial case studies (refs: smartbeans, yashbanka, ccunpacked).
- 2026-06-03 · Explorations are **boxed 2-col cards with category tags** · signal domain (incl. Hyperlocal Commerce).
- 2026-06-03 · Headless preview screenshots **blank when scrolled** on heavy-image pages · verify deep sections by DOM, not screenshot.

## Completed work (was "Active Work")

- [x] Rebuild the portfolio from the Sketch design (home, case studies, works, explorations).
- [x] Integrate 6 explorations (incl. Bhor weather macOS app) with category tags.
- [x] Promote the new site to the repo root and deploy on Vercel.
- [x] Footer social links (LinkedIn, X, HueGrid); removed empty Dribbble.

# eddiejohn-com

Eddie John's website — designed in Claude (project "Eddiejohn.com", artifact
"Eddie John website redesign"), deployed to Cloudflare and live at
https://eddiejohn.com

## Pages

- `index.html` — Version 1, the homepage visitors see first (identical copy of `Main.dc.html`)
- `Main.dc.html` — Version 1
- `V2.dc.html` — Version 2 — Classic
- `V3.dc.html` — Version 3 — Office
- `_runtime/` — the Claude Design runtime the pages load (React + support script)
- `canvas.json` — the design canvas layout from the Claude project

The three versions link to each other from the version menu, exactly as built.

## Assets

The `assets/` folder (124 images/videos, ~13 MB) is stored in this repo, and
Cloudflare Pages deploys the site from this repo — every push to `main`
rebuilds https://eddiejohn.com. The master export `Eddie John website
redesign-project.zip` (Claude project export, Dec 11, 2026) is the original
design source.

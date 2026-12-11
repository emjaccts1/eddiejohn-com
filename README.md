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

The `assets/` folder (124 images/videos, ~13 MB) is part of the site and is
deployed to Cloudflare with these files, but binary files are not stored in
this GitHub repo — Muse's GitHub connection can only push text files (same
setup as the gomez-plumbing repo). The complete site, assets included, is in
the master export `Eddie John website redesign-project.zip` (Claude project
export, Dec 11, 2026).

# AGENTS.md

## Cursor Cloud specific instructions

This repository is a single, static personal portfolio website (Bootstrap via CDN). There is no package manager, build step, lint config, or test suite.

- Files: `index.html`, `style.css`, and image assets under `img/`.
- Dependencies: Bootstrap 5.1.3 and Bootstrap Icons 1.8.1 are loaded from the jsDelivr CDN, so correct rendering requires internet access. There is nothing to install locally.
- Run (dev): serve the folder over HTTP, e.g. `python3 -m http.server 8000` from the repo root, then open `http://localhost:8000/`. Opening `index.html` directly via `file://` also works but HTTP is closer to production.
- Lint/Test/Build: none configured. Do not fabricate these steps.
- The contact form has no `action`/handler; submitting it just navigates to the in-page `#projects` anchor. This is expected behavior, not a bug.

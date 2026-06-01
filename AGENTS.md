# AGENTS.md

## Cursor Cloud specific instructions

### Product

Static marketing landing page for **Helen and Sons** SAIF Zone (Sharjah) business setup. No backend, database, package manager, or build step.

### Branch note

`main` may only contain a stub `README.md`. The site files (`index.html`, `styles.css`, `robots.txt`, `sitemap.xml`) live on `cursor/premium-saif-zone-landing-e92c` until merged. Check out that branch (or ensure those files exist) before running or testing the page.

### Running locally

From the repo root when `index.html` is present:

```bash
python3 -m http.server 8000
```

Use a **tmux** session for the dev server so it stays up across agent steps (see cloud agent tmux conventions). Preview at `http://localhost:8000`.

Opening `index.html` via `file://` also works but a local HTTP server is preferred for consistent asset loading.

### Lint / test / build

There are **no** project-defined lint, test, or build scripts. Reasonable checks without adding tooling:

- `curl -s -o /dev/null -w "%{http_code}" http://localhost:8000/` → expect `200`
- Parse JSON-LD blocks in `index.html` with Python `json.loads` after extracting `<script type="application/ld+json">` contents

### Optional externals

- **Google Fonts** (`fonts.googleapis.com`) — page degrades to system fonts if offline
- **Lead form** uses `mailto:Info@helensonsuae.com` — browser mail client only; no API to test

### Hello-world smoke test

1. Serve the site on port 8000.
2. Load the homepage; confirm SAIF Zone / Helen and Sons branding.
3. Use nav links (FAQ, Benefits, etc.) and confirm section scroll.
4. Expand an FAQ accordion item.
5. Fill the consultation form fields (no need to complete `mailto` submit).

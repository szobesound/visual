# visual — Docs

Quick local docs page (static):

- Open [docs/index.html](docs/index.html) in a browser, or serve locally:

```bash
cd docs
python3 -m http.server 8000

# then open http://localhost:8000
```

Files created:

- `docs/index.html` — simple HTML page with example snippet
- `docs/style.css` — basic styling for the page

Published site

- After you push this branch to GitHub, the workflow will publish `docs/` to GitHub Pages.
- The site will be available at https://szobesound.github.io/visual/ (may take a minute after first deploy).

If you prefer to view locally, serve the `docs` folder as described above.

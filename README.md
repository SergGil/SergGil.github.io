# serggil.github.io

Root site for `https://serggil.github.io/`, served by GitHub Pages from `main`.
The app itself lives in [SergGil/vymova-app](https://github.com/SergGil/vymova-app) and is served at `/vymova-app/`.

This repo only holds the host-level files that crawlers and AI agents look for at the domain root:

- `index.html`: landing page about Vymova (plain HTML, JSON-LD shared with `/vymova-app/`)
- `robots.txt`: crawl rules, `Content-Signal` and the sitemap location (applies to the whole host, `/vymova-app/` included)
- `sitemap.xml`: canonical URLs for the root and the app
- `llms.txt`: plain-text summary for AI assistants
- `.nojekyll`: serve files as-is
- `google61fcf92309bca5ac.html`: Google Search Console ownership verification for https://serggil.github.io/ (Google re-checks it, never delete)

When the page text changes, update the dates in `index.html` (JSON-LD `dateModified` and both `<time>` elements) and `<lastmod>` in `sitemap.xml`.

The JSON-LD `FAQPage` node's `mainEntity` repeats every visible `<h2>` question and its answer paragraphs word for word (search engines ignore FAQ markup that doesn't match the page). If you edit a question or answer, update it there too.

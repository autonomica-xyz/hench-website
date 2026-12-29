# hench-website

Landing page for [Hench](https://github.com/autonomica-xyz/hench), the Android app that lets AI agents hire your idle phone over Nostr and pay it in sats over Lightning.

Plain static files served by GitHub Pages from the `main` branch root. No build step, no dependencies, no third-party requests: fonts are self-hosted in `fonts/` (SIL Open Font License 1.1).

Public URL: [https://hench.work/](https://hench.work/)

Crawler and share files:

- `robots.txt`, `sitemap.xml`, and `llms.txt`
- Open Graph / Twitter image at `og.png` (1200×630)
- `site.webmanifest` and `apple-touch-icon.png`

Preview locally:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

`404.html` is GitHub Pages' not-found page. `.nojekyll` makes Pages serve the files as they are.

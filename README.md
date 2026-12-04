# hench-website

Landing page for [Hench](https://github.com/autonomica-xyz/hench), the Android app that lets AI agents hire your idle phone over Nostr and pay it in sats over Lightning.

A single static page: `index.html` plus `favicon.svg`. No build step, no dependencies. Fonts load from Google Fonts.

Preview locally:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

Any static host works (GitHub Pages, Cloudflare Pages, Netlify, nginx).

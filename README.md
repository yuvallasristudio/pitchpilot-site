# pitchpilot-site

Marketing site for the **PitchPilot** Chrome extension.

- Landing page, pricing, and feature overview: `index.html`
- Legal: `privacy.html`, `terms.html`, `refund.html`

Hosted via GitHub Pages from the `main` branch.

## Editing

All pages are static HTML with inline CSS. Edit, commit, push — Pages
redeploys automatically within a minute or two.

## Links to keep updated

If the Chrome Web Store listing URL changes, update the three
occurrences in `index.html`:

```
https://chromewebstore.google.com/detail/pitchpilot/mjclkechmmbnlagclaphacbkkccaaoao
```

LemonSqueezy checkout links in `index.html`. Each one must pin its variant with
`enabled=`: the product URL without it shows both the $19 and the $0 trial
variant.

- Pro, $19 (hero, Free/Pro spotlight card, pricing):
  `https://ylstudio.lemonsqueezy.com/checkout/buy/7671ad48-662f-428f-888b-9288be978c62?enabled=1619694&media=0`
- 7-day Pro trial, $0 (hero, pricing):
  `https://ylstudio.lemonsqueezy.com/checkout/buy/c374a86a-19e5-4054-92c6-611a50ff4800?enabled=2391357`

## Media

Images and the demo video live in `assets/` (web-optimized). Raw source
files go in `media/`, which is git-ignored — re-export from there with
`cwebp` / `ffmpeg` when screenshots change.

## Backlog

- [ ] **Google Search Console** (optional, skipped for now). Add a URL-prefix
  property for `https://yuvallasristudio.github.io/pitchpilot-site/`, verify
  with the HTML file method (put Google's `google….html` file in the repo
  root, not `assets/`, and keep it there), submit `sitemap.xml`, then use URL
  Inspection > Request indexing on the homepage. Search data only starts from
  the day the property is added.

# www.gg-sec.com

Personal and company site of Johannes Bär (GG-Sec), built with [Hugo](https://gohugo.io) and published to GitHub Pages by `.github/workflows/pages.yaml` on every push to `master`. The design follows the GG-Sec slide template, variant D "Stille".

## Writing

| What | Where |
|---|---|
| Blog post | `content/blog/<slug>/index.en.md` (add `index.de.md` next to it for a German version) |
| Talk | `content/talks/<yyyy-slug>/index.en.md` with `event:` and `links:` in the front matter |
| CV entries | `data/cv.yaml` |
| Start page text and focus areas | `content/_index.en.md`, `content/_index.de.md` |
| Contact details, PGP fingerprint, Impressum data | `hugo.toml` under `[params]` |

Posts that exist only in English also appear in the German lists, marked "EN".

Front matter for a post:

```yaml
---
title: Title of the post
date: 2026-12-24
description: One sentence for lists and link previews.
draft: true   # remove to publish
---
```

## Preview

```bash
hugo server -D        # http://localhost:1313/en/ – -D also shows drafts
```

Open `/en/` or `/de/` directly: the root page `/` is `static/index.html`, which forwards to the browser's language and remembers a manual switch.

## Maintenance

- `/.well-known/security.txt` is generated on every build with `Expires` one year ahead. Push or run the workflow by hand (Actions → Build and deploy → Run workflow) at least once a year.
- Hugo version: `HUGO_VERSION` in the workflow. Actions are pinned to commit SHAs.
- Logos (`static/img/`) were generated from the slide template's sources in the `gg-sec-folien` repository; the font is Montserrat (OFL, `static/fonts/OFL.txt`), subset to Latin.

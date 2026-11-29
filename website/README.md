# bluepuff marketing site

A single static page: `index.html` with inline CSS and JS, no build step.

```sh
cd website && python3 -m http.server 8000   # then open http://localhost:8000
```

Any static host works (Cloudflare Pages, Netlify, GitHub Pages, S3). Publish the `website/` folder as the site root.

## What's here

| Path | What |
|---|---|
| `index.html` | The page, with meta tags, Open Graph and JSON-LD (Organization, WebSite, MobileApplication, FAQPage) |
| `fonts.css`, `fonts/` | Self-hosted fonts, latin and latin-ext subsets |
| `assets/` | Wordmark (transparent), app icon, two app screens, Open Graph card (`og.png`, 1200×630) |
| `robots.txt`, `sitemap.xml`, `llms.txt` | Crawlers and AI answer engines |
| `DESIGN.md` | Tokens and rules for the site's look |

## Fonts

All three are SIL Open Font License 1.1, free for commercial use and self-hosting:

- **Big Shoulders** (display): condensed, built for big numerals, like sail numbers and committee boards.
- **Atkinson Hyperlegible Next** (body): designed for legibility, which matters on a phone in glare on the water.
- **Atkinson Hyperlegible Mono** (times and measurements only).

The wordmark stays the brand PNG (`assets/wordmark.png`, cut from `brand/` with a transparent background).

## Before it goes live

- **Forms**: the launch-list and club forms post to the URL in their `data-endpoint` attribute (`FormData`, POST). It's empty, so they currently say they aren't connected. Point them at a mailing-list or form service.
- **Domain**: `bluepuff.app` in the canonical, Open Graph, JSON-LD, robots and sitemap is a placeholder.
- **Prices** are the November 2026 drafts. Racer Pro's extras (regatta mode, the full 51-run spread) are proposed, not built.
- **Sample data**: the hero briefing and the timeline use made-up numbers for Hayling Island SC. Both are labelled as samples.
- **App screens** are from the development build. Swap in store screenshots once they exist.

# Trash Pandaz Website

Roll-off dumpster rental site for Trash Pandaz, Grantsville, UT. Static HTML, so it deploys anywhere (Vercel, Netlify, GitHub Pages) with no build step.

## Editing
Everything the business may change is in the `CONFIG` block near the bottom of `index.html`:

| Setting | What it does |
|---|---|
| `phone`, `email` | Contact info shown across the site |
| `sizes` | Dumpster sizes, prices, tons included, uses (**prices are samples**) |
| `includedDays`, `extraDay` | Rental length included and the per-day charge after that |
| `towns` | Service towns and delivery fee for each (`null` = quote by phone) |
| `formEndpoint` | Formspree URL so booking requests arrive by email |
| `background`, `heroBackground` | Background GIF or video (see below) |

## Background GIFs / videos
1. Put the file in `assets/bg/` (e.g. `assets/bg/hero.mp4`).
2. Set `heroBackground: 'assets/bg/hero.mp4'` (top section) or `background:` (whole page).

MP4/WebM is recommended over GIF: same look at a fraction of the file size. Keep files under ~5 MB.

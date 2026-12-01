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

## Animations
Powered by [anime.js](https://animejs.com) v4.5.0, loaded from esm.sh in the module at the bottom of `index.html`. If it can't load, the page falls back to simple CSS fades. Animations are skipped for visitors who have "reduce motion" turned on.

## Design tokens
Brand colors, font pairing, type scale, spacing scale and corner radius all live in `assets/tokens.css`. Change a value there and every page (including the 404) updates. Product bottle colors are product data in `index.html`, not brand tokens.

## Launch setup (already in the repo)
- `vercel.json`: clean URLs, short links (see `redirects`), www → apex redirect, security headers (X-Frame-Options, X-Content-Type-Options, Permissions-Policy, Referrer-Policy, HSTS) and asset caching.
- `404.html`: branded not-found page (Vercel serves it automatically).
- `robots.txt`, `sitemap.xml`, canonical URL, social share image (`assets/og-image.png`) and Google business info (JSON-LD).
- Analytics hooks: `track('event', {...})` in `index.html`. Turn on a tool under `CONFIG.analytics` (Vercel, Plausible or GA4). Events always go to `window.dataLayer` for Google Tag Manager.

## Before going live
- [ ] Confirm the domain. It's set in `vercel.json`, `robots.txt`, `sitemap.xml` and the `<head>` canonical/share tags.
- [ ] Replace placeholder contact info and prices in `CONFIG`.
- [ ] Set `formEndpoint` (e.g. Formspree) so forms arrive by email.
- [ ] Turn on one analytics option in `CONFIG.analytics`.

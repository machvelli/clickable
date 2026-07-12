# clickable

Marketing site + privacy policy for **Clickable**, a Chrome extension that
scans images, video, and screens for QR codes and text URLs — 100% locally.

**Live site:** https://machvelli.github.io/clickable/
(update this once GitHub Pages is enabled — see below)

## What's in here

```
index.html               Landing page
privacy.html              Privacy policy (styled, matches PRIVACY_POLICY.md)
PRIVACY_POLICY.md         Privacy policy source text (plain markdown)
assets/
  css/style.css            Shared site styles
  icons/                   Extension icons, reused for favicon/branding
  screenshots/             Drop product screenshots here, then wire them
                           into index.html's screenshot-grid section
.nojekyll                 Tells GitHub Pages to serve files as-is (no Jekyll)
```

## Publishing with GitHub Pages

1. Push this repo to GitHub as `machvelli/clickable` (or update the links
   in `index.html` / `privacy.html` / this README if you use a different
   name).
2. Repo Settings → Pages → Source: **Deploy from a branch** → Branch:
   `main`, folder: `/ (root)`.
3. Wait a minute or two; GitHub will give you a URL like
   `https://machvelli.github.io/clickable/`.
4. Use `https://machvelli.github.io/clickable/privacy.html` as the privacy
   policy URL in the Chrome Web Store Developer Dashboard.

## Screenshots

Six real screenshots are wired in under "See it in action" — a hero shot
(QR scan in a live video) plus five alternating feature callouts (region
select, OCR reading a data table, the empty/starting state, history, and
settings). To swap one out: replace the file in `assets/screenshots/`
(keep the same filename, or update the `src` in `index.html`) and adjust
the `alt` text and caption if the new shot shows something different.
Large/photographic screenshots are saved as `.jpg` (much smaller than PNG
for that kind of content); clean UI-only screenshots stay `.png`.

## Updating the privacy policy

Edit `PRIVACY_POLICY.md` first (it's the source of truth), then mirror the
same changes into `privacy.html`'s content and bump the "Last updated" date
in both places.

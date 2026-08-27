# K Manasa — Portfolio

A single-file, animated personal portfolio. Everything (HTML, CSS, JS, and the
hero photo) lives inside **`index.html`** — no build step, no dependencies. Just
open it or host it anywhere.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site. Photo is embedded as a base64 data URI. |
| `assets/manasa.jpg` | The hero photo as a normal image (880×1100), in case you want to reference it externally or edit it. |

## Preview locally

Double-click `index.html`, or serve the folder:

```bash
python -m http.server 8799
```

Then open <http://127.0.0.1:8799>.

## Deploy (free)

**GitHub Pages**

```bash
cd D:/portfolio
git init && git add . && git commit -m "Portfolio site"
git branch -M main
git remote add origin https://github.com/manasak-12/portfolio.git
git push -u origin main
```

Then on GitHub: **Settings → Pages → Source: `main` / root**. Live in ~1 min at
`https://manasak-12.github.io/portfolio/`.

**Netlify / Vercel** — drag the folder onto their dashboard, or point them at the
repo. No settings needed.

After deploying, paste the real URL into the two `og:` meta tags near the top of
`index.html` so link previews work on LinkedIn/WhatsApp.

## Customising

- **Swap the photo** — replace `assets/manasa.jpg`, or in `index.html` change the
  `<img>` `src` from the long `data:image/jpeg;base64,...` string to
  `src="assets/manasa.jpg"` (comment right above it points at the spot).
- **Colours** — every colour is a CSS variable in the `:root { … }` block near the
  top of the `<style>` (light theme) and mirrored in the dark-theme blocks.
- **Copy / links** — plain HTML in the `<body>`, section by section.
- **Animations** — `@keyframes` are grouped near the end of the `<style>` block:
  `morph` / `morphframe` (the blob + photo frame), `gradient-pan` (the coloured
  words), `marquee` (the scrolling tech strip), `floaty`, `spin`, `pingdot`.

Respects `prefers-reduced-motion` and `prefers-color-scheme`, and has a manual
light/dark toggle in the nav.

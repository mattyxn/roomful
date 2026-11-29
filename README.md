# Roomful Storybook

Storybook-first static package. No build step, no CDN, no external JS.

## Local

```bash
cd site
python3 -m http.server 8080
# open http://localhost:8080/
```

Open over HTTP rather than `file://`: the Tokens / Code copy reads `document.styleSheets`; some browsers block CSSOM on local files.

## GitHub Pages

This folder is already an initialized git repository on `main`; no build step is needed. The repository root must be this folder, not the parent `roomful/` folder.

```bash
git remote add origin https://github.com/<account>/<repo>.git
git push -u origin main
```

Then in the repository: **Settings → Pages → Source: Deploy from a branch → `main` / root**. The site opens on `index.html`, which redirects to `storybook-ui.html`.

## What is included

- `storybook-ui.html` — the main catalog.
- `house-ui.html` — secondary room shell; keeps Open room / drawer iframe links alive.
- `tokens.css`, `tokens-ui.css`, `components.css`, `components-ui.css` — design system.
- `icons-ui.js`, `pill-tab.js`, `portrait.js`, `copy-manifest.js`, `archive/v1/objects-legacy.js`.
- Three preview images, one logo, five fonts, one Figma variables zip.

The full `preview/` folder is intentionally excluded; it is about 90 MB and Storybook only uses three images.

## Copy contract

Each card exposes `Tokens`; component cards also expose `Code`.

- Tokens: `[data-rf="key"]{ … }`, current theme, recursive `var()` dependencies.
- Code: one `[data-rf]` root with scoped CSS, current canonical markup, real state script where needed, and behavior / states / aria comments.
- Selectors are scoped; `#id`, `html`, `body`, `!important` are removed.
- Pure CSS components have no empty `<script>`.

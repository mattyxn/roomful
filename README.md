# Roomful / Memory House — static build

Three surfaces, one deploy root. No build step, no CDN, no external JS.

`index.html` is only the launcher. The three sites are:

1. `storybook-ui.html` — the catalog: tokens, foundations, components, live previews, copy.
2. `house-ui.html` — the room shell at 375 × 812, with its right-side palette rail.
3. `tweaks.html` — the workbench: House palette, theme preview, and two read-only legacy canvases.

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

Then in the repository: **Settings → Pages → Source: Deploy from a branch → `main` / root**. `index.html` opens the launcher; the three surfaces are one click away.

## Folder map

```
site/
├── index.html                 launcher, not a fourth site
├── storybook-ui.html          catalog
├── house-ui.html              room shell
├── tweaks.html                workbench
├── archive/
│   ├── v1/objects-legacy.js   room fallback used by Storybook
│   ├── origin_tweaks.html     legacy tweak canvas v1
│   └── origin_tweaks_v2.html  legacy tweak canvas v2
├── assets/
│   ├── logo/roomful-mark-48.png
│   └── illustration/illustration_definition.png
├── fonts/                     5 woff2 + OFL licenses
├── preview/                   three images used by Storybook
├── exports/roomful-figma-variables.zip
├── tokens.css / tokens-ui.css
├── components.css / components-ui.css
└── icons-ui.js / pill-tab.js / portrait.js / copy-manifest.js
```

The full root `preview/` folder is intentionally excluded; it is about 90 MB and Storybook only uses three images.

## Copy contract

Each card exposes `Tokens`; component cards also expose `Code`.

- Tokens: `[data-rf="key"]{ … }`, current theme, recursive `var()` dependencies.
- Code: one `[data-rf]` root with scoped CSS, current canonical markup, real state script where needed, and behavior / states / aria comments.
- Selectors are scoped; `#id`, `html`, `body`, `!important` are removed.
- Pure CSS components have no empty `<script>`.

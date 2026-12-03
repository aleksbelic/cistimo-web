# cistimo-web (redirect)

This repository only keeps the old address `https://abelic.com/cistimo-web/` working.
The real site moved to `https://codemajesty.com/ciscenje-vule/` (repository `CodeMajesty/ciscenje-vule`).

- `index.html` sends visitors of the old address to the new site.
- `404.html` does the same for any deeper old link and keeps the rest of the path,
  e.g. `/cistimo-web/img/og-image.jpg` → `/ciscenje-vule/img/og-image.jpg`.

GitHub Pages cannot send a real 301 redirect, so this uses an instant meta refresh plus JavaScript.

## Publishing

Settings → Pages → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)` → Save.

## When Vule's domain is bought

Replace `https://codemajesty.com/ciscenje-vule/` with `https://ciscenjevule.rs/` in `index.html` and `404.html`.

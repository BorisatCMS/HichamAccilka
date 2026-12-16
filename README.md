# Accilka

Website for Accilka — pure, cold-pressed argan oil from a women's cooperative in Morocco.

## Pages

- Accilka Presents (`docs/index.html`)
- FAQ (`docs/faq.html`)
- Timeline (`docs/timeline.html`)
- How it's made (`docs/how-its-made.html`)
- How to use (`docs/how-to-use.html`)

Plain HTML and CSS, no build step. Styles are in `docs/styles.css`.

## Publishing

GitHub Pages publishes the site straight from the `docs` folder:

**Settings → Pages → Source: Deploy from a branch → Branch: `v5`, folder: `/docs`.**

Every push to `v5` updates the site. `docs/.nojekyll` tells GitHub to serve the files as they are.

## Domain

The site has no custom domain, so it is served at the repository's GitHub Pages
address. To use your own domain (for example `accilka.com`), enter it under
Settings → Pages → Custom domain; GitHub then adds a `CNAME` file to `docs`.

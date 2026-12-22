# LVGO website

Static website for the London Video Game Orchestra (lvgo.co.uk). Vanilla HTML, CSS and JavaScript, no runtime dependencies, no build step for development.

## Layout

- `index.html`, `arrangements.html`, `join-us.html`, `policies.html`, `404.html`: page shells.
- `js/content.js`: single source of truth for site data (concerts, team, about text, `concerts.comingSoon`). Routine updates happen here.
- `js/app.js`: renders content into the DOM (header, concerts, people cards, person modal).
- `js/cookie.js`: cookie consent config (CookieConsent v3, Google Consent Mode v2).
- `css/style.css`: design tokens, layout, responsive rules.
- `assets/`: `concerts`, `images`, `logo`, `people` (500x500 `.webp`, kebab-case, `lvgo-avatar.webp` fallback), `programmes` (PDFs).
- `scripts/prerender.js`: Puppeteer prerender used in CI.
- `.htaccess`: Apache config for Hostinger (HTTPS, legacy WordPress 301s, clean URLs).

## Commands

- `npm run dev` (or `npm start`): serve on http://localhost:3000.
- `npm run lint` (ESLint on `js/`, Stylelint on `css/`); `lint:js` and `lint:css` separately.
- `npm run format` / `npm run format:check`: Prettier.
- `npm run prerender`: runs `scripts/prerender.js` (needs `puppeteer` installed).

## Deploy

`.github/workflows/deploy.yml` runs on push to `main`: prerender, minify JS/CSS in place (terser, clean-css), update sitemap `lastmod`, Lighthouse CI (non-blocking), publish to GitHub Pages, then mirror to Hostinger over FTPS only if the three `HOSTINGER_*` repository secrets are set. `lighthouse.yml` runs on pushes and PRs to `main`. Do not run minifiers locally; they overwrite source files.

## Gotchas

- Pages is served from the subpath `/lvgo/`, so use relative paths (`./css/style.css`, `./arrangements.html`), never `/...`.
- Only `index.html` is prerendered. The other pages render client-side, so check them in a browser, not with curl or grep.
- `renderHeader()` prefixes hash links with `./index.html` when the page is not home; keep that when editing nav.
- The Hostinger mirror uses `--delete`; anything not in the repo (or the exclude list) is removed from `public_html`.
- Code is MIT; photos, likenesses, logos and programme PDFs are all rights reserved.

## Conventions

- Vanilla JS only; add content by editing `js/content.js`, not the HTML.
- Keep accessibility at WCAG AA (skip link, focus-visible, accessible dialogs, reduced motion).
- Do not add AI-written public copy or put people's names, likenesses or personal data into AI tools. Source wording from the orchestra.
- British English in all text.

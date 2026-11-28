# Balina Antonella

Italian portfolio site (`lang="it"`) for the sculptor Antonella Balina, built with `@minimaz/sitekit`. Three pages plus an error page, a gallery with a lightbox, no forms, no cookies, no analytics, no third-party code. All content is real: the gallery and curriculum come from the artist's portfolio and CV PDFs and photos, and the contact details are in `output.replace`. The site is deployed (first push to `main` on 2026-11-19) but every page stays `noindex,nofollow` until launch (see "Before launch").

## Commands

The scripts are the shared ones plus one more:

```bash
npm run check:release  # build, then fail while any placeholder, unresolved token or noindex (other than the error page's) is left in dist/
```

The lint scripts and `check:release` are the checks. To check one file while iterating, run the tool on it directly: `npx htmlhint src/pages/index.html`, `npx stylelint src/styles/header.css`, `npx cspell src/pages/index.html`, `node scripts/check-release.mjs <dir>` (any built folder). Prefer `build` and these one-shot checks to `npm start`.

`npm install` needs Node 26 (without switching the machine default, prefix the PATH: `PATH="<nvm dir>/v26.13.0:$PATH" npm install`), while build and lint also run on Node 24.

`lint:a11y` and `lint:links` serve `dist/` on port 4175 (`serve.port` in `minimaz.config.json`; the sibling sites use 4173 and 4174), so stop any other server first. `lint:links` skips URLs on `https://balinaantonella.it`, because canonical, Open Graph and sitemap URLs point at the live domain, which does not resolve before the first deploy. `check:release` is expected to fail until the steps in "Before launch" are done.

## Pages

- `src/pages/index.html`: home, the gallery of works (seven `figure.work` items, newest first) and the lightbox `dialog`. Carries the `Person` JSON-LD.
- `src/pages/curriculum.html`: portrait, bio, a row of four studio photos and the timelines (formazione, mostre collettive, residenze), all from the artist's CV.
- `src/pages/contatti.html`: email, phone, Instagram and LinkedIn, every value coming from `output.replace` tokens.
- `src/pages/linkinbio.html` with `linkinbio/linkinbio.css`: the link-in-bio page for her Instagram bio (same pattern as `zellerindustries-com`). A standalone page with no site nav: portrait, name and two button lists (the work: opere and curriculum; contacts and social: Instagram, LinkedIn, email, phone), every value from the same `output.replace` tokens. Its stylesheet is linked directly after `/style.css` (not in the `@import` chain), wrapped in `@layer components`, and uses only tokens from `root.css`. Its robots meta is `__ROBOTS__` like the other pages, and it is in the sitemap.
- `src/pages/error/index.html` with `script.ts`: one page for every HTTP error (same pattern as `zellerindustries-com` and `deshart-it`). It reads `?code=` and fills in the code, title, description and document title from a code-to-text map in `script.ts` (400, 401, 403, 404, 408, 429, 500; an unlisted 5xx shows as 500, anything else as 404). The static markup is the 404, so it also works without JavaScript. Kept out of the sitemap, with a permanent `noindex, follow` meta.

URLs are flat `.html` files: `/`, `/curriculum.html`, `/contatti.html`, `/linkinbio.html`, plus the error page at `/error/`. The web server must route the error codes to it, for example `error_page 404 /error/?code=404;` in nginx. That config lives on the server, not in this repo. `mz serve` does not route errors, so locally you open `/error/?code=500` by hand. Every page copies the head of `index.html` (CSP meta, canonical, Open Graph and Twitter tags, fonts), with `__SITE_URL__`, `__SITE_NAME__` and `__ROBOTS__` tokens instead of literals. The og:image and twitter:image are always `__SITE_URL__/assets/works/01-full.webp`, the first gallery image.

## Structure

- Navigation: one `<nav>` inside `header.site-header` on every page, no duplicate markup. Below 768px it is a bar docked to the bottom of the screen (three equal items, icon over label, accent top edge on the current page); from 768px it is the usual top nav next to the wordmark, text only (the icons are `display: none`). The bar height is `--bottom-bar-height` in `root.css`. The footer and `html` `scroll-padding-block-end` reserve that height on phones, and the lightbox dialog sits above the bar. Each nav link is `<a><i class="icon name" aria-hidden="true"></i><span>Label</span></a>`, so a new page needs its link added to every page and an icon rule in `icons.css`.
- Header wordmark: the artist's signature, `src/public/signature.svg`, shown as a CSS mask (on `.site-name::before`) filled with `--color-text`, with the name kept as visually hidden text in the link. Its size is `--signature-height` and `--signature-ratio` in `root.css`.
- `src/style.css` holds the `@import`s in cascade order, and each `src/styles/*.css` stays under 250 lines. The page-local CSS is `src/pages/linkinbio/linkinbio.css`.
- Design tokens (colours, type scale, spacing, breakpoints 480 / 768 / 1024) live only in `src/styles/root.css`, light theme only. The palette is violet and lilac, as the artist likes: lilac-tinted neutrals, one violet accent (`--color-accent`, rebeccapurple `#663399`, a web-safe violet) and a soft lilac (`--color-accent-soft`) for the current page in the phone nav. All text pairs are AA or better (ratios are in the `root.css` comments); recheck contrast when changing a colour. The `theme-color` meta on every page repeats `--color-bg`, so change both together.
- Cascade layers are declared once in `root.css`: `reset, base, layout, components, utilities`. Each stylesheet wraps its rules in one of them.
- `src/script.ts` is the single script entry (`<script type="module" src="/script.js">`). It imports `initLightbox` from `src/scripts/lightbox.ts`, which opens the full image of a work in the `#lightbox` dialog from the `data-*` attributes on each `.work-open` button. Without JavaScript the thumbnails stay visible as inert buttons. On touch screens a horizontal swipe steps through the works (`swipeDistance` and `swipeSlope` at the top of `lightbox.ts`; the dialog has `touch-action: pan-y pinch-zoom`, so vertical scrolling and pinch zoom still work).
- `src/public/`: `robots.txt` (blocks AI crawlers, allows Googlebot and Bingbot, points at the sitemap), `sitemap.xml` (home, curriculum, contatti and linkinbio, not the error page), `.well-known/security.txt`, `favicon.ico`, `favicon.svg`, self-hosted `fonts/` (Figtree body, Besley headings) and `assets/` (`works/`, `portrait.webp` and `studio-01` to `04.webp`).
- `scripts/` holds the Node tooling behind the npm scripts: `check-release.mjs` (takes an optional directory, default `dist`), `lint-a11y.mjs`, `lint-links.mjs` and `serve-dist.mjs`.
- `minimaz.config.json` maps `pages`, `public` and `styles` to the `dist/` root, and also holds `input.externals` (the icon font), `output.replace` (the tokens) and `serve.port`. CSS is bundled into one minified `style.css`. JS is minified, but sitekit keeps each module separate: `dist/script.js` imports `./scripts/lightbox.js`.

## Build-time replacements

Values that repeat or change at launch live once in `output.replace` in `minimaz.config.json`, and the pages carry `__TOKEN__` placeholders that the build swaps in (same pattern as `zellerindustries-com` and `yamastavernagreca-it`):

- `__SITE_URL__` (canonical, og:url, og:image, twitter:image, JSON-LD `url` and `image`) and `__SITE_NAME__` (og:site_name, JSON-LD `name`).
- `__ROBOTS__`: the robots meta of the home, curriculum and contacts pages. It is `noindex,nofollow` for now; the error page keeps its own literal `noindex, follow`.
- `__EMAIL__`, `__PHONE_DISPLAY__`, `__PHONE_TEL__`, `__INSTAGRAM_URL__`, `__INSTAGRAM_HANDLE__` and `__LINKEDIN_URL__`: the contact details (contacts page, and the two profile URLs in the JSON-LD `sameAs`). The Instagram URL and handle are still the fakes `https://www.instagram.com/example` and `@example`; put the real values in `output.replace`.

`robots.txt`, `sitemap.xml` and `security.txt` keep the real domain written out, so a domain change also means editing those. A token with no entry in `output.replace` is a typo that reaches production: `check:release` fails on any `__TOKEN__` left in `dist/`.

## Icons

- The icon stylesheet is `src/styles/icons.css`. The self-hosted font keeps the CSP at `font-src 'self'`. It is about 134 KB, but a browser only fetches it on a page that shows an icon (the contacts page, and the lightbox once opened).
- In use: envelope, telephone, instagram and linkedin on the contacts page, images, person and envelope in the phone nav bar, and x-lg, chevron-left and chevron-right on the lightbox buttons.

## Content Security Policy

Every page has the same meta CSP: `default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self'; font-src 'self'; object-src 'none'; base-uri 'self'; form-action 'none'`. So there are no inline `<style>` blocks, `style=""` attributes, inline scripts or `javascript:` URLs, no CDN and no external origin: set sizes with CSS classes and the `width` and `height` attributes. The one inline script is the JSON-LD block on the home page. It is a data block (`type="application/ld+json"`), never executed, so `script-src` does not govern it (`deshart-it` does the same). Any real script must stay an external file.

## Images

- Gallery: masonry columns (CSS `column-count`, 1 / 2 / 3) with every work at its own proportions, so no cropping. WebP, the real `width` and `height` on every `img`, `loading="lazy"` below the fold.
- Portrait and studio photos: uniform 4:5 `object-fit: cover` crops (`--ratio-work`). On phones the curriculum portrait is capped at `--portrait-max-width-narrow` so the bio starts on the first screen; from 768px it uses `--portrait-max-width`.
- A work has a thumbnail `NN-thumb.webp` (fitted inside 600x750) and a full image `NN-full.webp` (fitted inside 1600x1600, never upscaled) in `src/public/assets/works/`. The lightbox reads the full size from `data-full-width` and `data-full-height` on the `.work-open` button.

## Before launch

No placeholder content is left. The originals sent by the artist live in `data/`, which is git-ignored and never built. The robots meta of the home, curriculum and contacts pages comes from `__ROBOTS__` in `output.replace` and is still `noindex,nofollow`.

`check:release` scans the built `dist/`. It flags every `[PLACEHOLDER]` marker, every fake contact value (`example.it`, `instagram.com/example`, `@example`, `linkedin.com/in/example`, `+390000000000`), every unresolved `__TOKEN__` and every robots `noindex` meta except the error page's. It is the launch gate: it fails until `__ROBOTS__` is changed. The error page (`src/pages/error/index.html`) keeps its `noindex, follow` meta permanently, since an error page must never be indexed, and `check:release` exempts it.

To launch:

- Put the real Instagram URL and handle in `output.replace` (`__INSTAGRAM_URL__`, `__INSTAGRAM_HANDLE__`).
- Set `__ROBOTS__` to `index, follow` in `minimaz.config.json`.
- Update the `lastmod` dates in `src/public/sitemap.xml`.
- Run `npm run check:release` and expect it to pass, then `npm run lint`, `npm run lint:a11y` and `npm run lint:links`.
- Make sure the web server routes error codes to `/error/?code=NNN`.

Content to confirm with the artist: the unit of Cookies (66x40, read as cm), the spelling of the curator "Nãgele" and that she agrees to the studio portrait. Her birthplace is Scafati (the November 2026 portfolio and CV agree). `03` Legami e tensioni (2025) is her degree thesis work. Two works in the portfolio have no photo file yet: Il nostro dolore (2023) and Untitled (2023, with Marco Graziano).

To add a work: resize the original outside the build, add `NN-thumb.webp` and `NN-full.webp`, and copy a `figure.work` item with the real `width`, `height`, `data-full-width` and `data-full-height`.

## Lint

- stylelint covers every CSS file under `src/` (the bundle and page-local CSS), cspell covers `src/pages/` with Italian and English dictionaries. `src/scripts/` is excluded from cspell.

## Deploy

The workflow (`.github/workflows/deploy.yml`) only builds: it does not run `check:release`, so run it locally before merging to `main`.

## Scope

@SCOPE.md

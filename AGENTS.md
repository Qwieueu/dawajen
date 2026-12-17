# AGENTS.md

## What this project is

A static mirror of https://bbfnftn.com/ (دلمون البحرين — متجر شركة دلمون للدواجن,
Bahrain poultry storefront). The source site is a client-side React SPA built with
Vite; this repo hosts its compiled production output directly. There is no build
step here.

## Architecture

- **No bundler in this repo.** `index.html` loads `assets/index-JTSzacnH.js`
  (React production bundle, content-hashed filename) and
  `assets/index-DYAkLw37.css`. Do not rename these files — the HTML references
  the hashed names.
- **Single screen, no router.** The SPA renders one storefront screen into
  `<div id="root">`. The `/* → /index.html` redirect in `netlify.toml` exists
  only as a SPA fallback (e.g. `/admin` resolves to the app, as on the source
  site).
- **Runtime data services are external and client-side:**
  - Firebase Realtime DB `esfgdr-default-rtdb.firebaseio.com` (orders/state).
  - Firebase Auth via Google securetoken endpoints (login screen).
  - Telegram Bot API endpoint string exists in the bundle (notification path).
  - `wa.me/97317608282` WhatsApp contact links.
- **Imagery:** local files live under `assets/products`, `assets/brand`,
  `assets/aistudio`. The bundle also hotlinks a few product images from
  `mazzratyhomedelivery.com` at runtime — those URLs are inside the bundle, not
  in this repo.

## Conventions

- Do not add a package.json build pipeline unless re-syncing from source; edits
  to app behavior live on the source project, not in this compiled bundle.
- `netlify.toml` publishes from the repo root (`publish = "."`); keep new static
  assets under `assets/` and cache headers will apply automatically.

## Syncing from source

If the source site is rebuilt, copy its new `index.html` (minus the
Netlify-injected HUD `<script>` at the bottom) and the renamed `assets/` files
here, and update the two `<script>`/`<link>` hashes in `index.html`.

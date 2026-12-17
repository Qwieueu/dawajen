# دلمون للدواجن — Delmon Poultry (bbfnftn.com mirror)

Full copy of the production site https://bbfnftn.com/ — the official storefront of
شركة دلمون للدواجن (ش.م.ب), Bahrain. It is an Arabic, RTL, single-screen React
SPA (Vite build) for ordering fresh poultry products with refrigerated delivery
and Benefit payment.

## What's here

- `index.html` — the SPA entry point (Arabic RTL, Tajawal font from Google Fonts).
- `assets/index-JTSzacnH.js` — the production React bundle (byte-identical to source).
- `assets/index-DYAkLw37.css` — the production stylesheet.
- `assets/products/*.png` — product images (whole chicken, fillet, wings, marinated, etc.).
- `assets/brand/*` — brand lockup and mark.
- `assets/aistudio/*` — promo/hero imagery and favicon.
- `netlify.toml` — static publish from repo root, SPA fallback (`/* → /index.html`), long-term immutable caching for `/assets/*`.

## Runtime services

The bundle is fully client-side and calls its own runtime services at run time:

- Firebase Realtime Database (`esfgdr-default-rtdb.firebaseio.com`) for order state.
- Firebase Auth (Google securetoken endpoints) for the login screen.
- `wa.me` links for WhatsApp order support.
- A handful of third-party product images are hotlinked from
  `mazzratyhomedelivery.com` by the bundle itself (not stored here).

## Run locally

It's plain static hosting — any static server works:

```bash
npx serve .
```

Or `netlify dev`, which also emulates the redirects and headers in `netlify.toml`.

## Roadmap

The site is a byte-for-byte copy of the current production build. Future work
(if the storefront evolves on the source site) is to re-sync the rebuilt
`assets/` and `index.html` from there, or rebuild the source project into this
repo directly.

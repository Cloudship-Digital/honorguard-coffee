# Honorguard Coffee landing page preview

A static web copy of the round 2 Figma design (page "V3 Gift Box: round 2" in https://www.figma.com/design/rxfxVlSZm7qSAnDnSAaGPF) plus the SEO/GEO content from `shopify/` (quick answer, December lot table, how it works, FAQ). It is for Joshua and Steven to review in a browser. It is not the store: the real page goes into Steven's Shopify theme from `shopify/`.

- Its own Cloudflare Worker, `honorguard-coffee` (`wrangler.jsonc`), static assets only. Workers Builds root directory: `preview`. Once connected it serves at https://honorguard-coffee.joshua-44f.workers.dev.
- `noindex` in the page, an `X-Robots-Tag` header (`public/_headers`) and `robots.txt` keep it out of search. Keep them: a public copy would compete with the real store page.
- Buttons link to the real product page on honorguardcoffee.com with the monthly plan (`selling_plan=690341675283`).
- Anything in [brackets] waits on Steven (order-by date, a real review, gift option, skip a month, shipping reach).
- Images: `public/img/`. The hero is an AI image (see `assets/ai-hero-images/README.md`); its bag label shows "pair veterans with service dogs", which the brief bans. The illustrations are AI drawings. The other photos come from the live site.
- Preview locally: `cd preview/public && python3 -m http.server 8000`, or `cd preview && npx wrangler dev`.
- After changing `styles.css`, bump `?v=` in `index.html`.

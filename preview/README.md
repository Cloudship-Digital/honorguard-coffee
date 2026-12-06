# Honorguard Coffee landing page preview

A static web copy of the Figma design, built to match it exactly: frame "V3 Gift Box (round 2)" (node 12:3) on page "V3 Gift Box: round 2" in https://www.figma.com/design/rxfxVlSZm7qSAnDnSAaGPF. Only what is in that frame goes on the page: nav, hero, mission, community, founder trust. Joshua builds the site out in Figma first; add sections here only after they exist there. Desktop is 1440px Figma pixels, scaled down on narrower screens; below 900px the same sections stack (Figma has no phone design yet). Seal and icons are SVG exports from Figma (`public/img/seal.svg`, `public/img/icons/`). It is for Joshua and Steven to review in a browser. It is not the store: the real page goes into Steven's Shopify theme from `shopify/`.

- Its own Cloudflare Worker, `honorguard-coffee` (`wrangler.jsonc`), static assets only. Workers Builds root directory: `preview`. Once connected it serves at https://honorguard-coffee.joshua-44f.workers.dev.
- `noindex` in the page, an `X-Robots-Tag` header (`public/_headers`) and `robots.txt` keep it out of search. Keep them: a public copy would compete with the real store page.
- Anything in [brackets] waits on Steven (order-by date, a real review).
- Images: `public/img/`. The hero is the AI kitchen v3 image (see `assets/ai-hero-images/README.md`); its bag label shows "pair veterans with service dogs", which the brief bans. The illustrations are AI drawings. The other photos come from the live site.
- Preview locally: `cd preview/public && python3 -m http.server 8000`, or `cd preview && npx wrangler dev`.
- After changing `styles.css`, bump `?v=` in `index.html`.

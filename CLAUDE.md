# Honorguard Coffee (Cloudship Digital client)

Working repo for Cloudship Digital's work on honorguardcoffee.com (a Shopify store, Dawn-based custom theme that Steven Ferguson owns). Cloudship's owner is Joshua: always "Joshua", never "Josh".

Nothing here deploys except `preview/`, a static review copy of the landing page design (its own Worker, `honorguard-coffee`, noindex; see `preview/README.md`). The live theme is Steven's: we hand him files in `shopify/` with install steps, and he installs and tests them. Never edit the live store, post ads, or send anything to Steven or anyone else without Joshua's approval of the exact text.

## Read first

- `docs/brand-brief.md`: the client brief. Source of truth. Its hard rules override the live site, which is stale where they disagree.
- `docs/brand-profile.md`: company profile and brand package (built from the brief plus research on the live site).

## Hard rules (check every page, ad, meta description and schema block)

- No donation percentage or forward promise; mission wording follows the approved shape in the brief.
- Name only the three partners: Guardian Paws Service Dogs, Heavy Hitters Project, Vital Roots Foundation.
- No "paired service dogs". No "Swiss Water" (decaf is "water process").
- "Nampa, ID" only, no street address, no phone number (email steven@honorguard.coffee).
- No Honorguard Foundation, Sable Warriors, B Corp, or claims of Idaho/local roasting.
- No emojis. Brand name is "Honorguard Coffee" (one word).
- Never change a product handle or URL (printed QR codes point at them); 301 if unavoidable.
- The subscription is "Venus' Rare Ground: Coffee of the Month". Make "coffee" unmistakable in titles and schema (dog names get mistaken for dog food).
- Appstle subscriptions are fragile in the theme: any template change must be tested against the widget.
- Out of scope: office coffee, wholesale, coffee cart pages.

## Layout

- `docs/research/`: discoverability (SEO/GEO), Meta ad teardown, StoryBrand notes.
- `docs/keyword-next-steps.md`: keyword research steps for Joshua.
- `ads/meta-rare-coffee/`: creative brief and ad concepts (drafts; not launched).
- `preview/`: static review copy of the landing page (Cloudflare Worker `honorguard-coffee`).
- `shopify/`: landing page section and template for `/pages/rare-coffee-of-the-month`, with `INSTALL.md`.

## Current state

`docs/SUMMARY-and-next-steps.md` is the overview of the Q4 2026 work and the to-do list; start there. Figma: vision board https://www.figma.com/board/LV2OnuK9aLSHrk1iELyJ5Q/Honorguard-Coffee and landing page designs (3 versions) https://www.figma.com/design/rxfxVlSZm7qSAnDnSAaGPF

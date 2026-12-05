# Honorguard Coffee: Q4 Rare Coffee of the Month, findings and next steps

Written 5 December 2026 for Joshua. This pulls together the four research files, the Figma work and the Shopify page files into one place. Every detail lives in the linked files; this is the map and the to-do list.

## TL;DR

- **The biggest blocker for Christmas: there is no gift option.** The subscription is monthly pay-as-you-go only (10% off). No prepaid 3, 6 or 12 month plan, no gift plan, no gift card. Steven needs to switch on a prepaid gift plan in Appstle (it may be half set up already) or we sell "ship it to them" at checkout.
- **Christmas sales come from the Meta ad. The new page builds search and AI visibility from Q1 onward.** A page will not rank in Google within three weeks.
- **Nobody in the 10 competitor ads states a Christmas order-by date.** Honorguard roasts to order, so the deadline is both true and a reason to buy now without a discount. The order-by date has to be confirmed first (see conflicts below).
- **The live site breaks the brand brief in many places.** It says "25%" of profits, names organizations outside the three partners, makes "paired service dog" claims and uses "Be the Hero". The policy pages show a Cheyenne, WY address and a phone number. The subscription goes by 9 names across 5 URLs. This is a cleanup job for Steven, listed in `brand-profile.md` section 4.
- **Built so far:**
  - The vision board, tidied into three sections.
  - Three Figma designs of the hero, mission and founder sections.
  - A drop-in Shopify landing page with install steps.
  - A Meta creative brief with 3 concepts.
  - A keyword research method.
  - StoryBrand notes with a draft BrandScript.

## Links

- Figma vision board (tidied): https://www.figma.com/board/LV2OnuK9aLSHrk1iELyJ5Q/Honorguard-Coffee
- Figma landing page, 3 versions: https://www.figma.com/design/rxfxVlSZm7qSAnDnSAaGPF
- Repo files:
  - `docs/brand-brief.md`: the client brief as supplied, the source of truth
  - `docs/brand-profile.md`: company profile, brand package, the subscription today, site discrepancies, 16 questions for Steven
  - `docs/research/discoverability-coffee-of-the-month.md`: SEO and answer engine criteria, competitors, build checklist
  - `docs/keyword-next-steps.md`: step-by-step keyword research with Keyword Planner and Search Console, 48 seed keywords, AI citation checks
  - `docs/research/meta-ad-teardown.md`: 10 verified ads with links, patterns
  - `ads/meta-rare-coffee/creative-brief.md`: audiences, budget, 3 concepts, UTMs, test plan
  - `docs/research/storybrand-storytelling.md`: SB7, one-liners, BrandScript, wireframe, Klaviyo email drafts
  - `shopify/`: the landing page section, template and `INSTALL.md`

## 1. The company (from `brand-profile.md`)

- Honorguard Coffee is a veteran-owned (96%) specialty coffee company in Nampa, ID, founded April 2023 by Steven Ferguson and John, both Marine veterans.
- It sells roasted-to-order coffee online through a Coffee Collective run by Temecula Coffee Roasters.
- The coffees are named after military working dogs. Venus, Steven's service dog, is the face of the brand and the namesake of the subscription.
- Brand colors and fonts, read from the live theme (not yet confirmed by Steven):
  - Colors: #191614 (near black), #221E1B, #F1E9DC (canvas), #C39A5B (brass), #A1070D (red)
  - Fonts: Barlow Condensed for headings, Barlow for body text
- **The subscription today:** "Venus' Rare Ground: Coffee of the Month", `/products/single-origin-coffee-of-the-month`.
  - Price: $26 one-time, or $23.40 a month on subscription.
  - Bag and grind: 12 oz; whole bean, drip or coarse.
  - Shipping: free, per the page.
- **December's coffee:** Java Kayumas Natural from East Java, Indonesia.
  - Producer: a cooperative of small family farms.
  - Process and roast: natural, medium.
  - Tasting notes: guava, cherry, dark chocolate, baking spice, lime.
  - The current page calls it a "microlot". By the brief's definition it isn't one (it's a cooperative lot), so the page needs fixing.
- The Appstle plan group is still named "Rags' Rare Roasts" internally.
- No independent reviews or press were found. Facebook, Instagram and TikTok could not be read by the agent.

## 2. Discoverability (from `discoverability-coffee-of-the-month.md`)

The top 5 criteria for this page, in order of impact:

1. **One purchasable entity.** The subscription currently has at least four live URLs. Keep the product URL as the place to buy (QR codes point at it) and make `/pages/rare-coffee-of-the-month` the one club page. 301 the old microlot page once Steven confirms no QR code points to it, and rename the Appstle plan.
2. **A plain-fact answer block, lot table and visible questions at the top, in the server-rendered HTML**, not hidden in the Appstle JavaScript or in accordions. Google dropped FAQ rich results in May 2026, so the questions are there for answer engines.
3. **Entity clarity.**
   - Fix the Organization schema: trailing space in the name, empty `sameAs` entries, no TikTok.
   - Add the founder and founding date.
   - Name the three partners in visible text.
   - This also guards against the old Folds of Honor confusion. The agent's search found no confusion today, but it could not see a Google results page, so recheck by hand.
4. **Third-party mentions.** "Best coffee subscription" roundups, veteran-owned lists, Reddit and YouTube decide which brands AI engines name.
5. **Monthly freshness.** Each month: update the lot, the "Updated" line, the archive and the blog post.

Recommended title: `Rare Single Origin Coffee of the Month Club | Honorguard Coffee`. The H1 in the Shopify file is "Rare Single Origin Coffee of the Month Club".

## 3. Keywords: what you do next (from `keyword-next-steps.md`)

1. Paste the 48 seed keywords (commercial, gift, informational, brand/mission) into Keyword Planner and export volume and competition for Idaho plus the states we ship to.
2. In Search Console, filter Queries for "subscription", "month", "single origin", "gift" and "veteran" over 16 months, and look at the product page's queries.
3. Check Google Trends for "coffee subscription gift" against "coffee of the month club" (December spike), and record autocomplete and People Also Ask for the top 10 seeds.
4. Run the 12 AI prompts in ChatGPT, Perplexity and Gemini (for example "best single origin coffee subscription", "veteran owned coffee subscription"). Record who gets named and cited, then repeat monthly.
5. Pick one primary target (likely "single origin coffee subscription") and 5 to 8 supporting terms for the page and the monthly blog posts.

## 4. Meta ads (from `meta-ad-teardown.md` and `creative-brief.md`)

All 10 were seen in the Meta Ad Library on 5 Dec 2026. The agent read the text, but could not see images or video, so open the links to view the creative. Some ads switch between active and inactive; if a direct link is empty, use the brand search link in the teardown.

1. Bean Box, "You've given Bean Box before": https://www.facebook.com/ads/library/?id=1021921413502034
2. Bean Box, "This one's for you": https://www.facebook.com/ads/library/?id=2438619183212539
3. Atlas Coffee Club, "Month after month after month": https://www.facebook.com/ads/library/?id=996089893571715
4. Atlas Coffee Club, "Why I'm giving up Big Coffee": https://www.facebook.com/ads/library/?id=1178046331316189
5. Big Island Coffee Roasters, "Hawaiian Coffee of the Month Club": https://www.facebook.com/ads/library/?id=1161558052974962
6. Carrabassett Coffee, "A pound a month every month": https://www.facebook.com/ads/library/?id=1125700666845778
7. Trade, "the nation's hidden-gem roasters": https://www.facebook.com/ads/library/?id=1029248786131306
8. Intelligentsia, "The Gift That Gets Opened Every Morning": https://www.facebook.com/ads/library/?id=2250558045879039
9. Grounds & Hounds, "Coffee with a cause": https://www.facebook.com/ads/library/?id=677068884876311 and https://www.facebook.com/ads/library/?id=1091182323296069
10. Aerial Resupply (veteran-owned), "They seem to like it. You might too.": https://www.facebook.com/ads/library/?id=1735845144774302

Supporting examples, mostly ones to avoid:
- Cometeer advent: https://www.facebook.com/ads/library/?id=1359170459506936
- Warpath: https://www.facebook.com/ads/library/?id=1780595539687332
- Australian Warfighters, an example of the banned donation percentage: https://www.facebook.com/ads/library/?id=740840278313882

**Patterns:**
- The gift is the monthly delivery, said in one line ("the gift that gets opened every morning").
- One checkable proof point beats adjectives.
- Big brands lead with discounts and creator videos; small and cause brands sell on story and product.
- Brands often pair "for them or for you" so the ad still works after the shipping cutoff.
- No one states a Christmas order-by date.

**The three concepts:**
1. "Order by [ORDER-BY DATE]" (gift-led)
2. "Steven and Venus" (founder story)
3. "One Single Origin a Month" (the coffee itself)

The agent suggests $1,500 to $3,500 over about 10 days. Audiences: the states we ship to, Klaviyo lookalikes and retargeting, excluding current subscribers. Nothing has been built in Ads Manager.

## 5. StoryBrand (from `storybrand-storytelling.md`)

- In StoryBrand the customer is the hero, but only as a role in the planning document. The page copy never calls them a hero, so the brief's rule holds.
- The "villain" is the guesswork gift: buying coffee for someone without knowing what they like.
- Honorguard is the guide (empathy plus authority: Marine founders, specialty grade, roasted to order).
- The plan is three steps.
- Stakes stay mild and true (an unused gift, a missed order date).
- Best one-liner draft: "Stuck on a gift for the coffee drinker? A new specialty-grade single origin every month, roasted to order and shipped to them. One order, [3 / 6 / 12] months of good coffee." This only works once prepaid plans exist.
- The file also has a section-by-section page plan and six Klaviyo gift emails. Emails to customers need your and Steven's approval of the wording.

## 6. Design (Figma)

**Vision board:** tidied into three labeled sections:
1. Missions told well
2. Design inspiration
3. Honorguard today

Every image is captioned. The empty background square was removed and the loose direction note moved to the top. Bean Box's mission section and curator section are flagged as the models for our mission and founder sections.

**Landing page file:** three versions of the hero, mission and founder sections, all using the real site photos of Venus and Steven:

- **V1 Field Post:** light canvas, split hero with Venus and a "this month" card, Bean Box style four-column mission, founder letter with facts. Closest to today's brand.
- **V2 Night Roast:** dark and cinematic (Onyx feel). Full-bleed Venus photo, serif headlines in Cormorant Garamond, brass accents, the donated figure shown large.
- **V3 Gift Box:** Christmas push. Trade style card over the product photo, red "Order by" badge, gift-first buttons, red donation band, Bean Box style round founder portrait with checklist. Depends most on the gift option.

The notes card in the Figma file lists the placeholders and rules. Cormorant Garamond is a new accent font, a proposal for Steven.

## 7. Shopify page (`shopify/`)

- One section plus one page template for `/pages/rare-coffee-of-the-month`, styled like V1. Restyle it once you pick a version.
- The price is read from the product. The lot table, order-by date, donated figure and gift copy are editable fields.
- It includes 10 visible questions and WebPage JSON-LD pointing at the product.
- No Appstle widget on this page: the buttons go to the product page with the monthly plan selected. That avoids the theme fragility.
- `INSTALL.md` walks Steven through installing it on a duplicate theme and testing it with a test subscription order.

## 8. Conflicts and facts to settle

| Item | What we have | Who decides |
|---|---|---|
| Christmas order-by date | Ad agent assumed Dec 14 to 16. Discoverability agent suggests about Dec 11 (USPS Ground Advantage cutoff Dec 17, plus roast and ship days). | Steven with Temecula |
| Gift option | None today | Steven (Appstle) |
| Donated figure | Product page: $2,267.23 (as of 2 Nov 2026). Old microlot page: $767 for 2025. Some FAQ copy: "over $2,000". | Steven, plus whether a figure may appear at all |
| Shipping reach | Brief: "more than 20 states". Product page: "anywhere in the US", free. | Steven |
| Skip a month | The site says you can skip or swap; the Appstle plan (STARTER) may not allow it | Steven |
| "Microlot" wording | December is a cooperative lot, not a microlot | Fix the product meta title and description |
| Steven's face in the founder photo | Shown unblurred on the live site | Steven confirms he's happy with the photo |
| Brand colors and fonts | Read from the theme | Steven confirms |
| Final URL | `/pages/rare-coffee-of-the-month` recommended | Steven |

## 9. Best next steps

**This week (for Christmas):**
1. Joshua sends Steven the questions in section 8 (one email, Joshua approves the wording first). Most urgent: the gift option, the order-by date and the donated figure.
2. Joshua picks a Figma version (or a mix), then Steven reviews it.
3. Steven turns on a prepaid gift plan in Appstle, or we commit to "ship to them" for this year.
4. Install the landing page on a duplicate theme (`shopify/INSTALL.md`), restyle it to the chosen version, test the Appstle checkout and publish.
5. Build the Meta campaign from `creative-brief.md` once the date and gift path are confirmed. Launch by about Dec 8 to get a full 7 to 10 days before the cutoff, then switch to "for you" or New Year copy after it.
6. Fix the product page's meta title and description ("microlot" and the doubled shop name), without changing the URL.

**Q1:**

7. Site cleanup against the brief:
   - remove "25%"
   - remove the unapproved organizations and "paired service dog" claims
   - remove "Be the Hero"
   - remove the address and phone number from the policy pages
   - remove the old "Honor Guard" spelling
   - fill in the empty shipping policy page
8. Consolidate the subscription names and URLs: rename the Appstle plan, 301 the old pages, update the navigation.
9. Fix the Organization schema and set up Bing Webmaster Tools. Check that AI crawlers aren't blocked.
10. Run the keyword method and the AI citation check, then set the monthly routine: lot update, blog post, founder update.
11. Outreach for roundup and veteran-owned lists, partner backlinks, a reviews app. Nothing is sent without approval.
12. Klaviyo gift and nurture emails from the StoryBrand drafts, after wording approval.

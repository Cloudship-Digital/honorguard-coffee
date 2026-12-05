# Discoverability research: rare / single origin coffee of the month page

Prepared by Cloudship Digital for Honorguard Coffee, 5 December 2026.
Scope: the planned landing page `/pages/rare-coffee-of-the-month` for "Venus' Rare Ground: Coffee of the Month", ranking in Google Search and getting cited by generative engines (Google AI Overviews and AI Mode, ChatGPT search, Perplexity, Gemini, Copilot).

`docs/brand-brief.md` overrides anything here. Where classic SEO and answer-engine optimization disagree, this document follows the brief and picks the answer-engine option.

How to read the evidence labels:
- **Primary**: the platform's own documentation (Google Search Central, Schema.org, Shopify, OpenAI, Perplexity, Microsoft, USPS).
- **Study**: published research with a stated method. Most AI-citation studies are run by SEO software vendors; they are marked as vendor studies and they disagree with each other. Treat them as direction, not law.
- **Observed**: what we fetched or searched on 5 December 2026. Search results change daily.

---

## 0. What we found on the live site first (read before building)

These were observed on honorguardcoffee.com on 5 December 2026 and change the plan.

1. **The subscription already has at least four URLs.** The brief says "one subscription, one URL"; today it has:
   - `/products/single-origin-coffee-of-the-month`: the buyable product. Title "Venus' Rare Ground Coffee of the Month | Honorguard Coffee", H1 "Venus' Rare Ground: Coffee of the Month", self-canonical, `ProductGroup` + `Offer` JSON-LD from Shopify's `structured_data` filter, Appstle widget, a Questions section. This is in good shape.
   - `/pages/rare-grounds-microlot-of-the-month`: title "Rare Grounds: Microlot of the Month" (an old name), H2 "Rare Ground: The Monthly Single Origin Coffee Subscription". Indexable, no `noindex`.
   - `/pages/rare-ground-archive` plus monthly pages (`/pages/microlot-march-2026`, `/pages/rare-ground-rwanda-jarama-april-2026`, `/pages/rare-ground-bolivia-san-juan-may-2026`).
   - The planned `/pages/rare-coffee-of-the-month` (currently 404) would be a fifth.
2. **The Appstle selling plan group is still named "Rags' Rare Roasts"** in the product JSON (`/products/single-origin-coffee-of-the-month.js`). That name can surface in the subscription widget, cart, checkout, customer portal, and in product data Shopify shares with AI channels. Rename it in Appstle to "Venus' Rare Ground: Coffee of the Month" (rename only; do not delete and recreate the plan, which could orphan existing subscribers).
3. **Organization JSON-LD on every page is malformed for entity purposes:** `"name": "Honorguard Coffee "` (trailing space) and a `sameAs` array full of empty strings, with only Facebook and Instagram filled in and TikTok missing. This comes from the theme's social settings.
4. **The homepage H1 is empty** (an empty `<h1>` tag). Not this page's job, but it weakens entity clarity site-wide.
5. **Facts disagree between pages.** The product page says "Since founding in 2023 we've donated $2,267.23 (as of 2 Nov 2026)"; the old microlot page says "$767 donated to veteran nonprofits in 2025 and we're just getting started" and has headings "What 1,000 Subscribers Makes Possible" and "Be One of 1,000." The last three risk the brief's "no forward promise" rule and should be checked with Steven before that page is redirected or reused.
6. **No gift product and no prepaid plan exist yet.** The only selling plan is "Monthly Subscription" with a percentage discount. "Coffee subscription gift" searches are therefore not winnable this December without a new purchase option (see section 3).

**Decision needed from Steven before the build** (it is an open item in the brief):
- Recommended: keep the product URL as the place where the coffee is bought (it is the only URL eligible for Google merchant listings and the one Shopify Catalog sends to AI shopping channels), and make `/pages/rare-coffee-of-the-month` the single club landing page that explains the club, shows this month's lot, compares options, answers questions, and carries a working buy box or a prominent "Subscribe" link to the product. Then 301 `/pages/rare-grounds-microlot-of-the-month` to the new page (Shopify admin: Online Store, Navigation, URL Redirects). This is a page, not a product, so the "never change product URLs" rule is not touched; but first confirm no printed QR code points at that page.
- Give the two URLs different jobs so they do not compete: the landing page targets the category ("rare / single origin coffee of the month club", "coffee subscription gift", "veteran owned coffee subscription"); the product page targets "this month's coffee" and the buy action. Each links to the other with descriptive anchor text.
- Monthly lot pages stay as the archive (they are the "freshness" and "first-hand" evidence) and each links up to the landing page.

---

## 1. Discoverability criteria in 2026, by area

### 1a. What the platforms themselves say (primary sources)

**Google (AI Overviews, AI Mode, classic results).** Google's "Optimizing your website for generative AI features on Google Search" guide (published 15 May 2026, absorbed the older "AI features" page on 2 December 2026):
- To appear at all, "a page must be indexed and eligible to be shown in Google Search with a snippet", and the site must be included in Search generative AI features in Search Console.
- AI features run on the core ranking and quality systems with grounding and "query fan-out"; Google treats "AEO" and "GEO" as SEO.
- Content advice: first-hand, non-commodity information ("don't just recycle what others on the internet have already said"), accurate and up-to-date facts, clear headings and sections.
- Mythbusting: no llms.txt, no special schema, no chunking into tiny pieces, no rewriting for AI, and chasing inauthentic mentions "isn't as helpful as it might seem". Structured data is still recommended for rich results.
- Ecommerce: Merchant Center feeds and Google Business Profile help products appear in AI responses.
- Measurement: the Search Console Generative AI performance report (announced 3 June 2026, worldwide from 1 September 2026) shows clicks, impressions and CTR from AI Overviews and AI Mode by page, country, date and device. Insights query groups with "impression share" for generative AI began rolling out around 1 December 2026 (secondary coverage; small properties may not see it).

**Google structured data changes that matter here:**
- **FAQ rich results are gone.** Google deprecated them on 8 May 2026 (stopped showing 7 May 2026) and removed the documentation on 15 June 2026. FAQPage markup no longer earns a rich result in Google. Visible Q&A on the page is still valuable for answer engines (see Microsoft below); FAQPage JSON-LD is now optional and low priority.
- **Merchant listings** (Product + Offer): only "pages where a shopper can purchase a product" are eligible; Product markup is for single-product pages, not category or landing pages. Required: `name`, `image`, `offers` (an `Offer`, not `AggregateOffer`) with `price` above zero and `priceCurrency`. Recommended: `brand`, `description`, `sku`/`gtin`, `aggregateRating`/`review`, `shippingDetails`, `hasMerchantReturnPolicy`, member/strikethrough pricing via `UnitPriceSpecification`. Shipping and return policies are now best declared once at Organization level (`hasShippingService`, `hasMerchantReturnPolicy`), with Merchant Center settings taking precedence over markup.
- Google's merchant listing docs **do not mention subscriptions**. Schema.org has `UnitPriceSpecification.billingDuration`, `billingIncrement` and `billingStart` for subscription pricing, but Google does not document using them. Merchant Center has a `subscription_cost` feed attribute, but Google's help page restricts it to approved countries and categories and it is aimed at contract subscriptions (phones, plans). Do not rely on schema for the subscription price; state the subscription price in visible text.
- **Organization** markup: put it on the homepage or one about page; `sameAs`, `logo`, `url`, `name`, `alternateName`, `description`, `email`, `foundingDate` help Google "disambiguate your organization from other organizations". This is the main lever for the Folds of Honor confusion noted in the brief.
- **Review snippets**: on 24 July 2026 Google added a guideline against fake and undisclosed incentivized reviews.

**OpenAI (ChatGPT search and shopping).**
- `OAI-SearchBot` decides whether a site can appear in ChatGPT search answers: "Sites that are opted out of OAI-SearchBot will not be shown in ChatGPT search answers." `GPTBot` is training only; `ChatGPT-User` is user-initiated fetching.
- ChatGPT shopping uses "structured metadata from first-party and third-party providers" and ranks merchants on "availability, price, quality" and whether they are the maker or primary seller. **Shopify merchants are already integrated through Shopify Catalog**; review summaries come from public review sites.

**Perplexity.** `PerplexityBot` surfaces and links sites in results and should be allowed in robots.txt; `Perplexity-User` is user-triggered.

**Microsoft (Bing, Copilot).** "Optimizing your content for inclusion in AI search answers" (Microsoft Advertising blog, 8 October 2025, written by a Bing team member):
- Align title, H1 and meta description.
- "Don't hide important answers in tabs or expandable menus": AI systems "may not render hidden content".
- Q&A pairs can be lifted "word for word"; use lists and comparison tables; avoid walls of text, PDFs and key facts only in images.
- It even says to be cautious with em dashes and decorative symbols, which matches the brand rules.

**Shopify agentic storefronts.** Shopify's help center lists ChatGPT, Google AI Mode and Gemini, Microsoft Copilot and Meta as agentic channels fed from Shopify Catalog, on by default for eligible stores and managed under Sales channels, Agentic. Honorguard's robots.txt and sitemap already show Shopify's agentic discovery files (`sitemap_agentic_discovery.xml`, `/agents.md`, UCP endpoint), so the store is in that program. Product titles, descriptions and selling-plan names flow into these channels, which is why the "Rags' Rare Roasts" plan name matters.

### 1b. What studies say about AI citations (vendor studies unless stated)

- **Academic:** "GEO: Generative Engine Optimization" (Aggarwal et al., KDD 2024, arXiv 2311.09735) found content changes such as adding citations, quotations and statistics raised visibility in generative engine answers by up to 40% in their test setup, with effects varying by domain. Lab conditions, 2023 engines.
- **Ahrefs (vendor), 75,000 brands, May 2025 and 12 December 2025:** brand visibility in AI Overviews, AI Mode and ChatGPT correlated most with off-site signals: YouTube mentions (about 0.74), branded web mentions (0.66 to 0.71), branded anchors (0.51 to 0.63), branded search volume (0.35 to 0.47). Domain Rating and backlinks were weaker. Sample limited to domains with DR above 40, so small brands like Honorguard are outside it. Correlation, not causation.
- **Citation source mixes (vendor studies, 2026, conflicting):** several studies rank Reddit as the most-cited domain on Perplexity and AI Overviews; Ahrefs' November 2026 data puts Wikipedia first for ChatGPT (10.1%) ahead of Reddit (6.2%); listicles and comparison articles are a large share of ChatGPT citations in one study and falling on Perplexity in another. The consistent pattern: third-party roundups, Reddit threads and YouTube shape which brands get named; the brand's own page is what gets cited for facts about the brand.

### 1c. The criteria, grouped

**On-page**
| Criterion | What good looks like for this page | Evidence |
|---|---|---|
| Title tag | Category phrase + brand, about 60 characters, "coffee" unmistakable | Microsoft alignment advice; brief (dog names confused with dog food) |
| H1 | Same idea as the title, includes the exact product name | Microsoft |
| Direct-answer block | 40 to 80 words directly under the H1, plain facts: what it is, price, size, freshness, cancel terms, who sells it | Brief; Microsoft Q&A advice; Google "clear structure" |
| This month's lot, visible | Origin, region, producer, process, elevation, varieties, tasting notes, roast level, month and year | Google first-hand, non-commodity content; GEO study (specific facts) |
| Spec / comparison table | Rare Ground vs one-time bag vs (future) gift option; and Honorguard vs typical club on verifiable points only | Microsoft tables |
| Visible Q&A section | 6 to 10 real questions, answers visible (not accordion-only) | Microsoft hidden-content warning; FAQ rich results gone, so this is for answer engines |
| Freshness signals | "December 2026 lot" in visible text; "Updated" date; monthly change; archive links to past lots | Google "keep important information accurate and up to date" |
| E-E-A-T / founder | Short founder line from Steven (first person), Marine veteran, why he picks the lots; who roasts (the Temecula Coffee Roasters collective wording) | Google people-first content; brief |
| Mission, approved wording | One line, approved shape, three named partners | Brief; entity association |
| Images | Real bag and Venus photos with descriptive alt text; key facts never only in images | Microsoft; Google image guidance |

**Technical**
| Criterion | Recommendation |
|---|---|
| Page vs product | Product URL stays the buy target and keeps Product schema; the landing page is a `WebPage` with `about`/`mainEntity` pointing at the product `@id` (see checklist). Do not put a second full Product block on the page unless the page itself has a working add-to-cart for that product. |
| Canonical | Both pages self-canonical. Do not canonical the product to the page (it would remove the product from merchant listings) or the page to the product (it would make the new page pointless). |
| Subscription in schema | Show subscription price, discount and cancel terms in visible text. Optionally add a second `Offer` or `UnitPriceSpecification` with `billingDuration`, but Google does not document support; treat as optional. |
| FAQPage JSON-LD | Optional. No Google rich result since May 2026. Other engines read visible text; markup is harmless if it matches the visible Q&A exactly. |
| Organization | Fix name, `sameAs` (Facebook, Instagram, TikTok, YouTube when it exists), add `logo`, `foundingDate` 2023-04, `email`, `description`, `founder` (Steven Ferguson). One block, on the homepage, rendered once. |
| Merchant Center / free listings | Confirm the Google & YouTube Shopify app feed includes the Rare Ground product, shipping (free) and return policy are set in Merchant Center, and the product title says "coffee". |
| App-rendered content | Appstle renders its widget with JavaScript from an app embed; its docs say the widget only shows outside product pages on Business+ plans. Anything that must be read by crawlers (price, subscribe discount, cancel terms) must also be in server-rendered Liquid text, not only inside the widget. |
| Crawler access | robots.txt is Shopify default and allows all. Keep `OAI-SearchBot`, `PerplexityBot`, `Bingbot`, `Googlebot` allowed; check Cloudflare or any bot protection is not blocking them. Search Console: confirm the site is included in generative AI features. |
| Bing | Verify in Bing Webmaster Tools, submit the sitemap; its AI Performance report shows Copilot citations. |
| Speed / CLS | Dawn is light; test the page after Appstle and review apps are added. |

**Off-page**
| Criterion | Why | First moves |
|---|---|---|
| Inclusion in "best coffee subscriptions" roundups | These pages dominate the SERP and AI answers for every commercial query we ran (section 2) | Pitch the coffee of the month to writers of veteran-owned and gift roundups; send a sample offer, never pay for placement without disclosure |
| Veteran-owned lists | AARP, GI Jobs, Military Spouse, Fox News run "veteran-owned coffee" lists; Black Rifle and Victory dominate | Ask to be added with a factual one-paragraph blurb and the 96% veteran-owned fact |
| Reviews | Google review snippets and ChatGPT review summaries come from public reviews | Product reviews app with genuine, non-incentivized reviews on the product page |
| Reddit | Most-cited domain in several studies for Perplexity and AI Overviews | Steven answers questions in r/coffee-style threads as himself, disclosed; no astroturfing (Google calls inauthentic mentions unhelpful, Reddit bans it) |
| YouTube | Strongest correlate in Ahrefs' 2025 study | The planned founder video series: one short video per monthly lot, linked from the landing page |
| Entity associations | Fixes the Folds of Honor confusion | Ask Guardian Paws Service Dogs, Heavy Hitters Project and Vital Roots Foundation to list Honorguard Coffee with a link on their supporter pages |

### 1d. Top five criteria for this page (ranked by expected impact)
1. **One clear, purchasable entity**: consolidate the subscription URLs, rename the "Rags' Rare Roasts" plan, give page and product distinct jobs.
2. **Plain-fact answer block and visible spec/Q&A** at the top: what it is, price, size, freshness, cancel terms, this month's lot details.
3. **Entity clarity**: correct Organization schema with `sameAs`, founder and the three named partners in visible text.
4. **Third-party mentions**: roundups, veteran-owned lists, YouTube, Reddit; this is where AI engines decide which clubs to name.
5. **Monthly freshness**: lot details change every month on both page and product, with a dated archive entry and blog post per lot.

---

## 2. What the SERPs and answer engines show (observed 5 December 2026)

Method: US web search tool queries on 5 December 2026, plus direct fetches of the ranking pages. The search tool does not display Google AI Overviews, so AI Overview contents were not observed; the manual check in `docs/keyword-next-steps.md` covers that. Treat the lists as a snapshot.

| Query | What dominates | Common pattern |
|---|---|---|
| best coffee of the month club | Roundups: Bean Box's own blog roundup, Yahoo/Rolling Stone, Corner Coffee Store, Taste of Home, Homegrounds review of Atlas, Real Homes, Quartz/Reader's Digest; Atlas Coffee Club homepage and single-origin landing page; a "Coffee of the Month Club vs Black Rifle" comparison page | Listicles with a winner per category ("best for gifting", "best for beginners"), prices, bag sizes; brand homepages with "#1" claims |
| rare coffee subscription | Blue Bottle (Exceedingly Rare), Good Boy Bob "Rare Coffee Subscription", Paradise Roasters "Rare Coffees Tour", Colonna "Rare", The Morning Movement, Big Island Coffee Roasters, Afar roundup | Product pages with "Rare" in the H1, varieties named (Geisha, eugenioides), published schedule of lots |
| single origin coffee subscription | Counter Culture "Single-Origin Subscription" product pages (several URLs), shop.app listings for many roasters, America's Test Kitchen review, Saveur roundup, Verve "Roaster's Choice Single Origin Subscription", Sightglass, Crema | Product page whose H1 contains "single origin subscription"; Shopify product pages also appear via shop.app |
| coffee subscription gift | Trade "Coffee Gift Subscription" product page, Peet's 3/6/12 month gift pages, Counter Culture holiday gift page, Uncommon Goods, Driftaway gifts, Bean Box, Paradise, Craft Coffee, Rolling Stone deal post | Prepaid 3/6/12 month options, email or printable gift, recipient sets address later, no auto-renew |
| veteran owned coffee subscription | AARP "5 Veteran-Owned Gourmet Coffee Brands", Black Rifle (FAQ, ID.me discount), Military Spouse, Fox News deals, Cratejoy review of Victory Coffees, GI Jobs list, BevNet | Lists by trusted publishers; Black Rifle owns the brand space; very few subscription product pages rank |

Note: shop.app (Shopify's Shop app) listings appear for single origin subscriptions, so Honorguard's product data on Shop matters for this query too.

### Competitor page patterns (fetched 5 December 2026)
| Brand / URL | Title tag | H1 | Schema seen | Notable structure |
|---|---|---|---|---|
| Atlas Coffee Club, homepage | "Atlas Coffee Club® \| The Best Coffee Subscription, Rated #1" | "Try coffee from around the world" | Organization, WebSite | How it works; what each box includes; first-bag discount |
| Atlas, `/pages/lp-single-origin-1a-pse` | "Freshly Roasted Single Origin Coffee for the Perfect Cup" | none | Organization | Paid-search landing page: "top 1%", roasted fresh, "Recommended by" press logos |
| Bean Box, `/coffee-gifts/coffee-of-the-month-club` | "Coffee of the Month Club Gift: 3, 6 or 12 Months \| Bean Box®" | "Curator's Coffee of the Month Club" | Product, Offer, AggregateRating, Review, Person, Breadcrumb | Gift terms in the title; reviews on page |
| Bean Box, plan configurator | "Bean Box® \| Configure Your Coffee Subscription" | "Your Coffee Plan" | Breadcrumb | Plan FAQs |
| Trade, `/pages/subscribe` | "Coffee Subscription from America's Best Roasters \| Trade Coffee" | "Treat yourself to better coffee" | FAQPage, Organization | Quiz flow; "435,000+ coffee drinkers"; guarantee |
| Trade, `/products/coffee-gift-subscription` | "Coffee Gift Subscription \| Trade Coffee" | "Coffee Gift Subscription" | Product, Offer, UnitPriceSpecification, OfferShippingDetails, AggregateRating, FAQPage | The most complete schema seen; how it works; corporate gifting; reviews |
| Counter Culture, single-origin product | "Single-Origin Subscription - Two Bags - Counter Culture Coffee" | "Single Origin Series" | Product, Offer, Breadcrumb | "Coming in your next delivery"; "Coffees for this week" (freshness) |
| Counter Culture, `/pages/holiday-gift-subscription` | "Holiday Gift Subscription" | "Gift Coffee on Repeat to Your Favorite Coffee Lover" | Organization | Separate seasonal page listing gift options |
| Verve, Roaster's Choice Single Origin | "Verve Coffee \| Roaster's Choice Single Origin Subscription" | same as product name | Product, Offer | Subscription FAQ, calculator |
| Paradise Roasters, Rare Coffees Tour | "Rare Coffee Subscription: Eugenioides, Geisha & Exotic Origins \| Paradise Roasters" | "Rare Coffees Tour" | Product, Offer | Title uses the query, H1 uses brand name; "2026 Subscription Schedule" |
| Big Island Coffee Roasters | "Best Hawaiian Specialty Coffee Subscription, Free U.S. Shipping" | "Hawaiian Coffee of the Month Club" | FAQPage, Breadcrumb | Prepaid 3/6/12 month gift blocks on the same page |
| America's Test Kitchen review | "The Best Coffee Subscription Services of 2025" | "The Best Coffee Subscription Services" | Article, ItemList, Product, Review | Last modified 4 Feb 2025; winner Stumptown; tested Counter Culture single-origin |
| Blue Bottle, Black Rifle, Saveur | Blocked our fetcher (Cloudflare 403); not observed | | | |
| Onyx, Driftaway | Old subscription URLs return 404; not observed | | | |

**What the winners have in common**
- The query phrase is in the title tag even when the H1 uses a brand name (Paradise, Bean Box).
- Price, bag size and frequency are visible near the top.
- Gift terms (3, 6, 12 months) are spelled out, often in the title.
- Rare-coffee pages name varieties, producers and a lot schedule.
- Third-party proof: review stars, press logos, "recommended by".
- Few of them have a short plain-fact summary at the top; that is an opening for Honorguard.
- None of the veteran-owned brands we saw has a subscription page ranking for the single origin or rare queries; the veteran-owned plus rare single origin combination is open.

---

## 3. Gift subscriptions for Q4 2026

**What Google shows for "coffee subscription gift" (5 December 2026):** product pages from Trade, Peet's, Counter Culture and Bean Box, plus deal posts and gift guides. Pattern: prepaid terms (3, 6, 12 months), buyer chooses email or printable gift, recipient enters the shipping address on redemption (Trade, Atlas) or buyer picks the first ship date (Peet's), and gift subscriptions end without auto-renewal (Trade, others).

**Shipping deadlines (primary, USPS national release, 22 September 2026)**, contiguous US, for delivery before 25 December 2026:
- USPS Ground Advantage and First-Class Mail: 17 December
- Priority Mail: 18 December
- Priority Mail Express: 19 December

Honorguard roasts to order (usually within 48 hours) and ships 1 to 3 days after roasting. Working back from 17 December for Ground Advantage, a safe "order by" for a physical first box is around **Friday 11 December 2026**; confirm the exact date and carrier with Steven and Temecula before publishing. After that date, sell the gift as an emailed or printable gift note with the first bag arriving in January.

**Options, in order of effort:**
1. **This December, no new app work:** a "Gift it" section on the landing page explaining how to send a single bag or a subscription to someone else's address, the order-by date, and a Shopify gift card as the last-minute route. Keep it factual; do not promise delivery dates the roaster cannot hit.
2. **Prepaid gift plans for Q1 and next Q4:** Shopify selling plans support prepaid billing (one billing policy, a different delivery policy). Appstle offers Prepaid One-Time (ends after the set number of deliveries) and Prepaid Auto-Renew plan types. A 3- or 6-month "Prepaid One-Time" plan on the same product gives a gift option without a new product URL. Test it against the theme's Appstle widget.
3. **Mother's Day, Father's Day and Veterans Day** are the next gift windows; the same section can be reused with new dates.

Gift copy must not use hero framing ("be a hero") or war metaphors per the brief.

---

## 4. Build checklist, ordered by impact

For a developer working in Steven's Dawn-based theme with Appstle. Never change a product handle or URL. Test every template change against the Appstle widget on the product page and, if used, on the landing page, on mobile and desktop, then place a test subscription order.

### Priority 1: consolidate and name (do first, low effort, high impact)
- [ ] Get Steven's decision on the final URL (brief open item). Recommended: `/pages/rare-coffee-of-the-month` as the club page, product URL unchanged.
- [ ] Confirm no printed QR code points at `/pages/rare-grounds-microlot-of-the-month`, then add a 301 from it to the new page (Online Store, Navigation, URL Redirects). Shopify only applies a redirect when the old page no longer exists, so unpublish or delete that page after copying anything worth keeping.
- [ ] Decide what happens to `/pages/microlot-march-2026` and the other monthly pages: keep them, add a line and link "Part of Venus' Rare Ground: Coffee of the Month" pointing to the new page.
- [ ] In Appstle, rename the selling plan group "Rags' Rare Roasts" to "Venus' Rare Ground: Coffee of the Month" (rename, do not recreate).
- [ ] Update main navigation item "Rare Ground" to point at the new page; keep the footer and homepage section links consistent.
- [ ] Search the theme and pages for "Micro Lot of the Month", "Microlot of the Month", "Rare Grounds" (with s) and "Rags' Rare Roasts" and replace with the fixed name, except in archived lot history where the old name is a fact.

### Priority 2: the page template (new `page.rare-coffee-of-the-month.json` built from Dawn sections)
- [ ] **Title tag:** `Rare Single Origin Coffee of the Month Club | Honorguard Coffee` (62 characters). Set in the page's SEO fields.
- [ ] **H1:** `Rare Single Origin Coffee of the Month Club: Venus' Rare Ground`. Only one H1; check the theme does not output a second one from the page title.
- [ ] **Meta description** (about 150 characters): `One rare, specialty-grade single origin coffee each month, roasted to order. 12 oz bag, free shipping, skip or cancel any time. Veteran-owned, Nampa, ID.`
- [ ] **Direct-answer block** as the first text under the H1, in a Rich text section, server-rendered, not in an accordion. Draft (pull price and discount from the product, do not hard-code if a metafield or Liquid can supply it):
  > Venus' Rare Ground is Honorguard Coffee's coffee of the month: one small-lot, specialty-grade single origin coffee each month, roasted to order and shipped 1 to 3 days after roasting. A 12 oz bag is $26 with free shipping. Subscribers save 10% and can skip or cancel any time. Honorguard Coffee is veteran-owned and based in Nampa, ID.
- [ ] **Buy box:** either a Dawn "Featured product" section for the Rare Ground product (requires Appstle widget placement on non-product pages, a Business+ plan per Appstle's docs) or, if the plan does not allow it, a clear button "Subscribe or buy this month's bag" to the product URL. Put the subscription price, discount and cancel terms in Liquid text next to it so crawlers see them without JavaScript.
- [ ] **This month's lot** section: month and year as a heading ("December 2026: Java Kayumas Natural"), then a table: origin, region, producer, process, elevation, varieties, roast level, tasting notes. Source the values from product metafields so the product page and landing page cannot disagree.
- [ ] **How it works**: three to five numbered steps (we pick a lot, roast to order, ship, next month a different farm; skip or cancel).
- [ ] **Spec table** "What you get": bag size (12 oz, about 30 cups), grind options (whole bean, drip, coarse), specialty grade (SCA 80+), freshness (roasted usually within 48 hours of the order, shipped 1 to 3 days after roasting, about 7 days from roast to door; no roast date printed on the bag), shipping (free), frequency, cancel terms, satisfaction policy wording from the brief.
- [ ] **Comparison table** "One bag or subscription" (and "gift" once a prepaid plan exists). Compare only Honorguard's own options; do not make claims about named competitors.
- [ ] **Who picks the coffee**: two or three first-person sentences from Steven, his name and "Marine Corps veteran", and the roaster wording from the brief. Link to the About page.
- [ ] **Why Venus**: one short paragraph on Venus, Steven's service dog, with a real photo and alt text "Venus, Steven's black-and-white border collie mix service dog". No handler stories.
- [ ] **Mission line** in the approved shape only, naming Guardian Paws Service Dogs, Heavy Hitters Project and Vital Roots Foundation, covering service dogs, professional support services and agricultural therapy. Use the dollar figure Steven approves; no percentage, no future promise.
- [ ] **Gift section** (Q4): order-by date, how to ship to someone else, gift card route; later the prepaid options.
- [ ] **Past lots**: list of the last 6 to 12 lots (month, country, producer) linking to the archive and monthly pages.
- [ ] **Questions** section with visible answers (Dawn Collapsible content is fine only if the answer text is in the HTML and opened by default for the first few; better to use plain headings and paragraphs). Suggested questions: What is a coffee of the month club? What makes a coffee rare or microlot? What is single origin coffee? How fresh is it? Can I choose whole bean or ground? Can I skip or cancel? Can I send it as a gift, and by when for Christmas? Who roasts it? Where does the money go?
- [ ] **"Updated" line** near the top or bottom: "Updated 5 December 2026 for the December lot", changed each month.
- [ ] Internal links in: homepage Rare Ground section, nav, product page ("What is Rare Ground?" link), each monthly lot page and blog post, the About and mission pages.
- [ ] Re-read against the brief's hard-rule checklist before publishing.

### Priority 3: structured data
- [ ] **Landing page JSON-LD** (one block in the page template): `WebPage` with `name`, `description`, `dateModified` (from the page's `updated_at`), `breadcrumb`, `about` and `mainEntity` referencing the product by `@id` (`https://www.honorguardcoffee.com/products/single-origin-coffee-of-the-month#product`), `publisher` referencing the Organization `@id`. Do not add a second full Product/Offer unless the page has the working Featured product buy box.
- [ ] **Product page**: keep Dawn's `structured_data` output (ProductGroup). If customizing, add `brand`, `aggregateRating` only when the reviews app supplies real reviews, and avoid duplicate Product blocks from apps (check with Google's Rich Results Test).
- [ ] **Organization** (theme layout, homepage only): fix `name` to "Honorguard Coffee", remove empty `sameAs` entries, add TikTok (and YouTube once it exists), `logo`, `foundingDate: "2023-04"`, `email: steven@honorguard.coffee`, `founder` (Person, Steven Ferguson), `description` with "veteran-owned specialty coffee company in Nampa, ID", `hasMerchantReturnPolicy` and `hasShippingService` once Steven confirms the policies. No `address` street, no `telephone`. Give it `@id: https://www.honorguardcoffee.com/#organization` so other blocks can reference it.
- [ ] **FAQPage JSON-LD**: optional, only if it matches the visible Q&A word for word. No Google rich result since May 2026.
- [ ] Validate with Google's Rich Results Test and the Schema.org validator.

### Priority 4: crawl, index, feeds
- [ ] Search Console: submit the new URL for indexing, confirm the site is included in Search generative AI features, then watch the Generative AI performance report for the page.
- [ ] Merchant Center (Google & YouTube app): check the Rare Ground product is approved, title includes "coffee", free shipping and return policy are set.
- [ ] Shopify admin, Sales channels, Agentic: confirm channels are on and product data reads correctly.
- [ ] Bing Webmaster Tools: verify site, submit sitemap.
- [ ] Check robots.txt and any bot protection allow Googlebot, Bingbot, OAI-SearchBot and PerplexityBot.
- [ ] Fetch the page with JavaScript off (or "view source") and confirm the answer block, price, lot table and Q&A are present in the HTML.
- [ ] PageSpeed Insights on mobile after the Appstle widget loads.

### Priority 5: monthly routine (keeps the page fresh)
- [ ] On each lot change: update product metafields (feeds both pages), the "Updated" line, add the previous lot to Past lots, publish the lot's blog post and archive entry, record the founder video if the series is running.
- [ ] Quarterly: re-run the AI-engine check in `docs/keyword-next-steps.md` and update the comparison and Q&A if engines get facts wrong.

### Priority 6: off-page (Joshua and Steven)
- [ ] Short factual pitch to writers of "best coffee subscriptions" and "veteran-owned coffee" lists (AARP, GI Jobs, Military Spouse and current gift guides). Joshua sends; nothing is sent without Steven's approval of the wording.
- [ ] Ask the three partners to list Honorguard Coffee with a link.
- [ ] Turn on a product reviews app and ask real subscribers for reviews; no incentives that break Google's review guideline.
- [ ] Steven answers relevant Reddit and forum questions as himself, disclosed.

---

## Sources

All accessed 5 December 2026 unless noted. "Last updated" dates are given where the page shows one.

Primary (platform documentation)
- Google, Optimizing your website for generative AI features on Google Search: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide (published 15 May 2026; AI features page folded in 2 December 2026)
- Google, Search Central blog, a new resource for optimizing for generative AI (May 2026): https://developers.google.com/search/blog/2026/05/a-new-resource-for-optimizing
- Google, Latest Search Central documentation updates (FAQ deprecation 8 May 2026, removal 15 June 2026; merchant listing changes 7 July 2026; review snippet guideline 24 July 2026; generative AI reporting 1 December 2026): https://developers.google.com/search/updates
- Google, Merchant listing (Product, Offer) structured data: https://developers.google.com/search/docs/appearance/structured-data/merchant-listing
- Google, Organization structured data: https://developers.google.com/search/docs/appearance/structured-data/organization
- Google, Search Central blog, Search generative AI performance reports (3 June 2026): https://developers.google.com/search/blog/2026/06/gen-ai-performance-reports
- Google Search Console Help, Generative AI performance report (Search): https://support.google.com/webmasters/answer/16984139
- Google, Search Central blog, Query groups in Search Console Insights (October 2025): https://developers.google.com/search/blog/2025/10/search-console-query-groups
- Google Merchant Center Help, Subscription cost [subscription_cost]: https://support.google.com/merchants/answer/7437904
- Schema.org, UnitPriceSpecification (billingDuration, billingIncrement, billingStart): https://schema.org/UnitPriceSpecification
- OpenAI, Overview of OpenAI crawlers: https://developers.openai.com/api/docs/bots
- OpenAI Help Center, Shopping in ChatGPT: https://help.openai.com/en/articles/11128490
- OpenAI, Submit product feeds (commerce docs): https://developers.openai.com/commerce/guides/submit-product-feeds
- Perplexity, Perplexity crawlers: https://docs.perplexity.ai/guides/bots
- Microsoft Advertising blog (Bing team author), Optimizing your content for inclusion in AI search answers (8 October 2025): https://about.ads.microsoft.com/en/blog/post/october-2025/optimizing-your-content-for-inclusion-in-ai-search-answers
- Shopify Help Center, Shopify agentic storefronts: https://help.shopify.com/en/manual/online-sales-channels/agentic-storefronts
- Shopify, Winter '26 Edition, agentic storefronts (10 December 2025): https://www.shopify.com/news/winter-26-edition-agentic-storefronts
- Shopify.dev, Liquid `structured_data` filter: https://shopify.dev/docs/api/liquid/filters/structured_data
- Shopify.dev, About selling plans (prepaid, billing and delivery policies): https://shopify.dev/docs/apps/build/purchase-options/subscriptions/selling-plans
- Appstle developer docs, FAQ (app embed, widget placement on Business+ plans): https://developers.appstle.com/subscription/faq
- Appstle Help, Subscription plan types (vendor help center): https://intercom.help/appstle/en/articles/5275198-subscriptions-plan-types
- USPS, Postal Service recommends 2026 holiday mailing and shipping dates (22 September 2026): https://about.usps.com/newsroom/national-releases/2026/0922-usps-recommends-2026-holiday-mailing-shipping-dates.htm

Studies
- Aggarwal et al., "GEO: Generative Engine Optimization", KDD 2024, arXiv:2311.09735 (v3, 28 June 2024): https://arxiv.org/abs/2311.09735
- Ahrefs (vendor study), An Analysis of AI Overview Brand Visibility Factors, 75K brands (May 2025): https://ahrefs.com/blog/ai-overview-brand-correlation/
- Ahrefs (vendor study), Top Brand Visibility Factors in ChatGPT, AI Mode, and AI Overviews (12 December 2025): https://ahrefs.com/blog/ai-brand-visibility-correlations/
- 5WPR (PR agency study), State of AI Citations 2026: https://www.5wpr.com/research/state-of-ai-citations-2026/
- Contently (vendor), Top 10 Sources LLMs Cite Most in 2026 (29 April 2026, cites SE Ranking data): https://contently.com/2026/04/29/top-sources-llms-cite/
- Lightsite (vendor), AI Citation Sources in 2026: https://www.lightsite.ai/blog/ai-citation-sources-study-2026

Observed pages (fetched 5 December 2026)
- Honorguard: https://www.honorguardcoffee.com/products/single-origin-coffee-of-the-month , https://www.honorguardcoffee.com/products/single-origin-coffee-of-the-month.js , https://www.honorguardcoffee.com/pages/rare-grounds-microlot-of-the-month , https://www.honorguardcoffee.com/pages/rare-ground-archive , https://www.honorguardcoffee.com/robots.txt , https://www.honorguardcoffee.com/sitemap.xml
- Atlas Coffee Club: https://atlascoffeeclub.com/ , https://atlascoffeeclub.com/pages/lp-single-origin-1a-pse
- Bean Box: https://beanbox.com/coffee-gifts/coffee-of-the-month-club , https://beanbox.com/coffee-subscription/configure , https://beanbox.com/blog/best-coffee-of-the-month-clubs
- Trade: https://www.drinktrade.com/pages/subscribe , https://www.drinktrade.com/products/coffee-gift-subscription
- Counter Culture: https://counterculturecoffee.com/products/single-origin-subscription-two-bags-2 , https://counterculturecoffee.com/pages/holiday-gift-subscription
- Verve: https://www.vervecoffee.com/products/roasters-choice-single-origin-subscription
- Paradise Roasters: https://paradiseroasters.com/products/rare-coffees-tour
- Good Boy Bob: https://goodboybob.com/products/rare-coffee-sub
- Big Island Coffee Roasters: https://bigislandcoffeeroasters.com/collections/hawaiian-coffee-subscription
- Driftaway: https://store.driftaway.coffee/
- America's Test Kitchen, The Best Coffee Subscription Services (modified 4 February 2025): https://www.americastestkitchen.com/taste-tests/2790-the-best-coffee-subscription-services
- AARP, 5 Veteran-Owned Gourmet Coffee Brands: https://www.aarp.org/veterans/military-owned-coffee-brands/
- Rolling Stone roundup: https://www.rollingstone.com/product-recommendations/lifestyle/best-coffee-subscription-1142653/
- Atlas gift help (email delivery, certificates): https://help.atlascoffeeclub.com/en-US/articles/gifts-139851
- Peet's gift subscriptions: https://www.peets.com/pages/gift-subscriptions
- Not observable (blocked our fetcher or 404): Blue Bottle subscriptions, Black Rifle Coffee Club, Saveur, Serious Eats, Onyx subscription URL, Driftaway subscription URL.

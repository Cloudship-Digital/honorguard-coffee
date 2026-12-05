# Honorguard Coffee: Brand Profile

Prepared by Cloudship Digital on 5 Dec 2026 for the "Venus' Rare Ground: Coffee of the Month" Q4 Christmas landing page and Meta ad. Builds on `docs/brand-brief.md`, which is the source of truth: where the live site disagrees with the brief, the brief wins and the site is treated as stale. Everything below was read from the live site, its Shopify JSON endpoints and its Appstle storefront config on 5 Dec 2026 unless marked otherwise. Anything not confirmed is marked "(unverified)".

---

## 1. Company profile

**Plain answer.** Honorguard Coffee is a veteran-owned specialty coffee company in Nampa, ID, founded in April 2023 by Marine Corps veteran Steven Ferguson and co-founder John, also a Marine veteran. It sells specialty-grade coffee (whole bean, ground and K-cup style pods), tea and a monthly single-origin subscription, "Venus' Rare Ground: Coffee of the Month", online at honorguardcoffee.com. Coffee is roasted to order through a Coffee Collective run by Temecula Coffee Roasters in Southern California. A portion of profits supports veteran mental health programs, including Guardian Paws Service Dogs, Heavy Hitters Project and Vital Roots Foundation. The brand is built around Steven's service dog Venus and around military working dogs, whose names are on every coffee.

| Fact | Value | Source |
|---|---|---|
| Brand name | Honorguard Coffee (one word, capital H only) | Brief |
| Legal entity | Honorguard Coffee, Inc | Brief; contact page shows "Honorguard Coffee, Inc." |
| Location (public) | "Nampa, ID" only | Brief |
| Founded | April 2023 | Brief; `/pages/veteran-owned-coffee` |
| Founders | Steven Ferguson (Marine Corps veteran; site says infantryman 2010 to 2019, medically retired Staff Sergeant) and co-founder John (Marine veteran; site gives surname Buettner, see open questions) | Brief; `/pages/veteran-owned-coffee` |
| Ownership | 96% veteran-owned (site adds "with 4% entrusted to their family members") | Brief; homepage |
| Founder status | Site says Steven has been full time on the company since September 2026 | `/pages/veteran-owned-coffee` |
| Products | Specialty-grade coffee (whole bean, drip, coarse, K-cup style pods), monthly single-origin subscription, loose-leaf tea, one hat | Brief; `/products.json` |
| Quality standard | Every coffee is specialty grade (SCA 80+) | Brief; site |
| Roasting | Member of a Coffee Collective run by Temecula Coffee Roasters; roasted in Southern California | Brief; site |
| Freshness | Roasted to order, usually within 48 hours; ships 1 to 3 days after roasting; about 7 days from roast to door; no roast date on bag | Brief; `/pages/why-our-coffee` |
| Shipping reach | Brief: "More than 20 states". Site: "anywhere in the US" (conflict, see section 4) | Brief; product FAQs |
| Shipping cost | Site: free shipping on every order | Site-wide banner and FAQs |
| Contact | steven@honorguard.coffee, email only | Brief; `/pages/contact` |
| Social | Facebook, Instagram, TikTok (Honorguard.Coffee / Honorguard_coffee); site footer also links YouTube @HonorguardCoffee | Brief; footer |
| Platform | Shopify, custom Dawn 16.0.0 theme named "honorguard-theme-v4"; subscriptions on Appstle (STARTER plan); email on Klaviyo | Page source; Appstle config; brief |
| Retail (local) | Site says on shelf at the Wheatless Crumb and Gather & Grow Idaho, and a coffee cart at the Wheatless Crumb on Fridays and Saturdays | `/pages/veteran-owned-coffee`, `/pages/contact` |
| Donations to date | Site: $2,267.23 since 2023 "as of 2 Nov 2026" "across eight programs". Brief: Steven supplies the current figure; whether a dollar figure may appear is an open question | Site; brief |
| Reviews | Homepage shows "5.0 on Google" with four quoted reviews (unverified: Google profile not fetched) | Homepage |
| Press | None found. No independent news coverage surfaced; a Mission Roll Call nominee profile and a babyboomer.org listing mention Steven (both returned 403, unverified) | Web search |

---

## 2. Brand package

### Positioning

For people who buy good coffee and want it to come from people they can trust, Honorguard Coffee is the veteran-owned specialty coffee company whose every coffee is specialty grade and roasted to order, with a portion of profits supporting veteran mental health programs. Unlike veteran coffee brands built on tactical swagger, Honorguard leads with the coffee and states the mission as work already done.

"Why our coffee" answers in two facts: **specialty grade** and **roasted to order** (brief).

### Audiences

| Audience | What they want | What to lead with |
|---|---|---|
| Specialty coffee drinkers looking for a single origin coffee subscription (primary for Rare Ground) | A new, traceable, good coffee each month without thinking about it | Specialty grade, roasted to order, full sourcing on the page, a different origin each month |
| Gift buyers in Q4 (primary for the Christmas push) | A gift that feels personal and arrives fresh | The coffee and the Venus story; be honest that there is no gift subscription option today (see section 3) |
| Veteran supporters and veteran families | To buy something that does real good | Veteran-owned (96%), the named partners, the dollar figure Steven approves |
| Treasure Valley locals | A local, veteran-owned brand | Nampa, ID; local shelves and the coffee cart. Never "roasted in Idaho" |
| Pod and convenience buyers | Better coffee in a Keurig | K-cup style pods, watery-Keurig content |

### Pillars (from brief: Marine, Builder, Steward, Founder)

The brief names the four pillars without definitions. Working definitions below are Cloudship's reading of the brief and site; confirm with Steven.

| Pillar | Working meaning (unverified, Cloudship interpretation) | Show it with |
|---|---|---|
| Marine | Founded and run by Marines; direct, disciplined, plain-spoken | Steven's service record as stated on `/pages/veteran-owned-coffee`; no tactical aesthetics |
| Builder | A company built by hand, step by step, from a mechanic's paycheck to full time | The founding story; the long-term ranch goal framed as a goal only |
| Steward | Care for the coffee, the farms, the land and the money given | Specialty grade, full sourcing, compostable bags, donations reported after the fact |
| Founder | Founder-led voice and accountability | First-person founder pieces, monthly founder update, "a real person answers" |

### Voice rules

The copy sounds like the founder talking to one person: direct, plain, factual, no marketing gloss. "We" for the company, "I" for founder pieces. The company should never read as a one-man operation.

| Do | Don't |
|---|---|
| "Every coffee we sell is specialty grade. Every one." (site, `/pages/why-our-coffee`) | "Every cup you enjoy contributes to the fight against the veteran suicide crisis" (homepage) |
| "Your order goes into the roast queue when you place it." | "Mission-roasted Coffee" (`/pages/specialty-coffee-supporting-heroes`) |
| "A portion of profits supports veteran mental health programs like service dogs for veterans. Since founding, we have donated over $X." | "We donate 25% of our profits" (`/pages/about-coffee-that-delivers`) |
| "Truthfully, she mostly trained herself, which was a good thing, because I was in active crisis." (dry, self-deprecating, `/pages/the-dogs`) | "We stand the watch. We go back into the darkness." (vet bro posturing, `/pages/fight-for-veterans`) |
| Treat the reader as someone buying good coffee: "Pick a dog, pick a bag." | Hero framing: "Be the Hero", "Join the Fight", "Buy Coffee, Save a Life" |
| Tell the dogs' service records (Cairo, Lucca, Summer, Stubby, Nemo, Chopper) and Steven's own story | Tell John's, Marcos', a handler's or a recipient veteran's story |
| Plain punctuation; no emojis | Emojis, star emoji ratings, decorative symbols as bullets |
| Lead with the plain answer, then the story | Bury facts under narrative brand copy |

Register reminder for ads: no "save a life", "fight", "mission accomplished", "warrior", "operation", "call sign" or similar war metaphors for the mission.

### Visual identity as observed on the site

Read from the live theme on 5 Dec 2026 (theme `honorguard-theme-v4`, Dawn 16.0.0). The brief says the theme is the source for colors and fonts; Steven has not confirmed these as the official palette (see open questions).

**Colors** (Dawn color schemes in the homepage inline CSS, plus `assets/honorguard.css` which defines `--hg-brass: 195,154,91` and `--hg-red: 161,7,13`):

| Role in theme | RGB | Hex | Where it shows |
|---|---|---|---|
| Near-black walnut background (scheme 1) | 25,22,20 | #191614 | Main dark background, text on light schemes |
| Dark brown background (scheme 2) | 34,30,27 | #221E1B | Alternate dark sections |
| Canvas cream (foreground on dark, scheme 5 background) | 241,233,220 | #F1E9DC | Body text on dark, light sections |
| Brass / tan (`--hg-brass`, scheme 3 background, links) | 195,154,91 | #C39A5B | Labels, links, secondary buttons, header rule |
| Deep red (`--hg-red`, primary button, scheme 4 background) | 161,7,13 | #A1070D | Primary buttons |
| White | 255,255,255 | #FFFFFF | Button text |

`assets/hg-sections.css` also uses a brown ramp for roast-level scales (#E3C99A, #DCBF8C, #D9B985, #CFAC72, #CEAA70, #C39A5B, #B2874C, #A87F45, #9F733F, #8C6532, #875D33, #6E4828, #55351E, #3D2415).

**Fonts** (theme CSS variables): headings `"Barlow Condensed", sans-serif`, weight 700, uppercase with 0.03em letter spacing; body `Barlow, sans-serif`, weight 400. Buttons, nav, prices and small labels use the heading font, uppercase, letter-spaced (labels 0.16em in brass).

**Logo usage** (theme assets): a monogram mark (interlocking serif "HG" in cream inside two brass laurel-style arcs with a brass star below) plus a separate wordmark ("HONORGUARD" in a cream slab serif with "COFFEE CO." in brass between two short rules and stars). Light versions sit on the dark header; the wordmark hides on mobile and the mark shows alone. Note the wordmark reads "Honorguard Coffee Co.", while the brief's brand name is "Honorguard Coffee". The bag labels use a different, older treatment: "Honorguard Coffee" in a red display type over an illustrated dog portrait in a circular badge, on kraft bags with a QR code.

**Photography style** (observed): warm natural light, kraft bags on rustic wood (stumps, a walnut-and-iron chair, burlap coffee sacks), water and hills in soft focus, mugs of black coffee and loose beans. People mostly shown from behind or at a distance (hero: Steven from behind holding Venus). This matches the brief's lumber-camp field-post feel. Exceptions to check: a portrait of Steven "in front of American and USMC flag" on the homepage (heavy flag treatment the brief says to avoid), and photos of other veterans with dogs (Marcos, John). Do not swap, crop or unblur images without Steven.

**Product photography for Rare Ground**: three images, all a kraft Rare Ground bag with an illustrated Venus portrait ("Venus" banner, "Rare Ground, Whole Bean Coffee", QR code) next to a cream mug on a tree stump outdoors.

### Message house

**Core message:** Specialty-grade single origin coffee, roasted to order, from a veteran-owned company in Nampa, ID. A portion of profits supports veteran mental health programs.

| Support 1: The coffee | Support 2: The freshness | Support 3: The mission, as work done |
|---|---|---|
| Every coffee is specialty grade (SCA 80+), always. Rare Ground is a new single origin each month, with full sourcing on the page. | Roasted to order, usually within 48 hours; ships 1 to 3 days after roasting; about 7 days from roast to door. | A portion of profits supports veteran mental health programs: service dogs, professional support services and agricultural therapy. Partners: Guardian Paws Service Dogs, Heavy Hitters Project, Vital Roots Foundation. |
| Proof: SCA 80+ standard explained on `/pages/learn-specialty-grade`; December lot details (producer, region, elevation, varieties, process) | Proof: roast queue described on `/pages/why-our-coffee` and `/pages/learn-how-its-made`; free shipping | Proof: "Since founding, we have donated over $X" (Steven to confirm X); 96% veteran-owned; founded by Marines |

Story layer: Venus, Steven's black-and-white border collie mix and service dog, is the heart of the founder story and gives the subscription its name. Military working dogs name the other coffees; their service records are part of the brand.

### Approved mission wording

Use exactly this shape (brief):

> A portion of profits supports veteran mental health programs like service dogs for veterans. Since founding, we have donated over $X.

Rules: state only what has already happened; no percentage; no forward promise; three strands (service dogs, professional support services, agricultural therapy); name only Guardian Paws Service Dogs, Heavy Hitters Project and Vital Roots Foundation; describe all other recipients as "other veteran nonprofits"; never "paired service dogs"; the veteran healing ranch may be described only as a long-term goal of Honorguard Coffee; never mention the Honorguard Foundation, B Corp or any percentage.

The site's current figure is $2,267.23 "as of 2 Nov 2026". Do not use it in the ad or landing page until Steven confirms the current figure and that a dollar figure may appear at all.

### Product naming rules

- Titles: dog's name in the possessive plus a coffee descriptor ("Cairo's Breakfast Blend", "Lucca's Peru Decaf").
- Subscription: "Venus' Rare Ground: Coffee of the Month" (apostrophe after the s, colon before "Coffee of the Month").
- Make "coffee" unmistakable in titles, meta titles and schema; some shoppers mistake the products for dog food.
- Decaf is "water process"; never "Swiss Water"; never chemical-process decaf.
- "Microlot" means farm-level isolation and small volume, not limited-time. Rare Ground lots are often cooperative lots from many smallholders (December is a cooperative lot), so do not call them microlots unless the lot qualifies. The site's own club post says Rare Ground coffees are "limited, traceable lots".
- Blends and single origins stay separate in copy.
- "Fair trade organic" only on certified products.
- Satisfaction line: "If you aren't satisfied, let us know and we'll make it right."
- Never change product handles or URLs (QR codes on labels). The subscription handle is `single-origin-coffee-of-the-month`.

---

## 3. The subscription product today

Read from `https://www.honorguardcoffee.com/products/single-origin-coffee-of-the-month.js`, the product page HTML and the Appstle storefront config on 5 Dec 2026.

| Item | Current value |
|---|---|
| Title | Venus' Rare Ground: Coffee of the Month |
| URL / handle | `/products/single-origin-coffee-of-the-month` (canonical) |
| Shopify product ID | 9207676666131 (created 2 Apr 2024, published 27 Apr 2025) |
| Vendor / type / tags | Honorguard Coffee / Coffee Beans / "Single Origin" |
| One-time price | $26.00 (12 oz) |
| Subscription price | $23.40 per delivery (10% off $26.00, from the selling plan allocation) |
| Variant option "Style" | Whole Bean (Best Flavor); Drip Ground (Coffee Machine & Pour Over); Coarse Ground (French Press & Cold Brew). All $26.00, all in stock |
| SKUs | MONTH-WHOLE-12OZ-BLACK, MONTH-DRIP-12OZ-BLACK, MONTH-CRSE-12OZ-BLACK (variant weights are 0) |
| Size | 12 oz only ("about 30 cups"). Larger bags by request (see conflicts below) |
| Requires subscription? | No; one-time purchase allowed |
| Collection | `/collections/limited-micro-lot-of-the-month` (title "Limited Micro lot of the Month"); main nav "Rare Ground" links straight to the product |

**Selling plans (Appstle).** One selling plan group on this product, internally named **"Rags' Rare Roasts"**, with one plan:

| Plan | Interval | Billing | Discount | Prepaid | Gift |
|---|---|---|---|---|---|
| Monthly Subscription (Shopify ID 690341675283) | Every 1 month, on the purchase day | Pay as you go, monthly | 10% | No (`prepaidFlag: false`, `planType: PAY_AS_YOU_GO`) | No (`gift: false`) |

- **No prepaid 3, 6 or 12 month plans exist** on this product or anywhere in the store's Appstle config (all six store plans have `prepaidFlag: false`).
- **No gift subscription exists.** No plan has `gift: true`, there is no gift card product (`/products/gift-card` returns 404), and the site's own club post says: "There's no gift option on the site right now. Reach out to us with what you have in mind and we'll help however we can." The Appstle config does carry gift-flow label text ("Gifts check out on their own, at quantity 1...", "When should we email the gift?"), so a gift flow may have been set up and not switched on (unverified).
- Appstle plan: STARTER, with `enableCancellationFlow` and `accessAdvanceSubscriptionPlanOptions` off. Whether customers can actually "skip" or "swap" in the portal, as the site claims, is unverified.
- The plan's option value is stored as an Appstle-encoded string ("1MONTH1MONTHMIN_CYCLES=NULL...Monthly Subscription"); whether that string or the group name "Rags' Rare Roasts" shows in cart, checkout or emails is unverified.
- Other coffees carry "12 oz Subscription" (monthly, 10%), "5 lb Subscription" (monthly 10%; every 2 or 3 months 5%) and some a "7 Week 5 Pound" group whose plan is named "Monthly Subscription" though it ships every 7 weeks at 15%. None of these are on Rare Ground.

**Current featured coffee (December 2026): Java Kayumas Natural**

| Field | Value |
|---|---|
| Origin | East Java, Indonesia |
| Region | Kayumas and Curah Tatal, Situbondo |
| Producer | Koperasi Surya Abada Kayumas (cooperative of small family farms) |
| Farm | No single farm; smallholder cooperative lot |
| Process | Natural |
| Elevation | About 1,000 to 1,600 meters |
| Varieties | S-795 and USDA 762 |
| Roast | Medium |
| Tasting notes | Guava, cherry, dark chocolate, baking spice and lime |
| Brew suggestion | Pour-over to bring the fruit forward; French press for more chocolate and spice |
| Dog name | Venus (the subscription carries her name; the monthly lot has no separate dog) |
| Blog post | `/blogs/coffee-of-the-month/december-2026-java-kayumas-natural` (2 Dec 2026) |

Previous lots on the site: Peru Café Femenino CECANOR (March 2026), Rwanda Jarama (April 2026), Bolivia San Juan Caranavi (May 2026), Nicaragua Finca La Flor (June 2025, per a blog post), Kenya Nyeri Gura Peaberry (October 2026), Indonesia Flores Bajawa Ngura (November 2026). The archive page lists only March to May 2026.

**Shipping and terms as stated on the page:** free shipping on every order; "Specialty grade (SCA 80+), roasted to order and shipped 1–3 days after roasting"; "Subscribe and save 10%: delivered on the schedule you choose, cancel any time"; FAQ "Skip, swap or cancel any time"; "When it's gone it's gone; the next lot starts on the first of the month"; "Where do you ship? Free, on every order, anywhere in the US." The club blog post adds: charged on the same day of the month as the first order; subscribers' coffee is reserved before each lot goes live. The shipping policy page (`/policies/shipping-policy`) is empty. The cancellation policy is Shopify's generic text.

**Mission line on the page:** "A portion of Honorguard's profits supports mental health programs for veterans, like service dogs. Since founding in 2023 we've donated $2,267.23 (as of 2 Nov 2026)." The page FAQ, from a shared product template, says "over $2,000" in the same breath.

**SEO and schema on the page**

| Item | Value |
|---|---|
| `<title>` | "Venus' Rare Ground Coffee of the Month \| Honorguard Coffee – Honorguard Coffee" (theme appends the shop name again) |
| Meta description | "A new specialty grade single origin microlot every month, named for Venus, a service dog. Buy one bag or subscribe." |
| OG / Twitter | Same title and description; og:image `Rare_Ground_Single_origin_microlot_of_the_month_wooden_stump.jpg` (2304x1536); og:price 26.00 USD |
| Canonical | `https://www.honorguardcoffee.com/products/single-origin-coffee-of-the-month` |
| Schema | `ProductGroup` (brand Honorguard Coffee, category "Coffee Beans & Ground Coffee", three variant `Product`s with `Offer` 26.00 USD InStock) and `Organization` (name "Honorguard Coffee " with a trailing space; `sameAs` lists only Facebook and Instagram plus seven empty strings). No `FAQPage`, no subscription pricing, no shipping details, no `aggregateRating` |
| H1 | "Venus' Rare Ground: Coffee of the Month" (appears twice in the markup) |
| Image alt text | "Honorguard Coffee package with a mug and coffee beans on a wooden surface", and two similar |
| Keyword fit | The page does not use the exact phrase "single origin coffee subscription" in its title, H1 or meta description |

---

## 4. Discrepancies: live site vs. the brief's hard rules and naming

Checked on 5 Dec 2026 across all 126 sitemap URLs plus policies. No "Swiss Water", no "Sable Warriors", no "Honorguard Foundation", no "B Corp" and no "Folds of Honor" text was found on the live site. Search-engine snippets still show stale text (B Corp, 25%, "Honor Guard"), listed at the end.

### Percentages and forward promises about donations

| URL | What it says |
|---|---|
| `/` (homepage) | "They said 25% would kill us. You can prove them wrong and save lives." |
| `/pages/about-coffee-that-delivers` (nav "About Honorguard"; old URL `/pages/about-honorguard-coffee` 301s here) | "We donate 25% of our profits to veteran-led nonprofits"; "Our mission is ambitious: End veteran suicide, full stop." |
| `/pages/fight-for-veterans` (nav "Our Impact") | "We donate 25% of profit each month" and "We donate 25% of gross profit each month" (two contradictory statements) |
| `/pages/support-veterans-with-every-bag-of-coffee` | "100 bags of coffee = 1 month of service dog training"; "It's fully funded by the coffee we sell here"; "We lose 22 a day. You can stop that." |
| `/pages/specialty-coffee-supporting-heroes` (QR landing) | "11 Suicides prevented"; "78 bags = 1 month of service dog training" (conflicts with 100 bags above) |
| `/pages/rare-grounds-microlot-of-the-month` | 1,000-subscriber plan with "The Honorguard Service Dog Program launches", ranch as Step 3, "With your support, we will save lives", "Every subscription directly funds the veteran mission" (forward promises; ranch framed as a plan, not a goal) |
| `/pages/veteran-owned-coffee` and `/pages/why-our-coffee` | "as soon as I'm able, we will roast local" (forward promise; brief allows local roasting only as a long-term plan) |
| `/blogs/the-honorguard/january-2025-mission-impact-report` | "We will continue expanding our network..." |
| `/blogs/the-honorguard/july-mission-report-230-lives-touched` | Title claims "230 Lives Touched" (overclaim, unverified figure) |

### Organizations other than the three approved partners

| URL | Names |
|---|---|
| `/pages/fight-for-veterans` | Combat Veterans Motorcycle Association |
| `/pages/support-veterans-with-every-bag-of-coffee` | Veteran Canine Intelligence Academy, Paws of Honor, Overwatch Collective (with dollar amounts) |
| `/pages/about-coffee-that-delivers`, `/blogs/the-honorguard/honorguard-coffee-expands-mission-to-support-veterans` | Heroic Hearts Project (with an Ayahuasca ceremony story) |
| `/blogs/the-honorguard/february-2025-mission-impact-report` | QRFUP |
| `/` (homepage review quote) | Building Stronger Veterans (in a customer's words; lower priority) |
| `/pages/rare-grounds-microlot-of-the-month` | "The Honorguard Service Dog Program" (a program that does not exist yet) |

Also: Guardian Paws Service Dogs is not named on the homepage, About or Our Impact pages, and the homepage names only Heavy Hitters Project and Vital Roots Foundation.

### "Paired service dogs" and service-dog claims

| URL | What it says |
|---|---|
| `/` | "What began as a mission to pair veterans with service dogs"; image alt text "Charlie service dog is delivered to vietnam veteran", "Marcos ... with Service dog Rebel", "John ... with service dog woody" |
| `/pages/specialty-coffee-supporting-heroes` | "1 dog paired to a Marine in South Orange Count" |
| `/pages/fight-for-veterans`, `/pages/support-veterans-with-every-bag-of-coffee` | "Operation Arctic Blitz ... secure his lifeline companion"; "Rebel ... force multiplier"; "These dogs save veteran's from what comes after war"; "we're training veterans to train their own dogs" |
| `/pages/fight-for-veterans` meta description, `/pages/veteran-owned-coffee`, club blog post | "helped pair two veterans with dogs" (says "dogs", not "service dogs"; acceptable wording, but confirm with Steven) |
| Stubby's bag label in product photos | Label appears to read "Every cup fuels our mission to pair veterans with life-saving service dogs" (unverified, read from a photo) |
| Search snippets (stale) | "we contribute 25% of the profits to pairing veterans with a service dog" |

### Street address and phone number

| URL | What it says |
|---|---|
| `/policies/terms-of-service` | "1718 Capitol Ave, Cheyenne, Wy 82001 307.222.8155" and "Support@honorguard.coffee" (a second email address) |
| `/policies/privacy-policy` | "1718 Capitol Avenue, Cheyenne WY 82001, United States" |
| `/policies/contact-information` (footer "Contact information") | "Phone number: 3072228155" |
| `/pages/contact` and site-wide footer | "Nampa, ID 83686" and "Nampa, Idaho 83686" (ZIP code added; brief says "Nampa, ID" only) |

### War metaphors, hero framing and vet bro tone

Concentrated on `/pages/fight-for-veterans` (20 hits: "Built for the Fight", "Join the Fight", "Fuel the Fight", "billion-dollar battle", "strategic reserve", "Damn that advice", "You and I, we are the Honorguard"), `/pages/support-veterans-with-every-bag-of-coffee` (10: "Buy Coffee, Save a Life", "your cup fuels a warrior's healing"), the homepage ("Be the Hero", "Your coffee choice has the power to save a life", "We ain't Wall Street", "Support Veterans" buttons), `/pages/rare-grounds-microlot-of-the-month` ("JOIN THE MISSION", "Be One of 1,000") and `/pages/specialty-coffee-supporting-heroes` (handle and copy: "healing a warrior", "standing with our warriors"). The newer pages (`/pages/veteran-owned-coffee`, `/pages/why-our-coffee`, `/pages/the-dogs`, product pages) already follow the brief.

### Other people's stories

The homepage cards "Marcos and Rebel" and "John and Woody", and the Operation Arctic Blitz / Pacific Guardian blocks on `/pages/fight-for-veterans` and `/pages/support-veterans-with-every-bag-of-coffee`, tell recipient veterans' and John's stories. `/blogs/dogs-of-honorguard/nemo-a534-the-war-dog` centres a handler's experience (check against the "dogs' records, not handlers' stories" rule).

### Subscription naming (one subscription, many names)

| Name used | Where |
|---|---|
| Venus' Rare Ground: Coffee of the Month | Product title, homepage card (correct) |
| Rare Ground | Nav, product page body, blog, archive (short form; confirm if allowed) |
| Rare Grounds: Microlot of the Month | `/pages/rare-grounds-microlot-of-the-month` `<title>` |
| Limited Micro lot of the Month | Collection title `/collections/limited-micro-lot-of-the-month` |
| Rare Ground Microlot of the Month | Collection meta title |
| Single Origin Coffee of the Month Club | `/blogs/coffee-of-the-month/single-origin-coffee-of-the-month-club` |
| March Microlot | `/pages/microlot-march-2026`, `/blogs/coffee-of-the-month/march-microlot-a-peruvian-gem` |
| Rags' Rare Roasts | Appstle selling plan group name (internal; customer visibility unverified) |
| Monthly Subscription | Appstle plan name and homepage card label |

Competing URLs for the same intent: the product page, `/pages/rare-grounds-microlot-of-the-month` (old founder landing page, no meta description, no noindex), `/pages/rare-ground-archive`, the collection, and the club blog post.

### Facts that conflict with the brief or with each other

| Topic | Live site | Brief or other page |
|---|---|---|
| Shipping reach | "anywhere in the US" (every product FAQ); "We ship within the US" | Brief: "More than 20 states" |
| Subscription price | Archive: "$28/month" | Product: $26.00 one-time, $23.40 subscribed |
| Larger sizes | Product: 2 lb and 5 lb "on special request"; blog: "1 lb, 2 lb and 5 lb bags are by request"; archive: "12oz, 2lb, and 5lb ... The 2lb and 5lb sizes are subscriber-exclusive" | Only 12 oz variants exist |
| Delivery schedule | "delivered on the schedule you choose" | Only one monthly plan on this product |
| Lot timing | "the next lot starts on the first of the month" | Subscribers are charged on their own purchase day each month |
| Donation total | $2,267.23 (as of 2 Nov 2026); "over $2,000"; "$767 donated in 2025"; "$509.03 donated this year"; search snippet "$1,609.97" | Brief: Steven supplies the figure |
| Microlot | Meta descriptions call Rare Ground a "microlot" every month | December lot is a cooperative lot; brief defines microlot as farm-level isolation |
| Roasting location | `/pages/why-our-coffee` places the image caption "Venus and me in the Idaho mountains." directly before "Who roasts it" (could read as Idaho roasting); `/pages/rare-grounds-microlot-of-the-month` "Small-batch roasted" | Brief: never imply Idaho roasting |
| Brand name | "Honor Guard Coffee" on `/pages/rare-ground-archive` (twice), `/pages/rare-ground-rwanda-jarama-april-2026`, `/pages/rare-ground-bolivia-san-juan-may-2026` (which also say "Honor Guard Coffee exists to fund one thing: placing trained service dogs with veterans in the Treasure Valley"), `/pages/rare-grounds-microlot-of-the-month` (twice); "Honorguard Coffee Co." in the logo wordmark; "Honorguard Coffee " with a trailing space as the shop name (shows in schema and og:site_name) | "Honorguard Coffee" |
| Product titles | "Colombia Single Origin" and "6 Bean Dark Blend, Zero-Dark Espresso (Single-Serve Pods)" have no dog name; `/pages/the-dogs` says "Every coffee we sell is named for a dog" | Brief: dog's name in the possessive plus a coffee descriptor |
| Old dog name | Hero bag label and image file names say "Summer Fidelis" | Product is "Summer's Costa Rica Single Origin" |
| Hero alt text | "Venus ... delivered by Honorguard Coffee" | Venus is Steven's own dog, not one Honorguard delivered |
| Homepage meta description | "Founded by a Marine veterans" (grammar); "Every purchase helps change lives" | Plain, verifiable copy |
| Our Impact page | Meta description is the new "Where the Money Goes" ledger text; the body is still the old "Built for the Fight" page | One consistent page |

### Emojis and symbols

| URL | What |
|---|---|
| `/pages/rare-grounds-microlot-of-the-month` | star emoji review ratings and four-pointed star bullet symbols (20 hits) |
| `/blogs/how-to-coffee/is-coffee-healthy-or-unhealthy-the-full-breakdown-from-a-coffee-pro` | check-mark emoji headings (5) |
| `/blogs/how-to-coffee/colombian-coffee-a-deep-dive-into-tolimas-liquid-gold`, `/blogs/how-to-coffee/the-story-behind-the-cup-finca-la-flor-nicaragua`, `/blogs/the-honorguard/609-03-and-counting-may-giveback-update` | pointing-hand emoji before links |
| `/blogs/the-honorguard/april-mission-update-new-partnerships-viral-growth-and-service-dog-progress` | rocket emoji |
| `/blogs/the-honorguard/february-2025-mission-impact-report`, `/blogs/the-honorguard/how-coffee-heals-veterans-with-horticulture` | seedling emoji |
| `/blogs/the-honorguard/september-honorguard-update-how-you-support-veterans-and-exciting-news` | coffee cup emoji |
| Site-wide cart drawer, homepage reviews, K-cup product page | black star characters (before "Free shipping on every order" and as five-star review ratings) |

Em dashes (Cloudship house style, not a brief rule): 215 across the site, mostly in older blog posts and the old landing pages.

### Off-site and search-index issues

- Search results for "Honorguard Coffee" still quote stale copy: "25% of the profits ... pairing veterans with a service dog", "Honor Guard Coffee is registered as a veteran-owned small business ... We are pursuing B Corp certification as we grow", and a "$1,609.97" contribution total. These come from older versions of the homepage and `/pages/about-honorguard-coffee` and `/blogs/the-honorguard/yes-honorguard-coffee-is-veteran-owned-heres-what-that-actually-means` (both now 301 to current pages). They should clear once the live pages are fixed and recrawled.
- Folds of Honor: a search for "Honorguard Coffee Folds of Honor" (Cloudship's search tool, not a logged-out Google SERP) returned no result connecting the two; Folds of Honor appears only with other brands (Joffrey's, Founding Fathers, Commitment Coffee, Lee Brice blend). Whether Google itself still shows the confusion, for example in a knowledge panel or AI Overview, is unverified.
- No independent reviews or press coverage were found. Facebook was a login wall, Instagram returned 429, TikTok returned no profile content; social profiles are unverified.
- `Organization` schema lacks TikTok and YouTube in `sameAs` and carries seven empty strings.

---

## 5. Open questions for Steven

1. **Donation figure:** What is the current "donated over $X" figure, and may a dollar figure appear on the landing page and in the Meta ad at all?
2. **Gift option for Christmas:** There is no gift subscription and no prepaid plan today. Do you want one for the Q4 push (for example prepaid 3, 6 or 12 months, or a gift flow in Appstle)? The Appstle config already has gift labels; was a gift flow set up and left off? If not, what should the landing page tell gift buyers (buy a one-time bag shipped to the recipient, email you, or something else)?
3. **Final landing page URL:** Is the landing page the product page itself, or a separate page? What happens to `/pages/rare-grounds-microlot-of-the-month`, the archive and the collection so the subscription has one URL?
4. **Shipping reach:** The brief says "more than 20 states"; the site says "anywhere in the US". Which is correct today, and is free shipping on every order still true through December?
5. **Price:** Is $26 one-time / $23.40 subscribed (10% off) the price for the ad? The archive says $28/month.
6. **Larger bags:** 1 lb, 2 lb and 5 lb by request, or 2 lb and 5 lb only? Subscriber-exclusive or not?
7. **Short name:** May copy use "Rare Ground" as a short form after the full name, or always "Venus' Rare Ground: Coffee of the Month"?
8. **Skip and swap:** Can subscribers skip or swap in the Appstle portal on your current plan? The site promises both.
9. **Christmas timing:** What is the last order date for delivery before 25 Dec, and will a January lot be named before the ad runs?
10. **John:** May the site use John's surname (Buettner) and his photo with Woody, and the homepage cards for Marcos and Rebel?
11. **Brand assets:** Are the theme colors (#191614, #221E1B, #F1E9DC, #C39A5B, #A1070D) and fonts (Barlow Condensed, Barlow) the official brand palette? Can we have the logo files (mark, wordmark, full lockup) and is "Honorguard Coffee Co." in the wordmark intended?
12. **Bag labels:** The Stubby's label appears to say the mission is to "pair veterans with life-saving service dogs". Are labels being reprinted (your September 2026 update mentions new label designs)?
13. **Pillars:** How do you define Marine, Builder, Steward and Founder in your own words?
14. **Folds of Honor:** Do you still see Google mixing Honorguard up with Folds of Honor, and where (search results, knowledge panel, AI answers)?
15. **Policies:** The terms of service and privacy policy list a Cheyenne, WY street address and a phone number (likely a registered agent). Can these be changed to email only, and is support@honorguard.coffee a live address?
16. **Reviews:** Can we quote the Google reviews in the ad and landing page, and what is the current Google rating and count?

---

## 6. Sources

Live site and data endpoints (all fetched 5 Dec 2026):

- https://www.honorguardcoffee.com/
- https://www.honorguardcoffee.com/products/single-origin-coffee-of-the-month
- https://www.honorguardcoffee.com/products/single-origin-coffee-of-the-month.js
- https://www.honorguardcoffee.com/products.json?limit=250
- https://subscription-admin.appstle.com/app/storefront-config/d4752f.myshopify.com/config-96ad4ead3aa79edc.json (Appstle storefront config referenced by the product page)
- https://www.honorguardcoffee.com/cdn/shop/t/39/assets/honorguard.css
- https://www.honorguardcoffee.com/cdn/shop/t/39/assets/hg-sections.css
- https://www.honorguardcoffee.com/sitemap.xml and its product, page, collection, blog and article sitemaps (126 URLs fetched)
- https://www.honorguardcoffee.com/collections/limited-micro-lot-of-the-month
- https://www.honorguardcoffee.com/pages/rare-grounds-microlot-of-the-month
- https://www.honorguardcoffee.com/pages/rare-ground-archive
- https://www.honorguardcoffee.com/pages/microlot-march-2026
- https://www.honorguardcoffee.com/pages/rare-ground-rwanda-jarama-april-2026
- https://www.honorguardcoffee.com/pages/rare-ground-bolivia-san-juan-may-2026
- https://www.honorguardcoffee.com/blogs/coffee-of-the-month/single-origin-coffee-of-the-month-club
- https://www.honorguardcoffee.com/blogs/coffee-of-the-month/december-2026-java-kayumas-natural
- https://www.honorguardcoffee.com/pages/about-coffee-that-delivers
- https://www.honorguardcoffee.com/pages/fight-for-veterans
- https://www.honorguardcoffee.com/pages/support-veterans-with-every-bag-of-coffee
- https://www.honorguardcoffee.com/pages/specialty-coffee-supporting-heroes
- https://www.honorguardcoffee.com/pages/veteran-owned-coffee
- https://www.honorguardcoffee.com/pages/why-our-coffee
- https://www.honorguardcoffee.com/pages/the-dogs
- https://www.honorguardcoffee.com/pages/contact
- https://www.honorguardcoffee.com/pages/sustainability
- https://www.honorguardcoffee.com/pages/learn-how-its-made
- https://www.honorguardcoffee.com/pages/learn-decaf
- https://www.honorguardcoffee.com/products/luccas-peruvian-single-origin
- https://www.honorguardcoffee.com/blogs/the-honorguard (mission updates, including the January, February, April, May, July and September posts and september-2026-mission-update-sorry-its-so-late)
- https://www.honorguardcoffee.com/policies/terms-of-service
- https://www.honorguardcoffee.com/policies/privacy-policy
- https://www.honorguardcoffee.com/policies/contact-information
- https://www.honorguardcoffee.com/policies/shipping-policy
- https://www.honorguardcoffee.com/policies/refund-policy
- https://www.honorguardcoffee.com/policies/subscription-policy

Search and off-site (5 Dec 2026):

- Web searches: "Honorguard Coffee"; "Honorguard Coffee Nampa Idaho veteran owned Steven Ferguson"; "Honorguard Coffee Folds of Honor"; "Sable Warriors" Honorguard; reviews and social queries
- https://www.aarp.org/veterans/military-owned-coffee-brands/ (returned in results; does not mention Honorguard)
- https://missionrollcall.org/veteran-voices/articles/veteran/ferguson/ (403, unverified)
- https://babyboomer.org/?p=665192 (403, unverified)
- https://www.facebook.com/p/Honorguard-Coffee-61550838926220/ (login wall)
- https://www.instagram.com/honorguard_coffee/ (HTTP 429)
- https://www.tiktok.com/@honorguard.coffee (no profile content returned)
- https://www.youtube.com/@HonorguardCoffee (linked from footer; not fetched)

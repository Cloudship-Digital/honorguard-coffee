# Installing the Rare Ground landing page (for Steven)

Two files: `sections/rare-coffee-of-the-month.liquid` and `templates/page.rare-coffee-of-the-month.json`. They add a new page only; no product, product URL or existing template changes. The buy buttons link to the existing product page, so the Appstle widget stays where it already works.

Before publishing, Steven approves every word, fills in or confirms the bracketed items, and Joshua checks the page against the hard rules in `../CLAUDE.md`.

## Steps

- [ ] Duplicate the live theme (Online Store, Themes, ... , Duplicate) and work on the copy.
- [ ] In the copy, Edit code: add a new section `rare-coffee-of-the-month.liquid` and paste the file; add a new template `page.rare-coffee-of-the-month.json` and paste the file.
- [ ] Online Store, Pages, Add page: title "Rare Single Origin Coffee of the Month Club", handle `rare-coffee-of-the-month`, template `page.rare-coffee-of-the-month`. Leave the body empty (the section supplies the H1; check the theme does not print a second H1 from the page title).
- [ ] SEO fields: title `Rare Single Origin Coffee of the Month Club | Honorguard Coffee`, description from `../docs/research/discoverability-coffee-of-the-month.md` (Priority 2), after Steven confirms shipping and cancel terms.
- [ ] Customize the page in the theme editor: pick the product, hero image (Venus) and founder image (Steven with Venus), fill the gift copy, the order-by date and the donated figure (or leave blank to hide), and check the lot table.
- [ ] Preview the copy theme on mobile and desktop. View source and confirm the answer block, price, lot table and questions are in the HTML.
- [ ] Click both buttons: "Start the subscription" must open the product with the monthly plan selected; place a test subscription order through Appstle and cancel it.
- [ ] Run Google's Rich Results Test on the preview URL.
- [ ] Publish the theme copy, then point the "Rare Ground" menu item at `/pages/rare-coffee-of-the-month`.
- [ ] Only after confirming no printed QR code points there: 301 `/pages/rare-grounds-microlot-of-the-month` to the new page.

## Monthly

Update the lot fields and the "Updated" line when the coffee changes. Later improvement: move the lot fields into product metafields so the product page and this page can't disagree.

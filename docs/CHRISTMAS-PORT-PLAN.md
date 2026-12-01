# magyxco.nl — Christmas port from tryscent.co (plan, 01.12.2026)

Store `mymsoffice.myshopify.com`, live theme #161178288266 `magyxconl-fm-theme/main` (GitHub-connected, we have push).
Source of everything ported: tryscent.co work tree
`C:/Users/adrwa/AppData/Local/Temp/claude/4b640565c2a7acbf/04249a88-508c-4aa5-8e0d-06ff0bcfd6c6/scratchpad/tsco-local/`
(before-state: `.../1f92d1b5-3a1b-497e-b5df-fc3e9c3a5654/scratchpad/push/base/`; per-file diffs: `.../scratchpad/nl-xmas/diffs/`).

## Decisions (Adrian, 01.12.2026)
- Offer: flat 30%, like tryscent.co (tryscent.co = automatic "30% OFF", min 2 items, collections lagerforsaljning + black-utique).
- Look: same as tryscent.co (red/green top bar, green header scheme, green/gold card strip).
- Hero: tryscent.co Christmas homepage hero (section + desktop layout + 2 Christmas images).
- Search: price comparison against the designer retail price (`custom.original_retail_price`, EUR), no scraping.

## Work, in order
1. Worktree from fresh `origin/main` (not the gift-guide checkout). Backup: branch + tag at origin/main on the remote, `theme pull` of live into `Documents/dev/_backups/magyxconl-live-2026-12-xx/`.
2. Christmas look
   - `assets/pm-card.css`: 1:1 green/gold strip from tryscent.co. `settings_data.json` `product_card_promo_text` (EN source).
   - `settings_data.json`: add `scheme-xmas` (#0e3b27 bg, white text/buttons); header section `color_scheme` → scheme-xmas. Do NOT port tryscent.co's drawer-menu pm-header.css changes.
   - `header-group.json` `offer_timebar_PNTbqg`: red #b3121f + green #14502f, prepend/append Christmas texts.
   - Goal line: port tryscent.co's Kite goal mode (`goal_source: kite`, `goal_kite_*`) into offer-timebar.liquid + tb-goal-line.liquid/js/css, adapted to magyxco.nl's newer tb-goal-line.js (384 lines). Kite NL goals: free shipping €50, Beauty Box €70.
3. Homepage hero: copy `sections/homepage-hero.liquid` + `assets/pm-s-homepage-hero.css` from tryscent.co (replaces aaroma's mgx-hero version; only used in index.json). index.json: enable it with tryscent.co's settings (overlay, Christmas images, mobile_fit_screen), disable `black_friday_hero`. Copy `Magyx_Christmas_PC_hero.jpg` + `Magyx_Christmas_Mobile_hero.jpg` from globisoft Files to mymsoffice Files (staged upload of original bytes). Text: reuse magyxco.nl's current hero copy (NL/FR translations exist; setting ids differ, so re-register).
   - Desktop CSS: products start differs per picture; with the Christmas image the tryscent.co numbers (47%, 2.36:1) apply as-is.
4. Lander-v1 `black_friday_hero`: settings like tryscent.co (gift-guide image, Julrea colours, one highlighted 30% tile, others disabled).
5. Misc copy: `builder-alpine.liquid` H1 "Black Friday Just Got Personal" → Christmas; `product.bundle-save.json` timer eyebrow; `product.payday-60.json` "Early Black Friday deal" badge (check use first).
6. Gift guide: port flat-offer mode (`flat_text` in gg-bundle-builder.liquid, `nextText` fallback in gg-builder.js — NL file is older, patch by hand), gg-hero `newline_to_br`; page.gift-guide.json copy → 30%.
7. Search comparison (new on magyxco.nl): step B in the existing `mgx-search` overlay — picking a perfume shows "our price vs designer price" from `custom.original_retail_price` (93/134 active products), our row clickable to the product page. Price per 100 ml in EUR, page-locale number format. Number parsing "Nr." + "No.", gender tags Voor Mannen/Voor Vrouwen/Unisex. All labels as locale keys (en/nl/fr/et/lt/lv). Products without the metafield: no comparison, row opens the product as today.
8. Discounts (admin, at go-live): update "30% OFF" (1420399902858) min 4 → 2; end 25/35/40% OFF (1420399870090/…935626/…968394) by setting endsAt = now (reversible, not deleted). Free-shipping discount untouched. Kite untouched.
9. Translations: EN source in templates/settings; native NL + FR via translationsRegister (current digests) for every new/changed text; ET/LT/LV where a translation already existed, else leave EN fallback (as today).
10. QA on a share preview of the dev theme (1440/1920/2560 + 390; NL + FR), then: fetch → empty HEAD..origin/main → `git push origin <branch>:main` → ~1 min → pull touched files, compare after `tr -d '\r'` (context/template files: compare body.content) → discounts swap → live check (no "Black Friday"/"40%" text, cart shows 30% from 2 bottles via /cart.js read, never a real checkout).

## Rollback
`git revert` the merge on main (or push files from the backup folder with `--only`), restore discounts (clear endsAt, min back to 4).

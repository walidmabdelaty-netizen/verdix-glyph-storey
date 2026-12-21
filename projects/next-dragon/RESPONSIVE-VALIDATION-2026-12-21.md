# NEXT DRAGON — Responsive Revision and Verification Record

**Date:** 2026-12-21  
**Repository:** `walidmabdelaty-netizen/verdix-glyph-storey`  
**Branch:** `model/next-dragon`  
**Shopify store:** `dev-stores-vsowys0m.myshopify.com`  
**Shopify theme:** NEXT DRAGON — `gid://shopify/OnlineStoreTheme/142795538507`

## Purpose

This record documents the final responsive refinement requested for the non-transferable NEXT DRAGON reference model. It records the source change and the checks actually performed. It does not certify a production release.

## Source changes synchronized to the model branch

The following three files were synchronized from the Shopify theme to the public model source layer:

- `projects/next-dragon/theme/assets/next-dragon-hero-poster.css`
- `projects/next-dragon/theme/sections/next-dragon-hero.liquid`
- `projects/next-dragon/theme/templates/index.json`

The Hero section now exposes an editable `brand_logo` image-picker setting. The homepage template points this setting to the uploaded NEXT DRAGON circular logo. The existing campaign Hero image, text, button, and page structure are retained.

Responsive styles preserve the logo's black canvas through screen blending and reserve separate text and logo lanes. A dedicated tablet rule targets widths from 750px through 989px. The mobile layout retains its separate image-first presentation below 750px.

GitHub synchronization commits on `model/next-dragon`:

- CSS: `6423b0f835dd3488cc39c3c8b734b3d3b4d370f7`
- Hero Liquid section: `7c1723193662b67a738c3f3a3689add797ee6d3b`
- Homepage template: `e98efd2441abf59aa7f698375efc8281970c62ee`

Shopify theme-history commit: `7067d97a612cabc85c90d5add593298c38d72996`. Shopify reports the changed files under `awaitingPublish`; the theme has not been published to storefront visitors.

## Rendered preview captures

Shopify theme preview captures were generated at **390px mobile width** for:

- `/`
- `/products/cressi-diver-man-one-piece-wetsuit-5-mm`
- `/collections/diving-water-sports`
- `/pages/contact`
- `/cart`

The homepage was also captured at **1440px desktop** and **390px mobile** after the responsive Hero update.

These are rendered screenshot captures, not automated interaction tests. Menu activation, CTA clicks, form submission delivery, and checkout/order behavior were not functionally exercised by the screenshot tool.

## Static checks performed

| Check | Result |
|---|---|
| Homepage `templates/index.json` parse | PASS — JSONC parsed |
| All seven theme template JSONC files | PASS — parsed |
| Hero Liquid conditional balance | PASS — 13 `if` / 13 `endif` |
| Hero Liquid schema delimiters | PASS — one open / one close |
| Hero poster CSS brace balance | PASS — 37 opening / 37 closing |
| Escaped-newline artifact scan in changed Shopify files | PASS — none found |
| Tablet responsive rule | PRESENT — 750px–989px |
| Shopify Theme Check against active Horizon | NOT RUN |

Static checks establish syntax and source structure only; they do not prove complete browser compatibility.

## Explicit limitations and outstanding acceptance

1. **Tablet visual capture remains unverified.** The connected Shopify screenshot tool exposes mobile (390px) and desktop (1440px) captures, but no custom tablet viewport. The 750px–989px layout was reviewed and given a dedicated responsive rule, but it was not visually captured at a real tablet width.
2. **Public storefront identity remains unverified.** The user reported that the public store URL displayed a wine-demo storefront rather than NEXT DRAGON. An admin theme preview capture is not proof that the public visitor URL now resolves to the NEXT DRAGON theme. No theme publication was performed to try to change that.
3. **Functional end-to-end tests remain unverified.** Screenshot capture does not test touch interactions, form delivery, or real visitor navigation.
4. **Shopify Theme Check was not run** in this session.

## Gate decision

**Responsive source refinement: synchronized.**  
**Mobile rendered preview captures: generated.**  
**Tablet visual acceptance: OPEN.**  
**Public storefront/theme alignment: OPEN.**  
**Publication: NOT AUTHORIZED / NOT PERFORMED.**

NEXT DRAGON should not be marked fully closed or used as a verified public customer preview until the tablet visual check and correct public storefront theme resolution are confirmed. The next commercial theme project remains separate and must not be started from this demo branch.

## GitHub Actions execution status

Push-triggered runs associated with the three source-sync commits and the validation-record update ended with conclusion `failure`. The latest inspected run had one job, an empty `steps` array, and `runner_id: 0`; therefore no validation step is recorded as having executed. This must not be reported as a failed JSON/schema assertion or as evidence that the changed source itself failed the workflow tests.

The account also displayed a GitHub payment-authorization/billing warning in the owner-provided settings capture. This is a possible explanation for the runner not starting, but the precise cause was not established from the run metadata. CI status remains **INCONCLUSIVE — workflow did not reach test steps**. The owner must restore GitHub Actions availability/billing and obtain a completed run before CI can be accepted.

## Final business identity and policy integration — 2026-12-21

The Shopify theme received an additional committed version, `637cff58a260a6737af8d30e28eeaa48c179d31e`, with eight files awaiting publication. It adds the official Verdix Glyph contact component to the footer and Contact page, changes the copyright label to Verdix Glyph, and links the custom Privacy Policy and Portfolio Terms of Use pages.

The published custom Privacy Policy page was updated and a Portfolio Terms of Use page was created. The Shopify-native Privacy Policy record could not be changed because the connected app lacks `write_legal_policies`. Shopify's store contact email remains the personal Gmail account address; the new official business email is displayed to visitors but is not yet confirmed as the contact form's notification destination.

The final theme source overlay now has 24 approved public files. The repository's workflow has been updated to validate the exact inventory, eight JSON/JSONC files, and thirteen Liquid schema files.

The public root was successfully opened using the retained visitor password `777`; the page identity and Hero heading were confirmed as NEXT DRAGON. The earlier 390px mobile smoke test was against the then-published version and reported no horizontal overflow. The latest committed contact/footer changes have not yet been visually accepted on all three device classes because those changes remain unpublished. The 768px tablet session returned the page accessibility tree but no dependable screenshot/computed layout report. Desktop acceptance after the final contact changes is also open.

The theme has not been published. A completed GitHub Actions pass and Shopify Theme Check remain outstanding. The final acceptance decision and exact owner-side administrative actions are in [FINAL-ACCEPTANCE-AND-INTEGRATION-2026-12-21.md](FINAL-ACCEPTANCE-AND-INTEGRATION-2026-12-21.md).

## Public browser metrics — current published version only

A browser session opened the public preview using the retained visitor password and measured the then-published storefront at 390px, 768px and 1440px widths. In all three captures, `document.documentElement.scrollWidth` did not exceed `innerWidth`; no horizontal document overflow was detected.

Important boundary: the captured page still showed the pre-publication footer (copyright label `Verdix-Vg`, no Verdix contact cards, and only the prior Privacy Policy link). This proves that the browser was rendering the current published version, not the newly committed eight-file release. It is therefore a baseline measurement only; it is **not** responsive acceptance of the latest saved changes.

The latest committed theme remains awaiting publication. Visual acceptance of the new circular logo overlay, contact cards, Terms link and updated copyright on mobile/tablet/desktop must be repeated against the published update or an authenticated current-theme preview before this gate is closed.


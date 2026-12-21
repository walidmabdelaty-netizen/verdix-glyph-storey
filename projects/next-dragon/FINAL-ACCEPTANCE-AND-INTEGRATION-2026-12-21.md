# NEXT DRAGON — Final Portfolio Model Acceptance & Repository Integration Report

**Report date:** 2026-12-21  
**Project:** NEXT DRAGON portfolio reference model  
**Shopify store:** `dev-stores-vsowys0m.myshopify.com`  
**Shopify theme:** `NEXT-DRAGON` · `gid://shopify/OnlineStoreTheme/142795538507` · role `MAIN`  
**Public evidence repository:** `walidmabdelaty-netizen/verdix-glyph-storey`  
**Model source branch:** `model/next-dragon`

## 1. Executive decision

NEXT DRAGON remains a **password-protected, non-sale, non-transferable Shopify portfolio model**. It is not a store for selling products, accepting orders, taking payments, shipping products, or transferring the original theme/store to a customer.

The visitor preview password is intentionally retained as `777`. The password was used for preview verification; no password setting was removed or changed.

The Shopify theme changes have been saved in theme history. They are **not yet published**. The matching public source layer has been expanded and synchronized to the dedicated `model/next-dragon` branch of Verdix Glyph Storey. No changes were made to `main`, the private engineering repository, or customer projects.

## 2. Shopify theme changes saved

The latest theme-history commit is:

`637cff58a260a6737af8d30e28eeaa48c179d31e`

Shopify returned no rejected files, no pending unsaved edits, and no push errors. The following eight files are in `awaitingPublish`:

- `assets/next-dragon-hero-poster.css`
- `blocks/footer-copyright.liquid`
- `blocks/footer-policy-list.liquid`
- `sections/footer-group.json`
- `sections/next-dragon-hero.liquid`
- `sections/verdix-business-contact.liquid`
- `templates/index.json`
- `templates/page.contact.json`

The Hero uses an editable logo image-picker setting connected to the supplied NEXT DRAGON circular logo. The ring, cyan/blue palette, existing campaign image, headings and primary CTA were retained. The tablet breakpoint is explicitly styled for 750px–989px; mobile uses a separate image-first layout.

A reusable Verdix Glyph business contact section was added to the footer and Contact page. It displays:
- Business email: `walidabdelatyverdixglyph.msf@gmail.com`
- WhatsApp Business: `+201014000611`
- Direct call: `+201280730797`

Each item is a working `mailto:`, `https://wa.me/`, or `tel:` link. The footer copyright label now uses **Verdix Glyph**, while the Shopify Admin store name remains unchanged. The footer policy menu includes both Privacy Policy and Portfolio Terms of Use.

## 3. Shopify pages and policies

The custom Privacy Policy page (`/pages/privacy-policy`) was updated to describe the portfolio accurately, remove the personal Gmail address, and display the approved Verdix Glyph business contact details.

A new published page was created:

- **Portfolio Terms of Use**
- Handle: `terms-of-use`
- Page ID: `gid://shopify/Page/380220538955`

It explains that NEXT DRAGON is a reference model only, is not offered for sale or transfer, and that customer implementations are separately scoped and built.

The Shopify-native Privacy Policy record was **not** updated. Shopify rejected `shopPolicyUpdate` because the connected app does not have the `write_legal_policies` scope. The custom portfolio Privacy Policy page is updated and linked, but the native Shopify policy record still requires owner action in Shopify Admin.

## 4. Official source repository integration

The public source layer in `projects/next-dragon/theme/` now has an exact expected inventory of **24 files**. It remains a sanitized custom overlay, not a complete Horizon theme export.

| Source class | Count |
|---|---:|
| CSS assets | 2 |
| Liquid sections | 11 |
| Liquid blocks | 2 |
| Liquid snippets | 1 |
| JSON/JSONC files | 8 |
| **Total** | **24** |

Newly represented public source files include:
- `sections/verdix-business-contact.liquid`
- `sections/footer-group.json`
- `blocks/footer-copyright.liquid`
- `blocks/footer-policy-list.liquid`

The Contact page template and all changed Shopify-owned source files were synchronized to the same model branch. The GitHub source validation workflow has been expanded to check the exact 24-file inventory, eight JSON/JSONC files and thirteen Liquid schema files.

**Repository boundary:** this public repository contains approved portfolio source and professional evidence only. The private engineering repository remains separate. No customer credentials, personal Gmail address, API tokens, private Shopify settings, customer/order data, or internal secrets were added.

## 5. Verification record

### Static Shopify theme source checks

The following checks were run against the changed theme files:

| Check | Result |
|---|---|
| `sections/footer-group.json` parse | PASS |
| `templates/page.contact.json` parse | PASS |
| Verdix contact section schema JSON | PASS |
| Footer copyright block schema JSON | PASS |
| Footer policy block schema JSON | PASS |
| NEXT DRAGON Hero schema JSON | PASS |
| Liquid `if`/`endif` balance in the four changed Liquid files | PASS |
| CSS brace balance in contact section and Hero asset | PASS |
| Search for personal Gmail in changed theme source | No matches |
| Password configuration modified | No |

Shopify Theme Check was not available in the connected theme shell; it was **not run** and is not marked as passed.

### Browser and responsive checks

The public root URL was opened with the visitor password `777`. The storefront identity was confirmed as NEXT DRAGON, with the expected Hero heading:

“Dive deeper. Train stronger. Explore further.”

A mobile-width check at 390px on the currently published visitor version reported no horizontal overflow, no clipped headings, and fit for the Hero, category/product cards, CTA and footer. This check predates publication of the latest eight-file theme version and therefore does not constitute final visual acceptance of the newly added contact elements.

The connected Shopify screenshot tool supports fixed 390px mobile and 1440px desktop captures, but not a custom tablet width. A tablet-width browser preview was opened at 768px; the returned accessibility tree showed the expected storefront sections, but it did not provide a reliable rendered screenshot or computed overflow report for the latest committed theme.

Accordingly:
- Mobile current live version: **smoke check passed; latest committed version still awaits publication**.
- Tablet latest committed version: **not visually accepted**.
- Desktop latest committed version: **not visually accepted after the final contact/policy changes**.
- Contact form delivery: **not tested**.

## 6. Administrative actions still required

Two Shopify account settings remain outside the connected app's permissions:

1. **Contact-form notification destination.** Shopify Admin currently reports both `shop.email` and `shop.contactEmail` as the personal Gmail address `walid.m.abdelty@gmail.com`. The new public business email is displayed on the portfolio, but the contact form's notification destination has not yet been changed. Set the Shopify store contact email to `walidabdelatyverdixglyph.msf@gmail.com` in Settings → General, then submit a controlled contact test and confirm receipt.
2. **Shopify-native Privacy Policy record.** The connected app lacks `write_legal_policies`. Review and update the native policy in Settings → Legal so its wording matches a non-sale portfolio model and does not describe retail purchases or transactions. The custom portfolio Privacy Policy page is already updated.

The owner-facing Admin links are recorded in the project handover instructions:
- Settings → General: `https://admin.shopify.com/store/dev-stores-vsowys0m/settings/general`
- Settings → Legal: `https://admin.shopify.com/store/dev-stores-vsowys0m/settings/legal`

## 7. GitHub Actions status

The source-validation workflow had previously ended before any job steps were executed (empty `steps` array and `runner_id: 0`). The owner's GitHub settings page showed a payment-authorization warning. This makes the earlier CI outcome **inconclusive**, not a confirmed source-code test failure.

The workflow now targets the 24-file source set and its schema checks. A completed green run is still required before CI can be marked PASS. No false CI success is claimed in this report.

## 8. Release and closure decision

**Completed and recorded:**
- The approved logo overlay and responsive CSS are saved in Shopify theme history.
- Business email, WhatsApp Business and direct-call links are added to Contact and footer.
- Footer copyright branding is Verdix Glyph.
- Custom Privacy Policy and Portfolio Terms of Use pages are published.
- Theme source inventory has been expanded and synchronized to the 24-file public model layer.
- Public source branch is `model/next-dragon`; `main` and the private engineering repository were not changed.
- Password `777` remains part of the model preview access design.

**Not yet closed:**
- Publish the committed Shopify theme version (requires explicit owner approval).
- Verify the published result on mobile, tablet and desktop.
- Change Shopify's Contact email from the personal Gmail to the official business email.
- Update the Shopify-native Privacy Policy record from Settings → Legal.
- Test a Contact submission and confirm arrival at the official business inbox.
- Obtain a completed successful GitHub Actions run.
- Run Shopify Theme Check.

NEXT DRAGON is therefore **source-integrated and saved, but not yet release-accepted**. The commercial Shopify Theme Store product remains a separate next project and is not included in this model branch.

## 9. Final repository tree and latest CI read-back

The GitHub tree at commit `99b754a2bf41dce3d7c49e2f758a0f42ddfa28a9` was read recursively. The tree response was not truncated and contained **exactly 24 files** under `projects/next-dragon/theme/`, matching the workflow's expected inventory.

Latest inspected source-validation run:
- Workflow run: `50708372984` (run number 34)
- Commit: `99b754a2bf41dce3d7c49e2f758a0f42ddfa28a9`
- Conclusion: `failure`
- Job steps: empty
- Runner ID: `0`

Because no job steps executed, this remains **CI startup failure / inconclusive**, not a source assertion failure. The GitHub billing/payment authorization issue previously displayed in account settings remains the suspected operational cause, not a verified causal diagnosis.

## 10. Exact source-tree verification snapshot

At verification snapshot commit `32611ce1b93e0746e0039c81470813f9d95cf27f`, the recursive Git tree (`5d1027644a0700e99411efc1d6d9507fa18e66fe`) was not truncated and contained exactly **24** files under `projects/next-dragon/theme/`. The 24-path list matched the validation workflow inventory. Subsequent commits in this sequence updated documentation only, not the theme source inventory.


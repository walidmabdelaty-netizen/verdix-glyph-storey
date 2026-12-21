# NEXT DRAGON — Public Reference Model

**Original record date:** 2026-11-30  
**Gate 01 publication update:** 2026-12-07  
**Project type:** Shopify reference storefront / illustrative catalog  
**Base theme:** Horizon

## Approved scope

NEXT DRAGON is a public reference model demonstrating Shopify storefront design and implementation. It is not a retail offer, checkout flow, wholesale/B2B platform, store-transfer marketplace, or client project repository. Product and brand references are illustrative display material.

**The NEXT DRAGON reference model is not for sale, transfer, or handover.** A customer's selection of this model does not transfer the original demo store, its original theme, or its model-specific repository branch.

The model exists so prospective customers and B2B companies can inspect the work, consider whether its design and capabilities fit their needs, and choose the scope of a separate engagement. The customer may choose:

- A Shopify store implementation only;
- Brand identity and digital assets only;
- A combined brand, digital-assets, and Shopify-store package.

The customer is not required to select the full package. Any customer implementation is built separately, with a customer-specific Shopify store and an original theme, under an agreed scope and contract.

The delivery model uses a **90% reference-model gate**: the final **10% remains deliberately deferred** until the prospective customer selects the required scope from the options above. This is a commercial and implementation decision gate, not a claim that code completion, QA, or release readiness has been measured and proven at exactly 90%.

## Customer preview access

**Preview storefront:** https://dev-stores-vsowys0m.myshopify.com/  
**Storefront preview password:** `777`

The password is intentionally published as a customer-facing demo access code. It is for the storefront password page only; it is not a Shopify Admin, staff, API, or account credential.

Because this repository is public, anyone who finds this record can use the preview password. The preview store must contain only information and assets intended for public demonstration. Do not add real customer information, private orders, private contact details, credentials, confidential commercial data, or internal operational details.

## Repository boundary

This public project record belongs in Verdix Glyph Storey as authorized professional-work evidence. The private Shopify Engineering Workflow repository remains the operational boundary for store identifiers not intended for publication, customer data, credentials, private configurations, internal workflows, and client operations.

The public `theme/` directory contains only the sanitized NEXT DRAGON-specific source layer. It is not a complete Horizon theme export or a standalone copy of the base theme. The base Horizon theme and its core layout/configuration files remain in Shopify and are not redistributed here.

The operational `DESIGN.md` was excluded because it contains private store/contact details and internal operational context. No Shopify settings export, product/customer/order data, credentials, private contact details, or confidential operational files are included in this public record.

## Verified implementation evidence

- The active Horizon theme uses custom NEXT DRAGON sections for the portfolio experience.
- Product, collection, search, and cart experiences are portfolio-oriented.
- Product and collection presentation labels identify the displayed content as illustrative and not for sale.
- The cart page is a portfolio CTA rather than an order or checkout interface.
- Shopify read-back recorded 22 active products and 62 variants; all 62 variants had inventory tracking enabled, DENY inventory policy, zero quantity, and availableForSale=false at the recorded check.
- A separate portfolio-specific privacy page is published and footer-linked. The Shopify-native privacy policy record remains generic because the connected Admin API lacked the required write scope.
- Store contact and identity updates remained pending in Shopify Admin at the original evidence extraction. Private values are intentionally not reproduced here.
- Contact-form delivery to the final approved recipient has not been independently tested.

## Pre-synchronization and publication checks

| Check | Result |
|---|---|
| Published JSON/JSONC templates parsed on 2026-12-07 | PASS — 7/7 |
| Custom Liquid section schema blocks parsed on 2026-12-07 | PASS — 10/10 |
| Active Shopify Horizon contains all ten NEXT DRAGON sections and both CSS assets | PASS |
| Active Horizon theme pending edits at read-only inspection | None reported |
| Credential-pattern scan over selected published source files | PASS — no matches in the recorded scan |
| Private contact/detail scan over selected published source files | PASS — no matches in the recorded scan |
| Rendered desktop/mobile visual inspection | NOT VERIFIED |
| Theme Check against the current active Horizon theme | NOT RUN |
| Rill browser entry into the storefront homepage | NOT VERIFIED — the password handoff timed out |
| Real contact-form email delivery | NOT VERIFIED |

The Rill attempt confirmed that the homepage URL redirected to the password page and that the password page returned HTTP 200. It did not enter the homepage. Two 404 errors were recorded on the password page for a ShopifySans regular-font resource and `favicon.ico`; those observations do not establish that the main storefront has the same errors.

A historical Theme Check record dated 2026-08-16 describes a separate local theme working copy. Its result is not proof that the current active Horizon theme passed Theme Check.

## Gate 01 record

The formal scope, evidence, access boundary, and remaining unverified checks are recorded in [NEXT DRAGON — Gate 01 Closure Record](GATE-01-CLOSURE-2026-12-07.md).

Gate 01 is closed for the model's public identity, non-transfer boundary, repository/source linkage, independent model branch, and publication of preview access details. This does not certify production readiness, a complete Horizon theme export, full visual acceptance, or successful browser and Contact end-to-end tests.

## Synchronization note

This public evidence record is not a substitute for a complete customer-specific source package. The Shopify theme version and GitHub commit are separate artifacts. Repository synchronization does not publish a Shopify theme or transfer the demo store.


## Final source synchronization — 2026-12-07

The active Shopify Horizon theme inventory was reconciled to **495 files**. The public model folder contains the **20-file NEXT DRAGON custom overlay**, not a full Horizon export. Those 20 paths were compared against Shopify; 7 JSON templates and 10 Liquid section schema blocks passed static parsing. The dedicated GitHub Actions validation workflow checks the same bounded public source layer.

See [FINAL-INTEGRATION-CLOSURE-2026-12-07.md](FINAL-INTEGRATION-CLOSURE-2026-12-07.md) for the final closure record and verification boundaries. Theme Check and full browser/contact end-to-end acceptance remain separate and unverified.

## Responsive refinement — 2026-12-21

The latest responsive source update and its verification boundaries are recorded in [RESPONSIVE-VALIDATION-2026-12-21.md](RESPONSIVE-VALIDATION-2026-12-21.md). Mobile screenshot previews were generated for the homepage, a product page, a collection page, Contact, and Cart. The homepage was also captured at desktop width.

The tablet layout has a dedicated 750px–989px rule, but a rendered tablet-width screenshot was not available from the connected Shopify preview tool. The public storefront URL was also reported to show a different wine-demo storefront, so public visitor access to the NEXT DRAGON theme remains unverified. The Shopify theme-history commit is awaiting publication; no publication was performed. Do not treat the model's responsive or public-preview gate as fully closed until those outstanding checks are completed.

GitHub Actions push runs for this update ended before any job steps executed (the latest job reported an empty step list and `runner_id: 0`). CI is therefore **inconclusive**, not a source-validation failure. The owner-provided GitHub settings capture also shows a payment-authorization warning; whether this caused the runner-start failure is not confirmed. See the responsive validation record for exact evidence.

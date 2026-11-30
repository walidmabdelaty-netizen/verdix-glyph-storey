# NEXT DRAGON — Portfolio Evidence Record

**Record date:** 2026-11-30  
**Project type:** Shopify portfolio / illustrative catalog  
**Source theme:** Horizon, main theme at the time of review

## Approved scope

NEXT DRAGON is a portfolio demonstration of Shopify storefront design and implementation. It is not a retail store, checkout flow, wholesale/B2B platform, store-transfer marketplace, or client project repository. Product and brand references are display material only. The intended inquiry path is a request for a separate Shopify development engagement.

## Repository boundary

This record belongs in Verdix Glyph Storey as authorized professional-work evidence. The private Shopify engineering workflow repository remains the operational boundary for store identifiers, customer data, credentials, private configurations, and client operations.

The operational DESIGN.md was excluded because it contains private store/contact details and internal operational context. No Shopify settings export, product/customer/order data, credentials, store-specific identifiers, or private contact details are included in this record.

## Verified implementation evidence

- The active Horizon theme uses custom NEXT DRAGON sections for the portfolio experience.
- Product, collection, search, and cart experiences are portfolio-oriented.
- Product and collection presentation labels display-only and illustrative content as not for sale.
- The cart page is a portfolio CTA rather than an order or checkout interface.
- Shopify read-back recorded 22 active products and 62 variants; all 62 variants had inventory tracking enabled, DENY inventory policy, zero quantity, and availableForSale=false at the recorded check.
- A separate portfolio-specific privacy page is published and footer-linked. The Shopify-native privacy policy record remains generic because the connected Admin API lacked the required write scope.
- Store contact and identity updates remained pending in Shopify Admin. Private values are intentionally not reproduced here.
- Contact-form delivery to the final approved recipient has not been independently tested.

## Pre-synchronization checks

| Check | Result |
|---|---|
| Seven selected JSON/JSONC page templates parsed | PASS |
| Ten custom Liquid section schema blocks parsed as JSON | PASS |
| Credential-pattern scan over selected project files | PASS — no matches |
| Private store-domain and personal-contact scan over selected project files | PASS — no matches |
| Shopify theme pending-edit check | PASS — no pending theme edits at extraction |
| Rendered desktop/mobile visual inspection | NOT VERIFIED |
| Theme Check / complete Liquid static analysis | NOT RUN |
| Browser end-to-end test | NOT RUN |
| Real contact-form email delivery | NOT VERIFIED |

## Claims boundary

This record does not claim a complete theme export, successful public storefront access, completed legal review, verified external email delivery, browser-level acceptance, or a 10/10 release status. Shopify Partner Development password protection is a platform constraint, not a project defect.

## Synchronization note

This evidence record is not a substitute for the complete selected source package. The Shopify theme version and GitHub commit are separate artifacts. No Shopify publish action is performed by repository synchronization.

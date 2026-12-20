---
name: ecommerce-ucp-feed-audit
description: Audit Shopify or WooCommerce category architecture, faceted filter crawl traps, out-of-stock equity, Product/Offer/Shipping schema, Google Merchant Center feed health, and Universal Commerce Protocol (UCP) readiness in File 08 (08-ecommerce-feed-plan.md). Use when optimizing an online store for Google Shopping and AI shopping agents.
---

# Ecommerce SEO, Merchant Feed and UCP Readiness Audit

## 1. Purpose and Inputs
- **Goal:** Optimize Shopify or WooCommerce stores so high-intent category pages rank cleanly, product data passes Google Merchant Center checks, and structured catalog feeds stay ready for AI shopping agents and Universal Commerce Protocol (UCP).
- **Read First:** `CLAUDE.md`, `06-tech-wp-fix-log.md` (if present), and store details or a product feed CSV (`sample-merchant-feed.csv` from the Practice Sample Dataset Kit if practicing).
- **Gear 1/2 Plain-Text Parity:** Paste this file plus your platform (Shopify or WooCommerce), top 3 categories, and sample feed rows into any web AI chat.
- **Output Target:** Write or update `08-ecommerce-feed-plan.md` inside `seo-command-center/`.

## 2. Step-by-Step Workflow
1. **Audit Category-First Architecture:** Verify that broad commercial queries map to clean collection/category pages (with concise intro copy, clear H1, and buyer guide links) rather than forcing individual product pages to carry broad category demand.
2. **Check Faceted Filters, Variants and Pagination:** Identify crawl traps from filter URLs (`?color=`, `?sort=`, `?price=`). Recommend clean canonical tags or `noindex` rules on low-value filter combinations while keeping high-demand sub-categories cleanly indexable.
3. **Protect Out-of-Stock (OOS) Equity:** Confirm temporarily out-of-stock products stay live at `200 OK` with clear restock alerts or alternative links (never sudden `404` drops). Permanently discontinued URLs with strong links should `301` redirect to the closest active replacement or parent category.
4. **Validate Product, Offer and Shipping Schema:** Check that product pages expose accurate `Product`, `Offer` (price, currency, availability), `AggregateRating` (real reviews only), `MerchantReturnPolicy`, and `OfferShippingDetails` JSON-LD matching visible on-page numbers.
5. **Audit Merchant Center Feed and UCP Readiness:** Inspect product feed attributes (`id`, `title`, `description`, `gtin`/`mpn`, `brand`, `price`, `availability`, `shipping`, `image_link`, `google_product_category`). Flag missing IDs, price mismatches, or vague titles that block Google Shopping and AI commerce agents (UCP).

## 3. Chief Editor 3-Check Verification
Before finishing, verify all three items:
1. **Exact Feed Values Only:** Every missing attribute, price mismatch, or SKU count must come from the provided feed CSV or live store inspection. Mark unchecked store settings `[NEEDS LIVE CHECK]`.
2. **Zero Fake Reviews or Mismatched Prices:** Never add synthetic review counts in `AggregateRating` or let schema prices differ from checkout prices.
3. **Platform-Accurate Steps:** Keep recommendations clean and specific to the learner's stated platform (Shopify vs WooCommerce).

## 4. Clean Markdown Output Template

```markdown
# File 08: Ecommerce SEO, Merchant Feed and UCP Plan

**Store Platform:** [Shopify / WooCommerce / Practice Dataset]
**Store URL / Feed Reviewed:** [Domain or `sample-merchant-feed.csv`]
**Audit Date:** [YYYY-MM-DD]

## 1. Category, Filter and Out-of-Stock Architecture
- **Priority Category Pages to Upgrade:** [List top 3 categories + missing buyer copy]
- **Faceted Filter / Variant Crawl Traps:** [Observed URL patterns or `[NEEDS LIVE CHECK]`]
- **Out-of-Stock Policy Check:** [Keep 200 OK with alternatives / 301 permanent retirements]

## 2. Product, Offer and Shipping Schema Check
| Schema Field | Status | Fix Needed |
|---|---|---|
| `Product` + `brand` + `gtin`/`sku` | [Pass / Missing / `[NEEDS LIVE CHECK]`] | [Exact fix] |
| `Offer` (`price`, `priceCurrency`, `availability`) | [Status] | [Exact fix] |
| `OfferShippingDetails` + `MerchantReturnPolicy` | [Status] | [Exact fix] |

## 3. Merchant Center Feed and AI Shopping (UCP) Readiness
| Feed Issue Observed | Affected Rows / SKUs | Impact on Google Shopping & AI Agents | Concrete Fix |
|---|---|---|---|
| [Missing GTIN / Weak title / Price mismatch] | [Exact IDs or count] | [Disapproval or weak agent matching] | [Specific edit] |

## Chief Editor 3-Check Verification
- [ ] All SKU issues and feed counts match the provided CSV or live store check.
- [ ] Schema recommendations strictly match visible on-page prices, stock, and real reviews.
- [ ] Uninspected checkout, canonical, or Merchant Center settings are marked `[NEEDS LIVE CHECK]`.
```

---
name: international-hreflang-audit
description: Validate multi-country or multi-language SEO demand, compare subfolder versus country-domain structures, and audit reciprocal hreflang plus x-default tags in File 09 (09-international-plan.md). Use when expanding into new regions, fixing wrong-country search results, or preventing duplicate-language conflicts.
---

# International SEO and Hreflang Audit

## 1. Purpose and Inputs
- **Goal:** Verify genuine cross-border search demand before adding site complexity, choose the simplest sustainable URL structure, and generate error-free reciprocal `hreflang` and `x-default` mappings.
- **Read First:** `CLAUDE.md`, `05-gsc-refresh-backlog.md` (country performance if available), and the list of target countries, languages, and URLs.
- **Gear 1/2 Plain-Text Parity:** Paste this file plus your current site URL, target countries/languages, and sample page URLs into any web AI chat.
- **Output Target:** Write or update `09-international-plan.md` inside `seo-command-center/`.

## 2. Step-by-Step Workflow
1. **Validate Real Cross-Border Demand First:** Check GSC country impressions/clicks, customer orders, or support inquiries before expanding. Do not add extra locales without clear demand and localization capacity.
2. **Evaluate URL Structure (Subfolders vs Subdomains vs ccTLDs):** Compare maintenance cost and domain authority sharing. For most small and mid-sized teams, clean subfolders (`/en-gb/`, `/es/`, `/de/`) beat buying and managing multiple ccTLDs unless strict local legal or brand requirements apply.
3. **Check Cultural Localization (Not Raw Machine Translation):** Flag currency, spelling (`color` vs `colour`), units, shipping rules, and local search phrasing that need native review instead of literal word-for-word translation.
4. **Build and Validate Reciprocal `hreflang` + `x-default` Tags:**
   - Use valid ISO 639-1 language codes (`en`, `es`, `fr`) and optional ISO 3166-1 Alpha-2 region codes (`en-GB`, `es-MX`). Never invent invalid codes like `en-UK` (use `en-GB`).
   - Confirm every alternate URL includes a self-referencing `hreflang` tag AND reciprocal return tags on all sister pages.
   - Include one `x-default` tag pointing to the global fallback or country-selector page.
   - Confirm canonical tags are self-referencing on each localized page (never canonicalize `/en-gb/` back to `/en-us/`).

## 3. Chief Editor 3-Check Verification
Before finishing, verify all three items:
1. **Valid ISO Codes Only:** Double-check every language-region code (`en-GB` not `en-UK`, `ja` not `jp`).
2. **Reciprocal and Canonical Integrity:** Confirm no localized URL canonicalizes away to another locale, and mark uninspected live headers/tags `[NEEDS LIVE CHECK]`.
3. **No Retired Tools:** Never instruct users to configure the retired GSC International Targeting report.

## 4. Clean Markdown Output Template

```markdown
# File 09: International SEO and Hreflang Plan

**Primary Domain:** [Domain]
**Target Markets / Languages:** [List, e.g., `en-US`, `en-GB`, `es-ES`]
**Recommended Structure:** [Subfolders `/xx-yy/` / Existing ccTLDs]
**Audit Date:** [YYYY-MM-DD]

## 1. Cross-Border Demand and Structure Rationale
- **Observed Country Demand:** [GSC country data or `[NEEDS LIVE CHECK]`]
- **Why This URL Structure Fits:** [Plain-English reasoning on authority and maintenance]

## 2. Reciprocal `hreflang` and `x-default` Tag Map (Sample Page Pair)
```html
<link rel="alternate" hreflang="en-US" href="https://example.com/page" />
<link rel="alternate" hreflang="en-GB" href="https://example.com/en-gb/page" />
<link rel="alternate" hreflang="x-default" href="https://example.com/page" />
```

## 3. Localization and Technical Validation Checklist
- [ ] Every localized URL has a self-referencing `rel="canonical"` tag.
- [ ] Every page lists itself AND every sister locale reciprocally (or via clean XML sitemap).
- [ ] Currency, shipping terms, spelling, and local buyer keywords are culturally localized.

## Chief Editor 3-Check Verification
- [ ] All language and region codes match valid ISO standards (`en-GB`, not `en-UK`).
- [ ] Zero references to the retired GSC International Targeting tool appear.
- [ ] Unchecked live country traffic or existing `<head>` tags are marked `[NEEDS LIVE CHECK]`.
```

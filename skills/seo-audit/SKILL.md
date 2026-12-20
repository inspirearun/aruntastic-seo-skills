---
name: seo-audit
description: Run a beginner-safe technical SEO audit across Screaming Frog 500-URL CSV exports, Lighthouse Core Web Vitals, robots.txt AI bot rules, JSON-LD schema, and WordPress staging drafts in File 06 (06-tech-wp-fix-log.md). Use when diagnosing crawl blocks, slow pages, broken links, canonical errors, or preparing safe staging fixes.
---

# Technical SEO and Staging Fix Audit

## 1. Purpose and Inputs
- **Goal:** Identify real technical blockers hurting Google crawlability, AI bot access, page speed, and structured data, then organize fixes safely by impact without touching live production unreviewed.
- **Read First:** `CLAUDE.md`, `05-gsc-refresh-backlog.md` (if present), and any provided inputs: Screaming Frog free 500-URL CSV export, Lighthouse report numbers, `robots.txt` text, XML sitemap URL, or WordPress staging details.
- **Gear 1/2 Plain-Text Parity:** Paste your `robots.txt`, Lighthouse scores, or Screaming Frog CSV summary along with this file into any web AI chat.
- **Output Target:** Write or update `06-tech-wp-fix-log.md` inside `seo-command-center/`.

## 2. Step-by-Step Workflow
1. **Check Crawlability and AI Bot Rules (`robots.txt` + Sitemap):** Inspect `robots.txt` for accidental full-site disallows, broken sitemap links, or unintended AI search bot blocks. Clearly distinguish training crawlers (`GPTBot`) from live search/answer crawlers (`OAI-SearchBot`, `ChatGPT-User`), and remember `Google-Extended` does not block Google Search or AI Overviews.
2. **Audit Crawl Health (Screaming Frog CSV or Live Check):** Flag high-impact technical issues only: `4xx`/`5xx` broken URLs, redirect chains, missing or duplicate title tags, accidental `noindex` directives, and wrong canonical tags.
3. **Review Core Web Vitals (Lighthouse):** Log observed `LCP` (Largest Contentful Paint), `INP` (Interaction to Next Paint), and `CLS` (Cumulative Layout Shift) scores. Recommend plain quick wins first (WebP/compressed hero image, explicit image dimensions, removing unused heavy plugins).
4. **Validate Useful Schema Markup:** Check existing JSON-LD for valid `Organization`, `LocalBusiness`, `Article`, `Product`, or `BreadcrumbList` markup. Verify via Google Rich Results Test. Do NOT recommend retired FAQ or How-To rich result schema.
5. **Stage Fixes Safely:** Group fixes into `P1 Critical (Crawl/Index Blockers)`, `P2 High (Speed/Canonical/Schema)`, and `P3 Clean-Up`. If using WordPress MCP or a staging site, draft changes in staging or draft status first and require human approval before publishing live.

## 3. Chief Editor 3-Check Verification
Before finishing, verify all three items:
1. **No Invented Crawl Errors:** Only report HTTP codes, Lighthouse scores, or `robots.txt` lines directly read from the CSV, tool output, or live fetch. Mark uninspected items `[NEEDS LIVE CHECK]`.
2. **Safe Staging Rule:** Never recommend blind edits to live `robots.txt`, `.htaccess`, or production redirects without a backup and staging preview.
3. **Current Technical Facts Only:** Do not reference retired Mobile-Friendly Test, retired FAQ/How-To rich results, or paid-only CDN features as free defaults.

## 4. Clean Markdown Output Template

```markdown
# File 06: Technical SEO and Safe Staging Fix Log

**Target Website:** [Domain or Staging URL]
**Audit Date:** [YYYY-MM-DD]
**Inputs Reviewed:** [Screaming Frog CSV / Lighthouse / `robots.txt` / Schema / Live Check]

## 1. Crawlability, `robots.txt` and AI Bot Access
- **XML Sitemap Status:** [Valid / Issues / `[NEEDS LIVE CHECK]`]
- **Googlebot and Live AI Search Bots (`OAI-SearchBot`, `ChatGPT-User`):** [Allowed / Blocked / `[NEEDS LIVE CHECK]`]
- **Training Bot Policy (`GPTBot`):** [Owner preference noted]

## 2. Prioritized Technical Fix Log
| Priority | Category | Affected URL(s) | Exact Issue Observed | Safe Fix Step | Staging Verified |
|---|---|---|---|---|---|
| P1 | Crawl / Index | `/[url]` | [Observed error] | [Concrete fix] | `[ ]` |
| P2 | Core Web Vitals | `/[url]` | [Observed LCP/INP/CLS] | [Compress hero / fix layout shift] | `[ ]` |
| P2 | Schema | `/[url]` | [Missing or invalid JSON-LD] | [Add valid schema + test] | `[ ]` |

## 3. WordPress / CMS Staging Draft Notes
- **Backup Taken Before Edits:** `[ ] Yes`
- **Drafts Prepared for Human Review:** [List of staged drafts or `None yet`]

## Chief Editor 3-Check Verification
- [ ] Every HTTP status, CWV score, and `robots.txt` directive was directly observed (others marked `[NEEDS LIVE CHECK]`).
- [ ] All changes are routed through backup/staging drafts prior to live publish.
- [ ] Zero retired tools or retired schema types were recommended.
```

---
name: gsc-decay-and-indexing
description: Analyze Google Search Console performance and indexing data to find striking-distance pages (positions 4 to 15), 28-day CTR decay, and page indexing blockers in File 05 (05-gsc-refresh-backlog.md). Use with a live GSC MCP connection, an exported GSC CSV, or the course practice file sample-gsc-90d.csv.
---

# Google Search Console Decay and Indexing Audit

## 1. Purpose and Inputs
- **Goal:** Turn raw Google Search Console clicks, impressions, CTR, position, and indexing statuses into a ranked weekly refresh backlog without guessing.
- **Read First:** `CLAUDE.md`, `01-visibility-audit.md`, and GSC data from EITHER (a) a connected GSC MCP tool, (b) an uploaded Search Console CSV export, or (c) `sample-gsc-90d.csv` from the Practice Sample Dataset Kit.
- **Gear 1/2 Plain-Text Parity:** Upload or paste your GSC CSV rows (or `sample-gsc-90d.csv`) along with this file into ChatGPT, Gemini, or Claude web.
- **Output Target:** Write or update `05-gsc-refresh-backlog.md` inside `seo-command-center/`.

## 2. Step-by-Step Workflow
1. **Separate Brand vs Non-Brand Queries:** Group queries containing the brand name separately from non-brand discovery queries so real organic growth is never hidden by brand searches.
2. **Find Striking-Distance Wins (Positions 4 to 15):** Filter non-brand queries or URLs ranking between average position `4.0` and `15.0` with meaningful impressions. These are the fastest page-one climbs.
3. **Detect CTR Decay and Content Rot (28d vs Prior 28d):** Compare the most recent 28 days against the previous 28 days (or flag high-impression queries with unusually low CTR). Spot pages losing clicks due to stale titles, weak opening answers, or new AI Overviews.
4. **Decode Page Indexing Issues:** Translate GSC Page Indexing statuses into plain English and next steps:
   - `Crawled - currently not indexed`: Google read the page but saw weak uniqueness or internal links -> improve substance and internal links.
   - `Discovered - currently not indexed`: Crawl budget or weak site signals -> verify XML sitemap and link from top pages.
   - `Duplicate, Google chose different canonical` / `Excluded by noindex`: Check canonical tag or accidental noindex toggle.
5. **Build the Top-5 Refresh Queue:** Rank the top 5 pages to refresh first with exact action tags (`Rewrite Title/Meta`, `Add Top Answer Block`, `Expand Missing Subtopic`, `Fix Internal Links`, or `Resolve Indexing Blocker`).

## 3. Chief Editor 3-Check Verification
Before finishing, verify all three items:
1. **Exact CSV/MCP Numbers Only:** Every click, impression, CTR, and position figure MUST match the provided GSC export or live MCP response. Never estimate missing periods; label missing comparison windows `[NEEDS 28D COMPARISON EXPORT]`.
2. **Verify Live URL Before Advising Edits:** Confirm the flagged URL still loads cleanly before recommending a content refresh (or mark `[NEEDS LIVE CHECK]`).
3. **No Legacy GSC Tools:** Never reference retired GSC features (URL Parameters, International Targeting, or the old robots.txt tester).

## 4. Clean Markdown Output Template

```markdown
# File 05: Google Search Console Refresh and Indexing Backlog

**Property / Dataset:** [Domain or `sample-gsc-90d.csv`]
**Date Range Reviewed:** [Start Date to End Date]

## 1. Striking-Distance Opportunities (Positions 4 to 15)
| Page URL | Top Non-Brand Query | Impressions | Clicks | CTR | Avg Pos | Fastest Upgrade Action |
|---|---|---|---|---|---|---|
| `/[url]` | [Exact query] | [Num] | [Num] | [%] | [Pos] | [Title/Meta / Direct Answer / Internal Links] |

## 2. CTR Decay and Content Rot Watchlist (28d vs Prior 28d)
| Page URL | Click Change | Impression Change | Likely Cause | Planned Refresh |
|---|---|---|---|---|
| `/[url]` | [Delta or `[NEEDS 28D COMPARISON EXPORT]`] | [Delta] | [Stale title / AI Overview / Seasonality] | [Specific edit] |

## 3. Page Indexing Status Decoder
| GSC Status | Affected URLs | Plain-English Meaning | Concrete Fix |
|---|---|---|---|
| [Status from GSC or `[NEEDS LIVE CHECK]`] | [Count or URL] | [Simple explanation] | [Exact action] |

## 4. Ranked Top-5 Weekly Refresh Queue
1. `/[url-1]` - Action: [Exact edit] - Verify via GSC URL Inspection after publish.
2. `/[url-2]` - Action: [Exact edit]
3. `/[url-3]` - Action: [Exact edit]

## Chief Editor 3-Check Verification
- [ ] Every metric came directly from the provided GSC CSV or live GSC MCP tool.
- [ ] Brand and non-brand performance were separated clearly.
- [ ] Zero retired GSC tools were referenced; unverified live checks are marked `[NEEDS LIVE CHECK]`.
```

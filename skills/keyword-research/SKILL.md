---
name: keyword-research
description: Build a 4-intent keyword and buyer-question cluster map without paid SEO suites and save it to File 04 (04-keyword-and-topic-map.md). Use when discovering what real buyers search, sorting keywords by search intent, or grouping terms so pages never cannibalize each other.
---

# Keyword Research and Intent Clustering

## 1. Purpose and Inputs
- **Goal:** Uncover real buyer search queries across all four search intents using free live search signals, group them into clean one-page-per-topic clusters, and pick the best starter targets.
- **Read First:** `CLAUDE.md`, `01-visibility-audit.md`, and `03-ai-citation-scorecard.md` (if available).
- **Gear 1/2 Plain-Text Parity:** Paste this file plus your core product or service, location (if local), and ideal customer description into any web AI chat.
- **Output Target:** Write or append to `04-keyword-and-topic-map.md` inside `seo-command-center/`.

## 2. Step-by-Step Workflow
1. **Define Seed Buyer Topics:** From `CLAUDE.md`, list 3 to 5 core problems, products, or services the business wants to win.
2. **Gather Real Search Language (Free Sources):** Use Google Autocomplete patterns, People Also Ask questions, related searches, and real customer questions (or live web search if enabled). Never rely on guessed paid-tool metrics.
3. **Classify by the 4 Search Intents:**
   - **Informational:** Learning and how-to questions (`how to...`, `what is...`).
   - **Commercial Investigation:** Comparing options before buying (`best...`, `[A] vs [B]`, `reviews`, `pricing`).
   - **Transactional:** Ready to buy, book, or request a quote (`buy...`, `near me`, `hire...`, `order...`).
   - **Navigational:** Looking for a specific brand or login page.
4. **Group Into Non-Cannibalizing Clusters:** Merge synonyms and close variations onto one single target page so two pages on the same site never fight for the same search intent.
5. **Prioritize by Business Value and Effort:** Label each cluster `High`, `Medium`, or `Low` buyer value, and match each cluster to the right page format (service page, product category, comparison guide, or how-to post).

## 3. Chief Editor 3-Check Verification
Before finishing, verify all three items:
1. **No Fake Search Volumes:** Never invent monthly search volume or Keyword Difficulty (KD) numbers. Use qualitative demand signals (Autocomplete presence, People Also Ask frequency, live SERP competition) or mark volume `[NEEDS LIVE CHECK]`.
2. **Live SERP Format Match:** Verify that the recommended page format matches what Google actually ranks on page one (for example, category page vs blog post).
3. **Cannibalization Check:** Confirm every cluster maps to one distinct URL path with zero duplicate intent overlap.

## 4. Clean Markdown Output Template

```markdown
# File 04: Keyword Research and Intent Cluster Map

**Target Business:** [Name and URL]
**Updated:** [YYYY-MM-DD]

## 1. Priority Keyword Clusters (One Page Per Cluster)
| Cluster Name | Primary Query | Supporting Queries / Buyer Questions | Search Intent | Best Page Format | Target URL Slug | Priority |
|---|---|---|---|---|---|---|
| [Cluster 1] | [Main query] | [3 to 5 related questions] | [Transactional / Commercial / Informational] | [Service / Comparison / Guide] | `/[slug]` | High |
| [Cluster 2] | [Main query] | [3 to 5 related questions] | [Intent] | [Format] | `/[slug]` | High |

## 2. High-Intent Buyer Questions for AI Answers
1. [Exact buyer question 1] -> Maps to `/[slug]`
2. [Exact buyer question 2] -> Maps to `/[slug]`
3. [Exact buyer question 3] -> Maps to `/[slug]`

## 3. First 3 Pages to Build or Refresh
1. `/[slug-1]` - Reason: [Direct revenue tie + clear buyer intent]
2. `/[slug-2]` - Reason: [Strong comparison intent + AI citation gap]
3. `/[slug-3]` - Reason: [Foundational question supporting main offer]

## Chief Editor 3-Check Verification
- [ ] Zero invented monthly search volumes or fake KD scores appear in this table.
- [ ] Every recommended page format was checked against live search results (or marked `[NEEDS LIVE CHECK]`).
- [ ] No two target URLs compete for the exact same primary search intent.
```

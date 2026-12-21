---
name: zyppy-5-feature-audit
description: Score any web page against the 5-Feature AI Citation Rubric paired with Cyrus Shepard's Zyppy 5-Feature Site Moat Check, audit entity clarity, and save File 03 (03-ai-citation-scorecard.md). Use when diagnosing why a ranking page is skipped by AI Overviews, ChatGPT, or Perplexity, or preparing an AI citation upgrade brief.
---

# Zyppy Site Moat & 5-Feature AI Citation Audit

## 1. Purpose and Inputs
- **Goal:** Objectively check a page across two clear layers so nothing gets misattributed:
  - **Layer A (Page-Level 5-Feature AI Citation Scorecard, 0 to 10):** Measures why a single page gets quoted or skipped by AI Overviews, ChatGPT, and Perplexity.
  - **Layer B (Zyppy 5-Feature Site Moat Check, 0 to 5):** Based on Cyrus Shepard's 400+ site study (68.1% to 69.7% win rate for sites with 4 to 5 features vs. 13.5% for 0 features): Own Product/Service, Task Completion (tools/calculators/downloads), Proprietary Assets, Tight Topical Focus, and Strong Brand.
- **Read First:** `CLAUDE.md`, `01-visibility-audit.md`, and the target page URL or local draft file.
- **Gear 1/2 Plain-Text Parity:** Paste this file plus the target URL (or full draft text) and the main buyer question into any web AI chat.
- **Output Target:** Write or update `03-ai-citation-scorecard.md` inside `seo-command-center/`.

## 2. Step-by-Step Workflow
1. **Inspect the Target Page:** Read the actual page content (live URL or local draft file). Note the page's primary topic, target buyer question, and current opening paragraph.
2. **Score Layer A: 5-Feature AI Citation Page Rubric (0 to 2 each, max 10):**
   - **Feature 1: Direct Answer First:** Does the top of the page answer the core buyer question in 40 to 60 crisp, quotable words without rambling filler?
   - **Feature 2: Scannable Structure:** Are headings clear question or topic labels, with clean bullets, numbered steps, or a short summary table AI engines can extract?
   - **Feature 3: Original Data and Proof:** Does the page include real first-hand numbers, examples, pricing ranges, test notes, or cited primary sources?
   - **Feature 4: Clear Entity Signals:** Are the brand name, author, location, product specs, and related concepts stated consistently in plain sentences?
   - **Feature 5: Freshness and Accuracy:** Are facts current, dates honest, and outdated claims removed?
3. **Check Layer B: Zyppy 5-Feature Site Moat Alignment (Yes / Partial / No):**
   - Check which of Cyrus Shepard's 5 anti-commodity site moats show up on or around this page: (1) Own Product or Service, (2) Task Completion (tool, calculator, booking, or download), (3) Proprietary Assets (original numbers, tests, or reviews), (4) Tight Topical Focus, and (5) Strong Brand recognition.
4. **Plan Multi-Draw AI Citation Check:** Because AI answers vary across runs, define a 2-to-3-draw unbranded prompt check across Google AI Overviews, ChatGPT, and Perplexity to separate repeat citations from one-off luck.
5. **Spot Entity or Brand Misinformation:** List any wrong prices, outdated offers, or confused brand details found in AI answers and log the exact source-of-truth fix.
6. **Draft Surgical Page Upgrades:** Write a clean replacement Answer Block (40 to 60 words), 1 scannable table or checklist addition, and 2 proof prompts for the human owner to fill in.

## 3. Chief Editor 3-Check Verification
Before finishing, verify all three items:
1. **No Invented Proof:** Never fabricate customer stats, case studies, or survey percentages. Insert `[OWNER TO ADD REAL EXAMPLE]` placeholders where first-hand proof is missing.
2. **Observed Page Only:** Score only text directly read from the URL or draft file. Mark uninspected live elements `[NEEDS LIVE CHECK]`.
3. **No Retired Tactics:** Do not suggest `llms.txt` hype, retired FAQ rich-result schema tricks, paid press releases, or keyword stuffing to chase citations.

## 4. Clean Markdown Output Template

```markdown
# File 03: 5-Feature AI Citation Scorecard and Entity Plan

**Page Audited:** [URL or Draft File]
**Target Buyer Question:** [Exact buyer question]
**Audit Date:** [YYYY-MM-DD]

## 1. Layer A: 5-Feature AI Citation Page Scorecard (Total: [X]/10)
| Feature | Score (0-2) | What Was Observed | Exact Upgrade Needed |
|---|---|---|---|
| 1. Direct Answer First | [0-2] | [Observed opening] | [Specific edit] |
| 2. Scannable Structure | [0-2] | [Headings/tables check] | [Specific edit] |
| 3. Original Data and Proof | [0-2] | [Observed proof] | [Specific edit] |
| 4. Clear Entity Signals | [0-2] | [Brand/location/author clarity] | [Specific edit] |
| 5. Freshness and Accuracy | [0-2] | [Currency check] | [Specific edit] |

## 2. Layer B: Zyppy 5-Feature Site Moat Alignment ([Y]/5 Active)
- **Own Product or Service:** [Yes / Partial / No + 1-line note]
- **Task Completion (Tool / Booking / Calculator):** [Yes / Partial / No + 1-line note]
- **Proprietary Assets (Original Data / Tests / Reviews):** [Yes / Partial / No + 1-line note]
- **Tight Topical Focus:** [Yes / Partial / No + 1-line note]
- **Strong Brand Signals:** [Yes / Partial / No + 1-line note]

## 3. Multi-Draw AI Citation Log (2+ Independent Runs)
- **Prompt Tested:** "[Unbranded buyer question]"
- **Draw 1 / Draw 2 Status:** `[Cited / Mentioned / Not Shown / NEEDS LIVE CHECK]`
- **Brand Misinformation Found:** [Outdated facts to correct or None observed]

## 4. Ready-to-Review Upgrade Draft
- **Proposed Top Answer Block (40 to 60 words):** [Crisp plain-English answer]
- **Scannable Addition:** [Short comparison table or numbered checklist]
- **First-Hand Proof Prompts for Owner:**
  1. [Question to capture real customer experience]
  2. [Question to capture real pricing, timeline, or kitchen data]

## Chief Editor 3-Check Verification
- [ ] All scores reflect directly observed page text (zero guessed elements).
- [ ] Zero fabricated statistics or fake testimonials were added.
- [ ] Entity corrections match `CLAUDE.md` ground-truth facts.
```

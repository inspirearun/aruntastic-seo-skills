---
name: zyppy-5-feature-audit
description: Score any web page against the Zyppy 5-Feature AI Citation Rubric, audit entity clarity, and run a multi-draw AI citation check in File 03 (03-ai-citation-scorecard.md). Use when diagnosing why a ranking page is skipped by AI Overviews, ChatGPT, or Perplexity, or preparing an AI citation upgrade brief.
---

# Zyppy 5-Feature AI Citation Audit

## 1. Purpose and Inputs
- **Goal:** Objectively score a target page on the five measurable signals linked to higher AI citation odds, verify entity clarity, and plan concrete upgrades that keep the author's real voice intact.
- **Read First:** `CLAUDE.md`, `01-visibility-audit.md`, and the target page URL or pasted draft text.
- **Gear 1/2 Plain-Text Parity:** Paste this file plus the target URL (or full draft text) and the main buyer question into any web AI chat.
- **Output Target:** Write or update `03-ai-citation-scorecard.md` inside `seo-command-center/`.

## 2. Step-by-Step Workflow
1. **Inspect the Target Page:** Read the actual page content (live URL or pasted text). Note the page's primary topic, target buyer question, and current opening paragraph.
2. **Score the 5 Citation Features (0 to 2 each, max 10):**
   - **Feature 1: Direct Answer First:** Does the top of the page answer the core question in 2 to 3 crisp, quotable sentences without filler?
   - **Feature 2: Scannable Structure:** Are headings clear question or topic labels, with clean bullets, numbered steps, or comparison tables AI engines can parse?
   - **Feature 3: Original Data and Proof:** Does the page include real firsthand numbers, examples, pricing ranges, test notes, or cited primary sources?
   - **Feature 4: Clear Entity Signals:** Are the brand name, author, location, product specs, and related concepts stated consistently in plain sentences?
   - **Feature 5: Freshness and Accuracy:** Are facts current, dates honest, and outdated claims removed?
3. **Run Multi-Draw Check Plan:** Because AI answers vary across runs, design 3 repeated unbranded prompt draws across ChatGPT, Perplexity, and Google AI Overviews to log consistent mentions versus one-off noise.
4. **Spot Entity or Brand Misinformation:** List any wrong prices, outdated offers, or confused brand details that appear in AI answers and draft the exact on-site facts needed to correct them.
5. **Draft Surgical Page Upgrades:** Write a clean replacement Answer Block (40 to 60 words), 1 scannable table or checklist addition, and 2 proof prompts for the human owner to fill in.

## 3. Chief Editor 3-Check Verification
Before finishing, verify all three items:
1. **No Invented Proof:** Never fabricate customer stats, case studies, or survey percentages. Insert `[OWNER TO ADD REAL EXAMPLE]` placeholders where firsthand proof is missing.
2. **Observed Page Only:** Score only text directly read from the URL or pasted draft. Mark uninspected live elements `[NEEDS LIVE CHECK]`.
3. **No Retired Tactics:** Do not suggest `llms.txt` hype, retired FAQ rich results, or keyword stuffing to chase citations.

## 4. Clean Markdown Output Template

```markdown
# File 03: 5-Feature AI Citation Scorecard and Entity Plan

**Page Audited:** [URL or Draft Title]
**Target Buyer Question:** [Exact question]
**Audit Date:** [YYYY-MM-DD]

## 1. Zyppy 5-Feature Scorecard (Total: [X]/10)
| Feature | Score (0-2) | What Was Observed | Exact Upgrade Needed |
|---|---|---|---|
| 1. Direct Answer First | [0-2] | [Observed opening] | [Specific edit] |
| 2. Scannable Structure | [0-2] | [Headings/tables check] | [Specific edit] |
| 3. Original Data and Proof | [0-2] | [Observed proof] | [Specific edit] |
| 4. Clear Entity Signals | [0-2] | [Brand/topic clarity] | [Specific edit] |
| 5. Freshness and Accuracy | [0-2] | [Currency check] | [Specific edit] |

## 2. Multi-Draw AI Citation Log (3 Runs)
- **Prompt Tested:** "[Unbranded question]"
- **Draw 1 / Draw 2 / Draw 3 Status:** `[Cited / Mentioned / Not Shown / NEEDS LIVE CHECK]`
- **Brand Misinformation Found:** [Outdated facts to correct or None observed]

## 3. Ready-to-Review Upgrade Draft
- **Proposed Top Answer Block (40 to 60 words):** [Crisp plain-English answer]
- **Scannable Addition:** [Table or numbered checklist outline]
- **Firsthand Proof Prompts for Owner:**
  1. [Question to capture real experience]
  2. [Question to capture real numbers or customer outcome]

## Chief Editor 3-Check Verification
- [ ] All scores reflect directly observed page text (no guessed elements).
- [ ] Zero fabricated statistics or fake testimonials were added.
- [ ] Entity corrections match `CLAUDE.md` ground-truth facts.
```

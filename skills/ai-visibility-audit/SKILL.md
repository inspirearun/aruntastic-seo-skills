---
name: ai-visibility-audit
description: Run a structured Google and AI search visibility audit for a target website and update File 01 (01-visibility-audit.md). Use when starting a baseline audit, checking how Google, AI Overviews, ChatGPT, or Perplexity show a business for unbranded buyer prompts, or verifying top visibility gaps.
---

# AI Visibility Audit

## 1. Purpose and Inputs
- **Goal:** Measure how a target website currently appears in traditional Google results (`site:` index check) and unbranded AI buyer answers, then prioritize the top three visibility fixes.
- **Read First:** `CLAUDE.md` (business name, URL, audience, location, and brand rules) and `01-visibility-audit.md` (existing baseline notes, if present).
- **Gear 1/2 Plain-Text Parity:** If pasting this file into ChatGPT, Gemini, or Claude web, paste your business URL, target city or niche, and 3 real customer questions at the bottom before sending.
- **Output Target:** Update or write `01-visibility-audit.md` inside `seo-command-center/`.

## 2. Step-by-Step Workflow
1. **Load Target Context:** Read `CLAUDE.md` and note the primary domain, main offers, target buyer, and geographic focus. Never audit private admin, staging, or excluded URLs listed in `CLAUDE.md`.
2. **Audit Google Index Coverage:** Review live `site:yourdomain.com` search results (or live findings provided by the user). Check approximate indexed page count, clarity of page titles, clean URL paths, and any obvious clutter (test pages, duplicate tags, or missing core service pages).
3. **Test Unbranded Buyer Prompts:** Build 3 realistic buyer prompts that never mention the brand name (for example, `"best [service] in [city]"` or `"compare [product] for [use case]"`). Check live web/AI results when web access is available, or review findings supplied by the user across Google AI Overviews, ChatGPT, and Perplexity.
4. **Log Cited Competitors and Sources:** Record which 2 to 4 competitors appear instead, and note which third-party sources (directories, reviews, YouTube, Reddit, or comparison guides) AI answers cite.
5. **Identify the Top 3 Visibility Gaps:** Diagnose the highest-impact gaps (missing direct answer block, weak local or entity proof, missing core service page, or unclear titles) and write 3 concrete next actions mapped to Days 1 to 30, 31 to 60, and 61 to 90.
6. **Update File 01 Cleanly:** Preserve earlier baseline dates if updating an existing `01-visibility-audit.md`, and place the verified summary clearly at the top or in a dated audit block.

## 3. Chief Editor 3-Check Verification
Before finishing, run all three checks and print the verification box in the output:
1. **Live Fact Check:** Never invent indexed page counts, traffic numbers, or AI citation results. Verify against live search results, live site pages, or user-supplied notes. Mark anything you could not directly inspect as `[NEEDS LIVE CHECK]`.
2. **Real Page Element Check:** Never quote a page title, heading, URL, or schema block you did not directly read from the live site or provided file.
3. **Zero Hype Check:** Stick to plain, actionable fixes. Do not recommend retired tricks (FAQ/How-To rich results, paid press releases, or mandatory `llms.txt` files).

## 4. Clean Markdown Output Template

```markdown
# File 01: Google and AI Visibility Baseline

**Target Website:** [Domain or Practice Target]
**Audit Date:** [YYYY-MM-DD]
**Data Source:** [Live Web Check / User Notes / Mixed]

## 1. Google Index Check (`site:` Operator)
- **Queries Checked:** `site:yourdomain.com`
- **Observed Indexed Pages:** [Observed count or `[NEEDS LIVE CHECK]`]
- **Clean Signals Spotted:** [Clear titles, key service pages present, clean URLs]
- **Clutter or Warning Signs:** [Missing core pages, thin tag pages, or none observed]

## 2. Unbranded AI Buyer Prompt Check
| Buyer Prompt (Unbranded) | Google AI Overview | ChatGPT | Perplexity | Cited Rivals / Sources |
|---|---|---|---|---|
| "[Prompt 1]" | [Cited / Mentioned / Not Shown / `[NEEDS LIVE CHECK]`] | [Status] | [Status] | [Competitors and cited sources] |
| "[Prompt 2]" | [Status] | [Status] | [Status] | [Competitors and cited sources] |
| "[Prompt 3]" | [Status] | [Status] | [Status] | [Competitors and cited sources] |

## 3. Top 3 Visibility Gaps and Immediate Actions
1. **Gap 1:** [Clear diagnosis] -> **Next Action:** [Specific 1-step fix]
2. **Gap 2:** [Clear diagnosis] -> **Next Action:** [Specific 1-step fix]
3. **Gap 3:** [Clear diagnosis] -> **Next Action:** [Specific 1-step fix]

## 4. 90-Day Search Marathon Scorecard
| Window | Primary Focus | Leading Indicators | Target Checkpoint |
|---|---|---|---|
| Days 1 to 30 | Clean foundation and top 3 page refreshes | Indexed key pages verified, workspace active | Baseline locked, first 3 upgraded pages live |
| Days 31 to 60 | Search Console and entity proof | Rising non-brand impressions, positions 4 to 15 | First unbranded AI mentions logged |
| Days 61 to 90 | Compounding clicks and leads | Growing buyer-page clicks, GA4 AI referrals | 15-minute weekly refresh loop active |

## Chief Editor 3-Check Verification
- [ ] Every count and AI citation status came from live checks or provided notes (unverified items marked `[NEEDS LIVE CHECK]`).
- [ ] Every cited URL, title, and competitor name was directly observed.
- [ ] Recommendations avoid retired tactics and match `CLAUDE.md` brand rules.
```

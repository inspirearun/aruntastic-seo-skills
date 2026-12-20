---
name: rank-tracking
description: Run a calm 15-minute weekly Google Search, AI visibility, and GA4 AI Assistant referral pulse check and log trends in File 11 (11-roi-cro-dashboard.md). Use for recurring weekly monitoring so operators focus on real clicks, citations, and leads instead of obsessing over daily rank fluctuations.
---

# 15-Minute Weekly Google and AI Visibility Pulse

## 1. Purpose and Inputs
- **Goal:** Maintain a calm, repeatable 15-minute weekly scoreboard tracking real business outcomes (non-brand Google clicks, AI answer visibility, GA4 Organic + AI Assistant referrals, and Key Events) without paid daily rank-tracker noise.
- **Read First:** `CLAUDE.md`, `01-visibility-audit.md`, `05-gsc-refresh-backlog.md`, and the latest weekly exports or GA4/GSC checks (or `sample-ga4-snapshot.csv` / `sample-gsc-90d.csv` when practicing).
- **Gear 1/2 Plain-Text Parity:** Paste this file plus this week's GSC clicks/impressions, GA4 Organic and AI Assistant sessions, and 3 quick AI prompt results into any web AI chat.
- **Output Target:** Append a dated weekly pulse entry to `11-roi-cro-dashboard.md` inside `seo-command-center/`.

## 2. Step-by-Step Workflow
1. **Log 5 Core Google Signals (5 Minutes):** Record 28-day rolling non-brand clicks, non-brand impressions, average CTR, top rising query, and top slipping URL from Google Search Console.
2. **Log 3 Live AI Visibility Prompts (5 Minutes):** Run the exact same 3 unbranded buyer prompts locked in `01-visibility-audit.md` across Google AI Overviews, ChatGPT, and Perplexity. Mark each `Cited`, `Mentioned`, or `Not Shown`.
3. **Log GA4 Business Outcomes (3 Minutes):** Check GA4 `Organic Search` and built-in `AI Assistant` channel sessions alongside total Key Events (leads, bookings, or sales) and any self-reported attribution notes ("How did you hear about us?").
4. **Pick Exactly ONE Weekly Action (2 Minutes):** Based on real trends, choose 1 focused action for the upcoming week (refresh 1 decaying URL, improve 1 striking-distance page, publish 1 planned spoke, or ship 1 CRO tweak). Ignore single-day rank wiggles.

## 3. Chief Editor 3-Check Verification
Before finishing, verify all three items:
1. **Real Data Only:** Never estimate missing weekly numbers or invent trend arrows. Mark any uninspected dashboard metric `[NEEDS LIVE CHECK]`.
2. **Consistent Prompt Set:** Confirm the 3 AI prompts tested match the exact baseline prompts from `01-visibility-audit.md` so week-over-week progress is apples-to-apples.
3. **Outcome Over Vanity:** Focus decisions on non-brand clicks, citations, and Key Events rather than chasing noisy daily single-keyword position shifts.

## 4. Clean Markdown Output Template

```markdown
## Part C: 15-Minute Weekly Search and AI Pulse Log

### Week of [YYYY-MM-DD]
| Metric | Current Period (28d) | Prior Period (28d) | Trend / Note |
|---|---|---|---|
| GSC Non-Brand Clicks | [Num or `[NEEDS LIVE CHECK]`] | [Num] | [Up / Flat / Down] |
| GSC Non-Brand Impressions | [Num] | [Num] | [Note] |
| GA4 Organic Search Key Events | [Num] | [Num] | [Note] |
| GA4 AI Assistant Sessions / Key Events | [Num] | [Num] | [Note] |
| Self-Reported "Found via AI / Google" Leads | [Num] | [Num] | [Note] |

### Unbranded AI Prompt Spot-Check (Same 3 Baseline Prompts)
- **Prompt 1:** `[Cited / Mentioned / Not Shown / NEEDS LIVE CHECK]`
- **Prompt 2:** `[Status]`
- **Prompt 3:** `[Status]`

### Top Rising and Slipping Pages (From GSC 28d)
- **Top Rising Page:** `/[url]` - Why it moved: `[Observed note or NEEDS LIVE CHECK]`
- **Top Slipping Page:** `/[url]` - Next step: `[Queue in 05-gsc-refresh-backlog.md]`

### This Week's Single Focused Action (15-Minute Decision)
- **Action:** [One concrete refresh, new page, or CRO fix] -> **Target File / URL:** `/[url]`

### Chief Editor 3-Check Verification
- [ ] Every GSC, GA4, and AI prompt cell comes from real live checks or provided CSV data.
- [ ] The 3 AI prompts match the locked baseline list in `01-visibility-audit.md`.
- [ ] Exactly one realistic action was picked for the coming week.
```

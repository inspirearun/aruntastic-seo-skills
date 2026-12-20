---
name: negative-seo-alert
description: Run a calm monthly site-protection check for hacked spam URLs, unauthorized redirects, GSC security/manual action alerts, spam link spikes, and brand impersonation, appending the log to File 10 (10-authority-and-pr-plan.md). Use for routine monthly security hygiene or after a sudden unexplained traffic drop.
---

# Monthly Negative SEO and Site Protection Check

## 1. Purpose and Inputs
- **Goal:** Catch real technical attacks (hacked pharma/casino pages, unauthorized redirects, brand spoofing, or GSC security issues) early while staying calm and avoiding panic over harmless automated scraper links.
- **Read First:** `CLAUDE.md`, `01-visibility-audit.md`, `05-gsc-refresh-backlog.md` (if present), and any GSC Manual Actions, Security Issues, or `site:` observations.
- **Gear 1/2 Plain-Text Parity:** Paste this file plus your domain, your latest `site:yourdomain.com` search observations, and any GSC security/link notices into any web AI chat.
- **Output Target:** Append to `10-authority-and-pr-plan.md` inside `seo-command-center/`.

## 2. Step-by-Step Workflow
1. **Check for Hacked Spam URLs (`site:` Inspection):** Review `site:yourdomain.com` (and targeted checks like `site:yourdomain.com casino OR pharma OR viagra`) for foreign-language Japanese keyword hacks, strange `.php` query strings, or unfamiliar pages.
2. **Verify Clean Homepage and Key URL Redirects:** Confirm the live homepage and top 3 money URLs return `200 OK` without sneaky redirects, pop-up injections, or altered title tags.
3. **Inspect GSC Security Issues and Manual Actions:** Verify both GSC tabs show zero issues. If an issue is flagged, list the exact affected URL pattern and prioritize server/CMS cleanup before requesting reconsideration.
4. **Evaluate Spam Link Spikes Calmly:** Distinguish routine automated scraper links (which Google's spam systems automatically ignore) from deliberate coordinated attacks paired with a real GSC Manual Action. Do NOT rush to upload a manual Disavow file unless a real Manual Action or extreme paid-link history exists.
5. **Check Brand Impersonation:** Search the exact brand name in quotes to spot clone domains, fake social accounts, or hijacked Google Business Profile listings.

## 3. Chief Editor 3-Check Verification
Before finishing, verify all three items:
1. **Observed Alerts Only:** Never report a hack, penalty, or redirect you did not directly observe in live checks or user-provided GSC screenshots/exports. Mark unchecked items `[NEEDS LIVE CHECK]`.
2. **Calm Disavow Restraint:** Remind the owner never to submit a knee-jerk Google Disavow file for routine low-quality scraper links.
3. **Clear Escalation Steps:** If real malware or unauthorized admin users are found, direct the owner to change passwords, rotate keys, and contact their host immediately.

## 4. Clean Markdown Output Template

```markdown
## Monthly Negative SEO and Security Pulse

**Domain Checked:** [Domain]
**Check Date:** [YYYY-MM-DD]
**Overall Status:** [Green: All Clear / Yellow: Needs Follow-Up / Red: Immediate Fix Required]

| Safety Check | Status | What Was Observed | Action Needed |
|---|---|---|---|
| 1. Hacked Spam URLs (`site:` check) | [Clear / Flagged / `[NEEDS LIVE CHECK]`] | [Notes] | [None / Clean & 410] |
| 2. Unauthorized Redirects / Defacement | [Clear / Flagged / `[NEEDS LIVE CHECK]`] | [Notes] | [None / Check CMS & host] |
| 3. GSC Security Issues & Manual Actions | [Clear / Flagged / `[NEEDS LIVE CHECK]`] | [Notes] | [None / Follow remediation] |
| 4. Sudden Spam Link Spike | [Normal / Review / `[NEEDS LIVE CHECK]`] | [Notes] | [Ignore routine scrapers; no knee-jerk disavow] |
| 5. Brand / GBP Impersonation | [Clear / Flagged / `[NEEDS LIVE CHECK]`] | [Notes] | [None / Report impersonator] |

### Escalation Protocol (Only If Status Is Yellow or Red)
1. **Immediate Lockdown:** Rotate CMS admin, hosting, and registrar passwords and enable two-factor authentication.
2. **Audit Users and Plugins:** Remove unknown admin users, outdated plugins, or modified theme files immediately.
3. **Clean Infected Pages:** Restore a verified clean backup and return `410 Gone` on any injected spam URLs.
4. **Verify Recovery:** Run GSC URL Inspection on core URLs and confirm Security Issues and Manual Actions return to All Clear.

### Next Scheduled Safety Pulse
- **Next Monthly Check Date:** [YYYY-MM-DD] (Takes 5 minutes once per month).

### Chief Editor 3-Check Verification
- [ ] Every check status reflects direct inspection or provided GSC notes (others marked `[NEEDS LIVE CHECK]`).
- [ ] No panic disavow recommendations were issued for routine automated links.
- [ ] Any Red flag includes immediate password, plugin, and hosting escalation steps.
```

---
name: seo-to-cro-bridge
description: Audit an organic landing page for above-the-fold message match, trust proof, friction removal, and call-to-action upgrades in File 11 (11-roi-cro-dashboard.md). Use when a page already gets Google or AI search clicks but fails to turn visitors into leads, bookings, or sales.
---

# SEO-to-CRO Landing Page Bridge Audit

## 1. Purpose and Inputs
- **Goal:** Turn hard-earned Google and AI search visitors into real leads, calls, or customers by fixing the exact conversion leaks on top organic landing pages without ruining SEO relevance.
- **Read First:** `CLAUDE.md`, `05-gsc-refresh-backlog.md` (top clicked queries/pages), and the target landing page URL or copy (plus GA4 key-event data or `sample-ga4-snapshot.csv` if available).
- **Gear 1/2 Plain-Text Parity:** Paste this file plus your landing page URL (or hero headline, subheadline, proof, and CTA button text) and the top search query bringing visitors there.
- **Output Target:** Append to `11-roi-cro-dashboard.md` inside `seo-command-center/`.

## 2. Step-by-Step Workflow
1. **Check Above-the-Fold Message Match (5-Second Test):** Compare the visitor's exact search query or AI citation context against the landing page H1, subheadline, and primary visual. Confirm the visitor immediately knows they landed in the exact right place on mobile and desktop.
2. **Audit Proof Placement:** Verify that specific trust proof (verified customer reviews, clear outcome numbers, client logos, transparent pricing/guarantees, or real product/team photos) appears right beside the main decision point rather than buried in the footer.
3. **Spot and Remove Conversion Friction:** Flag unnecessary form fields, confusing navigation distractions, missing pricing clarity, weak mobile tap targets, or slow above-the-fold loads that push searchers back to Google.
4. **Upgrade the Call to Action (CTA) by Intent Stage:**
   - **High-intent transactional pages:** Clear primary action (`Book Free 15-Min Call`, `Get Instant Quote`, `Add to Cart`) with zero vague `Submit` labels.
   - **Informational/comparison pages:** Low-friction next step (free checklist, quick calculator, or gentle bridge to the relevant service/product page).
5. **Preserve SEO Signals While Upgrading:** Confirm the revised hero keeps the clear topic H1, fast Core Web Vitals, and direct-answer clarity intact.

## 3. Chief Editor 3-Check Verification
Before finishing, verify all three items:
1. **Observed Page Elements Only:** Critique only headlines, CTAs, and forms directly read from the live URL or pasted text. Mark uninspected mobile or checkout screens `[NEEDS LIVE CHECK]`.
2. **Zero Fake Urgency or Fabricated Proof:** Never add fake countdown timers, invented review stars, or made-up scarcity notices.
3. **One Measurable Key Event:** Tie the page upgrade to one clear GA4 Key Event (form submit, call click, or checkout) so results can be verified in 30 days.

## 4. Clean Markdown Output Template

```markdown
## Part B: SEO-to-CRO Landing Page Bridge Audit

**Target Landing Page:** `/[url]`
**Top Incoming Search Query:** "[Exact query]"
**Primary GA4 Key Event:** [Form Submit / Call Click / Checkout / `[NEEDS LIVE CHECK]`]

### 1. 4-Point Conversion Leak Diagnosis
| Conversion Lever | Current Page Observation | High-Impact Upgrade |
|---|---|---|
| 1. Message Match (Hero H1 + Subhead) | [Observed headline] | [Sharper query-matched rewrite] |
| 2. Visible Trust Proof | [Observed proof or Missing] | [Specific real proof to place near CTA] |
| 3. Friction Removal | [Observed blockers] | [Cut fields / clarify price or next step] |
| 4. Primary CTA Button | [Observed CTA] | [Specific benefit-driven action label] |

### 2. Proposed Above-the-Fold Rewrite (SEO-Safe)
- **H1:** [Clear topic + buyer outcome]
- **Subheadline:** [Who it helps + concrete promise]
- **Primary CTA:** `[Action-Oriented Label]` + 1-line reassurance note (for example, response time or zero obligation)

### Chief Editor 3-Check Verification
- [ ] All current-page critiques come from directly observed copy or screenshots (else `[NEEDS LIVE CHECK]`).
- [ ] Zero fake urgency, fake testimonials, or invented guarantees were suggested.
- [ ] Hero edits preserve the core H1 topic relevance and clean mobile layout.
```

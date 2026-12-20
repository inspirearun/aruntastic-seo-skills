---
name: content-brief
description: Create a Chief-Editor-ready SEO and AI-citation content brief with E-E-A-T experience prompts, outline, title/meta options, and internal link targets in File 04 (04-keyword-and-topic-map.md). Use before drafting or refreshing any article, service page, or comparison guide so writers never publish generic AI filler.
---

# E-E-A-T Content Brief Builder

## 1. Purpose and Inputs
- **Goal:** Turn a chosen keyword cluster into a clear, human-first content blueprint that earns both Google clicks and AI citations while capturing real firsthand experience.
- **Read First:** `CLAUDE.md`, `03-ai-citation-scorecard.md` (if present), and `04-keyword-and-topic-map.md`.
- **Gear 1/2 Plain-Text Parity:** Paste this file plus your target query, page URL, and audience details into any web AI chat.
- **Output Target:** Append to `04-keyword-and-topic-map.md` inside `seo-command-center/`.

## 2. Step-by-Step Workflow
1. **Lock Page Goal and Audience:** Pull the target query, search intent, and business tone from `CLAUDE.md` and `04-keyword-and-topic-map.md`.
2. **Draft Click-Worthy Title and Meta Description:** Write 2 concise title tag options (under ~58 characters to prevent clipping) and 1 plain-English meta description (under ~155 characters) stating the clear benefit.
3. **Write the Top Direct Answer Spec:** Specify a crisp 40 to 60 word opening answer that directly resolves the reader's primary question for AI Overviews and hurried human readers.
4. **Build the Scannable H2/H3 Outline:** Structure clear question or action headings, calling out where a summary table, numbered step list, or original WebP image belongs.
5. **Insert E-E-A-T Experience Prompts:** Write 3 short interview questions the business owner or author should answer in 2 sentences each (real mistakes seen, actual numbers, or client stories) so the final draft contains uncopyable human proof.
6. **Map Internal Links and Trust Signals:** List 2 to 3 existing pages that should link TO this page, 2 to 3 pages this page should link OUT to, plus author bio and trust-page links (About, Contact, Pricing/Policy).

## 3. Chief Editor 3-Check Verification
Before finishing, verify all three items:
1. **Zero Fake Firsthand Stories:** Never write pretend anecdotes or made-up customer quotes inside the brief. Leave explicit `[OWNER INPUT]` prompts instead.
2. **Verified Internal Link URLs:** Only list internal URLs verified from `01-visibility-audit.md`, `04-keyword-and-topic-map.md`, or the live site. Mark new planned URLs `[PLANNED URL]`.
3. **No Keyword Stuffing or Word-Count Bloat:** Target crisp, complete usefulness rather than arbitrary word counts or repeating exact-match keywords unnaturally.

## 4. Clean Markdown Output Template

```markdown
## Content Brief: [Working Page Title]

- **Primary Query:** [Exact query]
- **Supporting Queries:** [3 to 4 related phrases]
- **Search Intent:** [Informational / Commercial / Transactional]
- **Target URL:** `/[slug]`
- **Title Tag Options (<=58 chars):**
  1. [Option 1]
  2. [Option 2]
- **Meta Description (<=155 chars):** [Clear benefit + next step]

### 1. Opening Direct Answer Spec (40 to 60 words)
- Answer "[Main buyer question]" directly in paragraph one using plain words and concrete facts.

### 2. Heading Outline and Visuals
- **H2:** [Core Question / Concept] *(Include 3-column summary table)*
- **H2:** [Step-by-Step Process or Comparison] *(Include numbered steps + 1 original WebP image with descriptive alt text)*
- **H2:** [Common Mistakes and Honest Trade-Offs]
- **H2:** [Next Step / Clear Call to Action]

### 3. E-E-A-T Human Experience Prompts (Owner to Answer Before Drafting)
1. [Real-world story or client example prompt]
2. [Specific cost, timeline, or number from direct experience]
3. [One honest situation where this option is NOT the right fit]

### 4. Internal Linking and Trust Checklist
- **Link FROM these existing pages:** `/[url-a]`, `/[url-b]` *(or `[NEEDS LIVE CHECK]`)*
- **Link TO these pages:** `/[pillar-hub]`, `/[offer-page]`
- **Trust Elements:** Named author bio, visible last-updated date, clear link to About/Contact page.

### Chief Editor 3-Check Verification
- [ ] Title and meta lengths stay concise without keyword stuffing.
- [ ] All firsthand proof slots are clearly marked for human input (zero invented stories).
- [ ] Internal links are verified live URLs or explicitly tagged `[PLANNED URL]`.
```

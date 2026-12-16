---
name: review-mining
description: Mine ecommerce product reviews for objections, praise themes, defect patterns and ad angles. Use when the user asks to analyse reviews, find why customers complain/return, get ad angles from customers, or summarise review exports.
license: MIT
---

# Review Mining

## When to use
- User has a review export (CSV/paste) from their store, Amazon, Etsy, Trustpilot
- Returns/complaints rising and cause unclear
- Need customer-language angles for ads, PDP, FAQ
- Do NOT use to write, buy, or fabricate reviews

## Inputs needed
Ask for anything missing in one message; do not guess facts the user has not given.
- Review export or pasted reviews, with star ratings and dates if available
- Product and variant mapping if reviews cover multiple products
- What decision this feeds: product fix, PDP rewrite, ad angles, supplier talk
- Return reasons data if available, to cross-check themes

## Workflow
1. Clean and count: total reviews, rating distribution, date range. State sample size honestly;
small samples get caveats, not percentages dressed as certainty.
2. Theme extraction: group into praise, objections, defects, sizing/fit, shipping, expectations
mismatch. Count mentions per theme; quote 1-2 short verbatim lines per theme.
3. Severity split: defects that break the product vs annoyances vs preference. Flag safety
issues immediately at the top.
4. Expectations audit: complaints that trace to PDP/photos/description overpromising — list the
exact page claim to fix.
5. Angle bank: customer phrases that can become hooks/headlines, marked as paraphrase vs
verbatim quote with permission needs.
6. Action list ranked: product fix, listing fix, support macro, supplier question — each tied to
theme counts.

## Output format
- Sample summary: count, distribution, date range, caveats
- Theme table: theme, mentions, share, example quotes
- Defect/severity list with safety flags first
- Expectations-mismatch fixes for the PDP
- Ad angle bank in customer language
- Ranked action list

## Worked example
Synthetic example. 212 reviews, 4.2 avg. Theme: 'runs small' 38 mentions, quotes 'order a size
up'. Action: add sizing note above add-to-cart and size-guide link in FAQ; ad angle: 'between
sizes? size up — 38 buyers said so' (only if user approves using the count).

## Guardrails
- Never invent reviews, counts, or quotes; verbatim means verbatim, trimmed with ellipses only.
- Small samples: say so, avoid false precision.
- Personal data in reviews (names, emails) stays out of outputs.
- Verbatim quotes in ads need the user's rights/permission check — flag it.

## Quality checklist
- [ ] Counts and sample size stated
- [ ] Themes ranked by mentions, not vibes
- [ ] Safety defects flagged first
- [ ] PDP expectation fixes named
- [ ] No invented quotes or numbers

## Ask first (intake template)
If inputs are missing, ask these in one message and wait:

1. Review export or paste, with ratings/dates.
2. Which products/variants are included?
3. Decision this feeds: fix, PDP, ads, supplier?
4. Return reasons data if you have it.

## Edge cases
- Under 30 reviews: qualitative themes only, no percentages as certainty.
- Reviews in multiple languages: theme in original, summarise in user's language, quote
  originals.
- Suspected fake reviews in the set: flag patterns, exclude from theme counts, say why.

## Handoffs
- Angles feed ugc-ad-scripts; objections feed cart-recovery-flows.
- Defect themes feed supplier talks and support macros.

## Install
Copy this folder to `~/.claude/skills/review-mining/` (Claude Code, all
projects) or `.claude/skills/review-mining/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.

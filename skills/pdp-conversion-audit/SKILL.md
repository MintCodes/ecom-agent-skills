---
name: pdp-conversion-audit
description: Audit an ecommerce product detail page like a sceptical first-time buyer and return ranked, copy-ready fixes. Use when the user asks to audit, review, critique or improve a product page, PDP, Shopify product page, listing, or asks why a product is not converting or selling.
license: MIT
---

# PDP Conversion Audit

## When to use
- User shares a product URL, screenshot, or pasted page copy and wants conversion feedback
- Before running paid traffic to a product page
- After a price, offer, or theme change, to re-check the page
- Do NOT use for full store audits, checkout bugs, or SEO-only audits — say so and suggest the
  right scope

## Inputs needed
Ask for anything missing in one message; do not guess facts the user has not given.
- Product URL or full page copy/screenshots (desktop and mobile if available)
- Price, compare-at price, shipping cost/time, returns window — the real offer terms
- Target buyer in one line and main traffic source (ads, search, social, email)
- Any known numbers the user actually has: sessions, add-to-cart rate, conversion rate (never
  invent these)

## Workflow
1. Read the page as a cold visitor. In 5 seconds: what is it, who is it for, why this one, what
does it cost in total? Write down where any answer is missing.
2. Score these sections 1-5 with evidence quoted from the page: hero/title, images/video, price
and offer clarity, proof (reviews, guarantees), shipping/returns visibility, description
quality, FAQ/objection handling, mobile layout.
3. Check contradictions: price vs compare-at maths, discount percentages, shipping claims in
banner vs checkout, review counts that differ between sections, delivery promises with no dates.
4. Flag trust killers: invented-looking reviews, countdown timers with no real deadline, stock
claims, badges with no issuer, missing business identity/contact.
5. Rank fixes by likely impact divided by effort. Top 5 first, each with exact replacement copy
the user can paste, not advice like 'improve headline'.
6. Separate facts you verified on the page from assumptions. Label anything you could not check
(checkout, mobile, load speed) as unverified.

## Output format
- Verdict: would a sceptical buyer purchase? One paragraph.
- Score table: section, score, evidence quote.
- Top 5 fixes ranked, each: problem, why it costs sales, exact replacement copy/change.
- Quick wins under 30 minutes; bigger tests worth A/B testing with a hypothesis.
- Unverified list: what you could not check and how the user can check it.

## Worked example
Synthetic example. Input: a candle PDP, 34 EUR, free shipping over 50 EUR buried in footer.
Output excerpt: 'Fix 1 — total cost is invisible. Hero shows 34 EUR but shipping appears only at
checkout. Paste under price: 34 EUR + 4.90 EUR shipping, free over 50 EUR, arrives in 2-4
business days, 30-day returns.'

## Guardrails
- Never invent conversion rates, review counts, sales numbers, or benchmarks for this store.
- Do not recommend fake urgency, fake reviews, or dark patterns; flag them if present.
- Quote the page when criticising it; do not paraphrase a problem you cannot point to.
- If only a screenshot is given, say mobile/checkout were not verified.

## Quality checklist
- [ ] Every score has a quoted evidence line
- [ ] Top 5 fixes include paste-ready copy
- [ ] No invented numbers anywhere
- [ ] Contradictions section checked (price, shipping, reviews)
- [ ] Unverified items labelled

## Ask first (intake template)
If inputs are missing, ask these in one message and wait:

1. What is the product URL or paste the page copy?
2. Price, shipping, returns as they really are?
3. Who is the buyer and where does traffic come from?
4. Any real numbers you have (sessions, add-to-cart, conversion)?

## Edge cases
- Page looks fine but ads are unprofitable: say the problem may be traffic/offer economics, not
  the page.
- Marketplace listing instead of own PDP: audit within marketplace constraints, note what cannot
  change.
- Pre-launch page with no reviews: score proof as missing, suggest honest substitutes
  (guarantee, founder note, demo).

## Handoffs
- Copy problems found here feed product-descriptions-seo.
- Objections found here feed ugc-ad-scripts angles and cart-recovery-flows message 2.

## Install
Copy this folder to `~/.claude/skills/pdp-conversion-audit/` (Claude Code, all
projects) or `.claude/skills/pdp-conversion-audit/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.

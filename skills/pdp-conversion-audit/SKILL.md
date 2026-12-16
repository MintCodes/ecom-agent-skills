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

## Deep dive: detailed sub-steps

### 1. Cold-visitor pass (do this before scoring)
- Open the page (or read the copy top to bottom) without scrolling first. Time-box it:
  note what is visible above the fold on desktop, then on mobile if provided.
- Answer four questions from the fold alone: What is it? Who is it for? Why this one
  instead of the obvious alternative? What is the total cost to get it?
- Write each answer as a quote or "not stated". A missing answer is a finding, not a
  prompt to guess from the product name.
- Note the first clickable action a visitor sees and whether price, variants, and the
  buy button are visible together without hunting.

### 2. Offer-clarity pass
- Reconstruct the full price stack: product price, compare-at price, shipping threshold,
  shipping cost below threshold, taxes/duties if mentioned, subscription vs one-off.
- Check the maths yourself: a "save 30%" claim must match the two prices shown.
- Find where shipping time, returns window, and guarantee first appear. Footer-only
  counts as buried; note the scroll depth honestly.
- If variants change price, check whether the displayed price updates or a "from"
  price is used without saying so.

### 3. Proof pass
- List every proof element: review count, rating, testimonials, logos, press, badges,
  guarantees, founder note, demo media. Quote each one.
- For each, ask: could a sceptical buyer verify this? Named reviewer + date + specific
  detail reads differently from an anonymous five-star block.
- Flag proof that contradicts itself (two different review counts, a rating with no
  reviews behind it, badges with no issuing body).

### 4. Objection pass
- Write the top five reasons this buyer would not buy today, in buyer language.
- For each, find where the page answers it. No answer, buried answer, and vague answer
  ("fast shipping") are three different findings — label which.
- Check FAQ quality: real objections (sizing, compatibility, delivery, returns cost)
  beat filler ("why choose us?").

### Decision table: what to recommend
| Finding | Likely cause | Recommend | Do not recommend |
|---|---|---|---|
| Total cost invisible until checkout | Shipping hidden to lift add-to-cart | State shipping + threshold under price | A bigger discount banner |
| Strong traffic, weak add-to-cart | Fold does not answer what/who/why | Rewrite title + first image caption | More traffic or a site-wide sale |
| Good add-to-cart, weak checkout completion | Checkout friction or cost shock | Audit checkout; surface total earlier | PDP copy changes alone |
| No reviews yet | Pre-launch or low volume | Guarantee, demo, founder note, beta quotes with permission | Invented or imported reviews |
| Discount claim does not match prices | Stale compare-at price | Fix maths or remove percentage | Rounding in the store's favour |
| Marketplace listing, low conversion | Constraints of the platform | Title, first image, bullet order within limits | Changes the platform forbids |

## Scoring rubric (weighted, 100 points)
Score each section 1-5, multiply by its weight, and report the weighted total plus
the raw scores. Weights are a prioritisation aid, not a benchmark — say so.

| Section | Weight | 5 looks like | 1 looks like |
|---|---|---|---|
| Hero/title clarity | 20 | What + who + key benefit in one line | Brand slogan, product unclear |
| Images/video | 15 | Shows scale, use, variants, what's included | One supplier render only |
| Price and offer clarity | 20 | Total cost + threshold visible at price | Shipping only at checkout |
| Proof | 15 | Verifiable reviews/guarantee near buy button | Anonymous or contradictory proof |
| Shipping/returns visibility | 10 | Times, cost, window stated near price | Footer only or vague |
| Description quality | 10 | Benefits tied to specs, scannable | Copied supplier paragraph |
| FAQ/objection handling | 5 | Real objections answered specifically | Filler questions |
| Mobile layout | 5 | Price, variants, buy button together | Buy button buried, text clipped |

Interpretation bands (label as judgement, not data): 80-100 ready for traffic;
60-79 fix the top 5 first; 40-59 offer or proof problem, not a copy tweak;
under 40 do not buy traffic yet. If mobile was not provided, score it "unverified"
and renormalise the total out of 95, stating that you did.

## Output templates

### Short template (chat reply, under ~40 lines)
```
Verdict: [would/would not] buy yet — [one-sentence reason].
Weighted score: [X]/100 (mobile [scored/unverified]).
Top 3 fixes:
1. [Problem, quoted evidence] -> paste: "[exact replacement copy]"
2. ...
3. ...
Unverified: [checkout / mobile / load speed] — check by [how].
```

### Full template (document)
```
# PDP audit — [product], [date], [URL or source]
## Verdict
## Score table (section | raw 1-5 | weight | evidence quote)
## Contradictions found
## Top 5 fixes (problem | why it costs sales | exact change | effort)
## Quick wins under 30 minutes
## A/B test candidates (hypothesis | variant | primary metric | guardrail metric)
## Unverified list and how to check each
## Inputs used and assumptions made
```

## Second worked example — bad page (synthetic)
Synthetic example. Input: a posture-cushion PDP, 49 EUR, headline "Sit Better.
Live Better.", banner "50% OFF TODAY ONLY" with no end date, compare-at 79 EUR,
"4.9 stars (2,300+ reviews)" in the hero but 41 reviews in the review section,
shipping mentioned only in the footer, no returns window anywhere.
Output excerpt: "Fix 1 — the discount maths is wrong and the urgency is fake.
79 EUR to 49 EUR is roughly 38% off, not 50%, and 'today only' has no deadline.
Either set a real end date or paste: '49 EUR (was 79 EUR). Free shipping over
60 EUR, otherwise 4.90 EUR. 30-day returns.' Fix 2 — proof contradicts itself:
hero claims 2,300+ reviews, the section below shows 41. Use the true count in
both places or remove the hero claim." Note the pattern: quote, do the maths,
give paste-ready replacement, never invent the missing returns terms — ask.

## Common failure modes and fixes
| Failure mode | Symptom in the audit | Fix |
|---|---|---|
| Generic advice | "Improve the headline" with no replacement | Always ship exact copy the user can paste |
| Invented benchmarks | "Good PDPs convert at X%" stated as fact | Only use numbers the user supplied; label judgement as judgement |
| Scoring without evidence | 2/5 with no quote | No quote, no score — mark unverified instead |
| Desktop-only audit | Mobile claimed fine from a desktop screenshot | Score mobile unverified; ask for a mobile capture |
| Fix list ignores effort | Theme rebuild ranked above a copy fix | Rank by impact/effort; separate quick wins |
| Recommending dark patterns | "Add a countdown timer" | Only real deadlines; flag fake urgency instead |
| Auditing the wrong problem | Page fine, offer/traffic broken | Say so; point at economics or traffic quality |

## Copyable prompt snippets
Full audit:
```
Audit this product page like a sceptical first-time buyer: [URL or paste copy].
Price/shipping/returns as they really are: [terms]. Buyer: [one line].
Traffic source: [ads/search/social]. Score hero, images, offer clarity, proof,
shipping/returns, description, FAQ, mobile 1-5 with a quoted evidence line each.
Rank the top 5 fixes with exact paste-ready replacement copy. Label anything
you cannot verify. Do not invent numbers, reviews, or benchmarks.
```
Re-check after changes:
```
Here is the updated page: [URL/copy]. Re-score only the sections that changed,
quote the new copy, and tell me which of the previous top 5 fixes are resolved,
partially resolved, or still open. Flag any new contradictions.
```
Mobile-only pass:
```
These are mobile screenshots of my PDP. Check only: is price + variant + buy
button visible together, is total cost stated, is anything clipped or overlapping,
and how far must I scroll for shipping/returns? Quote what you see; do not
assume the desktop version matches.
```

## Metrics to track
Track these in the store's own analytics; never substitute industry figures.
| Metric | Definition | Source | Cadence | Caution |
|---|---|---|---|---|
| PDP conversion rate | Orders / PDP sessions | Store analytics | Weekly | Segment by traffic source |
| Add-to-cart rate | Add-to-carts / PDP sessions | Store analytics | Weekly | Separates page vs checkout problems |
| Checkout completion | Orders / checkouts started | Store analytics | Weekly | Cost shock shows up here |
| Revenue per session | Revenue / PDP sessions | Store analytics | Weekly | Moves with price tests; note them |
| Refund/return rate | Returns / orders for this SKU | Store + returns tool | Monthly | A page that oversells shows up here |
| Fix log | Date each top-5 fix shipped | Your own notes | Per change | Without it, metric moves are uninterpretable |

## Tools and data sources
- The page itself: URL, screenshots (desktop + mobile), or pasted copy — primary source.
- Store analytics the user exports or screenshots (sessions, add-to-cart, orders).
- Checkout walkthrough by the user, or a test order, for total-cost verification.
- Review platform export if proof counts need reconciling.
- Page-speed tool output the user provides; do not claim load times you did not measure.
- Competitor PDPs the user names, for offer comparison only — not for copying claims.

## FAQ
**Can you audit from a screenshot alone?** Yes, for visible copy and layout.
Checkout, mobile (unless shown), load speed, and anything below the fold are
labelled unverified.
**What if I have no analytics?** The audit still works on evidence from the page.
Scores are judgement with quotes, not performance data — the output says so.
**Should I fix everything at once?** Ship quick wins together; test bigger changes
one at a time or you will not know what moved the metric.
**The page scores well but sales are flat. Now what?** Look at traffic quality,
price versus alternatives, and checkout completion before rewriting copy again.
**Can you write the replacement copy in my brand voice?** Yes, if you paste a
voice sample. Without one, copy stays plain and factual rather than guessed.
**Who approves changes?** A human. This skill drafts fixes; nothing is published
or sent to customers automatically.

## Install
Copy this folder to `~/.claude/skills/pdp-conversion-audit/` (Claude Code, all
projects) or `.claude/skills/pdp-conversion-audit/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.

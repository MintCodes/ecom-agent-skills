---
name: product-descriptions-seo
description: Write or rewrite ecommerce product descriptions that rank in search and sell, with title, meta, bullets and FAQ. Use when the user asks for a product description, listing copy, Shopify/Amazon/Etsy listing, SEO copy, or to rewrite boring supplier copy.
license: MIT
---

# Product Descriptions + SEO

## When to use
- New product needs a full listing from specs/photos
- Supplier/manufacturer copy is generic, duplicated, or keyword-stuffed
- User wants search traffic for a product or collection
- Do NOT use to invent product claims, certifications, or medical/health benefits

## Inputs needed
Ask for anything missing in one message; do not guess facts the user has not given.
- Product name, category, materials/specs, dimensions, variants — verified facts only
- Target buyer and the problem the product solves, in the user's words
- Price positioning (budget/premium) and 1-3 competitor listings if available
- Target keyword if the user has one; otherwise derive from buyer language, labelled as a guess

## Workflow
1. Extract the fact sheet first. List every verified spec; mark anything unknown as [CONFIRM]
instead of filling it in.
2. Pick one primary search intent: what would the buyer type? Put that phrase naturally in
title, first 100 words, and one heading. No stuffing.
3. Structure: benefit-led title, 2-3 sentence hook (problem, product, outcome), 4-6 benefit
bullets each tied to a spec, specs table, how-to-use/care, FAQ (4-6 real buyer questions),
shipping/returns line.
4. Translate every feature into a buyer outcome: not '5000 mAh battery' but '5000 mAh — roughly
two full phone charges'. Only claim outcomes the spec supports.
5. Write meta title (under 60 chars) and meta description (under 155 chars) with the primary
phrase and a reason to click.
6. Give 3 title variants: SEO, benefit, and short/marketplace-safe. Note character counts for
marketplace limits the user names.

## Output format
- Fact sheet with [CONFIRM] gaps
- Title variants (3) with character counts
- Full description in the structure above
- Meta title + meta description
- FAQ block ready for schema
- Alt-text suggestions for product images

## Worked example
Synthetic example. Input: insulated steel bottle, 750 ml, keeps drinks cold 24 h per supplier
sheet. Output bullet: '750 ml — a full morning of water in one fill. Double-wall vacuum
insulation keeps drinks cold up to 24 hours (supplier tested); wide mouth fits ice cubes and a
bottle brush.'

## Guardrails
- Never invent certifications, awards, sales counts, health claims, or 'best-selling' status.
- Supplier performance claims must be attributed ('supplier tested') unless the user verified
  them.
- No keyword stuffing, no duplicated boilerplate across variants — vary by variant facts.
- Flag regulated claims (health, safety, children's products) for the user's own compliance
  check.

## Quality checklist
- [ ] Every claim traces to the fact sheet
- [ ] [CONFIRM] gaps listed, none silently filled
- [ ] Primary phrase natural, not stuffed
- [ ] Meta lengths within limits
- [ ] FAQ answers real buyer objections

## Ask first (intake template)
If inputs are missing, ask these in one message and wait:

1. Specs/materials/dimensions, verified only?
2. Buyer and problem in your words?
3. Price positioning and competitor listings?
4. Target keyword, or should I derive one?

## Edge cases
- Regulated product (health, kids, safety): flag claims for compliance review before publishing.
- Variant-heavy product: one master description plus variant-specific blocks, no duplicated
  boilerplate.
- Marketplace character limits: produce short version first, long version for own store.

## Handoffs
- FAQ objections pair with review-mining themes.
- Title/hook lines can seed ugc-ad-scripts.

## Deep dive: detailed sub-steps

### 1. Fact sheet before copy
- List every verified fact: materials, dimensions, weight, capacity, compatibility,
  care, what's in the box, warranty, country of origin if known.
- Mark each fact's source: user-verified, supplier sheet, or unknown. Unknowns become
  [CONFIRM] placeholders in the draft, never plausible filler.
- Separate performance claims ("keeps cold 24 h") from specs ("750 ml"). Performance
  claims keep their attribution until the user tests them.

### 2. Search-intent pass
- Write the three phrases a buyer would actually type: one generic ("insulated
  bottle 750 ml"), one problem-led ("bottle that keeps water cold all day"), one
  comparison-led ("steel vs plastic gym bottle") if relevant.
- Pick one primary phrase. Secondary phrases go in FAQ and alt text, not stuffed
  into every sentence.
- Check intent match: if searchers want a buying guide and the page is a single
  product, say the product page may not be the right target.

### 3. Structure pass
- Title: primary phrase + key differentiator + size/variant where it matters.
- Hook: problem, product, outcome in 2-3 sentences. No throat-clearing about the brand.
- Bullets: 4-6, each one spec -> outcome -> proof or limit. A bullet with no spec
  behind it gets cut or flagged.
- Specs table: everything a comparison shopper needs, units consistent throughout.
- How-to-use/care: short, only steps the user confirmed.
- FAQ: 4-6 real objections (fit, compatibility, cleaning, delivery, returns).
- Closing line: shipping, returns, guarantee — the real terms, once.

### 4. Claim-by-claim audit
- Highlight every adjective that implies a claim ("leak-proof", "eco-friendly",
  "medical-grade"). Each needs a fact-sheet line or it comes out.
- Check superlatives ("best", "fastest", "#1"): remove unless the user has evidence
  they can show a regulator or a sceptical customer.
- Read the draft as a competitor looking for something to report. Fix what they
  would circle.

### Decision table: copy choices
| Situation | Do | Do not |
|---|---|---|
| Supplier claim, user untested | Attribute it: "supplier tested" | State it as your own result |
| Spec unknown | [CONFIRM] placeholder + ask | Guess a round number |
| Keyword sounds unnatural | Use buyer language, phrase once in title | Force exact match into every bullet |
| Premium price | Justify with materials, warranty, service | Add luxury adjectives with no facts |
| Budget price | Lead with value per use, durability facts | Borrow premium claims |
| Variant-heavy product | Master copy + variant blocks | Duplicate full text per variant |
| Regulated category | Flag claims for compliance check | Soften wording to dodge the rule |
| Marketplace limit hit | Short version first, details in bullets | Truncate mid-sentence |

## Scoring rubric (weighted, 100 points)
Use to grade a draft before publishing, or to grade supplier copy before rewriting.

| Criterion | Weight | Full marks | Zero marks |
|---|---|---|---|
| Factual accuracy | 25 | Every claim traces to fact sheet | Invented specs or claims |
| Search intent fit | 15 | Primary phrase natural in title/hook | Stuffed or absent |
| Benefit translation | 15 | Each bullet: spec -> outcome | Raw spec list only |
| Structure/scannability | 10 | Hook, bullets, specs, FAQ, terms | Wall of text |
| Objection coverage | 10 | FAQ answers real buyer questions | Filler FAQ |
| Meta quality | 10 | Within limits, reason to click | Truncated or duplicated |
| Voice/positioning fit | 10 | Matches price tier and brand sample | Generic supplier tone |
| Alt text/accessibility | 5 | Descriptive, variant-specific | "image1.jpg" or keyword list |

Bands (judgement, not data): 85+ publish after human approval; 65-84 fix the
lowest-weighted gaps; under 65 rewrite from the fact sheet. Any [CONFIRM] left
in the text caps the score at 60 until resolved — accuracy outranks polish.

## Output templates

### Short template (single product, chat reply)
```
Fact sheet gaps: [CONFIRM] x[n] — [list]
Title: [primary] ([n] chars)
Hook: [2-3 sentences]
Bullets: [4-6 spec -> outcome lines]
Meta title: [..] ([n]/60) | Meta description: [..] ([n]/155)
FAQ: [4 questions, one-line answers]
```

### Full template (document / listing pack)
```
# [Product] — listing copy pack, [date]
## Fact sheet (fact | value | source | status)
## Title variants: SEO / benefit / marketplace-short (char counts)
## Description (hook, bullets, specs table, use/care, shipping/returns)
## Meta title + description (char counts)
## FAQ block (schema-ready Q&A)
## Image alt text (per image, variant-specific)
## [CONFIRM] list — decisions needed before publishing
## Claims flagged for compliance review
```

## Second worked example — bad input, handled honestly (synthetic)
Synthetic example. Input: user pastes supplier copy for a "miracle posture
corrector — fixes back pain in 7 days, doctor recommended, best-selling in
Europe" with no specs, no materials, no sizing.
Output excerpt: "I cannot use three claims in that copy: 'fixes back pain in
7 days' is a medical outcome claim, 'doctor recommended' needs a named source,
and 'best-selling' needs sales evidence. Here is a publishable draft from what
we can verify — adjustable strap brace, [CONFIRM: material], [CONFIRM: size
range], [CONFIRM: washing instructions] — plus the three questions that would
let us restore stronger claims honestly." Note the pattern: name the risky
claims, draft from verified facts, leave visible gaps, ask targeted questions.

## Common failure modes and fixes
| Failure mode | Symptom | Fix |
|---|---|---|
| Keyword stuffing | Primary phrase in every sentence | Once in title, once in hook, once in a heading; synonyms elsewhere |
| Supplier copy pasted | Same text as 50 other stores | Rewrite from fact sheet in buyer language |
| Benefit without spec | "Super durable!" with nothing behind it | Tie to material/test or cut |
| Spec without benefit | "5000 mAh" and nothing else | Add the outcome the spec supports |
| Invented certification | "CE/FDA approved" from nowhere | Only certifications the user can document |
| Duplicate variant text | Identical copy, colour word swapped | Variant blocks with real differences |
| Meta truncation | Title cut mid-word in results | Count characters; front-load the phrase |
| FAQ as filler | "Why buy from us?" | Replace with fit/compat/care/returns questions |

## Copyable prompt snippets
New listing from specs:
```
Write a product listing from these verified facts only: [paste specs].
Buyer: [one line]. Price positioning: [budget/premium]. Primary search phrase:
[phrase or "derive one and label it a guess"]. Structure: title variants (SEO,
benefit, short), 2-3 sentence hook, 4-6 spec->outcome bullets, specs table,
how-to-use/care, 4-6 FAQ, shipping/returns line, meta title under 60 chars,
meta description under 155 chars, image alt text. Mark anything unknown as
[CONFIRM]. Do not invent claims, certifications, or sales status.
```
Rewrite supplier copy:
```
Rewrite this supplier description so it is original and buyer-focused: [paste].
Keep only claims the text supports; attribute performance claims to the
supplier. List every claim you removed or softened and why.
```
Variant pack:
```
Master description: [paste]. Variants: [list with real differences].
Write a short variant block per variant using only its differences. Do not
duplicate the master text.
```

## Metrics to track
| Metric | Definition | Source | Cadence | Caution |
|---|---|---|---|---|
| Search impressions/clicks | Per product URL | Search Console (user's) | Monthly | New pages need time; note publish date |
| Click-through rate | Clicks / impressions | Search Console | Monthly | Title/meta changes confound it |
| PDP conversion rate | Orders / sessions for the SKU | Store analytics | Weekly | Copy is one factor among price/traffic |
| Return rate by reason | "Not as described" share | Returns tool | Monthly | Rising rate = copy overselling |
| Pre-sale questions | Support tickets asking covered facts | Support inbox | Monthly | Repeated question = missing FAQ |
| [CONFIRM] ageing | Open gaps and days open | Your notes | Per publish | Never publish with gaps silently filled |

## Tools and data sources
- User-supplied fact sheet, supplier spec sheet, packaging/labels, manuals.
- Search Console queries for the store (user export) — real buyer language.
- Competitor listings the user names, for structure and objection ideas only.
- Review themes from the store's own reviews, for FAQ wording.
- Marketplace listing requirements the user provides (character limits, fields).
- Keyword tools only if the user has one; label derived phrases as guesses otherwise.

## FAQ
**How long should a description be?** As long as the objections require: hook,
bullets, specs, FAQ. Padding for word count hurts scannability and trust.
**Can I use the supplier's photos and text?** Photos per your supplier agreement;
text should be rewritten — duplicated copy competes with every other store using it.
**What if I don't know my target keyword?** Derive from buyer language, label it
a guess, and revisit once Search Console data exists.
**Do FAQ answers need schema?** Schema helps machines read them; the answers must
still be true and match visible page content.
**Can you write health/beauty claims?** Only claims the user can substantiate,
flagged for their compliance check before publishing.
**Who approves publishing?** A human. Drafts are not published automatically.

## Install
Copy this folder to `~/.claude/skills/product-descriptions-seo/` (Claude Code, all
projects) or `.claude/skills/product-descriptions-seo/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.

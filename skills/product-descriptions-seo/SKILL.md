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

## Install
Copy this folder to `~/.claude/skills/product-descriptions-seo/` (Claude Code, all
projects) or `.claude/skills/product-descriptions-seo/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.

---
name: competitor-monitor
description: Track and compare ecommerce competitors: pricing, offers, bundles, positioning, ads and changes over time. Use when the user asks about competitors, competitor pricing, market comparison, who else sells this, or a weekly competitor check.
license: MIT
---

# Competitor Monitor

## When to use
- Before pricing or repositioning a product
- Weekly/monthly competitor watch with a change log
- User found a cheaper rival and wants a response plan
- Do NOT use to copy competitor copy, images, or branding, or to scrape against a site's terms

## Inputs needed
Ask for anything missing in one message; do not guess facts the user has not given.
- User's product, price, offer, shipping/returns terms
- Competitor names/URLs (verify each is the right company, not a namesake)
- Markets/countries and currency to compare in
- Previous snapshot if this is a repeat check, for change detection

## Workflow
1. Verify identity first: right company, right product line, official store vs marketplace
resellers. Note lookalike/fake stores separately — do not mix their prices in.
2. Capture per competitor with date: hero price, compare-at, bundle structure, shipping
cost/time, returns, guarantee, headline claim, proof shown, channels/ads visible.
3. Normalise comparison: total cost to buyer (product + shipping), per-unit price for bundles,
currency converted with rate and date noted.
4. Positioning map: who owns cheap, premium, fastest, most proof, niche audience. Find the gap
nobody owns that the user can honestly claim.
5. Change log vs previous snapshot: what moved, when seen, likely intent. Label inference as
inference.
6. Response options ranked: ignore, match, out-bundle, out-proof, niche down. Include margin
warning if matching price.

## Output format
- Comparison table with dated facts and source URLs
- Total-cost normalisation, currency/rate noted
- Positioning map and the open gap
- Change log (repeat checks) with inference labelled
- Response options ranked with risks

## Worked example
Synthetic example. Table row: 'Rival A — 39 EUR + 5.90 shipping, 14-day returns, headline:
lightest in class (unverified claim), checked 2026-12-16.' Gap noted: nobody offers 60-day
returns in this set.

## Guardrails
- Date every fact; prices change, stale data must be labelled stale.
- Verify company identity before comparing; flag fake/lookalike stores separately.
- Competitor claims are reported as their claims, not as truth.
- Respect site terms and robots; use public pages the user can view, no credential sharing.

## Quality checklist
- [ ] Identity verified per competitor
- [ ] Every price dated with source
- [ ] Total cost incl. shipping compared
- [ ] Inference labelled, facts separated
- [ ] Fake stores flagged, not averaged in

## Ask first (intake template)
If inputs are missing, ask these in one message and wait:

1. Your product, price, offer terms?
2. Competitor URLs (official stores)?
3. Markets and currency?
4. Previous snapshot for change detection?

## Edge cases
- Competitor is a marketplace seller swarm: compare the top 3 listings, label reseller pricing
  separately.
- Fake store undercuts everyone: flag via brand-impersonation-check, exclude from price table.
- No direct competitor: compare substitutes and the do-nothing option.

## Handoffs
- Positioning gap feeds product-descriptions-seo titles.
- Price moves inform cart-recovery incentive caps.

## Install
Copy this folder to `~/.claude/skills/competitor-monitor/` (Claude Code, all
projects) or `.claude/skills/competitor-monitor/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.

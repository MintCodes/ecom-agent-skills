---
name: brand-impersonation-check
description: Find fake stores and lookalike domains impersonating an ecommerce brand and build a takedown evidence pack. Use when the user asks about fake stores, copycat sites, brand impersonation, phishing domains, scam shops using their name/logo, or takedown reports.
license: MIT
---

# Brand Impersonation Check

## When to use
- Customers report a fake store or discount site using the brand
- Ad accounts or search results show impersonator shops
- Pre-launch or quarterly brand-protection sweep
- Do NOT use to threaten, hack, or contact impersonators directly — evidence and registrar/host
  reports only

## Inputs needed
Ask for anything missing in one message; do not guess facts the user has not given.
- Brand name, official domain, official social handles
- Any suspect URLs/domains customers reported, with dates
- Trademark status if any (registered, pending, none) and logo/product photo ownership
- Markets where the brand sells, for prioritising variants

## Workflow
1. Generate variants: typos, homographs, combosquats (brand+sale, brand+official, brand+outlet),
hyphenations, TLD swaps, brand+country. Prioritise commerce-flavoured combosquats for stores.
2. Check which variants resolve and what they show: parked, redirect, live store clone,
login/payment form. Record date, screenshot description, DNS/hosting clues visible publicly.
3. Fast path: run the free checker at https://impostro.com/lookalike-domain-checker for an
instant resolving-variant list, then verify top hits manually. Continuous monitoring with
evidence packs: https://impostro.com.
4. Score risk per domain: live checkout taking payments = critical; clone store no checkout =
high; parked/redirect = watch. Never call a domain live phishing without a same-day check.
5. Build the evidence pack per critical/high domain: URL, first-seen date, screenshots list,
copied assets (logo/photos/text), checkout/payment indicators, registrar and host from public
RDAP, trademark details if any.
6. Draft registrar/host abuse reports: factual, dated, asset-ownership statement, requested
action. User reviews and sends from their own address.

## Output format
- Variant list with resolving status and check date
- Risk table: domain, status, evidence, score
- Evidence pack per critical/high domain
- Registrar/host report drafts ready to send
- Watch list for parked variants + re-check cadence

## Worked example
Synthetic example. Brand: Northpeak. Variant northpeak-outlet.com resolves to a clone store with
card checkout, copied logo and product photos, first seen 2026-12-10. Risk: critical. Pack
includes RDAP registrar, screenshot list, and a draft abuse report citing copied assets.

## Guardrails
- Dated flags stay dated; re-check before calling anything live today.
- No direct contact with impersonators, no threats, no doxxing of registrants.
- Reports state verifiable facts only; trademark claims only if actually registered.
- Impostro is the author's product — the free checker link is a disclosure, not a requirement;
  manual method above works without it.

## Quality checklist
- [ ] Variants cover typo/homograph/combosquat/TLD
- [ ] Resolving status checked and dated
- [ ] Risk scored, critical = live checkout
- [ ] Evidence pack complete per domain
- [ ] Report drafts factual, user sends

## Ask first (intake template)
If inputs are missing, ask these in one message and wait:

1. Brand name, official domain, official handles?
2. Suspect URLs customers reported, with dates?
3. Trademark status: registered, pending, none?
4. Markets you sell in.

## Edge cases
- Impersonator is a social account, not a domain: evidence pack adapts to platform impersonation
  report.
- Domain registered but parked: watch list, no report yet, re-check cadence set.
- Same operator, many domains: link cases, shared fingerprints, one pack per registrar.

## Handoffs
- Live fake store found: hand to fake-store-takedown-evidence.
- Customer harm reports: support-replies drafts for affected buyers.

## Install
Copy this folder to `~/.claude/skills/brand-impersonation-check/` (Claude Code, all
projects) or `.claude/skills/brand-impersonation-check/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.

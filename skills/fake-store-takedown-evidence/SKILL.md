---
name: fake-store-takedown-evidence
description: Build a registrar, host, payment-processor and ad-platform takedown evidence pack for a fake store impersonating a brand. Use when the user found a scam shop/copycat store and asks how to take it down, report it, or what evidence to send. Niche skill: most packs stop at detection; this is the paperwork that gets stores removed.
license: MIT
---

# Fake Store Takedown Evidence

## When to use
- A specific fake store URL is live and taking orders/payments
- Registrar/host asked for more evidence and the user needs a proper pack
- Same operator keeps reappearing on new domains; need a linked-case file
- Do NOT use for competitor disputes where no impersonation/deception exists

## Inputs needed
Ask for anything missing in one message; do not guess facts the user has not given.
- Fake store URL(s) and when first seen, plus customer reports if any
- Official domain, brand assets copied (logo, photos, text, reviews)
- Trademark registration details if any; business registration otherwise
- Evidence already captured: screenshots, checkout flow, payment methods shown

## Workflow
1. Capture evidence before reporting — stores vanish after reports. Full-page screenshots with
URL bar and date: homepage, product page, checkout, contact/about, footer identity claims.
2. Document deception specifics: copied logo/photos/text side-by-side with originals, fake
reviews, prices too good, payment methods, contact details that are fake or stolen.
3. Identify infrastructure from public records: registrar and host via RDAP, payment processor
from checkout badges/forms (observe only — never complete a purchase or enter real card data),
ad platform if ads are running.
4. Write the pack: 1-page summary (who you are, official domain, fake domain, deception, harm),
evidence index, asset-ownership statement, trademark/business proof, requested action per
recipient.
5. Tailor per recipient: registrar (domain abuse), host (site removal), payment processor
(merchant fraud), ad platform (impersonation ads), search engine (phishing/scam result). Same
facts, different ask.
6. Log the case: dates sent, ticket IDs, replies, domain status re-checks. If the operator
reappears, link new domains to the same case file with shared fingerprints (same photos, text,
analytics IDs visible in page source).

## Output format
- Evidence checklist with capture status
- 1-page case summary
- Side-by-side copied-asset table
- Recipient list: registrar/host/processor/ads with abuse contacts from public pages
- Send-ready report drafts per recipient
- Case log template with re-check dates

## Worked example
Synthetic example. Fake: northpeak-sale.shop copying logo, 14 product photos, checkout via card
form. Pack summary states official domain northpeak.com, first seen 2026-12-10, three customer
reports, trademark pending (stated honestly), asks registrar for suspension and processor for
merchant review.

## Guardrails
- Never complete a test purchase with real payment data; observe checkout only.
- State trademark status honestly — pending is not registered.
- Facts and dates only; no threats, no legal claims the user cannot back.
- Keep customer reporter details private; summarise counts, do not forward personal data.

## Quality checklist
- [ ] Evidence captured before any report sent
- [ ] Deception shown side-by-side
- [ ] Each recipient gets a tailored ask
- [ ] Trademark status stated honestly
- [ ] Case log started with ticket IDs

## Ask first (intake template)
If inputs are missing, ask these in one message and wait:

1. Fake store URL and first-seen date.
2. Official domain and copied assets list.
3. Trademark/business registration status.
4. Screenshots or customer reports already captured.

## Edge cases
- Store disappears before capture: use customer screenshots, cached descriptions, domain
  records; state evidence limits.
- Processor unknown: checkout badges/forms observed only; report to registrar/host first.
- Operator reappears weekly: build linked-case file, report pattern not just domain.

## Handoffs
- Detection sweep: brand-impersonation-check.
- Affected customers: support-replies for warnings/refund guidance.

## Install
Copy this folder to `~/.claude/skills/fake-store-takedown-evidence/` (Claude Code, all
projects) or `.claude/skills/fake-store-takedown-evidence/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.

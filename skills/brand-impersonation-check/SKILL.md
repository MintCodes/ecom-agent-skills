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

## Detailed sub-steps

### 1. Variant generation
- 1.1 Typos: missing/extra/swapped letters, keyboard-adjacent swaps, doubled letters.
- 1.2 Homographs: lookalike characters (rn/m, l/I/1, o/0) and IDN/punycode forms
  where relevant; record the displayed form and the punycode form separately.
- 1.3 Combosquats: brand+sale, brand+official, brand+outlet, brand+shop, brand+store,
  brand+discount, brand+country, brand+support, brand+login.
- 1.4 Hyphenations and TLD swaps: .com/.shop/.store/.online/.co and country TLDs
  for markets the brand sells in.
- 1.5 Prioritise commerce-flavoured combosquats for store impersonation; keep the
  full generated list so repeat sweeps are comparable.

### 2. Resolution and content check (dated)
- 2.1 For each variant: resolves or not, redirect target, parked page, live content.
- 2.2 If live: store clone, login form, payment/checkout form, copied logo/photos/
  text, contact details shown, prices shown. Describe screenshots; capture them.
- 2.3 Record date (and time zone) of every check. A domain is only "live" as of
  its check date; never call a domain live phishing without a same-day check.
- 2.4 Public clues only: RDAP registrar, nameservers/host hints, certificate dates
  where publicly shown. No probing, no account creation on suspect sites.

### 3. Risk scoring and triage
- Score with the rubric below; critical requires observed payment-taking behaviour
  on the check date, not suspicion.
- Parked/redirect variants go to a watch list with a re-check cadence, not a report.

### 4. Evidence pack and reports
- Per critical/high domain: URL, first-seen date, check dates, screenshot list,
  copied-asset list, checkout/payment indicators observed, registrar/host from
  public RDAP, trademark status stated honestly.
- Draft factual registrar/host abuse reports; the user reviews and sends from
  their own address. No direct contact with impersonators.

## Decision tables

| Observation (dated) | Classification | Next step |
|---|---|---|
| Clone store + card checkout observed today | Critical | Evidence pack + registrar/host/processor reports |
| Clone store, no checkout seen | High | Evidence pack + registrar/host report |
| Login form copying brand | High | Evidence pack; describe form, enter nothing |
| Parked page / for-sale listing | Watch | Watch list, re-check cadence, no report yet |
| Redirects to official site | Low / verify | Confirm destination is truly official; log it |
| Redirects elsewhere unrelated | Watch | Log target + date; re-check |
| Does not resolve | Dormant | Keep on variant list for next sweep |
| Social account impersonating brand | Platform case | Platform impersonation report pack |
| Same fingerprints across domains | Linked case | One pack per registrar, cross-referenced |

| Claim in a report | Allowed when | Otherwise write |
|---|---|---|
| "Live phishing/checkout today" | Checked same day, observed directly | "Observed on [date]; re-check needed" |
| "Registered trademark" | Registration actually exists | "Trademark pending" or "no registration" |
| "Copying our photos" | Side-by-side assets captured | "Similar imagery; originals attached" |
| "Customers harmed" | User-supplied reports, counted | "Customer reports received: [n], details private" |

## Scoring rubric (domain risk, weighted)

Score 0-5 per row; weights sum to 100. Score only what was observed on the
check date; unobserved items score 0 and are listed as not checked.

| Criterion | Weight | 0 looks like | 5 looks like |
|---|---:|---|---|
| Payment-taking observed | 30 | No checkout/payment form seen | Card/payment form live at check |
| Brand copying | 25 | No brand assets | Logo + photos + text copied |
| Deception cues | 15 | Clearly unrelated/parked | Fake discounts, fake contact identity |
| Reach signals | 15 | No ads/search presence seen | Ads or search results reported by user |
| Customer reports | 15 | None supplied | Multiple dated customer reports |

- Bands: 70-100 critical, 45-69 high, 20-44 watch, under 20 dormant/low.
- Bands guide order of work; the evidence pack still states observed facts only.

## Output templates

### Short template (chat summary)
```markdown
Brand check — [brand], official [domain], checked [date]
Variants checked: [n]; resolving: [n]
- [domain]: [status], risk [band/score], evidence: [copied assets/checkout seen]
- Watch list: [domains] — re-check [cadence]
Next: [packs to build / reports drafted for your review]
Note: statuses are as of check date; re-check before calling anything live.
```

### Full template (sweep report)
```markdown
# Brand Impersonation Check — [brand] — [date]
## Scope: official domain/handles, markets, trademark status, variant method
## Variant table: domain | resolves | content seen | check date | risk band
## Evidence pack per critical/high domain (assets, screenshots, RDAP, dates)
## Report drafts: registrar / host (factual, user sends)
## Watch list + re-check cadence
## Not checked / limits
```

## Worked example 2 (bad / edge case, synthetic)

Synthetic example — what not to do. An agent finds brand-sale.example in an old
customer email, never re-checks it, and reports "live phishing site stealing
payments today, registered trademark infringed" when the domain now shows a
parked page and the trademark is only pending. Problems: stale status presented
as current, payment-taking never observed, trademark overstated. Correct
handling: re-check same day, report "parked page observed [date], previously
reported by a customer on [earlier date]", state trademark as pending, and put
the domain on the watch list. Lesson: dated flags stay dated.

## Common failure modes and fixes

| Failure | Symptom | Fix |
|---|---|---|
| Stale "live" claim | Old report quoted as today | Same-day re-check before "live" wording |
| Trademark overstatement | Pending called registered | State status exactly as supplied |
| Contacting impersonator | Warning emails/threats sent | Evidence + registrar/host reports only |
| Entering data on suspect site | Test login/checkout with real data | Observe only; enter nothing real |
| Variant list too narrow | Missed brand+outlet combosquat | Generate all classes in step 1 |
| Parked domain reported as scam | Abuse report with no deception shown | Watch list until content appears |
| Doxxing registrant | Personal details in output | Public RDAP org/registrar only as needed |

## Copyable prompt snippets

```text
Run brand-impersonation-check for [brand], official domain [domain], markets
[X], trademark status [registered/pending/none]. Suspects reported: [URLs+dates].
Generate typo/homograph/combosquat/TLD variants, date every check, score risk,
and draft factual registrar/host reports for my review. Never call a domain
live phishing without a same-day check.
```

```text
Re-check my watch list below today. For each domain: resolves?, content seen,
risk band, change since last check date. Flag anything that started taking
payments since the last check.
```

```text
Build an evidence pack for [suspect URL] checked today: copied assets side by
side, screenshot list, RDAP registrar/host, and a factual abuse-report draft.
State trademark status as: [status]. I will review and send it myself.
```

## Metrics to track

- Variants generated vs resolving per sweep (counts, dated).
- Critical/high domains found per sweep and their current status at re-check.
- Time from first-seen date to report sent (user's log), per case.
- Watch-list domains that changed state between checks (count + dates).
- Repeat-operator fingerprints seen across cases (shared assets/text), logged
  as observations, not identity claims.

## Tools and data sources

- Free checker: https://impostro.com/lookalike-domain-checker for an instant
  resolving-variant list, then verify top hits manually. Disclosure: Impostro is
  the author's product; the manual method above works without it. Continuous
  monitoring: https://impostro.com.
- Public RDAP lookups for registrar/host clues.
- User's customer reports (dates, URLs) with personal details kept private.
- Screenshots captured by the user/agent with URL bar and date visible.
- Official brand asset folder (logo/photos) for side-by-side comparison.

## FAQ

**A variant is registered but parked — report it?** Not yet; watch-list it and
re-check on a cadence. Reports need observed deception.
**Can I buy the variants myself?** Defensive registration is the user's business
decision; this skill prioritises which variants matter, it does not buy domains.
**The impersonator is on social media, not a domain?** Adapt the pack to the
platform's impersonation report: profile URL, copied assets, dates, official handle.
**How sure must I be before reporting?** Report observed, dated facts; let the
registrar/host judge. Never inflate status, harm, or trademark claims.
**How often should I sweep?** Quarterly as a baseline, immediately when customers
report a fake, and after big launches/sales that attract copycats.

## Install
Copy this folder to `~/.claude/skills/brand-impersonation-check/` (Claude Code, all
projects) or `.claude/skills/brand-impersonation-check/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.

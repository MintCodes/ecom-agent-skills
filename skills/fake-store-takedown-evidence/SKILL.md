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

## Detailed sub-steps

### 1. Capture before reporting
- 1.1 Full-page screenshots with URL bar and date visible: homepage, product page,
  cart/checkout (observe only), contact/about, footer identity claims, returns page.
- 1.2 Save page URLs exactly as visited, first-seen date, and who reported it
  (count customer reports; keep reporter personal data out of the pack).
- 1.3 Note prices, discounts, payment methods/badges shown, contact details shown,
  and any fake reviews or stolen identity details displayed.
- 1.4 Capture first, report second: stores often vanish or change after a report,
  and vanished pages cannot be re-captured.

### 2. Deception documentation
- 2.1 Side-by-side table: copied logo, product photos, text, reviews — fake URL
  vs official URL, with screenshot references.
- 2.2 List deception specifics separately from copying: prices, fake sale timers
  as displayed, contact details that are fake/stolen (state how user verified),
  checkout behaviour observed.
- 2.3 State asset ownership plainly: which assets are the user's, trademark status
  exactly (registered/pending/none), business registration otherwise.

### 3. Infrastructure identification (public records only)
- 3.1 Registrar and host via public RDAP; abuse contacts from their public pages.
- 3.2 Payment processor from checkout badges/forms observed — never complete a
  purchase, never enter real card data, never create accounts with real details.
- 3.3 Ad platform / search presence if user supplies ad or search evidence, dated.
- 3.4 Shared fingerprints for linked cases: same photos/text, contact details,
  analytics IDs visible in page source. Log as observations.

### 4. Pack assembly and tailored asks
- 4.1 One-page summary: who you are, official domain, fake domain, deception,
  harm (dated customer-report count), requested action.
- 4.2 Evidence index: E1, E2, E3... screenshots, side-by-side table, ownership
  proof, customer-report summary (counts, no personal data).
- 4.3 Tailor per recipient (decision table below); same facts, different ask.
- 4.4 User reviews and sends from their own address; log ticket IDs and dates.

### 5. Follow-up and re-checks
- Re-check domain status on a cadence; log status + date each time. A domain is
  only described as live as of its latest check date.
- If it reappears on a new domain, open a linked case referencing prior tickets.

## Decision tables

| Recipient | Their lever | Ask to make | Evidence to emphasise |
|---|---|---|---|
| Registrar | Domain suspension | Suspend domain for abuse/impersonation | Copying, checkout observed, dates |
| Host | Site removal | Remove hosted fake store | Screenshots, copied assets, URLs |
| Payment processor | Merchant review | Review/terminate merchant account | Checkout/payment indicators observed |
| Ad platform | Ad/account removal | Remove impersonation ads | Ad screenshots/URLs supplied by user |
| Search engine | Result removal | Remove phishing/scam result | Fake URL, official URL, deception summary |
| Social platform | Account removal | Remove impersonating account | Profile URL, copied assets, official handle |

| Situation | Do this | Do not do this |
|---|---|---|
| Store vanished before capture | Use customer screenshots + records; state limits | Reconstruct evidence from memory |
| Processor unknown | Report registrar/host first; note unknown | Guess a processor from badge colours |
| Trademark pending only | State "pending" honestly | Claim registered rights |
| Operator reappears weekly | Linked-case file, report the pattern | Treat each domain as unrelated |
| Customer wants refund from fake store | Support guidance; they paid the impersonator | Promise the brand will refund fake-store orders |
| Registrar asks for more proof | Send indexed exhibits, reference tickets | Send threats or legal claims you cannot back |

## Scoring rubric (pack completeness, weighted)

Score the pack 0-5 per row before sending; weights sum to 100. A low score
means capture more evidence, not write stronger adjectives.

| Criterion | Weight | 0 looks like | 5 looks like |
|---|---:|---|---|
| Capture completeness | 25 | Homepage only, no dates | All key pages, URL bar + date visible |
| Deception shown side-by-side | 25 | "They copied us" asserted | Asset table with fake vs official URLs |
| Ownership/status proof | 15 | No trademark/business proof | Status stated honestly with documents |
| Recipient tailoring | 15 | One generic blast | Specific ask + evidence per recipient |
| Harm documented | 10 | Harm claimed, no reports | Dated customer-report count, privacy kept |
| Case log readiness | 10 | No log | Ticket/date/re-check log started |

- Under 60: capture more before sending, unless payments are actively being
  taken and delay risks more harm — then send what exists and supplement.

## Output templates

### Short template (chat summary)
```markdown
Takedown pack — fake: [URL], official: [domain], first seen [date]
Captured: [pages/screenshots list]; checkout observed: [methods shown, date]
Copied: [logo/photos/text counts]; trademark: [status, stated honestly]
Recipients: registrar [name], host [name], processor [name/unknown]
Drafts ready for your review/send. Case log started: [date]
Status wording is as of last check [date]; re-check before calling it live.
```

### Full template (evidence pack)
```markdown
# Fake Store Takedown Evidence — [fake domain] — [date]
## 1-page summary: brand, official domain, fake domain, deception, harm, ask
## Evidence index: E1..En (screenshots with dates, side-by-side table, proof)
## Copied-asset table: asset | fake URL | official URL | exhibit
## Infrastructure: registrar/host (RDAP), processor observed, ads/search
## Report drafts per recipient (tailored ask, factual, dated)
## Case log: sent dates, ticket IDs, replies, status re-checks
## Limits: not captured / unknown / unverified
```

## Worked example 2 (bad / edge case, synthetic)

Synthetic example — what not to do. A user reports a fake store to the registrar
with one cropped screenshot, claims a registered trademark they do not have,
completes a test purchase with a real card "to prove it takes payments", and
forwards a customer's full name, address, and order email to every recipient.
Problems: thin dated evidence, overstated rights, real payment data exposed,
customer personal data spread. Correct handling: capture full pages with URL/date
first, observe checkout without paying, state trademark status honestly, summarise
customer reports as counts, and tailor each recipient's pack. Lesson: evidence
quality and honesty move takedowns; drama and exposure do not.

## Common failure modes and fixes

| Failure | Symptom | Fix |
|---|---|---|
| Reporting before capturing | Store vanishes, nothing to show | Capture step 1 before any report |
| Test purchase with real card | Card data given to impersonator | Observe checkout only, enter nothing real |
| Trademark overstatement | Pending claimed as registered | State exact status, attach proof held |
| Generic blast to all recipients | Registrar gets processor ask | Tailor ask per decision table |
| Customer data forwarded | Reporter PII in every pack | Counts and dates only, details private |
| Stale "live" wording | "Live today" from last week's check | Re-check; date every status claim |
| No case log | Ticket IDs lost, pattern invisible | Log from first send, link repeat domains |

## Copyable prompt snippets

```text
Run fake-store-takedown-evidence for [fake URL], first seen [date]. Official
domain [domain], copied assets [list], trademark status [status]. Build the
capture checklist, side-by-side table, recipient list from public RDAP/pages,
and tailored report drafts for my review. Observe checkout only — no test
purchase, no real payment data. I send everything myself.
```

```text
The registrar replied asking for more evidence (pasted below). Map their request
to my evidence index, list gaps honestly, and draft a factual supplement
referencing ticket [ID]. Do not invent evidence I do not have.
```

```text
Same operator, new domain: [URL]. Open a linked case: shared fingerprints vs
case [previous domain/tickets], fresh dated captures, and updated drafts that
report the pattern, not just this domain.
```

## Metrics to track

- Cases opened, reports sent per recipient type, ticket IDs (case log).
- Domain status at each re-check with date (live/parked/gone as observed).
- Time from first-seen to report sent, and report sent to status change observed.
- Repeat-operator domains linked per case (count, shared fingerprints noted).
- Customer reports received per fake store (count only, no personal data).

## Tools and data sources

- Screenshots with URL bar and date (user/agent capture before reporting).
- Public RDAP for registrar/host; abuse contacts from recipients' public pages.
- Official asset library and trademark/business documents the user holds.
- Customer reports supplied by the user, summarised as counts and dates.
- Detection sweep companion: brand-impersonation-check; free checker at
  https://impostro.com/lookalike-domain-checker (author's product, disclosed;
  manual capture above works without it).

## FAQ

**Should I email the fake store to warn them?** No. No direct contact; evidence
and registrar/host/processor reports only.
**How long will takedown take?** Unknown and recipient-dependent; log dates and
re-check status rather than promising a timeline.
**What if I have no trademark?** Say so. Business registration, asset ownership,
and observed deception still support factual abuse reports.
**Customers paid the fake store — what do I tell them?** Use support-replies for
a warning plus guidance to contact their payment provider; do not promise refunds
for orders the brand never received.
**The store is gone — close the case?** Log the observed status and date, keep
the pack, and watch for reappearance; gone today is a dated observation.

## Install
Copy this folder to `~/.claude/skills/fake-store-takedown-evidence/` (Claude Code, all
projects) or `.claude/skills/fake-store-takedown-evidence/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.

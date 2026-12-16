---
name: chargeback-dispute-evidence
description: Assemble chargeback and payment dispute evidence packs for ecommerce orders (Shopify Payments, Stripe, PayPal). Use when the user gets a chargeback, dispute, 'item not received' or 'not as described' claim and asks how to respond or what evidence to submit. Niche skill: disputes are won on paperwork structure, not argument.
license: MIT
---

# Chargeback Dispute Evidence

## When to use
- A dispute/chargeback notification arrived with a deadline
- User needs an evidence checklist per dispute reason code
- Repeat disputes from one product/carrier need a pattern summary
- Do NOT use to fabricate delivery proof, signatures, or customer communications

## Inputs needed
Ask for anything missing in one message; do not guess facts the user has not given.
- Dispute reason and deadline from the processor notice, verbatim
- Order record: items, amount, dates, shipping address country, tracking history
- Customer communications: emails/chat with dates, refund offers made
- Policy pages as they were at purchase: shipping, returns, product description snapshot

## Workflow
1. Read the reason code first; evidence differs by reason. Not-received needs tracking/delivery
proof; not-as-described needs listing accuracy proof; fraud/unauthorised needs AVS/CVV results
and account history from the processor dashboard.
2. Build a timeline: order placed, confirmation sent, shipped, tracking events, delivery,
customer contact, refund offer, dispute opened. Dates from records only.
3. Assemble exhibits labelled E1, E2, E3: order confirmation, tracking/delivery proof, product
page as purchased, policy pages, communications, refund proof if issued.
4. Write the response letter: 1 page, factual, exhibit-referenced. State what was sold, what was
delivered, what the customer was told, what remedy was offered. No emotion, no accusations.
5. Check the deadline and submission format in the processor dashboard; submit through the
dashboard, keep copies of everything sent.
6. After submission, log outcome and root cause: carrier gap, description gap, sizing, slow
support. Feed fixes into PDP/support skills.

## Output format
- Reason-code evidence checklist with have/missing status
- Dated timeline from records
- Exhibit index E1-E3+ with file list
- 1-page response letter referencing exhibits
- Deadline + submission steps for the named processor
- Root-cause log entry and prevention fix

## Worked example
Synthetic example. Reason: item not received. Timeline shows shipped 2026-12-02, delivered
2026-12-05 per carrier scan, customer emailed 2026-12-08, reship offered same day, dispute
opened 2026-12-12. Letter references E2 tracking proof and E5 support thread.

## Guardrails
- Never fabricate or backdate evidence; missing proof is stated as missing.
- Submit only through the processor dashboard; never email card data anywhere.
- Customer personal data limited to what the dispute requires.
- This is paperwork help, not legal advice; large/fraud-pattern cases go to the processor or a
  professional.

## Quality checklist
- [ ] Evidence matched to reason code
- [ ] Timeline dates from records only
- [ ] Exhibits labelled and referenced
- [ ] Letter factual, one page
- [ ] Deadline checked and logged

## Ask first (intake template)
If inputs are missing, ask these in one message and wait:

1. Dispute reason and deadline, verbatim from notice.
2. Order record and tracking history.
3. Customer communications with dates.
4. Policy/product pages as at purchase.

## Edge cases
- Refund already issued but dispute opened anyway: exhibit refund proof first, processor may
  auto-resolve.
- Partial delivery or split shipment: timeline per parcel, exhibits per tracking number.
- Digital product: delivery/access logs replace tracking; state that clearly.

## Handoffs
- Root cause feeds pdp-conversion-audit and support-replies macros.
- Fraud-pattern disputes pair with brand-impersonation-check if fake stores involved.

## Detailed sub-steps

### 1. Read the notice first
- 1.1 Copy dispute reason, reason code, amount, currency, and deadline verbatim
  from the processor notice. Evidence strategy follows the reason, not instinct.
- 1.2 Confirm processor (Shopify Payments, Stripe, PayPal, other) and submission
  route in its dashboard. Never email card data anywhere.
- 1.3 Calendar the deadline with buffer; late evidence is usually no evidence.

### 2. Timeline from records only
- Order placed, confirmation sent, shipped, each tracking event, delivery scan,
  customer contacts, remedy offered, refund issued (if any), dispute opened.
- Every date comes from a record the user supplies. Gaps are labelled gaps.

### 3. Exhibit assembly by reason
- Label exhibits E1, E2, E3... and reference them in the letter. Keep file names
  matching exhibit labels.
- Include policy/product pages as they were at purchase where available; if only
  current versions exist, say so honestly instead of backdating.

### 4. Response letter
- One page, factual, exhibit-referenced: what was sold, what was delivered, what
  the customer was told, what remedy was offered. No emotion, no accusations.
- State missing proof as missing. A short honest pack beats a padded one.

### 5. Submit, log, prevent
- Submit through the processor dashboard; keep copies of everything sent.
- Log outcome and root cause; feed the fix into PDP/support/carrier process.

## Decision tables

| Dispute reason | Evidence that matters most | Weak substitute to avoid |
|---|---|---|
| Item not received | Tracking + delivery scan, address country, timeline | "We always deliver" assertion |
| Not as described | Product page as purchased, photos, specs, comms | Current page presented as purchase-time page |
| Fraud / unauthorised | AVS/CVV results + account history from dashboard | Accusing the customer in the letter |
| Cancelled / subscription | Cancellation terms shown, consent record, usage logs | Terms added after purchase |
| Refund not processed | Refund proof with date/amount/reference | Screenshot of an intended refund |
| Duplicate / wrong amount | Order record, invoice, amount breakdown | Bank statement of a different order |

| Situation | Do this | Do not do this |
|---|---|---|
| Refund already issued, dispute opened anyway | Lead with refund exhibit | Argue the customer acted in bad faith |
| Partial / split shipment | Timeline + exhibits per parcel/tracking | One blended delivery claim |
| Digital product | Delivery/access logs, stated clearly | Fake a tracking number |
| Tracking shows delivered, customer denies | Exhibit scan + comms + remedy offered | Fabricate a signature |
| Deadline is today | Submit best honest pack now, log gaps | Miss deadline polishing the letter |
| Repeat disputes, one product/carrier | Pattern summary + prevention fix | Treat each as isolated surprise |

## Scoring rubric (pack completeness, weighted)

Score 0-5 per row before submitting; weights sum to 100. Low scores point to
records to fetch, never to evidence to invent.

| Criterion | Weight | 0 looks like | 5 looks like |
|---|---:|---|---|
| Reason-code fit | 25 | Generic pack, wrong evidence type | Every exhibit answers the stated reason |
| Timeline completeness | 20 | Dates missing or from memory | Dated timeline, gaps labelled |
| Delivery/access proof | 20 | Assertion only | Carrier scan or access logs exhibited |
| Listing/policy proof | 15 | No purchase-time pages | Pages as at purchase, or gap stated |
| Communications record | 10 | No thread included | Dated thread + remedy offered shown |
| Letter clarity | 10 | Emotional, unreferenced | One page, factual, exhibit-referenced |

- Under 60 with deadline pressure: submit the honest pack on time and log what
  was missing for the prevention fix; do not fabricate to raise the score.

## Output templates

### Short template (chat summary)
```markdown
Dispute pack — reason: [verbatim], deadline: [date], processor: [name]
Timeline: ordered [d], shipped [d], delivered [d/scan], contacted [d],
remedy offered [d], dispute opened [d]
Exhibits: E1 [..], E2 [..], E3 [..]; missing: [honest list]
Letter drafted (1 page, exhibit-referenced) for your review.
Submit via [processor] dashboard by [deadline]; keep copies.
```

### Full template (evidence pack)
```markdown
# Chargeback Dispute Evidence — [order ref] — [date]
## Notice: reason/code, amount, deadline (verbatim), processor
## Reason-code checklist: required evidence | have | missing
## Timeline (records only, gaps labelled)
## Exhibit index: E1..En with file names
## Response letter (1 page, factual, exhibit-referenced)
## Submission steps for [processor] + copies kept
## Root-cause log entry + prevention fix
```

## Worked example 2 (bad / edge case, synthetic)

Synthetic example — what not to do. For a "not as described" dispute an agent
submits today's rewritten product page as if it were the purchase-time page,
adds a delivery signature that was never captured, and writes a letter calling
the customer a liar. Problems: backdated/misrepresented evidence, fabricated
proof, accusatory tone. Correct handling: exhibit the page version actually
held and state its date, mark signature proof as missing, show specs/photos and
the dated support thread, and keep the letter factual. Lesson: disputes are won
on paperwork structure and honesty, not argument.

## Common failure modes and fixes

| Failure | Symptom | Fix |
|---|---|---|
| Wrong evidence for reason | Tracking sent for not-as-described | Reason-code table before assembling |
| Fabricated/backdated proof | Signature or page that never existed | State missing proof as missing |
| Emotional letter | Accusations, no exhibit refs | One page, factual, E-referenced |
| Missed deadline | Polishing while clock runs | Deadline first, buffer, submit on time |
| Card data by email | Sensitive data outside dashboard | Dashboard submission only |
| Current page as purchase-time | Silent substitution | Date every page exhibit honestly |
| No root-cause log | Same dispute repeats monthly | Log cause + prevention fix each time |

## Copyable prompt snippets

```text
Run chargeback-dispute-evidence. Notice (verbatim): [reason/code/deadline].
Processor: [name]. Order record, tracking, comms and policy pages pasted below.
Build the reason-code checklist, dated timeline from records only, exhibit index
E1.., and a 1-page factual letter referencing exhibits. State missing proof as
missing; never fabricate evidence.
```

```text
Refund was already issued but a dispute opened anyway. Details below. Draft a
short pack leading with refund proof (date/amount/reference) and the timeline.
```

```text
Summarise my last [n] disputes (data below) for patterns by product/carrier/
reason, and propose prevention fixes. Counts only from the data supplied.
```

## Metrics to track

- Disputes by reason code, product, and carrier (counts per period, user data).
- Outcome per dispute as reported by the processor, with submission date.
- Evidence gaps that recur (missing proof types) across packs.
- Time from notice to submission vs deadline (process discipline).
- Root-cause categories and whether the prevention fix shipped.

## Tools and data sources

- Processor dashboard (Shopify Payments, Stripe, PayPal) for notice, AVS/CVV
  results where shown, deadline, and submission.
- Order record, carrier tracking history, support inbox/chat exports (user-supplied).
- Product/policy page snapshots as at purchase, where the user holds them.
- Refund records with date/amount/reference from the processor.
- This is paperwork help, not legal advice; large or fraud-pattern cases go to
  the processor or a qualified professional.

## FAQ

**Will this pack win?** Unknown — the processor/issuer decides. A complete,
reason-matched, honest pack is the controllable part.
**Customer never contacted us before disputing — say so?** Yes, factually, with
the timeline showing no contact in records supplied; avoid motive claims.
**Tracking says delivered but customer says not received?** Exhibit the scan,
address details as permitted, comms, and remedy offered; let the issuer weigh it.
**Can I contact the customer during a dispute?** Follow the processor's guidance
for the case; keep any contact factual and keep records of it.
**Digital goods with no tracking?** Delivery/access logs replace tracking; state
that clearly in the letter and exhibit the logs you actually hold.

## Install
Copy this folder to `~/.claude/skills/chargeback-dispute-evidence/` (Claude Code, all
projects) or `.claude/skills/chargeback-dispute-evidence/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.

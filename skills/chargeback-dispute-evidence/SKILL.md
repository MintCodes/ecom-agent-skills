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

## Install
Copy this folder to `~/.claude/skills/chargeback-dispute-evidence/` (Claude Code, all
projects) or `.claude/skills/chargeback-dispute-evidence/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.

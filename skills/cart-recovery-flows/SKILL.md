---
name: cart-recovery-flows
description: Build abandoned cart and checkout recovery email/SMS flows for an ecommerce store. Use when the user asks for abandoned cart emails, cart recovery, checkout abandonment, Klaviyo/Omnisend flows, or to recover lost checkouts.
license: MIT
---

# Cart Recovery Flows

## When to use
- Store has traffic and checkouts but no recovery flow, or a single generic email
- User wants subject lines, timing, and copy for a 3-4 message flow
- Discount strategy needs guardrails so recovery does not train discount-waiting
- Do NOT use for cold outreach lists — recovery is for people who started checkout with the
  store

## Inputs needed
Ask for anything missing in one message; do not guess facts the user has not given.
- Platform (Shopify/WooCommerce/other) and email tool (Klaviyo, Omnisend, etc.)
- Average order value and margin room for incentives, in the user's numbers
- Shipping cost/time, returns window, guarantee — the real objection killers
- Brand voice sample: one existing email or product page paragraph

## Workflow
1. Map objections first: shipping surprise, price shock, just browsing, payment friction,
delivery time, trust. Each message in the flow kills one objection.
2. Timing skeleton to adapt: message 1 within 1 hour (reminder + help), message 2 at 24 hours
(objection/proof), message 3 at 48-72 hours (incentive only if margin allows). SMS only with
consent and quieter timing.
3. Write subject lines in pairs per message (curiosity vs direct) for A/B testing, under 45
characters, no fake Re:/Fwd: tricks.
4. Message 1: no discount. Product image, total cost including shipping stated plainly, one-tap
return to checkout, reply-for-help line.
5. Message 2: proof and reassurance — real review quote the user supplied, returns/guarantee,
delivery estimate with dates logic.
6. Message 3: incentive with honest expiry only if a real code with a real end date exists.
State code, value, expiry.
7. Add flow filters: exclude recent purchasers, suppress after purchase, cap frequency, respect
consent and unsubscribe.

## Output format
- Flow map: trigger, delays, filters, exit conditions
- Full copy per message: subject pair, preview text, body, CTA
- SMS variants with character counts and consent note
- Incentive guardrails: when to offer, cap, expiry honesty
- Measurement plan: recovery rate, revenue per recipient, unsubscribe watch

## Worked example
Synthetic example. Message 1 subject pair: 'You left the trail shoes behind' / 'Your size 43 is
still in your cart'. Body states total with shipping, 30-day returns, and a help reply line. No
discount in message 1.

## Guardrails
- Never fake scarcity, stock, or expiry; codes must be real with real end dates.
- SMS only to consented numbers, with opt-out wording; follow the user's local rules.
- Do not promise delivery dates the store cannot meet.
- No purchased lists, no mailing people who never interacted with the store.

## Quality checklist
- [ ] Each message kills a named objection
- [ ] Total cost incl. shipping stated in message 1
- [ ] No discount before message 3 unless user insists
- [ ] Filters/exit conditions included
- [ ] Subject lines under 45 characters, no fake Re:

## Ask first (intake template)
If inputs are missing, ask these in one message and wait:

1. Platform and email tool?
2. Average order value and incentive margin room?
3. Shipping/returns/guarantee terms?
4. A voice sample from an existing email?

## Edge cases
- Low traffic store: flow still worth it, but judge over months not days; say so.
- High-ticket product: longer flow, human outreach option, smaller percentage incentive.
- Consumable product: add replenishment timing logic separately from recovery.

## Handoffs
- Objections mirror pdp-conversion-audit findings.
- Support replies skill handles replies the flow generates.

## Install
Copy this folder to `~/.claude/skills/cart-recovery-flows/` (Claude Code, all
projects) or `.claude/skills/cart-recovery-flows/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.

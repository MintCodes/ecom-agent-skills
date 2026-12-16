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

## Deep dive: detailed sub-steps

### 1. Objection mapping before copy
- List why this store's buyers abandon, from evidence the user has: support
  tickets, checkout analytics, shipping cost versus order value, delivery time.
- Rank objections: shipping surprise, price shock, just browsing/comparing,
  payment friction, delivery too slow, trust, sizing/fit uncertainty.
- Assign one objection per message. A message trying to kill three objections
  kills none and reads like a sales blast.

### 2. Flow architecture
- Trigger definition: started checkout vs added to cart are different intents;
  if the tool supports both, write separate flows or branch message 1.
- Entry filters: consent status, recent purchaser exclusion, minimum cart value
  if the user sets one, suppression after purchase mid-flow.
- Exit conditions: purchase, unsubscribe, flow completion, cart emptied if the
  platform tracks it. State each explicitly in the flow map.
- Frequency cap across flows: recovery plus welcome plus campaign must not stack
  into three emails in a day. Note the cap the user chooses.

### 3. Timing decisions
- Message 1 within about an hour: reminder + help, no discount. Earlier suits
  impulse categories; the user adapts to their buying cycle.
- Message 2 around 24 hours: proof and reassurance (real review, guarantee,
  delivery estimate logic).
- Message 3 at 48-72 hours: incentive only if margin allows and a real code
  with a real expiry exists. High-ticket: stretch all gaps; consumables:
  keep recovery separate from replenishment.
- SMS: consented numbers only, quieter hours, fewer messages than email, and
  never the same minute as the email. Follow the user's local rules.

### 4. Copy construction per message
- Subject pair per message: one direct ("Your cart at [store]"), one specific
  ("Size 43 trail shoes, still in your cart"). Under 45 characters, no fake
  Re:/Fwd:, no ALL CAPS shouting.
- Preview text completes the subject instead of repeating it.
- Body: product image/name, total cost including shipping stated plainly, one
  primary CTA back to checkout, reply-for-help line with a human behind it.
- Plain-text fallback reads sensibly; the email must work with images blocked.

### 5. Incentive guardrails
- No discount in message 1; discount-waiting is trained by predictable early codes.
- Cap the incentive from the user's margin numbers, not a copied percentage.
- Expiry honesty: code, value, and end date stated; the code actually stops
  working on that date. No evergreen "expires soon".
- Consider non-discount incentives first: free shipping threshold reminder,
  gift, extended returns — only if genuinely offered.

### Decision table: flow choices
| Situation | Choice | Avoid |
|---|---|---|
| Shipping cost is the top objection | Message 1 states total incl. shipping; threshold maths shown | Hiding shipping again in recovery |
| Low margin, no discount room | Proof + guarantee flow, no code | Copying a 20% code from a competitor |
| High average order value | Longer gaps, human reply offer, smaller % incentive | Same-day discount blast |
| Mostly mobile traffic | Short copy, one-thumb CTA, wallet payment reminder if offered | Desktop-length email |
| Repeat-purchase consumable | Recovery flow + separate replenishment logic | Mixing both in one flow |
| No reviews yet | Guarantee, returns, founder help line | Invented review quote in message 2 |
| SMS consent unclear | Email only until consent is verified | Texting checkout phone numbers by default |

## Scoring rubric (weighted, 100 points)
Grade the flow before switching it on, and re-grade after any edit.

| Criterion | Weight | Full marks | Zero marks |
|---|---|---|---|
| Objection coverage | 20 | Each message kills a named objection | Generic "come back" x3 |
| Cost transparency | 20 | Total incl. shipping in message 1 | Price shown, shipping hidden |
| Incentive discipline | 15 | No early discount; real expiry | Fake scarcity/evergreen code |
| Timing/filters | 15 | Delays, exits, purchaser suppression set | Sends to recent buyers |
| Subject/preview quality | 10 | Tested pairs, under 45 chars, honest | Fake Re:, clickbait |
| Voice/help path | 10 | Brand voice, reply reaches a human | No-reply dead end |
| Consent/compliance | 10 | Consent + unsubscribe + SMS rules honoured | Purchased list or unclear consent |

Bands (judgement): 85+ switch on after human approval; 65-84 fix the lowest
criterion first; under 65 rebuild the flow map before writing copy. Any fake
scarcity, fake expiry, or non-consented SMS caps the score at 40 until removed.

## Output templates

### Short template (one message, chat reply)
```
Message [n] — kills: [objection] — send: [delay]
Subject A: [...]  Subject B: [...]
Preview: [...]
Body: [product, total incl. shipping, one CTA, help line]
CTA button: [text] -> [checkout link placeholder]
```

### Full template (flow pack)
```
# Cart recovery flow — [store], [platform/tool], [date]
## Flow map (trigger | delays | filters | exits | frequency cap)
## Objection map (objection | evidence | message that kills it)
## Messages 1-3/4 (subject pair, preview, body, CTA, plain-text version)
## SMS variants (copy, character count, consent + timing note)
## Incentive guardrails (when, cap, expiry mechanics)
## Suppression and consent checklist
## Measurement plan (metrics, review date, decision rules)
## Inputs used / assumptions / [CONFIRM] list
```

## Second worked example — edge case handled honestly (synthetic)
Synthetic example. Input: user with a 28 EUR average order asks for "message 1
in 10 minutes with 25% off, subject 'Re: your order', and text everyone who
typed a phone number at checkout".
Output excerpt: "Three changes before this is safe to send. A 25% code in
message 1 trains buyers to abandon on purpose and, on your margin, likely
loses money — message 1 is reminder + total cost, code only in message 3 if
margin allows. 'Re: your order' fakes a conversation that never happened;
use 'Your cart is saved' instead. Phone numbers typed at checkout are not
SMS marketing consent in most places — email only until consent is captured
properly." Note the pattern: refuse the harmful mechanics, keep the recovery
goal, rebuild with honest timing, subjects, and consent.

## Common failure modes and fixes
| Failure mode | Symptom | Fix |
|---|---|---|
| Discount-first flow | Recovery works, full-price sales fall | Move incentive to message 3 or remove |
| Fake urgency | "Expires in 2 hours" code works next week | Real expiry or no expiry claim |
| Emailing purchasers | "You left this behind" after buying | Purchase suppression + mid-flow exit |
| Hidden shipping again | Clicks but no completions | State total incl. shipping in message 1 |
| Invented proof | Review quote nobody wrote | Only user-supplied real reviews, attributed |
| Subject trickery | Fake Re:/Fwd:, misleading caps | Direct/specific pairs, honest curiosity |
| SMS without consent | Complaints, carrier filtering | Consented numbers, opt-out wording, quiet hours |
| Judging too early | Flow killed after 3 days, low traffic | Review window matched to traffic volume |

## Copyable prompt snippets
Build the flow:
```
Build a 3-message abandoned checkout flow for my store. Platform/tool:
[Shopify + Klaviyo]. Average order value: [x]. Margin room for incentives:
[y]. Shipping: [cost/threshold/time]. Returns/guarantee: [terms]. Voice
sample: [paste]. Map objections first, one per message. Message 1 within
1 hour, no discount, total cost incl. shipping stated. Subject pairs under
45 characters, no fake Re:. Include filters, exit conditions, SMS variant
only for consented numbers, and a measurement plan. Do not invent reviews,
scarcity, or expiry dates.
```
Subject-line batch:
```
Write 10 subject-line pairs for recovery message [1/2/3] for [product
category]. One direct, one specific per pair, under 45 characters each.
No fake Re:/Fwd:, no discount mention unless message 3. Note character counts.
```
Audit an existing flow:
```
Here is my current recovery flow: [paste]. Grade it against: objection per
message, cost transparency, incentive discipline, timing/filters, subject
honesty, consent. Quote problem lines, give replacement copy, and list what
to switch off immediately.
```

## Metrics to track
Judge on the store's own numbers over a window matched to traffic.
| Metric | Definition | Source | Cadence | Caution |
|---|---|---|---|---|
| Recovery rate | Recovered orders / flow entrants | Email tool + store | Weekly/monthly | Low traffic needs a longer window |
| Revenue per recipient | Flow revenue / emails sent | Email tool | Monthly | Discount depth inflates short-term reads |
| Click rate per message | Clicks / delivered | Email tool | Per message | Message 1 should carry the flow |
| Unsubscribe rate | Unsubscribes / delivered | Email tool | Monthly | Spike after SMS or discount change = investigate |
| Spam complaint rate | Complaints / delivered | Email tool | Monthly | Consent or subject honesty problem |
| Full-price share | Non-discount orders / all orders | Store analytics | Monthly | Falling share can mean discount training |
| Reply themes | Help replies by objection | Support inbox | Monthly | Feeds PDP FAQ and message 2 copy |

## Tools and data sources
- Email/SMS platform the user already uses (Klaviyo, Omnisend, Shopify Email, etc.)
  — flow builder, filters, and reporting live there.
- Store analytics: checkout starts, completion rate, average order value.
- Support inbox themes: the real objections buyers state.
- Real review text the user supplies, with permission to quote.
- Margin/cost figures from the user for incentive caps — never assumed.

## FAQ
**How many messages?** Three is the working default; a fourth only for
high-ticket or long consideration cycles, with a new objection to kill.
**Should message 1 have a discount?** No. Reminder plus total-cost clarity
recovers the merely-distracted without training discount-waiting.
**Email or SMS first?** Email by default; SMS only with clear consent, fewer
messages, and respectful timing under local rules.
**What if I have almost no traffic?** Build the flow anyway, judge it over
months, and fix PDP/checkout friction first — recovery cannot fix no traffic.
**Can I use a countdown timer?** Only tied to a real code with a real end
date that actually stops working.
**Who approves switching the flow on?** A human. Copy and filters are reviewed
before anything sends to customers.

## Install
Copy this folder to `~/.claude/skills/cart-recovery-flows/` (Claude Code, all
projects) or `.claude/skills/cart-recovery-flows/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.

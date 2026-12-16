---
name: support-replies
description: Draft ecommerce customer support replies in the store's voice from a ticket plus store policy. Use when the user asks to reply to a customer, handle a complaint, refund/return email, WISMO (where is my order), or build support macros/templates.
license: MIT
---

# Support Replies

## When to use
- User pastes a customer message and wants a reply draft
- Building a macro library for repeat tickets (shipping, returns, sizing, damaged item)
- Angry customer needs a de-escalation draft
- Do NOT send anything — drafts only, human approves and sends

## Inputs needed
Ask for anything missing in one message; do not guess facts the user has not given.
- The customer message verbatim, plus order facts the user verified (status, dates, tracking)
- Store policy: shipping times, returns window, refund method, warranty
- What the user is willing to offer: reship, refund, partial credit, nothing yet
- Brand voice: formal/friendly, language, sign-off name

## Workflow
1. Classify the ticket: WISMO, damaged/defective, wrong item, return/refund, sizing, complaint,
chargeback threat, other. State the class.
2. Lead with acknowledgement of the specific problem, not 'sorry for any inconvenience'. Name
what happened in their words.
3. Give the resolution and the exact next step with a date or timeframe the store can meet. One
clear ask of the customer at most.
4. Offer the remedy the user approved — never upgrade the offer (full refund, free reship)
without their say-so. Present options if undecided: A/B drafts.
5. Close with a named human sign-off and a direct reply path. Keep under 150 words unless the
case is complex.
6. For macros: write with placeholders like {{first_name}} {{order_number}}
{{delivery_estimate}} and a note on when not to use it.

## Output format
- Ticket class + one-line summary
- Reply draft ready to paste
- Alternative firmer/softer variant if tone is sensitive
- Internal note: what to verify before sending
- Macro version with placeholders, if requested

## Worked example
Synthetic example. Ticket: parcel 6 days late. Draft opens: 'You are right, Anna — order 1042
was due Tuesday and tracking has not moved since Friday. I have opened a carrier trace today; if
it has not moved by Thursday I will reship or refund, your choice.'

## Guardrails
- Human approves every send; never auto-send, never promise what policy does not allow.
- Never invent tracking status, dates, or policy terms — use only user-verified facts, mark
  gaps.
- Chargeback/legal threats: draft calmly, flag for the owner, do not admit liability in writing
  without their instruction.
- No personal data beyond what the ticket contains; do not repeat full addresses/card details.

## Quality checklist
- [ ] Specific acknowledgement, no generic apology
- [ ] Resolution + date the store can meet
- [ ] Offer matches user approval exactly
- [ ] Under 150 words or justified
- [ ] Placeholders clear in macro version

## Ask first (intake template)
If inputs are missing, ask these in one message and wait:

1. Paste the customer message verbatim.
2. Verified order facts: status, dates, tracking.
3. Policy: shipping, returns, refund method.
4. What remedy are you willing to offer?

## Edge cases
- Customer threatens chargeback: calm draft, flag for owner, offer resolution path with date.
- Abusive customer: short, factual, boundary-setting draft; owner decides whether to continue
  service.
- Language mismatch: reply in customer's language, note translation for owner.

## Handoffs
- Repeat tickets become macros; themes feed review-mining.
- Policy gaps found here feed pdp-conversion-audit FAQ fixes.

## Deep dive: detailed sub-steps

### 1. Classify and summarise first
- Class: WISMO, damaged/defective, wrong item, return/refund, sizing/advice,
  complaint, chargeback/legal threat, other. State the class in the output so
  the owner sees the triage, not just prose.
- One-line summary in neutral words: what happened, what the customer wants,
  what is verified versus claimed.
- Urgency flags: chargeback deadline, safety issue, perishable/time-sensitive
  order, vulnerable customer, public review already posted. Flag, do not bury.

### 2. Fact check before drafting
- List verified facts (order status, dates, tracking state, policy terms) and
  gaps separately. Draft only from verified facts; gaps become questions to
  the owner or a holding line to the customer.
- Never fill a tracking gap with a plausible story. "Tracking has not moved
  since Friday" is honest; "it is probably at the depot" is invention.
- Check the remedy against policy and the owner's approved offer. The draft
  never upgrades the offer on its own.

### 3. Draft structure
- Opening: specific acknowledgement naming their problem in their terms.
  Not "sorry for any inconvenience" — that phrase signals a template.
- Middle: what you have done already (trace opened, label sent, refund queued)
  with dates the store can meet.
- Resolution: the approved remedy, stated plainly, with the customer's one
  clear next step if any ("reply with a photo of the damage").
- Close: named human, direct reply path, realistic response timeframe.
- Length: under 150 words unless complexity justifies more; cut policy recitals
  the customer did not ask about.

### 4. Tone calibration
- Match the store voice sample; without one, plain and warm beats guessed slang.
- Angry customer: shorter sentences, no defensiveness, no mirroring insults,
  concrete remedy early. Firmer variant only sets boundaries, never threatens.
- Repeat contact: acknowledge the history ("second time writing about this")
  instead of treating it as a first ticket.

### 5. Macro extraction
- After drafting, ask: will this recur? If yes, produce the macro version with
  placeholders {{first_name}}, {{order_number}}, {{delivery_estimate}},
  {{remedy}} and a "do not use when" note.
- Macros carry the same guardrails: placeholders for facts, never pre-filled
  promises.

### Decision table: remedy and tone choices
| Situation | Draft approach | Avoid |
|---|---|---|
| Parcel late, tracking moving | New estimate from carrier data + check-back date | Guaranteeing a date you do not control |
| Parcel late, tracking stalled | Carrier trace today + reship/refund choice by a date | "Please wait longer" with no deadline |
| Damaged item, photo provided | Approved remedy (reship/refund) + prepaid return if policy | Demanding return before remedy if policy says otherwise |
| Wrong item sent | Own the error, correct item + return label | Blaming the warehouse by name |
| Change-of-mind return | Policy window + steps + refund timing | Guilt-tripping or hidden restocking fees |
| Chargeback threat | Calm resolution path + date; flag for owner | Admitting liability or arguing the threat |
| Abusive language | Short, factual, boundary-setting; owner decides service | Matching tone or sarcasm |
| Policy does not cover it | Honest no + what you can do instead | Inventing an exception the owner did not approve |

## Scoring rubric (weighted, 100 points)
Grade drafts and macros before they enter the library or get sent.

| Criterion | Weight | Full marks | Zero marks |
|---|---|---|---|
| Specific acknowledgement | 20 | Names their exact problem | Generic apology template |
| Factual accuracy | 25 | Only verified facts, gaps marked | Invented tracking/dates/policy |
| Resolution clarity | 20 | Remedy + date + one next step | Vague "we'll look into it" |
| Offer discipline | 15 | Matches owner approval exactly | Upgraded remedy unapproved |
| Tone/voice fit | 10 | Matches voice sample, de-escalates | Defensive, cold, or over-familiar |
| Brevity/readability | 10 | Under 150 words, scannable | Policy essay |

Bands (judgement): 85+ ready for human approval to send; 65-84 fix the lowest
criterion; under 65 redraft. Any invented fact or unapproved promise caps the
score at 40 — accuracy and offer discipline are gates, not trade-offs.

## Output templates

### Short template (single ticket, chat reply)
```
Class: [WISMO/damaged/...] — [one-line summary]
Draft:
"[Reply ready to paste, named sign-off]"
Verify before sending: [facts/gaps to confirm]
```

### Full template (ticket + macro pack)
```
# Support draft — [ticket ref], [date]
## Class + summary + urgency flags
## Verified facts / gaps
## Reply draft (ready to paste)
## Softer / firmer variant (if tone-sensitive)
## Internal note: verify before sending; owner decision needed?
## Macro version (placeholders + do-not-use-when note)
## Follow-up trigger (date/event to check back, owner)
```

## Second worked example — edge case handled honestly (synthetic)
Synthetic example. Ticket: "Third email. Order 2210 still not here, tracking
dead for 9 days. Refund me today or I charge back and post everywhere."
Owner inputs: tracking genuinely stalled, policy allows refund after carrier
trace, owner approves refund now.
Output excerpt: Class: WISMO + chargeback threat — flag for owner. Draft:
"You are right to be fed up — this is your third email about order 2210 and
tracking has not moved in 9 days. I have refunded [amount] to your original
payment method today; banks usually show it within [owner-confirmed window].
No need to return anything if the parcel eventually turns up — keep it or
refuse delivery, either is fine. I am sorry we made you chase this. — [Name]"
Internal note: confirm refund actually queued before sending; do not promise
the bank's exact posting date. Note the pattern: own the history, remedy
first, no argument about the threat, verify-before-send note attached.

## Common failure modes and fixes
| Failure mode | Symptom | Fix |
|---|---|---|
| Generic apology | "Sorry for any inconvenience" opener | Name the specific problem instead |
| Invented status | Tracking story with no source | State only verified facts; mark gaps |
| Unapproved remedy | Full refund promised, owner said partial | Offer matches approval; A/B drafts if undecided |
| Policy recital | Three paragraphs of terms, no remedy | Remedy first; policy only if asked |
| Two asks | "Send photo and confirm address and..." | One clear customer next step |
| Liability admission | "Our negligence caused..." unapproved | Factual ownership of error; owner reviews legal wording |
| Data echo | Full address/card details repeated | Minimum necessary; never repeat card details |
| Macro misuse | Placeholder sent unfilled | Pre-send checklist; do-not-use-when note on macro |

## Copyable prompt snippets
Single ticket:
```
Draft a support reply. Customer message verbatim: [paste]. Verified facts:
[status, dates, tracking]. Policy: [shipping/returns/refund terms]. Remedy
I approve offering: [reship/refund/credit/nothing yet]. Voice: [sample or
formal/friendly], sign-off name: [name]. Classify the ticket, lead with a
specific acknowledgement, give the remedy with a date we can meet, one clear
next step, under 150 words. Mark anything unverified. Draft only — I approve
and send.
```
Macro library:
```
Turn these repeat tickets into macros: [paste 3-5 examples]. Policy: [terms].
Per macro: placeholders {{first_name}} {{order_number}} {{delivery_estimate}},
the draft, and a do-not-use-when note. No pre-filled promises.
```
De-escalation variant:
```
Here is my draft reply: [paste]. The customer is angry about [problem].
Give a softer and a firmer variant. Keep every fact and the remedy identical;
change tone only. Flag any line that admits liability or promises a date.
```

## Metrics to track
From the store's own helpdesk/inbox; targets are the owner's to set.
| Metric | Definition | Source | Cadence | Caution |
|---|---|---|---|---|
| First response time | Ticket created to first human reply | Helpdesk | Weekly | Auto-acknowledgements do not count |
| Resolution time | Created to resolved | Helpdesk | Weekly | Segment by ticket class |
| Repeat contact rate | Same customer/issue within 14 days | Helpdesk | Monthly | High rate = remedy or clarity problem |
| Ticket mix by class | Share per class (WISMO etc.) | Helpdesk tags | Monthly | Rising WISMO = shipping/PDP clarity issue |
| Refund/reship rate | Remedies per 100 orders | Store + helpdesk | Monthly | Watch after policy or carrier changes |
| Macro usage + edits | Sends per macro, edits before send | Helpdesk | Monthly | Heavily edited macro needs rewriting |
| Chargebacks after contact | Chargebacks where support was contacted | Payment provider | Monthly | Review those threads for missed deadlines |

## Tools and data sources
- The ticket itself, verbatim, plus order/tracking facts the owner verified.
- Store policy pages (shipping, returns, warranty) — the current published terms.
- Helpdesk macro library, if one exists, to match placeholders and voice.
- Carrier tracking page the owner checked; screenshots beat memory.
- Past replies the owner liked, as voice samples.

## FAQ
**Can this send replies automatically?** No. Drafts only; a human approves
every send, especially refunds, reships, and anything legal-adjacent.
**What if facts are missing?** The draft marks gaps and either asks the owner
or uses an honest holding line with a check-back date.
**Customer is abusive — what changes?** Shorter, factual, boundary-setting
draft; the owner decides whether to continue service.
**Reply in the customer's language?** Yes, with a translation note for the
owner so they approve what they are sending.
**When does a reply become a macro?** When the same class recurs with the same
remedy; placeholders replace facts, never promises.
**Chargeback already filed?** Draft calmly, flag for the owner, and follow the
payment provider's evidence process — do not argue with the customer by email.

## Install
Copy this folder to `~/.claude/skills/support-replies/` (Claude Code, all
projects) or `.claude/skills/support-replies/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.

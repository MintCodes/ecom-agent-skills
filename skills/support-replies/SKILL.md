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

## Install
Copy this folder to `~/.claude/skills/support-replies/` (Claude Code, all
projects) or `.claude/skills/support-replies/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.

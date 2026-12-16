---
name: ugc-ad-scripts
description: Generate honest UGC-style ad hooks and short video scripts for ecommerce products. Use when the user asks for UGC scripts, ad hooks, TikTok/Reels/Shorts ad ideas, creative angles, or 10-30 ad variants for testing.
license: MIT
---

# UGC Ad Scripts

## When to use
- User needs creative volume for Meta/TikTok testing
- A winning ad fatigued and needs fresh angles on the same product
- Creator brief needed before hiring UGC creators
- Do NOT use to script fake testimonials or reviews presented as real customers

## Inputs needed
Ask for anything missing in one message; do not guess facts the user has not given.
- Product, price, and the one demonstrable thing it does on camera
- Target buyer, their top 3 objections, and what they currently use instead
- Proof the user actually has: real reviews, before/after they can show, guarantees
- Platform, length (15/30/60 s), and whether a real creator or AI presenter will film it

## Workflow
1. List angles first, scripts second: problem, demo, objection-killer, comparison,
routine/day-in-life, mistake/myth, unboxing, FAQ-answer. Pick angles the product can prove on
camera.
2. Write hooks (first 3 seconds) as spoken lines plus on-screen text. Each hook names the buyer
or problem, never 'you won't believe'.
3. Script structure per variant: hook, problem in buyer's words, demo moment, proof or
guarantee, soft CTA. Timestamp beats for 30 s scripts.
4. Vary one variable per batch (hook, angle, or CTA) so test results mean something. Label
batches A/B/C.
5. Write the creator brief: framing, lighting, must-show shots, lines that must be exact
(claims), lines to improvise.
6. Add captions/subtitle text and a pinned-comment line for each script.

## Output format
- Angle map table: angle, buyer, proof needed
- 10-30 hooks grouped by angle
- Full scripts with timestamps and on-screen text
- Creator brief (shots, exact-claim lines, do-not-say list)
- Testing plan: which batch first, what metric decides, kill rule the user sets

## Worked example
Synthetic example. Product: posture cushion. Hook: 'Desk workers: your 3 pm back ache is a chair
problem.' Script beat 0-3 s hook to camera, 3-10 s slouch demo, 10-22 s cushion demo sitting
upright, 22-30 s '30-day returns if your back disagrees — link below.'

## Guardrails
- An AI presenter or actor must never claim to be a customer or to have used the product if they
  have not; disclose AI where the platform requires it.
- No invented results, timelines, discounts, or 'sold out' claims.
- Health/beauty/finance claims: only what the user can substantiate; flag regulated wording.
- Do not copy a competitor's script verbatim; angles may be similar, lines must be original.

## Quality checklist
- [ ] Every script has a demonstrable demo moment
- [ ] Hooks name buyer/problem in 3 seconds
- [ ] No fake-customer claims
- [ ] Claims match user-supplied proof
- [ ] Batches vary one variable at a time

## Ask first (intake template)
If inputs are missing, ask these in one message and wait:

1. Product, price, what it demonstrably does on camera?
2. Buyer, top objections, current alternative?
3. Real proof available (reviews, guarantee)?
4. Platform, length, real creator or AI presenter?

## Edge cases
- Product cannot be demoed visually: use routine, comparison, or screen-record angles instead.
- Creator refuses exact-claim lines: simplify claims, never pressure a creator to overclaim.
- Winning script fatigues: keep angle, rotate hook and first shot only.

## Handoffs
- Angles from review-mining customer language.
- Objection scripts pair with pdp-conversion-audit fixes.

## Install
Copy this folder to `~/.claude/skills/ugc-ad-scripts/` (Claude Code, all
projects) or `.claude/skills/ugc-ad-scripts/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.

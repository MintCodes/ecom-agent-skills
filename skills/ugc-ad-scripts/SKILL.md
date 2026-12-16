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

## Deep dive: detailed sub-steps

### 1. Angle selection before scripts
- List candidate angles: problem, demo, objection-killer, comparison, routine,
  mistake/myth, unboxing, FAQ-answer, before/after (only if real and showable).
- Score each angle on one question: can this be proved on camera in under
  10 seconds with what the user actually has? Angles that need invented results
  are cut, not softened.
- Pick 3-5 angles for the first batch. Volume comes from hooks per angle, not
  from scripting every angle at once.

### 2. Hook writing (first 3 seconds)
- Each hook names the buyer or the problem in spoken words, mirrored in on-screen
  text for muted autoplay.
- Write hooks in three families: call-out ("Desk workers..."), mistake ("Stop
  stretching your neck like this"), and demo-first (show the thing working,
  then speak). Label the family so test results are readable.
- Ban empty openers: "you won't believe", "POV: you found the best...", any
  superlative the product cannot prove.

### 3. Script beats
- 15 s: hook (0-3), demo (3-11), proof/guarantee + CTA (11-15).
- 30 s: hook (0-3), problem in buyer words (3-10), demo (10-22), proof (22-27),
  soft CTA (27-30).
- 60 s: add objection handling and a second demo angle; do not pad a 30 s idea.
- Every beat gets: spoken line, on-screen text, shot description. If a beat has
  no visual, it is a voiceover over nothing — rewrite it.

### 4. Claims discipline
- Exact-claim lines (price, guarantee, results, timelines) are written verbatim
  in the brief; creators improvise everything else.
- Each claim maps to proof the user supplied. No proof, no claim — the script
  uses a demo or guarantee instead.
- AI presenters/actors never claim personal use or customer status. Disclosure
  follows platform rules; note it in the brief.

### 5. Batch design
- One variable per batch: hooks (same script body), angle (same hook family),
  or CTA (same everything else). Label batches A/B/C with the variable named.
- Decide the kill rule before launch with the user: metric, threshold, minimum
  spend/impressions. The skill proposes the structure; the user sets numbers
  from their own account history, never invented benchmarks.

### Decision table: angle and format choices
| Situation | Angle/format | Avoid |
|---|---|---|
| Product demos visually in seconds | Demo-first hook, 15-30 s | Talking-head explanation |
| Benefit is invisible (sleep, focus) | Routine + honest timeframe language | Fake before/after |
| Price objection dominates | Objection-killer: cost-per-use maths user verifies | Invented discount or "sold out" |
| Strong real reviews exist | FAQ-answer using real questions, quoted with permission | Scripted fake testimonial |
| Comparison shopping is common | Honest comparison vs the alternative buyers use | Naming/knocking a competitor with unproven claims |
| Creator is an actor/AI | Presenter framing: "here's how it works" | "I've used this for months" |
| Winning ad fatiguing | Same angle, new hook + first shot | Rewriting everything at once |

## Scoring rubric (weighted, 100 points)
Grade each script before it goes to a creator or into production.

| Criterion | Weight | Full marks | Zero marks |
|---|---|---|---|
| Hook clarity (3 s) | 25 | Buyer/problem named, on-screen text matches | Generic or clickbait opener |
| Demonstrability | 20 | Core benefit shown, not just said | All claims, no visual proof |
| Claims honesty | 20 | Every claim maps to user proof | Invented results/timelines |
| Structure/pacing | 10 | Beats timestamped, no dead air | Rambling single take |
| CTA quality | 10 | One soft, specific next step | Three CTAs or fake urgency |
| Creator usability | 10 | Exact lines vs improvise clearly split | Word-for-word robot script |
| Captions/accessibility | 5 | Caption text + pinned comment supplied | Audio-only message |

Bands (judgement): 85+ shoot it; 65-84 fix hook or demo first; under 65 new
angle. Any fake-customer framing or unprovable claim scores the script 0
regardless of other marks — honesty is a gate, not a trade-off.

## Output templates

### Short template (hooks only, chat reply)
```
Angles chosen: [3-5, one line each with proof needed]
Hooks by angle (spoken line | on-screen text):
A1. "..." | [text]
A2. ...
Claims used: [each claim -> proof source]
Do-not-say list: [lines creators must not add]
```

### Full template (script pack)
```
# UGC script pack — [product], [platform], [length], [date]
## Angle map (angle | buyer | proof needed | batch)
## Scripts (per variant: beats with timestamps, spoken line,
   on-screen text, shot, caption text, pinned comment)
## Creator brief (framing, lighting, must-show shots,
   exact-claim lines, improvise zones, do-not-say list, disclosure)
## Testing plan (batch order, one variable each, metric,
   kill rule set by user, what a win triggers next)
## Claims register (claim | proof supplied | where used)
```

## Second worked example — edge case handled honestly (synthetic)
Synthetic example. Input: user wants a script for a magnesium sleep gummy:
"Creator says it cured her insomnia in a week, like a real customer review."
Output excerpt: "I can't script that: a cure claim plus a fake-customer frame
is exactly what gets ads rejected and brands in trouble. Honest version that
still sells the routine angle — hook: 'My 10 pm wind-down, minus the doom-
scrolling.' Beats: gummies by the bedside book, lights low, phone on charge
outside the room, morning alarm shot with no outcome claim. Exact-claim line
is only what you can substantiate about ingredients; the guarantee carries
the close." Note the pattern: refuse the deceptive frame, keep the commercial
goal, rebuild on demonstrable routine + substantiated facts.

## Common failure modes and fixes
| Failure mode | Symptom | Fix |
|---|---|---|
| Fake testimonial | Actor claims personal results | Presenter framing; real reviews only, with permission |
| Hook with no buyer | "Check this out!" | Name buyer/problem in 3 seconds |
| Undemonstrable script | Talking head listing benefits | Find the visual moment or change angle |
| Claim drift in filming | Creator ad-libs a stronger result | Exact-claim lines + do-not-say list in brief |
| Testing chaos | 20 variants, everything differs | One variable per batch, labelled |
| Copying a competitor | Same lines, new face | Similar angle is fine; lines must be original |
| Platform rejection | Health/finance wording flagged | Substantiated claims only; flag regulated lines pre-shoot |
| No captions | Muted viewers get nothing | Caption text + on-screen hook in every script |

## Copyable prompt snippets
Hook batch:
```
Product: [name, price]. It demonstrably does this on camera: [demo].
Buyer: [one line]. Top objections: [3]. Proof I actually have: [reviews/
guarantee/none]. Write 15 hooks grouped by angle (problem, demo, objection,
mistake). Each hook: spoken line for the first 3 seconds + on-screen text.
No fake-customer claims, no invented results, no "you won't believe".
```
Full scripts from chosen hooks:
```
Turn hooks [A1, B2, C1] into 30-second scripts. Beats with timestamps:
hook, problem in buyer words, demo, proof/guarantee, soft CTA. Per beat give
spoken line, on-screen text, and shot. Add caption text and a pinned comment
per script. Exact-claim lines must use only this proof: [paste proof].
```
Creator brief:
```
Write a creator brief for these scripts: framing, lighting, must-show shots,
lines that must be exact, lines to improvise, do-not-say list, and disclosure
wording if an AI presenter or actor is used. One page, plain language.
```

## Metrics to track
Use the ad account's own numbers; thresholds are the user's to set.
| Metric | Definition | Source | Cadence | Caution |
|---|---|---|---|---|
| Hook rate | 3-second views / impressions | Ad platform | Per batch | Compare within same placement/audience |
| Hold rate | Views at 50% / 3-second views | Ad platform | Per batch | Weak hold = demo beat problem |
| CTR (link) | Link clicks / impressions | Ad platform | Per batch | Curiosity hooks inflate CTR, hurt conversion |
| Cost per result | Spend / purchases or leads | Ad platform + store | Per batch | Judge on the metric the user chose pre-launch |
| Landing conversion | Orders / sessions from the ad | Store analytics | Weekly | Ad promise must match PDP or this drops |
| Creative fatigue | Frequency + CTR trend per variant | Ad platform | Weekly | Rotate hook/first shot before new angle |
| Claims incidents | Rejections, complaints, takedowns | Platform + inbox | Per incident | Any incident triggers claims-register review |

## Tools and data sources
- User-supplied proof: real reviews (with permission), guarantee terms, demo footage.
- Review-mining themes and PDP objections, for buyer language.
- Ad account history the user shares, for kill-rule thresholds.
- Platform ad policies for the category (health, beauty, finance) — check current
  rules before scripting regulated claims.
- Creator's own past videos, to match lines to how they actually speak.

## FAQ
**How many variants should I test first?** One batch, one variable: typically
3-5 hooks on the strongest angle before scripting new angles.
**Can an AI presenter read these?** Yes, with presenter framing and platform
disclosure; never as a fake customer with invented experience.
**What if I have no reviews yet?** Demo, routine, objection, and guarantee
angles carry the script. Proof gets added when real reviews exist.
**Should creators follow the script word for word?** Exact-claim lines yes;
everything else is a guide so it sounds like a person, not a press release.
**A competitor's ad is working — can we copy it?** Copy the angle structure if
it fits your product; write original lines and use only your own proof.
**Who approves scripts before filming/spending?** A human. Nothing here is
published or boosted automatically.

## Install
Copy this folder to `~/.claude/skills/ugc-ad-scripts/` (Claude Code, all
projects) or `.claude/skills/ugc-ad-scripts/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.

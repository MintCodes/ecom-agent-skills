---
name: review-mining
description: Mine ecommerce product reviews for objections, praise themes, defect patterns and ad angles. Use when the user asks to analyse reviews, find why customers complain/return, get ad angles from customers, or summarise review exports.
license: MIT
---

# Review Mining

## When to use
- User has a review export (CSV/paste) from their store, Amazon, Etsy, Trustpilot
- Returns/complaints rising and cause unclear
- Need customer-language angles for ads, PDP, FAQ
- Do NOT use to write, buy, or fabricate reviews

## Inputs needed
Ask for anything missing in one message; do not guess facts the user has not given.
- Review export or pasted reviews, with star ratings and dates if available
- Product and variant mapping if reviews cover multiple products
- What decision this feeds: product fix, PDP rewrite, ad angles, supplier talk
- Return reasons data if available, to cross-check themes

## Workflow
1. Clean and count: total reviews, rating distribution, date range. State sample size honestly;
small samples get caveats, not percentages dressed as certainty.
2. Theme extraction: group into praise, objections, defects, sizing/fit, shipping, expectations
mismatch. Count mentions per theme; quote 1-2 short verbatim lines per theme.
3. Severity split: defects that break the product vs annoyances vs preference. Flag safety
issues immediately at the top.
4. Expectations audit: complaints that trace to PDP/photos/description overpromising — list the
exact page claim to fix.
5. Angle bank: customer phrases that can become hooks/headlines, marked as paraphrase vs
verbatim quote with permission needs.
6. Action list ranked: product fix, listing fix, support macro, supplier question — each tied to
theme counts.

## Output format
- Sample summary: count, distribution, date range, caveats
- Theme table: theme, mentions, share, example quotes
- Defect/severity list with safety flags first
- Expectations-mismatch fixes for the PDP
- Ad angle bank in customer language
- Ranked action list

## Worked example
Synthetic example. 212 reviews, 4.2 avg. Theme: 'runs small' 38 mentions, quotes 'order a size
up'. Action: add sizing note above add-to-cart and size-guide link in FAQ; ad angle: 'between
sizes? size up — 38 buyers said so' (only if user approves using the count).

## Guardrails
- Never invent reviews, counts, or quotes; verbatim means verbatim, trimmed with ellipses only.
- Small samples: say so, avoid false precision.
- Personal data in reviews (names, emails) stays out of outputs.
- Verbatim quotes in ads need the user's rights/permission check — flag it.

## Quality checklist
- [ ] Counts and sample size stated
- [ ] Themes ranked by mentions, not vibes
- [ ] Safety defects flagged first
- [ ] PDP expectation fixes named
- [ ] No invented quotes or numbers

## Ask first (intake template)
If inputs are missing, ask these in one message and wait:

1. Review export or paste, with ratings/dates.
2. Which products/variants are included?
3. Decision this feeds: fix, PDP, ads, supplier?
4. Return reasons data if you have it.

## Edge cases
- Under 30 reviews: qualitative themes only, no percentages as certainty.
- Reviews in multiple languages: theme in original, summarise in user's language, quote
  originals.
- Suspected fake reviews in the set: flag patterns, exclude from theme counts, say why.

## Handoffs
- Angles feed ugc-ad-scripts; objections feed cart-recovery-flows.
- Defect themes feed supplier talks and support macros.

## Detailed sub-steps

### 1. Intake and cleaning
- 1.1 Confirm source platform, product/variant scope, export date, and whether
  ratings/dates are included. Note missing fields as limits.
- 1.2 Deduplicate exact repeats; keep a count of removed duplicates.
- 1.3 Strip personal data (names, emails, order numbers) before analysis/output.
- 1.4 Separate suspected fake/incentivised reviews into a flagged subset with
  reasons; do not silently delete or silently include them.

### 2. Counting rules
- 2.1 State total N, rating distribution, date range before any theme claim.
- 2.2 A review can count in multiple themes; say so, so shares need not sum to 100%.
- 2.3 Count mentions, not sentiment vibes. Define each theme in one line so a
  second pass would group the same way.
- 2.4 Small samples (under ~30): qualitative themes only, no percentage certainty.
  Medium samples: percentages with N shown next to them, always.

### 3. Theme extraction
- Praise: what buyers say worked, in their words.
- Objections: hesitations, price/value, comparisons mentioned.
- Defects: broken, faulty, safety-relevant — safety flagged first, separately.
- Fit/sizing, shipping/packaging, expectations mismatch (page promised X, got Y).
- For each theme: mention count, share of N, 1-2 short verbatim quotes (trimmed
  with ellipses only), variant split if variants differ.

### 4. Expectations audit
- Map each mismatch complaint to the exact PDP claim/photo/FAQ line that set the
  expectation. Quote the page claim; propose the fix next to it.
- Distinguish product problem (fix product/supplier) from page problem (fix copy).

### 5. Angle bank and actions
- Collect customer phrases; mark verbatim vs paraphrase. Verbatim use in ads needs
  the user's rights/permission check — flag, do not assume.
- Rank actions by mention count x severity, not by how easy they are.

## Decision tables

| Situation | Do this | Do not do this |
|---|---|---|
| N under 30 | Themes + quotes, caveat prominent | Percentages presented as certainty |
| Safety defect mentioned once | Flag at top, recommend user review | Bury it under higher-count themes |
| Theme is really a PDP overpromise | List page claim to fix | Recommend product redesign first |
| Suspected fake reviews present | Flag subset, exclude from counts, say why | Accuse named reviewers publicly |
| Reviews span variants | Split themes by variant where counts allow | Blend a variant defect into whole range |
| Multi-language set | Theme in original, summarise in user language | Machine-translate quotes and call them verbatim |
| Return reasons contradict reviews | Report both, note the tension | Pick the source that fits the story |

| Action type | Trigger | Owner to suggest |
|---|---|---|
| Product/supplier fix | Defect theme, severity high | User / supplier |
| Listing fix | Expectations mismatch theme | PDP owner |
| Support macro | Repeated question/objection | Support |
| Ad angle | Praise phrase repeated by buyers | Marketing, with permission check |
| FAQ addition | Same pre-purchase doubt in reviews | PDP owner |

## Scoring rubric (theme priority, weighted)

Score each theme 0-5 per row; weights sum to 100. This ranks attention, it does
not measure truth — mention counts stay visible beside scores.

| Criterion | Weight | 0 looks like | 5 looks like |
|---|---:|---|---|
| Mention frequency | 30 | Single mention in large N | Top theme by count |
| Severity | 30 | Preference/taste | Product broken or safety-relevant |
| Fixability | 15 | Needs new supplier/tooling | Copy/FAQ fix this week |
| Revenue linkage | 15 | No link to returns/conversion shown | Tied to return reasons supplied |
| Evidence quality | 10 | Vague one-liners | Specific, dated, variant-tagged |

- Priority = sum(score/5 x weight). Safety themes bypass ranking: flag first.
- Show N and counts with every score; a high score on tiny N carries a caveat.

## Output templates

### Short template (chat summary)
```markdown
Review mining — [product], N=[n], [date range], avg [x] (as supplied)
Top themes: [theme] ([count]/[N]) "[short verbatim]"; [theme] ([count]/[N]) ...
Safety flags: [none seen / details]
PDP fixes: [page claim] -> [proposed fix]
Angles (paraphrase unless marked verbatim): [phrases]
Next actions ranked: 1) ... 2) ... 3) ...
Caveats: [sample size / missing fields / flagged subset]
```

### Full template (report)
```markdown
# Review Mining — [product] — [date]
## Sample: source, N, distribution, date range, cleaning, flagged subset
## Theme table: theme | definition | mentions | share of N | example quotes
## Severity list (safety first) with variant split
## Expectations audit: complaint -> page claim -> fix
## Angle bank: phrase | verbatim/paraphrase | permission note
## Priority scores (rubric) with counts
## Ranked actions: product / listing / support / supplier
## Limits: what this sample cannot tell you
```

## Worked example 2 (bad / edge case, synthetic)

Synthetic example — what not to do. From 11 reviews an agent announces "73% of
customers hate the sizing" and invents a quote to illustrate it. Problems: tiny
sample dressed as precision, percentage without N, fabricated quote. Correct
handling: "11 reviews supplied; 8 mention sizing, quotes: 'order a size up'
(verbatim). Too small for percentages — treat as a signal to check the size guide
and gather more reviews." Lesson: honest N beats dramatic percentages, and a
quote that is not verbatim is not a quote.

## Common failure modes and fixes

| Failure | Symptom | Fix |
|---|---|---|
| False precision | Percentages from tiny N | Show N; qualitative under ~30 |
| Invented/embellished quotes | Quote not in export | Verbatim only, ellipses for trims |
| Sentiment-only summary | "Mostly positive" with no counts | Theme table with mention counts |
| Safety buried | Defect listed under praise | Safety flags first, always |
| Variant blending | One variant's defect smeared | Split by variant where possible |
| Fake reviews included silently | Inflated praise theme | Flag subset, exclude, state reasons |
| Angles without permission note | Verbatim quote straight into ad | Mark verbatim; flag rights check |

## Copyable prompt snippets

```text
Run review-mining on the export I paste below. State N, rating distribution and
date range first. Theme table with mention counts and 1-2 verbatim quotes per
theme. Flag safety issues first. No invented quotes or percentages without N.
Decision this feeds: [product fix / PDP / ads / supplier].
```

```text
Mine these reviews only for expectations mismatch: map each complaint to the
exact product-page claim that set the expectation, and propose the copy fix.
```

```text
Build an ad angle bank from these reviews. Mark every phrase verbatim or
paraphrase, and flag which verbatim lines need a permission check before use.
```

## Metrics to track

- N and rating distribution per mining run, with date range (comparability).
- Theme mention counts/shares over time using identical theme definitions.
- Safety/defect mentions per run (count, variant, action taken).
- Return-reason counts alongside review themes, where user supplies them.
- Actions shipped from prior runs and whether the theme count moved next run
  (report movement; do not claim causation from counts alone).

## Tools and data sources

- User-supplied review exports/pastes (store, Amazon, Etsy, Trustpilot, etc.).
- Return-reasons data the user supplies, for cross-checking themes.
- The live PDP/FAQ the user points to, for the expectations audit.
- Spreadsheet or text file for theme definitions so repeat runs stay comparable.
- No review generation, buying, or scraping against platform terms.

## FAQ

**How many reviews do I need?** Any number can be mined; under ~30 keep it
qualitative. Larger, dated, variant-tagged sets support stronger comparisons.
**Can I use quotes in ads?** Only with your own rights/permission check; this
skill flags verbatim lines, it does not clear them.
**What about 1-star rants with no detail?** Count them in distribution, theme
only what they actually state; do not infer a defect they did not describe.
**Reviews mention a competitor — use it?** Report the comparison buyers made;
do not turn it into a claim about the competitor without separate verification.
**How often should I re-mine?** After a product/listing change has had time to
collect new reviews, reusing the same theme definitions.

## Install
Copy this folder to `~/.claude/skills/review-mining/` (Claude Code, all
projects) or `.claude/skills/review-mining/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.

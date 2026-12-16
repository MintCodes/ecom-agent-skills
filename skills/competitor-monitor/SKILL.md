---
name: competitor-monitor
description: Track and compare ecommerce competitors: pricing, offers, bundles, positioning, ads and changes over time. Use when the user asks about competitors, competitor pricing, market comparison, who else sells this, or a weekly competitor check.
license: MIT
---

# Competitor Monitor

## When to use
- Before pricing or repositioning a product
- Weekly/monthly competitor watch with a change log
- User found a cheaper rival and wants a response plan
- Do NOT use to copy competitor copy, images, or branding, or to scrape against a site's terms

## Inputs needed
Ask for anything missing in one message; do not guess facts the user has not given.
- User's product, price, offer, shipping/returns terms
- Competitor names/URLs (verify each is the right company, not a namesake)
- Markets/countries and currency to compare in
- Previous snapshot if this is a repeat check, for change detection

## Workflow
1. Verify identity first: right company, right product line, official store vs marketplace
resellers. Note lookalike/fake stores separately — do not mix their prices in.
2. Capture per competitor with date: hero price, compare-at, bundle structure, shipping
cost/time, returns, guarantee, headline claim, proof shown, channels/ads visible.
3. Normalise comparison: total cost to buyer (product + shipping), per-unit price for bundles,
currency converted with rate and date noted.
4. Positioning map: who owns cheap, premium, fastest, most proof, niche audience. Find the gap
nobody owns that the user can honestly claim.
5. Change log vs previous snapshot: what moved, when seen, likely intent. Label inference as
inference.
6. Response options ranked: ignore, match, out-bundle, out-proof, niche down. Include margin
warning if matching price.

## Output format
- Comparison table with dated facts and source URLs
- Total-cost normalisation, currency/rate noted
- Positioning map and the open gap
- Change log (repeat checks) with inference labelled
- Response options ranked with risks

## Worked example
Synthetic example. Table row: 'Rival A — 39 EUR + 5.90 shipping, 14-day returns, headline:
lightest in class (unverified claim), checked 2026-12-16.' Gap noted: nobody offers 60-day
returns in this set.

## Guardrails
- Date every fact; prices change, stale data must be labelled stale.
- Verify company identity before comparing; flag fake/lookalike stores separately.
- Competitor claims are reported as their claims, not as truth.
- Respect site terms and robots; use public pages the user can view, no credential sharing.

## Quality checklist
- [ ] Identity verified per competitor
- [ ] Every price dated with source
- [ ] Total cost incl. shipping compared
- [ ] Inference labelled, facts separated
- [ ] Fake stores flagged, not averaged in

## Ask first (intake template)
If inputs are missing, ask these in one message and wait:

1. Your product, price, offer terms?
2. Competitor URLs (official stores)?
3. Markets and currency?
4. Previous snapshot for change detection?

## Edge cases
- Competitor is a marketplace seller swarm: compare the top 3 listings, label reseller pricing
  separately.
- Fake store undercuts everyone: flag via brand-impersonation-check, exclude from price table.
- No direct competitor: compare substitutes and the do-nothing option.

## Handoffs
- Positioning gap feeds product-descriptions-seo titles.
- Price moves inform cart-recovery incentive caps.

## Detailed sub-steps

### 1. Identity verification (per competitor)
- 1.1 Open the official store URL the user supplied; confirm brand name, legal/footer
  identity, and product line match the intended competitor.
- 1.2 Separate official store, authorised retailers, marketplace resellers, and
  lookalike/fake stores into different rows. Never average them together.
- 1.3 If identity is ambiguous (same name, different company), stop and ask the user
  which entity they mean before capturing any price.
- 1.4 Record: canonical URL, country storefront checked, date and time, currency shown.

### 2. Capture sheet (per competitor, same fields every time)
- Hero product: name, variant, size/quantity, headline price, compare-at price.
- Offer mechanics: bundle tiers, subscribe discount, gift-with-purchase, threshold
  for free shipping, promo code visibility.
- Fulfilment terms: shipping cost, shipping time claim, returns window, who pays
  return shipping, guarantee/warranty wording.
- Positioning: headline claim verbatim, sub-headline, proof shown (reviews count as
  displayed, badges, press mentions as displayed), target audience cues.
- Channels visible: marketplaces, retail stockists, ad/social presence the user
  can point to. Do not infer ad spend from visibility.

### 3. Normalisation
- Convert every price to total cost to buyer: product + shipping to the same market.
- For bundles, also show per-unit price and the minimum spend to unlock the tier.
- Convert currency only when needed; note rate source and date, keep original price.
- Align variants (same size/quantity) or flag "not like-for-like" explicitly.

### 4. Positioning and change detection
- Map each competitor on: price tier, speed, proof strength, niche focus, returns.
- Mark claims as "their claim, unverified" unless independently checked.
- Diff against the previous snapshot field by field; unchanged fields say "no change
  seen", not "unchanged" (you only saw one page on one date).

## Decision tables

| Situation | Do this | Do not do this |
|---|---|---|
| Rival cheaper on headline, pricier with shipping | Compare total cost; say so plainly | Report headline gap as the gap |
| Compare-at price with no history | Report as displayed, label unverified | Call it a fake discount without evidence |
| Fake/lookalike store undercuts all | Exclude from table, hand to brand-impersonation-check | Average it into market price |
| Marketplace resellers vary widely | Show top 3 listings, label reseller pricing | Pick the cheapest as "the competitor price" |
| Rival claim sounds false | Quote it as their claim, note unverified | Repeat it as fact or accuse without proof |
| No previous snapshot | Baseline only, no change claims | Invent a trend from one check |
| Price changed since last check | Date both values, note likely intent as inference | Present inferred intent as known motive |

| Response option | Consider when | Main risk |
|---|---|---|
| Ignore | Gap is small or rival is not like-for-like | Missing a real shift if repeated |
| Match price | Margin survives at matched total cost | Margin erosion, race to bottom |
| Out-bundle | Your unit economics favour bundles | Complexity, returns on bundles |
| Out-proof | You have honest proof they lack | Proof must stay verifiable and dated |
| Niche down | A segment is underserved by all rivals | Smaller addressable market |

## Scoring rubric (positioning strength, weighted)

Score each competitor 0-5 per row; weights sum to 100. Scores are judgement aids,
not measurements — show the evidence behind each score.

| Criterion | Weight | 0 looks like | 5 looks like |
|---|---:|---|---|
| Total-cost competitiveness | 25 | Highest total cost in set | Lowest like-for-like total cost |
| Offer clarity | 15 | Terms hidden or contradictory | Price, shipping, returns clear above fold |
| Proof shown | 20 | No proof, or unverifiable badges | Dated, attributable proof on page |
| Shipping/returns terms | 20 | Slow, costly, short returns | Fast claim, low cost, generous returns |
| Niche/audience focus | 10 | Generic for everyone | Clear segment, language matches it |
| Guarantee/risk reversal | 10 | None stated | Clear guarantee with conditions stated |

- Weighted score = sum(score/5 x weight). Report per-criterion scores, not just total.
- Never score a fake store in this rubric; flag it separately.

## Output templates

### Short template (chat / weekly note)
```markdown
Competitor check — [date], market [X], currency [Y]
- [Rival]: [price] + [shipping] = [total]; returns [n]d; headline: "[verbatim]"
- Change since [last date]: [field] [old] -> [new] (seen [date]); intent: [inference]
- Gap nobody owns: [gap]
- Suggested response: [option] because [evidence]; risk: [risk]
```

### Full template (report)
```markdown
# Competitor Monitor — [product] — [date]
## Scope: competitors, markets, currency, sources, identity checks
## Comparison table (dated, source URL per row)
| Competitor | Variant | Price | Shipping | Total | Returns | Headline claim |
## Normalisation notes: per-unit, currency rate + date, like-for-like flags
## Positioning map + open gap
## Change log vs [previous date] (inference labelled)
## Rubric scores with evidence per criterion
## Response options ranked, with margin warning where relevant
## Unverified / stale / not checked
```

## Worked example 2 (bad / edge case, synthetic)

Synthetic example — what not to do. An agent reports: "Rival B is 30% cheaper,
match them today." Problems: the price came from an undated marketplace reseller
listing, shipping was excluded, the variant was half the size, and the store was a
lookalike using the rival's logo. Correct handling: verify identity, exclude the
lookalike and flag it, compare like-for-like total cost from the official store,
date every figure, and only then discuss matching — with a margin check first.
Lesson: a dramatic gap is a reason to verify harder, not to act faster.

## Common failure modes and fixes

| Failure | Symptom | Fix |
|---|---|---|
| Namesake mix-up | Wrong company's prices in table | Identity step 1.1-1.3 before capture |
| Headline-only comparison | "Cheaper" rival costs more delivered | Always normalise to total cost |
| Stale prices quoted as current | Old snapshot, no date | Date every fact; label stale data stale |
| Fake store averaged in | Impossible low price skews market | Exclude, flag, hand off for takedown |
| Inference as fact | "They cut price to kill us" | Label intent as inference with evidence |
| Copying rival copy | Lifted headlines/claims | Report claims; write your own positioning |
| One-check trend | "Prices are falling" from one visit | Baseline first; trend needs repeat checks |

## Copyable prompt snippets

```text
Run competitor-monitor on these official stores: [URLs]. My product/price/terms:
[details]. Market/currency: [X]. Date every price, compare total cost incl.
shipping, flag any lookalike stores separately, and rank response options.
Do not copy competitor copy.
```

```text
Weekly competitor check: compare against the snapshot I paste below. Show only
fields that changed, with old/new values and dates. Label any inferred intent
as inference. If nothing changed, say "no change seen" per competitor.
```

```text
A rival looks much cheaper: [URL]. First verify it is the official store and
like-for-like variant, then normalise total cost before suggesting any response.
```

## Metrics to track

- Total-cost gap vs each rival (same market/variant), per check date.
- Number of fields changed per competitor per period (change log count).
- Returns-window and shipping-time claims over time (as displayed, dated).
- How often a flagged lookalike appears in competitor searches (count, dated).
- Response actions taken and the next check's observed rival move (no causal claim
  without evidence).

## Tools and data sources

- Official competitor store pages the user can view (primary source, dated).
- User's own store analytics/pricing sheet for the home row of the table.
- Previous snapshots saved by the user/agent (change detection baseline).
- Public RDAP/hosting clues only to help flag lookalikes, not for pricing.
- Currency converter of user's choice; record rate and date when converting.
- No scraping against site terms, no credential sharing, no fake accounts.

## FAQ

**How often should I run this?** Weekly for fast-moving offers, monthly otherwise;
the cadence matters less than using identical fields each time.
**Can you check ads competitors run?** Only what is publicly visible and attributable;
report it as observed on a date, never as spend or performance.
**What if a competitor hides shipping until checkout?** Report "shipping not shown
before checkout" as a finding; do not invent a figure.
**Should I match a lower price?** Only after like-for-like total-cost and margin
checks; the decision table above lists alternatives worth pricing first.
**What about a rival in another country/currency?** Compare in the buyer's market,
note conversion rate/date, and flag duties/taxes you could not verify.

## Install
Copy this folder to `~/.claude/skills/competitor-monitor/` (Claude Code, all
projects) or `.claude/skills/competitor-monitor/` (one project), or paste this
file into any AI chat as instructions. No API keys, no scripts,
nothing runs automatically — the agent follows the workflow above
and a human approves anything customer-facing before it is used.
